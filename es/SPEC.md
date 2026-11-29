# SPEC · Planificador diario

Especificación funcional y técnica. Describe **qué** hace la aplicación y **por qué**; el **cómo** (lenguaje,
almacén, alojamiento, autenticación) depende de las respuestas de `ONBOARDING.md`. Los nombres de campo van en
inglés (`snake_case`) para que las tres versiones del kit compartan el mismo modelo. Los textos que ve el usuario se
traducen a su idioma (ver §11).

---

## 1. Qué es y para qué

Una web privada, para una sola persona, con la que planificar el día en unos **5 minutos** y luego seguirlo.

Principios:
- **Mañana empieza en blanco.** Lo que no se hace hoy no pasa solo a mañana: va a *En espera* y cada tarde se decide
  otra vez qué entra.
- **Una sola tarea más importante (MIT) por día.**
- **Nada se pierde ni se esconde.** Todo lo abierto está en alguna columna; lo antiguo se señala para decidir.
- **El almacén manda.** La web es la pantalla: los datos viven en Notion, AppFlowy o una base local (según el
  cuestionario). Si el almacén no responde, la web no finge haber guardado nada.
- **Rápida en el móvil y en el PC.** Una sola web adaptable; en el móvil se puede instalar en la pantalla de inicio.

## 2. Conceptos

| Concepto | Definición |
|---|---|
| **Día lógico** | El día cambia a una hora configurable (por defecto **04:00**), no a medianoche, para poder cerrar el día pasadas las 00:00. Se calcula en la zona horaria del usuario. |
| **Laborable** | Día de la semana configurado (por defecto lunes a viernes) que **no** es festivo ni día libre. |
| **Siguiente laborable** | El primer laborable después de hoy. La pestaña «Mañana» lleva su nombre cuando no es el día siguiente (un viernes se llama «Lunes»). |
| **Laborable anterior** | El último laborable antes de hoy. Las ventanas «(laborable anterior, hoy]» recogen lo que cayó en fin de semana o festivo. |
| **Festivo** | Día festivo de uno o varios calendarios país + región elegidos por el usuario (librería offline, p. ej. `holidays` en Python o `date-holidays` en JS). |
| **Día libre** | Rango de fechas propio (vacaciones, festivos locales que la librería no trae). Máx. 92 días por rango. |
| **MIT** | *Most Important Task*: la tarea más importante de una fecha. Una por fecha. |
| **Decidir (⚠)** | Señal en una tarea de En espera, no agendada, que lleva **≥ 3 días** allí (sin contar festivos ni días libres; los fines de semana sí cuentan). |
| **Agendada** | Tarea abierta con `due` en el futuro que no está en Hoy ni en Mañana. |
| **Delegada** | Tarea con `status = blocked`, `delegated_to` y `follow_up` (fecha en la que vuelve a Hoy). |
| **Candado** | Una delegada que ha vuelto a Hoy por su seguimiento se ve con candado: no se puede mover, solo completar o reabrir. |

## 3. Modelo de datos

### 3.1 Tarea (`tasks`)

| Campo | Tipo | Significado |
|---|---|---|
| `id` | texto (UUID o id del almacén) | Identificador. |
| `title` | texto ≤ 500 | Título. |
| `status` | select: `not_started`, `doing`, `blocked`, `completed`, `archived` | Estado. `archived` = borrada desde la web (no se borra la fila). |
| `day` | select: `today`, `tomorrow`, `waiting` o vacío | Columna. **`waiting` y vacío significan lo mismo** (En espera) y las reglas los tratan igual; agendar y delegar lo dejan vacío, crear lo pone en `waiting` (o `today` si `due` = hoy). |
| `waiting_since` | fecha | Se pone al entrar en En espera; se borra al salir. Base para Decidir (si falta, `created`). |
| `mit_of` | fecha | Fecha de la que es MIT. Única por fecha. |
| `due` | fecha | Fecha límite / fecha agendada. |
| `effort` | select: S, M, L | Esfuerzo (S = 0,5 h, M = 1,5 h, L = 3 h; vacío = M). Se muestra como etiqueta. |
| `delegated_to` | texto ≤ 100 | Persona a la que se delega. |
| `follow_up` | fecha | Día en que la delegada vuelve a Hoy. |
| `inbox_source` | relación → Inbox | Nota de la que salió la tarea. |
| `created` | fecha-hora | Creación (la escribe la app si el almacén no la da). |
| `completed_on` | fecha | Día **lógico** en que se marcó hecha; se borra al reabrir. |
| `postponed` | número | +1 cada vez que la tarea sale de Hoy sin hacerse (al cerrar el día o en el paso a del job). |
| `last_edited` | fecha-hora | La da el almacén; se usa en el paso h. |

