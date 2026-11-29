# TESTS · Escenarios de prueba

Escenarios en prosa para que el agente los implemente. Todos corren **contra el almacén falso en memoria** detrás del
adaptador real (o del mismo interfaz), nunca contra los datos reales. Con **reloj congelado** (inyectable) en la zona
horaria configurada. Objetivo: todo en verde **dos veces seguidas** antes de cada puerta.

## 1. Unitarias

### 1.1 Reloj y calendario
1. A las 03:59 el día lógico sigue siendo ayer; a las 04:00, hoy.
2. Viernes → siguiente laborable = lunes y la etiqueta de Mañana es «Lunes».
3. Con un festivo el lunes, el siguiente laborable del viernes es el martes.
4. Un rango de días libres se salta igual que un festivo.
5. Cambio de hora (último domingo de marzo y de octubre en Europa): el día lógico y la hora del job son correctos.
6. Laborable anterior de un lunes = viernes (o antes si el viernes fue festivo).
7. Varios calendarios: es festivo si lo es en cualquiera.
8. Otra zona horaria en Ajustes mueve el cambio de día y la hora del job.

### 1.2 Reglas
9. Clasificación: `day=today` → Hoy; `tomorrow` → Mañana; blocked+follow_up → Delegadas; completada sin columna → oculta;
   el resto → En espera.
10. Decidir: 3 días en En espera → sí; 2 → no; agendada → no; sin `waiting_since` usa `created`.
11. Decidir no cuenta festivos ni días libres, pero sí fines de semana.
12. Orden de En espera: Decidir (más días arriba), `due` ascendente, sin fecha al final, más antiguas arriba, agendadas al
    final.
13. Mover a En espera pone `waiting_since`; salir lo borra; volver a mover dentro no lo cambia.
14. Agendar para hoy → Hoy; para el futuro → sin columna.
15. Delegar pone blocked, persona y seguimiento; mover a mano fuera de Hoy una delegada → `not_started`.
16. MIT única: poner MIT de una fecha quita la de otra tarea con esa fecha; MIT de mañana sobre una delegada → `not_started`.
17. Completar pone `completed_on` = día lógico (también a las 02:00 del día siguiente); reabrir lo borra.
18. Cerrar el día: pendientes de Hoy → En espera (delegadas → Delegadas) con `postponed + 1`; completadas no se tocan.

### 1.3 Job nocturno
19. Cada paso a, b, c, d, e, f por separado con una foto de tareas preparada.
20. Paso a solo si el día no se cerró; apunta `carried`.
21. Paso c el lunes recoge el `due` del sábado y domingo; lo vencido el jueves anterior **no** sube.
22. Paso d el lunes recoge seguimientos del fin de semana.
23. Paso f el viernes mete en Mañana lo agendado para el lunes; no mete delegadas; sí las que tienen `day = waiting`.
24. Paso r: `workday`, `weekly` (día X), `monthly` (día 31 en un mes de 30 → día 30; febrero); no duplica si la anterior
    sigue abierta; no duplica en un reintento.
25. Paso h pone `completed_on` a las completadas a mano (Notion/AppFlowy).
26. Idempotencia: ejecutar el job dos veces deja lo mismo.
27. Reanudación: un fallo en el paso c → el reintento continúa desde c.
28. Ponerse al día: arranque a las 09:00 ejecuta el día; a las 12:01 lo marca `expired`.
29. Primera instalación: no ejecuta el día del despliegue.
30. Fines de semana y festivos: no hay job.
31. Reintentos: 5, 5, 5, 15, 15, 30, 30… min; 30 si el almacén responde 4xx.
32. `--rerun-today` rehace el día pasado las 12:00.

### 1.4 API
33. Sin autenticación → 403; token/JWT con `aud`, `iss` o firma incorrectos → 403; usuario fuera de la lista → 403; sin
    poder descargar claves → 503.
34. POST sin `Content-Type: application/json` o de otro origen → 403 (CSRF).
35. Validaciones: título > 500, nombre > 100, fecha fuera de rango, esfuerzo inválido, `op` desconocida, id de otra base → 400.
36. `close` con una fecha que ya no es el día lógico → 409; con la fecha correcta → mueve y guarda `closed`.
37. `close` relee cada tarea antes de moverla (el almacén falso devuelve una consulta desfasada).
38. `close/start` mete en Mañana lo que vence el siguiente laborable solo una vez por tarea y día.
39. `batch`: acciones en orden, una que falla no impide las demás; una creación con `tmp` y acciones que la referencian.
40. Crear no se reintenta tras timeout/5xx; sí tras 429.
41. Dos `mit` simultáneas para la misma fecha → queda una sola.
42. Almacén caído → 502 y `/health` = `error`; `/livez` sigue `ok`.
43. Cabeceras de seguridad y `Cache-Control: no-store` en todas las respuestas de `/api`.
44. Historial: semanas 4 y 2; fin de semana en el viernes; MIT marcada; Próximas con agendadas, delegadas (día de vuelta),
    Mañana y Pendiente de hoy; «Se arrastran» con `postponed ≥ 3`.
