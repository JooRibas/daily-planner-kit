# ONBOARDING · Cuestionario inicial

El agente hace estas preguntas **antes de escribir código**, de una en una o en bloques cortos, y guarda las respuestas
en `DECISIONS.md` del proyecto nuevo (sin secretos). Cada respuesta cambia el plan como se indica. Si el usuario no sabe,
usar la opción marcada **(por defecto)**.

---

## 1. Almacén de datos

**P1. ¿Dónde quieres guardar las tareas?**

| Opción | Qué implica |
|---|---|
| **A. Base de datos local (SQLite)** **(por defecto si no usa ninguna herramienta)** | Lo más simple y rápido; sin cuentas ni límites de API. Los datos solo se ven y se editan desde esta web. El Inbox pasa a ser una tabla propia con un formulario de captura en la web (`POST /api/inbox`) y, si quiere, un atajo (iOS Shortcuts / marcador) que envía una nota. Hacen falta **copias de seguridad** (copia consistente diaria con `sqlite3 .backup` o `VACUUM INTO` a otro disco). El paso h del job no hace falta. |
| **B. Notion** | Puede ver y editar las tareas también desde Notion. Necesita una integración interna con acceso **solo** a las bases Tasks e Inbox, y crear las columnas de `SPEC.md` §3. Límite de ~3 peticiones/s y consistencia eventual. |
| **C. AppFlowy** (nube o autoalojado) | Como Notion, pero de código abierto/autoalojable. Comprobar las limitaciones de la API de su versión (ver §8). |

Preguntas que siguen:
- B/C: **¿Ya tienes bases de tareas e Inbox?** Si sí, el agente las inspecciona (solo lectura), propone qué columnas
  añadir y hace un *dry-run* de la migración antes de tocar nada. **Nunca borrar** datos existentes.
- A: **¿Quieres importar tareas de otro sitio (CSV, Todoist, Notion…)?** Si sí, añadir una fase de importación con
  dry-run.

## 2. Alojamiento

**P2. ¿Dónde va a correr?**
- **Servidor propio / NAS con Docker** **(por defecto)**: dos contenedores (web y job) con la misma imagen.
- **VPS**: igual, pero con cortafuegos y sin abrir puertos más allá del proxy/túnel.
- **Su PC**: posible, pero el job solo corre con el PC encendido (se pondrá al día al arrancar hasta las 12:00) y no
  habrá acceso desde el móvil fuera de casa sin túnel/VPN.

**P3. ¿Cómo se llega desde fuera?** Túnel (Cloudflare Tunnel, Tailscale Funnel) · proxy inverso con dominio
(Caddy, Traefik, nginx) · solo red local o VPN (Tailscale, WireGuard). Con túnel, **sin puertos publicados**.

## 3. Autenticación

**P4. ¿Cómo quieres entrar?**
- **Proxy de identidad** (Cloudflare Access con código por correo, Authelia, Authentik, oauth2-proxy) **(por defecto si
  hay túnel de Cloudflare)**: la app valida el JWT/cabecera y la lista de usuarios permitidos.
- **Usuario y contraseña propios**: login en la app (Argon2/bcrypt, sesión con cookie segura, bloqueo tras 10 fallos).
- **Solo VPN / red local**: aun así, contraseña en la app (defensa en profundidad).

**P5. ¿Quién puede entrar?** Una persona (una o dos direcciones de correo o usuarios). La app es monousuario.

## 4. Idioma, país y tiempo

- **P6. Idioma de la interfaz:** español, inglés, portugués (de Portugal o de Brasil) u otro. (Ver tabla de términos en `SPEC.md` §11.)
- **P7. País y región para festivos** (pueden ser varios: p. ej. donde vive y donde trabaja). Festivos locales que la
  librería no traiga → días libres en Ajustes.
- **P8. Zona horaria** (IANA, p. ej. `Europe/Berlin`, `America/New_York`).
- **P9. Días laborables** **(por defecto L–V)** y **hora de cambio de día** **(por defecto 04:00)**. El job corre 5 min
  después.

## 5. Dispositivos

**P10. ¿Desde dónde lo usarás?** iPhone/iPad (Safari), Android (Chrome), PC (Chrome/Edge/Firefox), Mac (Safari).
- Con iPhone: aviso «Tenla como app» e icono de 180×180; E2E con WebKit.
- Con Android: manifiesto de app instalable.
- Solo móvil o solo PC: se mantienen los dos diseños, pero las pruebas E2E se centran en el que use.