Campos libres opcionales del almacén (prioridad, contexto, etiquetas, proyecto) se pueden mostrar, pero la lógica no
depende de ellos.

### 3.2 Nota del Inbox (`inbox`)

| Campo | Tipo | Significado |
|---|---|---|
| `id`, `title`, `notes` | texto | La nota. |
| `status` | select: `to_triage`, `archived`, … o vacío | Se muestran las `to_triage` **y las que no tienen estado**. |
| `created` | fecha-hora | Creación. |
| `tasks` | relación inversa de `inbox_source` | Tareas que salieron de la nota. |

La web **nunca archiva ni borra notas**; solo crea tareas enlazadas. Una nota puede dar varias tareas.

### 3.3 Estado local (`data/`)

Ficheros pequeños en un volumen de la app (no en el almacén), escritos de forma atómica (escribir a temporal +
renombrar) y con cerrojo entre procesos:

- `state.json`: `installed` (fecha de la primera instalación), `closed` (último día lógico cerrado), `job` (fecha,
  pasos hechos, intentos, error, caducado), `carried` (ids que el paso a sacó de Hoy), `recur` ({plantilla: tarea y
  fecha creada}), `auto_tomorrow` (ids ya movidos a Mañana al abrir el cierre ese día).
- `settings.json`: zona horaria, calendarios de festivos, días libres, plantillas repetitivas.
- `heartbeat`: marca de tiempo del job.
- `events/AAAA-MM.jsonl`: registro de uso (§9).

Permisos 600 / carpeta 700. Si un fichero está corrupto o falta, se usan los valores por defecto de la configuración.

## 4. Columnas y orden

Clasificación de cada tarea (no archivada):

1. `day = today` → **Hoy** (las completadas, tachadas abajo).
2. `day = tomorrow` → **Mañana**.
3. Completada y sin columna → no se muestra (solo en Historial).
4. `status = blocked` con `follow_up` → **Delegadas**.
5. Todo lo demás abierto → **En espera**.

Orden de **En espera**: primero las de Decidir (más días arriba); luego por `due` ascendente (sin fecha al final; a
igualdad, las más antiguas arriba; después por título); al final las agendadas. Plegada si tiene más de 8.

Pantalla **Hoy**, de arriba abajo:
1. Aviso «No cerraste el día anterior» (si el paso a movió algo y el usuario no lo ha recolocado) con «Traer a Hoy» y
   «Dejarlas en En espera» (esto último se recuerda en el navegador).
2. **MIT** de hoy.
3. **Para empezar**: si Hoy no tiene nada pendiente y el día **no** está cerrado, las 3 primeras de En espera con
   botón «Hoy». Desaparece en cuanto hay algo pendiente en Hoy.
4. **Decidir** (en PC va en la columna lateral).
5. **Programadas hoy**: `due` = hoy y delegadas con candado.
6. **Resto** de Hoy; completadas tachadas al final.
7. Añadir rápido.
8. Plegable **«Delegadas y agendadas · N · próxima: <fecha>»**: delegadas por fecha de seguimiento y agendadas por fecha.
9. Plegable **«En espera · N · +M esta semana»** (M = entradas desde el lunes, por `waiting_since` o `created`).
   Las tarjetas de En espera (no agendadas) llevan un botón **«Hoy»** de un toque.
