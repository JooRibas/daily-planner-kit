# DESIGN · Sistema visual

Sistema visual **neutro** para el planificador. La paleta final la elige el usuario en el onboarding (`ONBOARDING.md`,
P11–P12). Todo el CSS usa **tokens** (variables CSS); cambiar de paleta = cambiar un bloque de variables.

## 1. Principios

- Calma y legibilidad: mucho espacio, poco color. El acento solo para lo accionable y la MIT.
- Una jerarquía clara: MIT > Hoy > el resto. Lo plegado no compite.
- Los estados no dependen solo del color (icono + texto).
- Igual de cómoda con el dedo que con el teclado.

## 2. Paletas

Todos los contrastes de texto y acento comprobados ≥ 4,5:1 sobre `bg`, `surface`, `surface-2` y `accent-soft` (WCAG AA). Si el usuario da su
propia paleta, el agente calcula estos mismos pares y ajusta la luminosidad hasta cumplir.

Tokens: `bg` (fondo) · `surface` (tarjetas) · `surface-2` (zonas hundidas, plegables) · `border` (separadores) · `border-strong` (bordes de campos, ≥ 3:1) · `text` · `text-2`
(secundario) · `accent` · `on-accent` (texto sobre acento) · `accent-soft` (fondo de selección/MIT) · `ok` · `warn` ·
`danger` · `focus` (anillo de foco).

### 2.1 Estilo Windows 11

Inspirada en los neutros y el azul de acento por defecto de Windows 11. Tipografía: `"Segoe UI Variable", "Segoe UI",
system-ui, sans-serif`.

| Token | Claro | Oscuro |
|---|---|---|
| bg | `#F3F3F3` | `#202020` |
| surface | `#FFFFFF` | `#2D2D2D` |
| surface-2 | `#F9F9F9` | `#272727` |
| border | `#E5E5E5` | `#3D3D3D` |
| border-strong | `#8A8A8A` | `#8A8A8A` |
| text | `#1B1B1B` | `#FFFFFF` |
| text-2 | `#5D5D5D` | `#C5C5C5` |
| accent | `#005FB8` | `#60CDFF` |
| on-accent | `#FFFFFF` | `#000000` |
| accent-soft | `#E5F1FB` | `#1F3A4D` |
| ok | `#0F7B0F` | `#6CCB5F` |
| warn | `#9D5D00` | `#FCE100` |
| danger | `#C42B1C` | `#FF99A4` |
| focus | `#005FB8` | `#60CDFF` |

Radios 4 px (controles) y 8 px (tarjetas); sombras muy suaves; esquinas y espaciado al estilo Fluent.

### 2.2 Grafito (por defecto)

Grises fríos y acento índigo. Tipografía del sistema: `system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans",
sans-serif`; cifras y fechas con `font-variant-numeric: tabular-nums`.

| Token | Claro | Oscuro |
|---|---|---|
| bg | `#F7F7F8` | `#121214` |
| surface | `#FFFFFF` | `#1C1C1F` |
| surface-2 | `#EFEFF1` | `#26262A` |
| border | `#D4D4D8` | `#3F3F46` |
| border-strong | `#71717A` | `#8A8A93` |
| text | `#18181B` | `#F4F4F5` |
| text-2 | `#52525B` | `#A1A1AA` |
| accent | `#4F46E5` | `#8B93FF` |
| on-accent | `#FFFFFF` | `#121214` |
| accent-soft | `#EEF0FF` | `#24264A` |
| ok | `#166534` | `#4ADE80` |
| warn | `#854D0E` | `#FACC15` |
| danger | `#B91C1C` | `#F87171` |
| focus | `#4F46E5` | `#8B93FF` |

### 2.3 Alto contraste

| Token | Claro | Oscuro |
|---|---|---|
| bg / surface | `#FFFFFF` / `#FFFFFF` | `#000000` / `#0A0A0A` |
| surface-2 | `#F0F0F0` | `#161616` |
| border / border-strong | `#000000` | `#FFFFFF` |
| text / text-2 | `#000000` / `#333333` | `#FFFFFF` / `#D6D6D6` |
| accent / on-accent | `#0040C0` / `#FFFFFF` | `#FFD400` / `#000000` |
| accent-soft | `#E0E8FF` | `#332B00` |
| ok / warn / danger | `#006400` / `#7A4A00` / `#B00000` | `#7CFF7C` / `#FFB000` / `#FF6B6B` |
| focus | `#0040C0` | `#FFD400` |