45. Ajustes: zona inválida, país inexistente, rango > 92 días → 400; fichero corrupto → valores por defecto.

### 1.5 Privacidad
46. `/api/events` descarta campos fuera de la lista y valores demasiado largos; `ev` inválido se ignora; > 200 eventos → 400.
47. Ningún log contiene títulos, notas, nombres ni tokens (capturar logs en una prueba que crea, edita y delega una tarea
    con un título centinela y buscarlo).
48. Retención: ficheros de eventos de hace más de 6 meses se borran.

### 1.6 Adaptador
49. Traducción ida y vuelta de cada tipo de campo (select, fecha, texto, número, relación).
50. Filtros soportados y orden.
51. 429 con `Retry-After` respetado; 5xx con reintento; error común `StoreError`.
52. (AppFlowy) archivar en vez de borrar; relación solo al crear. (SQLite) migraciones desde cero y desde la versión anterior.

## 2. E2E (navegador real)

Con Playwright en dos perfiles: **iPhone** (WebKit, 390×844, táctil) y **PC** (Chromium, 1280×800). La app arranca en
modo prueba con el almacén falso y unas rutas de control solo de prueba (`/_ctl/seed`, `/_ctl/fail`, `/_ctl/pages`) y
claves de autenticación de prueba. Capturas de pantalla de cada escenario en ambos perfiles.

1. Abrir Hoy: MIT, Programadas, Resto, plegables con sus resúmenes.
2. Añadir rápido con Intro → aparece en En espera; el campo queda vacío y con foco. Botón «Hoy» → aparece en Hoy.
3. Completar con la casilla y deshacer en 2 s → no llega nada al almacén.
4. Completar y esperar → llega; recargar → sigue completada.
5. Mover por el menú a Mañana; pestaña Mañana la muestra.
6. Arrastrar de En espera a Hoy (PC con ratón; iPhone manteniendo pulsado).
7. Botón «Hoy» en una tarjeta de En espera.
8. Decidir: tarea con 4 días → señal; «Hacer» la pasa a Mañana.
9. Agendar para dentro de 3 días → sale de En espera y aparece en «Delegadas y agendadas».
10. Delegar → plegable con la persona y la fecha.
11. MIT: elegir una, elegir otra para la misma fecha → solo una.
12. Editar título y fecha → la tarjeta no cambia de columna.
13. Borrar pide un segundo toque; tras él, desaparece y el almacén la tiene archivada.
14. Acción sobre una tarea recién creada antes de que exista en el almacén → se aplica a la real.
15. Fallo del almacén (`/_ctl/fail`) → la tarjeta vuelve y sale un aviso de una línea.
16. Ocultar la página con cambios pendientes → llega un lote ordenado; al volver, el estado coincide.
17. Recarga periódica sin perder lo escrito en el campo.
18. Cerrar el día completo (móvil en 3 pasos; PC en tres columnas): lo pendiente a En espera, MIT de mañana, pantalla final.
19. Cerrar con el día lógico ya cambiado → aviso y vuelta a Hoy.
20. «Para empezar» sale con Hoy vacío y desaparece al pasar una tarea a Hoy; no sale con el día cerrado.
21. Aviso «No cerraste el día anterior»: Traer a Hoy / Dejarlas en En espera (recordado).
22. Inbox → tarea: crea en En espera enlazada; la nota sigue.
23. Historial: 4 ↔ 2 semanas (recordado); Próximas; en móvil, Próximas arriba.
24. Ajustes: cambiar zona, añadir calendario y días libres, repetitiva; se reflejan en el tablero.
25. Atajos H, M, N, C, I en PC; no actúan mientras se escribe.
26. Accesibilidad: navegación solo con teclado, foco visible, foco devuelto tras cada acción, región viva anuncia, sin
    errores de axe-core.
27. Tema claro/oscuro y contraste de la paleta elegida.
28. iPhone: aviso «Tenla como app» y «Entendido» lo oculta para siempre.
29. Registro de uso: el lote enviado a `/api/events` no contiene el título centinela ni ids.
30. Sin errores en la consola del navegador y sin peticiones a dominios externos (CSP).

## 3. Prueba manual (piloto)

En los dispositivos reales del usuario: iniciar sesión, instalar en la pantalla de inicio, arrastrar en el iPhone real,
un ciclo completo de cerrar el día y comprobar a la mañana siguiente que el job movió lo esperado.