10. Plegable **«Hechas esta semana»** (por `completed_on` desde el lunes), cargado al abrirlo.

Los plegables recuerdan en cada navegador si estaban abiertos (almacenamiento local, sin datos de tareas).

## 5. Acciones

Todas desde un menú en la tarjeta (un toque) y, donde tiene sentido, arrastrando. El menú empieza por **Editar…** y
**Marcar hecha / Reabrir**.

| Acción | Efecto en los datos |
|---|---|
| **Mover a Hoy / Mañana / En espera** | `day`; al entrar en En espera se pone `waiting_since = hoy` (si no lo tenía); al salir se borra. Mover a mano una delegada fuera de Hoy la devuelve a `not_started`. |
| **Hacer** (desde Decidir) | Igual que mover a Mañana. |
| **Agendar** (fecha) | `due = fecha`, `day` vacío, borra `waiting_since`. Si la fecha es hoy → `day = today`. |
| **Delegar** (nombre, fecha) | `status = blocked`, `delegated_to`, `follow_up`, `day` vacío (o `today` si la fecha es hoy), borra `waiting_since`. |
| **Completar / Reabrir** | `status = completed` + `completed_on = hoy lógico` / `status = not_started` + borra `completed_on`. Funciona también con candado. |
| **MIT** (fecha) | `mit_of = fecha` y quita `mit_of` a cualquier otra tarea con esa fecha. Si la fecha es hoy, mueve la tarea a Hoy; si es el siguiente laborable, a Mañana (y si era delegada pasa a `not_started`); otra fecha solo pone `mit_of`. |
| **Quitar MIT** | Borra `mit_of`. |
| **Editar…** | Título y `due` (vacío la quita). Se guarda al momento, sin deshacer, y **no** cambia la columna. |
| **Borrar** | Pide un segundo toque. `status = archived` (o papelera del almacén). Recuperable desde el almacén. |
| **Añadir rápido** | Intro → crea en En espera (`waiting_since = hoy`, `not_started`). Botón «Hoy» → crea en Hoy. El campo se vacía antes de repintar y conserva el foco. |
| **Crear con `due` = hoy** | Va a Hoy. |
| **Inbox → tarea** | Ficha con la nota como referencia: título obligatorio, fecha y esfuerzo opcionales. Crea en En espera con `inbox_source`. La nota se queda. |

### 5.1 Deshacer y envío

- Cada acción se ve **al instante** y se envía al servidor a los **2 s** si no se deshace. Deshacer no envía nada (no
  hay escrituras inversas).
- Mientras el aviso de deshacer tiene el ratón o el foco, ni se oculta ni se envía.
- Los envíos van **en serie y en el orden en que se hicieron**.
- Al ocultar o cerrar la página, lo pendiente se envía en **un lote ordenado** (`POST /api/batch` con `keepalive`): lo
  confirmado queda hecho; lo que falla vuelve a su sitio con aviso; lo que no llegó a confirmarse en 15 s se descarta al
  volver y se recarga del almacén (con aviso).
- Si el almacén falla o tarda más de **20 s**, la tarjeta vuelve a su sitio y sale un aviso de una línea.
- La barra inferior dice «Guardando N cambios…» mientras hay envíos y «Última sincronización hh:mm» si no.
- Recarga al volver a la pestaña y cada 60 s, **sin perder lo que se está escribiendo**. Gana la última escritura.

### 5.2 Tareas recién creadas

Hasta que el almacén devuelve el id real, la tarea tiene un id provisional (`tmp-…`). Las acciones sobre ella esperan a
la creación y usan el id real (en el lote, la creación lleva un campo `tmp` y las acciones posteriores lo referencian).
Si la creación falla o se deshace, las acciones dependientes se descartan sin aviso.

**Crear no se reintenta** tras un timeout o un 5xx (podría duplicar la tarea); solo si es seguro que no se procesó
(429 o fallo al conectar).

## 6. Cerrar el día

Flujo (móvil: 3 pasos; PC: una pantalla con tres columnas «Queda de hoy · Mañana · En espera» y zona de borrar):