Bordes de 2 px en tarjetas y campos.

### 2.4 Paleta propia

El usuario da 1–3 colores. El agente: toma el principal como `accent`, deriva neutros con poco tinte del mismo tono,
genera `ok/warn/danger` estándar, comprueba todos los pares y enseña una página de muestra antes de aplicarla.

### 2.5 Tema

`prefers-color-scheme` por defecto, con selector en Ajustes (Automático / Claro / Oscuro) recordado en el navegador.
Implementar como variables sobre `:root` y `:root[data-theme="dark"]`.

## 3. Tipografía

- Una sola familia (la de la paleta), pesos 400/500/600. **Fuentes alojadas en el repo o del sistema; sin CDN.**
- Escala: 13 px (etiquetas), 15 px (cuerpo en PC), 16–17 px (cuerpo en móvil, evita el zoom de iOS en campos), 20 px
  (títulos de sección), 24–28 px (MIT y título de pantalla).
- Etiquetas pequeñas en mayúsculas con `letter-spacing: .06em` y `text-2`.
- Interlineado 1,4–1,5.

## 4. Espaciado, formas y movimiento

- Escala de espaciado 4 px: 4, 8, 12, 16, 24, 32.
- Radios: controles 6 px, tarjetas 10 px, pastillas 999 px (salvo la paleta Windows: 4/8).
- Sombras: una sola, baja (`0 1px 2px rgb(0 0 0 / .06)`), y otra al arrastrar.
- Movimiento 120–300 ms, `ease-out`, sin rebotes; todo desactivado con `prefers-reduced-motion`.
- Iconos de línea (2 px, extremos redondeados) de una librería libre alojada en el repo (p. ej. Lucide). Sin emoji en
  la interfaz: Decidir = triángulo en `warn` + número de días; candado = icono de candado.

## 5. Componentes

| Componente | Notas |
|---|---|
| **Tarjeta** | `surface`, borde `border`, casilla de completar a la izquierda (≥ 44 px de zona táctil), título, etiquetas (esfuerzo, fecha, «Decidir · 4 d», persona delegada), botón de menú a la derecha. Completada: tachada, `text-2`. Con candado: icono y sin asa de arrastre. |
| **MIT** | Tarjeta destacada con `accent-soft` y título más grande. Hueco vacío con borde discontinuo: «Elige la MIT». |
| **Menú de tarjeta** | Lista vertical; en móvil como hoja inferior. Orden: Editar…, Marcar hecha/Reabrir, Hoy, Mañana, En espera, MIT, Agendar…, Delegar…, Borrar (en `danger`, pide segundo toque). |
| **Aviso de deshacer** | Barra inferior con texto corto + «Deshacer»; no se oculta con foco/ratón encima. |
| **Barra de estado** | Abajo, discreta: «Guardando N cambios…» / «Última sincronización hh:mm» / aviso del job. |
| **Plegable** | Cabecera con resumen («En espera · 12 · +3 esta semana») y chevron; `surface-2`. |
| **Pestañas** | Móvil: barra inferior fija con iconos + texto. PC: barra superior. |
| **Hoja / diálogo** | `<dialog>` nativo; foco atrapado; Esc cierra. |
| **Campos** | Borde `border-strong` (≥ 3:1), etiqueta visible, error con texto. Selectores con estilo propio si los nativos fallan en WebKit. |
| **Botón «Hoy»** | Pequeño, secundario, en las tarjetas de En espera. |

## 6. Diseño adaptable

- **< 900 px (móvil):** una columna; pestañas abajo; Cerrar el día en 3 pasos; Inbox con hoja inferior; Historial como
  lista por días.
- **≥ 900 px (PC):** Hoy en dos columnas (principal + lateral con Decidir y añadir rápido); Cerrar el día en una pantalla
  de tres columnas; Inbox en dos paneles; Historial como rejilla por semanas.
- Respetar las zonas seguras de iOS (`env(safe-area-inset-*)`); sin desplazamiento horizontal.

## 7. App instalable

Manifiesto web, icono SVG y PNG 180×180 (apple-touch-icon) y 512×512, `theme-color` = `bg`. Icono simple: una casilla
marcada sobre el color de acento (el agente lo dibuja; nada de logotipos ajenos).
