# AGENTS · Cómo construir el planificador con este kit

Instrucciones para el agente de IA (Claude Code, Codex, Cursor…) que va a construir la aplicación para su usuario.

## Reglas de trabajo

1. **Primero el cuestionario** (`ONBOARDING.md`). No escribas código antes de tener `DECISIONS.md` aprobado.
2. **Plan por fases y puertas.** Al empezar cada fase, enseña qué vas a hacer, qué no se puede deshacer y las preguntas
   abiertas. Espera **«proceed»** del usuario antes de ejecutarla.
3. **Nunca enseñes secretos** (tokens, contraseñas, claves) en el chat, en logs, en la salida de comandos ni en ficheros
   versionados. Guárdalos en ficheros 600 fuera de git; en el chat, di solo «configurado».
4. **No borres datos** del almacén del usuario. Antes de cambiar el esquema o migrar: copia de seguridad + *dry-run*
   enseñado al usuario.
5. **Las acciones hacia fuera** (crear recursos en la nube, publicar un dominio, cambiar DNS, abrir puertos) piden
   confirmación explícita, una por una.
6. **Logs sin contenido de tareas.** Cualquier línea nueva de log se revisa con esa regla.
7. **Revisión independiente** antes de dar por terminada cada fase grande: otro agente (o subagente) sin el contexto de la
   implementación revisa contra `SPEC.md`, `TESTS.md` y la seguridad, e informa; las correcciones se aprueban con el usuario.
8. **Documenta** en `BLUEPRINT.md` del proyecto: arquitectura, inventario (sin secretos), reglas, API, operación,
   recuperación, decisiones (fecha, decisión, motivo, alternativa) y registro de cambios.
9. Si algo de la especificación no encaja con la realidad (límites de la API, del dispositivo), **pregunta**; no inventes
   comportamiento.
10. **Versión del kit.** Apunta la de `VERSION` en `DECISIONS.md` y `BLUEPRINT.md`. No edites los ficheros del kit
    (ficheros de la raíz, `.github/`, `docs/`, `en/`, `es/`, `pt/`): el código, el README y los ignores propios de la app
    van en `app/`, y las notas del proyecto en `DECISIONS.md` y `BLUEPRINT.md`. Si hay conflicto en un fichero del kit,
    quédate con la versión del kit.
11. **Actualizar el kit.** Cuando el usuario traiga una versión nueva (`git pull --no-rebase --no-edit kit main`), lee `CHANGELOG.md` desde la
    versión apuntada hasta la nueva, propone un plan solo con lo que cambia en su app (con pruebas) y espera «proceed». Después actualiza la versión apuntada.

## Pila recomendada

Ajustable en el onboarding; esta es la que ya se sabe que funciona:
- Backend: Python 3.12 + FastAPI + uvicorn; `httpx` para el almacén; librería `holidays` para festivos.
- Frontend: HTML + CSS + JavaScript sin framework ni paso de compilación; SortableJS para arrastrar; todo alojado en el
  repo (sin CDN).
- Pruebas: pytest (unitarias, con reloj inyectable) y Playwright (E2E WebKit + Chromium).
- Despliegue: una imagen Docker y dos contenedores (web y job) con `docker compose`.

## Fases

| Fase | Contenido | Puerta (espera «proceed») |
|---|---|---|
| **0 · Onboarding** | Cuestionario, `DECISIONS.md`, inspección del almacén existente (solo lectura). | Resumen de decisiones aprobado. |
| **1 · Esquema** | Crear bases/tablas y columnas (`SPEC.md` §3) en el almacén elegido. Si hay datos: copia, plan de migración y dry-run. | Antes de escribir en el almacén; luego, tras ver el dry-run. |
| **2 · Núcleo** | Configuración, reloj/calendario, modelo, reglas puras, adaptador + almacén falso, pruebas unitarias 1.1–1.3 y 1.6. | Pruebas en verde dos veces. |
| **3 · API y job** | Autenticación, anti-CSRF, cabeceras, rutas de `SPEC.md` §8, job nocturno, estado local, avisos, registro de uso. Pruebas 1.4–1.5. | Pruebas en verde; revisión de seguridad. |
| **4 · Frontend** | Pantallas, deshacer y envío, cerrar el día, Inbox, Historial, Ajustes, paleta elegida, accesibilidad. E2E de `TESTS.md` §2. | E2E en verde dos veces, capturas de ambos perfiles enseñadas. |
| **5 · Despliegue** | Imagen endurecida, compose, secretos en ficheros, healthchecks (`/livez`), copias. **Primero la protección (autenticación) y después la ruta pública.** Comprobar desde fuera que sin sesión no se entra. | Antes de publicar el dominio o abrir acceso externo. |
| **6 · Revisión independiente** | Revisión completa (funcional, seguridad, privacidad, accesibilidad). Informe `REVISION-AAAA-MM-DD.md`; correcciones aprobadas y aplicadas. | Usuario aprueba el informe y las correcciones. |
| **7 · Piloto** | 2–4 semanas de uso real; después, analizar el registro de uso (`ux_report`) y proponer mejoras con datos. | Cada mejora, con su propio plan y «proceed». |

## Definición de terminado

- Todas las pruebas de `TESTS.md` en verde dos veces seguidas.
- Búsqueda de secretos en el repo sin resultados (p. ej. `gitleaks` o `git grep` de patrones de token).
- `BLUEPRINT.md` al día.
- El usuario ha probado el flujo completo en sus dispositivos.