1. **Abrir** (`POST /api/close/start`): lo que vence el siguiente laborable (`due` en (hoy, siguiente laborable]) entra
   en Mañana, **una sola vez por tarea y día** (`auto_tomorrow`), para no volver a meter lo que el usuario sacó.
2. **Paso 1:** pendientes de Hoy, todas marcadas para En espera por defecto; el usuario arrastra o elige Mañana /
   En espera / Borrar.
3. **Paso 2:** hueco para la MIT de mañana, lista de Mañana (sin límite), En espera plegable.
4. **Paso 3:** confirmación con las MIT cumplidas de la semana (L–V).
5. **Cerrar** (`POST /api/close`): lo pendiente de Hoy sale de Hoy (delegadas → Delegadas; el resto → En espera con
   `waiting_since`), `postponed + 1` en cada una, y se guarda `closed = día lógico`.

Reglas:
- Antes de cerrar se envía todo lo pendiente del deshacer. Cerrar no tiene deshacer.
- El cliente envía **qué día lógico cierra**. Si en el servidor ya es otro día (pasadas las 04:00 o pestaña de ayer):
  **409**, y la web vuelve a Hoy con un aviso.
- Antes de mover cada tarea se **relee** (lectura consistente) por si la consulta aún no ve un cambio recién enviado.
- Las escrituras de la API pasan por un **cerrojo** (en serie) para que dos MIT simultáneas no queden duplicadas.

## 7. Job nocturno

Proceso aparte (mismo código, otro punto de entrada) que se ejecuta a la hora configurada (por defecto **04:05**
locales), **solo en laborables**. Idempotente: guarda en `state.json` qué pasos hizo y continúa desde el que falló.

Con T = hoy, P = laborable anterior, N = siguiente laborable:

| Paso | Qué hace |
|---|---|
| **a** | Si el último laborable no se cerró: lo pendiente de Hoy sale de Hoy (como al cerrar: delegadas → Delegadas, resto → En espera, `postponed + 1`). Apunta los ids en `carried`. |
| **b** | Mañana → Hoy. Las completadas que estaban en Mañana: quitar `day`. |
| **c** | Abiertas con `due` en (P, T] que no estén en Hoy → Hoy. Lo que vencía en fin de semana o festivo sale el siguiente laborable. |
| **d** | Delegadas con `follow_up` en (P, T] → Hoy (con candado). El lunes recoge las del fin de semana. |
| **e** | Completadas: quitar `day`. |
| **f** | Abiertas, no delegadas, con `due` en (T, N] que no estén en Hoy ni en Mañana → Mañana (un viernes ya prepara lo del lunes). Apunta sus ids en `auto_tomorrow` para que abrir el cierre no vuelva a meter lo que el usuario saque. |
| **r** | Repetitivas: crea en Hoy las plantillas que tocan en la ventana (P, T]. No crea otra si la anterior de esa plantilla sigue abierta. `recur` evita duplicados en reintentos. |
| **h** | Completadas sin `completed_on` (hechas a mano en el almacén): pone el día de su `last_edited`. (Con base local no hace falta.) |

Reglas del job:
- Lo **vencido** que no entró por c (anterior a P) **no** sube solo: se queda en En espera ordenado por fecha.
- **Ponerse al día:** si el proceso estaba parado, al arrancar ejecuta el día pendiente, **solo hasta las 12:00**
  (configurable). Después marca el día como `expired` y no lo aplica (el paso b pisaría el plan del día).
- **Primera instalación:** el marcador `installed` evita ejecutar el job el día del despliegue.
- **Reintentos:** 5 min los tres primeros, 15 min los dos siguientes y después cada 30 min (siempre 30 si el almacén
  rechaza la petición, 4xx).
- **Avisos:** si a las 04:20 no ha terminado, la web lo muestra («El cierre automático de anoche no se completó»); a
  las 04:30, aviso por el canal configurado (§8.5).