## 6. Aspecto

**P11. ¿Qué paleta de colores te gusta?** Enseñar las muestras de `DESIGN.md` §2 (o una página de prueba con las cuatro):

| Opción | Descripción |
|---|---|
| **1. Estilo Windows 11** | Neutros claros/oscuros del sistema y azul de acento clásico; tipografía Segoe UI en Windows. |
| **2. Grafito** **(por defecto)** | Grises fríos y acento índigo; sobria. |
| **3. Alto contraste** | Blanco y negro con un único acento; para máxima legibilidad. |
| **4. La tuya** | El usuario da 1–3 colores (hex) o una imagen; el agente genera los tokens y comprueba los contrastes. |

**P12. ¿Tema claro, oscuro o automático?** **(por defecto automático, según el sistema)**

## 7. Avisos y extras

- **P13. ¿Dónde quieres los avisos de fallo** (job nocturno, almacén caído)? ntfy, Telegram, correo, Discord… o ninguno
  (solo se ven en la web).
- **P14. Copias de seguridad:** ¿a qué disco o servicio? (obligatorio con base local; recomendable con `data/`).

Todas las funciones de `SPEC.md` son básicas: Hoy, Mañana, En espera, Decidir, MIT, Delegadas y agendadas, Inbox,
Cerrar el día, Historial con Próximas, Editar, repetitivas, festivos/días libres/zona horaria y registro de uso sin
contenido.

## 8. Patrón de adaptador de almacenamiento

Las reglas de negocio (`rules`) son **funciones puras** que reciben tareas y devuelven operaciones
`(id, {campo: valor})`. Solo el adaptador habla con el almacén. Interfaz común:

```text
interface Store
  query(db: "tasks"|"inbox", filter?, sort?) -> list[Row]   # filtros: and/or; select =, ≠, vacío, no vacío;
                                                            # fecha =, ≥; relación no vacía; last_edited ≥
  get(id, consistent=true) -> Row                           # lectura directa (no la consulta en caché)
  create(db, fields) -> Row                                 # NO reintentar tras timeout/5xx
  update(id, fields) -> Row
  archive(id)                                               # status = archived / papelera
  health() -> "ok"|"error"
errores: StoreError(status, code)   # 0 = red/tiempo, 4xx = rechazada, 5xx = caído
```

- Un modelo `Task` interno con los campos de `SPEC.md` §3; el adaptador traduce nombres y tipos (`day` ↔ select «Día»…).
  Los nombres visibles de las columnas en Notion/AppFlowy se eligen en el idioma del usuario y se mapean en configuración.
- Reintentos con espera exponencial en 429 (respetando `Retry-After`) y en 5xx/red, **salvo** en `create`.
- Límite de peticiones propio en el adaptador.
- Nunca registrar el token ni el contenido.
- **Almacén falso en memoria** con la misma interfaz para las pruebas (y modo E2E).

Notas por almacén (comprobar en la versión actual de cada API):
- **SQLite:** una tabla `tasks` y otra `inbox` (relación por `inbox_source`), migraciones versionadas, `WAL`, una
  conexión por proceso y el cerrojo de escrituras igual. La «consistencia» es inmediata.
- **Notion:** API con *data sources* (versión `2025-09-03` o posterior); una integración interna con acceso solo a las
  dos bases; ~3 peticiones/s; las consultas pueden no ver al instante un cambio recién hecho (por eso `get` consistente
  antes de mover al cerrar); «borrar» = mover a la papelera (`in_trash`). Campos: select, date, rich_text, number,
  relation (dual, para tener el lado inverso en Inbox).
- **AppFlowy:** en versiones recientes la API REST **no borra filas** (usar `status = archived`), las **relaciones solo
  se pueden poner al crear** la fila, y el detalle de fila puede no traer la relación (hay que leerla aparte y
  cachearla; no cambia). Las opciones de un select deben existir antes de usarlas. Si la base es pequeña, leer todas las
  filas y filtrar en memoria es aceptable.

## 9. Resultado del onboarding

Antes de seguir, el agente enseña al usuario un resumen: almacén, alojamiento, acceso, autenticación, idioma,
festivos, zona, laborables, hora de cambio, dispositivos, paleta y tema, avisos y copias. Lo guarda en `DECISIONS.md` y
espera **«proceed»** para la Fase 1 de `AGENTS.md`.
