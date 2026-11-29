# DESIGN · Visual system

A **neutral** visual system for the planner. The final palette is chosen by the user during onboarding
(`ONBOARDING.md`, Q11–Q12). All CSS uses **tokens** (CSS variables); switching palette = swapping one block of variables.

## 1. Principles

- Calm and legible: plenty of space, little colour. Accent only for what's actionable and for the MIT.
- Clear hierarchy: MIT > Today > the rest. Collapsed sections don't compete.
- States never rely on colour alone (icon + text).
- Equally comfortable by finger and keyboard.

## 2. Palettes

All text and accent contrasts checked ≥ 4.5:1 on `bg`, `surface`, `surface-2` and `accent-soft` (WCAG AA). If the user brings their own palette,
the agent computes the same pairs and adjusts lightness until they pass.

Tokens: `bg` (background) · `surface` (cards) · `surface-2` (sunken areas, collapsibles) · `border` (dividers) · `border-strong` (field borders, ≥ 3:1) · `text` · `text-2`
(secondary) · `accent` · `on-accent` (text on accent) · `accent-soft` (selection/MIT background) · `ok` · `warn` ·
`danger` · `focus` (focus ring).

### 2.1 Windows 11 style

Inspired by the Windows 11 neutrals and its default blue accent. Font: `"Segoe UI Variable", "Segoe UI", system-ui,
sans-serif`.

| Token | Light | Dark |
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

Radii 4 px (controls) and 8 px (cards); very soft shadows; Fluent-like corners and spacing.

### 2.2 Graphite (default)

Cool greys and an indigo accent. System font: `system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans", sans-serif`;
numbers and dates with `font-variant-numeric: tabular-nums`.

| Token | Light | Dark |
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

### 2.3 High contrast

| Token | Light | Dark |
|---|---|---|
| bg / surface | `#FFFFFF` / `#FFFFFF` | `#000000` / `#0A0A0A` |
| surface-2 | `#F0F0F0` | `#161616` |
| border / border-strong | `#000000` | `#FFFFFF` |
| text / text-2 | `#000000` / `#333333` | `#FFFFFF` / `#D6D6D6` |
| accent / on-accent | `#0040C0` / `#FFFFFF` | `#FFD400` / `#000000` |
| accent-soft | `#E0E8FF` | `#332B00` |
| ok / warn / danger | `#006400` / `#7A4A00` / `#B00000` | `#7CFF7C` / `#FFB000` / `#FF6B6B` |
| focus | `#0040C0` | `#FFD400` |

2 px borders on cards and fields.

### 2.4 Your own palette

The user gives 1–3 colours. The agent takes the main one as `accent`, derives slightly tinted neutrals of the same hue,
generates standard `ok/warn/danger`, checks every pair and shows a sample page before applying it.

### 2.5 Theme

`prefers-color-scheme` by default, with a selector in Settings (Automatic / Light / Dark) remembered in the browser.
Implement as variables on `:root` and `:root[data-theme="dark"]`.

## 3. Typography

- One family (the palette's), weights 400/500/600. **Fonts hosted in the repo or system fonts; no CDN.**
- Scale: 13 px (labels), 15 px (body on PC), 16–17 px (body on mobile; avoids iOS zoom on inputs), 20 px (section
  titles), 24–28 px (MIT and screen title).
- Small uppercase labels with `letter-spacing: .06em` and `text-2`.
- Line height 1.4–1.5.

## 4. Spacing, shapes and motion

- 4 px spacing scale: 4, 8, 12, 16, 24, 32.
- Radii: controls 6 px, cards 10 px, pills 999 px (except the Windows palette: 4/8).
- Shadows: a single low one (`0 1px 2px rgb(0 0 0 / .06)`), plus one while dragging.
- Motion 120–300 ms, `ease-out`, no bounce; everything disabled with `prefers-reduced-motion`.
- Line icons (2 px, round caps) from a free library hosted in the repo (e.g. Lucide). No emoji in the UI: Decide =
  triangle in `warn` + number of days; lock = lock icon.

## 5. Components

| Component | Notes |
|---|---|
| **Card** | `surface`, `border`, completion checkbox on the left (≥ 44 px touch area), title, tags (effort, date, "Decide · 4 d", delegate), menu button on the right. Completed: struck through, `text-2`. Locked: icon and no drag handle. |
| **MIT** | Highlighted card with `accent-soft` and a larger title. Empty slot with a dashed border: "Pick the MIT". |
| **Card menu** | Vertical list; bottom sheet on mobile. Order: Edit…, Mark done/Reopen, Today, Tomorrow, Waiting, MIT, Schedule…, Delegate…, Delete (in `danger`, needs a second tap). |
| **Undo toast** | Bottom bar with short text + "Undo"; doesn't hide while focused/hovered. |
| **Status bar** | Bottom, discreet: "Saving N changes…" / "Last sync hh:mm" / job notice. |
| **Collapsible** | Header with summary ("Waiting · 12 · +3 this week") and chevron; `surface-2`. |
| **Tabs** | Mobile: fixed bottom bar with icon + text. PC: top bar. |
| **Sheet / dialog** | Native `<dialog>`; focus trapped; Esc closes. |
| **Fields** | `border-strong` border (≥ 3:1), visible label, error as text. Custom-styled selects if native ones misbehave in WebKit. |
| **"Today" button** | Small, secondary, on Waiting cards. |

## 6. Responsive layout

- **< 900 px (mobile):** one column; tabs at the bottom; Close the day in 3 steps; Inbox with a bottom sheet; History as
  a list by day.
- **≥ 900 px (PC):** Today in two columns (main + side with Decide and quick add); Close the day on one three-column
  screen; Inbox in two panes; History as a weekly grid.
- Respect iOS safe areas (`env(safe-area-inset-*)`); no horizontal scrolling.

## 7. Installable app

Web manifest, SVG icon and 180×180 (apple-touch-icon) and 512×512 PNGs, `theme-color` = `bg`. Simple icon: a ticked
checkbox on the accent colour (the agent draws it; no third-party logos).