- **Rehacer el día** manualmente: comando `--rerun-today`, que funciona también pasadas las 12:00 (los pasos b–f son
  seguros de repetir; el a solo actúa si no se cerró).
- Escribe `heartbeat` tras cada escritura y en cada vuelta del bucle.

### 7.1 Repetitivas

Plantillas `{id, title, freq, weekday?, day?}` en `settings.json`:
- `workday`: cada laborable.
- `weekly`: el día de la semana X.
- `monthly`: el día N; el 31 vale como último día del mes.
Lo que cae en fin de semana o festivo aparece el siguiente laborable.

### 7.2 Festivos, días libres y zona horaria

- La zona horaria (IANA) mueve el cambio de día y la hora del job. Sin ajuste, la de la configuración.
- Es festivo si lo es en **cualquiera** de los calendarios elegidos.
- Un festivo o día libre funciona como un fin de semana: no hay job, «Mañana» lo salta y los seguimientos se recogen
  el siguiente laborable.
- Decidir no cuenta festivos ni días libres; el navegador descuenta las mismas fechas (`off_dates` del tablero).

## 8. API

JSON sobre HTTPS. Todas las rutas `/api/*` exigen usuario autenticado (§10). Respuestas con `Cache-Control: no-store`.
Errores: 400 entrada no válida · 403 sin autenticación o CSRF · 404 · 409 cambió el día lógico · 502 almacén caído ·
503 no se puede validar la autenticación.

| Método y ruta | Entrada | Salida |
|---|---|---|
| `GET /livez` (sin auth) | — | `{"ok":true}`; sin E/S (healthcheck del contenedor). |
| `GET /health` (sin auth) | — | `{"ok":true,"store":"ok\|error\|unknown"}`, cacheado 60 s. |
| `GET /api/me` | — | `{"user"}` |
| `GET /api/board` | — | `today`, `next`, `next_label`, `closed`, `tasks[]` (con `col`, `decidir`, `scheduled`, `locked`, `section`), `week` (MIT L–V), `carried`, `off_dates`, `job` (estado). |
| `GET /api/inbox` | — | Notas a mostrar con sus tareas enlazadas. |
| `POST /api/inbox` | `{title, notes?}` | Nota creada (**solo con base local**, que no tiene otra forma de capturar). |
| `POST /api/tasks` | `{title, due?, effort?, inbox_id?, to?: "today"}` | Tarea creada. |
| `POST /api/tasks/{id}` | `{op: "move", to}` · `{op: "complete", done}` · `{op: "mit", date}` · `{op: "unmit"}` · `{op: "schedule", date}` · `{op: "delegate", name, date}` · `{op: "edit", title, due}` · `{op: "delete"}` | `{ok}` |
| `POST /api/batch` | `{ops: [{kind: "act", id, body} \| {kind: "create", tmp, body}]}` (≤ 50) | `{results: [{ok, id?}…]}`; en orden, cada una independiente. |
| `POST /api/close/start` | `{date}` | Tablero (409 si cambió el día). |
| `POST /api/close` | `{date}` | Tablero (409 si cambió el día). |
| `GET /api/done` | — | Completadas desde el lunes. |
| `GET /api/history?weeks=4\|2` | — | Ver §8.1. |
| `GET /api/settings` | — | Ajustes, zona efectiva, próximos festivos, lista de países/regiones. |
| `POST /api/settings` | `{tz, calendars:[{country, subdiv}], days_off:[{from,to,label}], recurring:[…]}` | Igual que GET. |
| `POST /api/events` | `{events:[…]}` (≤ 200) | `{stored}` (§9). |

Validaciones: ids con el formato del almacén; la tarea debe pertenecer a la base de tareas (y `inbox_id` a la de
Inbox); título ≤ 500, nombre ≤ 100; fechas ISO entre hoy −1 año y +5 años; esfuerzo S/M/L; `op` y `to` de listas
cerradas.

### 8.1 Historial

Pestaña propia: lo terminado cada laborable (L–V) de las últimas **4 semanas** (2 como opción, recordada en el navegador).
- PC: rejilla por semanas (la actual arriba). Móvil: lista por días, del más reciente hacia atrás.
- Lo terminado en fin de semana sale en el viernes anterior con la etiqueta del día; la MIT cumplida lleva «MIT».
- **Próximas:** una fila más con la semana que viene (y los días que quedan de esta): agendadas (`due`), delegadas
  (`follow_up`, con el nombre) en el laborable en que volverán a Hoy, y lo que ya está en Mañana en el siguiente
  laborable. En cursiva y con «→». La casilla de hoy enseña además lo pendiente de Hoy («Pendiente»), que pasa a ✓ al
  completarse. Una delegada cuyo `due` es anterior a su `follow_up` sale en la fecha del `due`. Lo de más allá o sin
  fecha no sale. En móvil, «Próximas» va al principio.
- **Se arrastran:** abiertas con `postponed ≥ 3`, de más a menos aplazadas, máximo 15.

Salida: `{weeks, from, today, total, days:[{date, off, future, tasks:[{id,title,mit,weekend}], upcoming:[{id,title,kind: scheduled|delegated|tomorrow|today, who}]}], dragged:[…]}`.

### 8.2 Otras pantallas

- **Pestañas:** Hoy · Mañana (con el nombre del siguiente laborable; enseña MIT, tareas y si el día está cerrado, con
  el mismo menú) · Inbox · Historial · Ajustes (icono).
- **Inbox:** PC: lista a la izquierda, nota a la derecha con sus tareas y el formulario. Móvil: lista y hoja inferior.
- **Ajustes:** zona horaria, calendarios de festivos (país + región), días libres, repetitivas, próximos festivos.
- **Atajos de teclado (PC):** H (Hoy), M (Mañana), N (nueva), C (cerrar), I (Inbox). Desactivados mientras se escribe.
  (Adaptar las letras al idioma de la interfaz si hace falta.)
- **Aviso «Tenla como app»** en Safari de iPhone/iPad: cómo añadirla a la pantalla de inicio (y que puede pedir otra vez
  el inicio de sesión). «Entendido» lo oculta para siempre en ese navegador.

### 8.3 Arrastrar

Ratón en PC; mantener pulsado en táctil (con retardo ~220 ms para no pelear con el scroll de iOS). Use una librería con
modo *fallback* (p. ej. SortableJS) para que ratón y dedo se comporten igual. El menú es siempre la alternativa.

### 8.4 Accesibilidad

Objetivos táctiles ≥ 44 px; contraste ≥ 4,5:1; anillo de foco visible; `prefers-reduced-motion`; anuncios en una
región viva aparte; el foco vuelve a la tarjeta (o a la que ocupa su sitio) tras cada acción y al cerrar el menú.

### 8.5 Avisos

El job envía avisos **solo al cambiar de estado** (fallo / recuperado) a un canal configurable (webhook genérico:
ntfy, Telegram, correo, Discord…; URL y token en un fichero secreto). Claves:
- `job`: a las 04:30 de un laborable el job no ha terminado, o caducó.
- `store`: sin almacén 30 min.
- `auth`: no se pueden obtener las claves del proveedor de identidad durante 30 min (si aplica).
Sin canal configurado, los avisos quedan desactivados y la web sigue mostrando el estado.

## 9. Registro de uso (sin contenido)

Para que un agente analice el uso real y proponga mejoras. La web envía sus eventos cada 15 s y al ocultarse a
`POST /api/events`; el servidor los guarda en `data/events/AAAA-MM.jsonl` (600, se conservan 6 meses).

- **Lista cerrada de campos** con longitud máxima (entre paréntesis): `ev` (40), `sid` (16), `scr` (20), `dev` (10),
  `el` (60), `op`, `via`, `kind`, `from`, `to` (20), `k` (4), `os` (10), `code` (40) (texto) y `ts, x, y, dur_ms, age_ms, n, actions, vw, vh, step, standalone` y recuentos (números). Cualquier otro campo se
  descarta en el servidor. `ev` debe cumplir `^[a-z0-9_:.\-]{1,40}$`.
- Eventos: `session` (dispositivo, tamaño, instalada como app, recuentos), `click` (control descrito por un atributo
  `data-ev`, p. ej. `menu:tomorrow`, y posición en % de la pantalla; `none` = toque en zona muerta), `action` (tipo y vía:
  casilla, menú, arrastre, decidir, rápido, inbox), `undo`, `drag_end`, `close_open/close_step/close_done/close_abandon`
  (duración y acciones), `save_fail`, `error_shown`, `sync_fail`, `key`.
- **Nunca** títulos, notas, nombres ni ids.
- Informe por consola (`ux_report --days 7`): tiempo de cierre frente al objetivo de 5 min, arrastre frente a menú, uso
  de deshacer, errores, controles más usados y zonas de toques muertos.

## 10. Seguridad

- **Autenticación delante** y comprobada **también** en la app (defensa en profundidad). Opciones en `ONBOARDING.md`:
  proxy de identidad (Cloudflare Access, Authelia, Authentik, oauth2-proxy…) cuyo token/JWT la app valida (firma,
  `aud`, `iss`, usuario en lista permitida), o inicio de sesión propio (hash Argon2/bcrypt, cookie de sesión `HttpOnly`,
  `Secure`, `SameSite=Lax`; 10 fallos → IP bloqueada 15 min). Si la identidad llega por cabecera, aceptarla **solo**
  desde el proxy de confianza.
- **Publicar primero la protección, después la ruta pública**: el dominio nunca debe quedar abierto.
- **Anti-CSRF:** las escrituras (POST) solo con `Content-Type: application/json` y del mismo origen
  (`Origin` / `Sec-Fetch-Site`); si no, 403.
- **Cabeceras:** CSP `default-src 'self'` sin scripts ni estilos inline, `X-Frame-Options: DENY`, `nosniff`,
  `Referrer-Policy: no-referrer`, `Permissions-Policy`, COOP. Librerías y fuentes alojadas en el propio repo (sin CDN).
- **Secretos** (tokens del almacén, del canal de avisos, claves) en ficheros con permisos 600 montados en el contenedor,
  fuera de git y de la imagen; nunca en logs, en la salida de comandos ni en el chat del agente.
- **Logs** a stdout en formato `[evento] clave=valor`, **sin títulos ni contenido de tareas** (`task_action op=…`,
  `job_step date=… step=… changed=…`, `job_expired`, `alert key=… state=…`, `auth_denied reason=…`, `csrf_denied`). El
  log de acceso omite `/livez` y `/health`.
- **Contenedores:** sin puertos publicados si va detrás de un túnel; usuario no root, sistema de ficheros de solo lectura,
  `/tmp` tmpfs `noexec`, sin capabilities, `no-new-privileges`, límite de procesos, `init`.
- **Modo de prueba** (almacén falso, claves de prueba, rutas `/_ctl/*`) solo si una variable explícita lo activa; nunca
  en producción.

## 11. Textos e idioma

Todos los textos de la interfaz en un fichero de cadenas por idioma. Términos de referencia:

| es | en | pt |
|---|---|---|
| Hoy | Today | Hoje |
| Mañana (Lunes…) | Tomorrow (Monday…) | Amanhã (Segunda…) |
| En espera | Waiting | Em espera |
| Decidir | Decide | Decidir |
| MIT | MIT | MIT |
| Delegadas y agendadas | Delegated & scheduled | Delegadas e agendadas |
| Para empezar | Get started | Para começar |
| Cerrar el día | Close the day | Fechar o dia |
| Historial · Próximas · Se arrastran | History · Upcoming · Carried over | Histórico · Próximas · Arrastadas |
| Hechas esta semana | Done this week | Feitas esta semana |
| Ajustes | Settings | Definições |

Fechas en el formato del idioma elegido (no el del navegador). Para portugués de Brasil, ajustar el vocabulario
(celular, tela, configurações…).

## 12. Fuera de alcance

Varios usuarios, equipos, notificaciones push, calendario, edición de notas del Inbox, estadísticas de productividad.
