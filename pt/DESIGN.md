# DESIGN · Sistema visual

Sistema visual **neutro** para o planeador. A paleta final é escolhida pelo utilizador no onboarding (`ONBOARDING.md`,
P11–P12). Todo o CSS usa **tokens** (variáveis CSS); mudar de paleta = trocar um bloco de variáveis.

## 1. Princípios

- Calma e legibilidade: muito espaço, pouca cor. O destaque só para o que é acionável e para a MIT.
- Uma hierarquia clara: MIT > Hoje > o resto. O que está recolhido não compete.
- Os estados nunca dependem só da cor (ícone + texto).
- Igualmente confortável com o dedo e com o teclado.

## 2. Paletas

Todos os contrastes de texto e destaque verificados ≥ 4,5:1 sobre `bg`, `surface`, `surface-2` e `accent-soft` (WCAG AA). Se o utilizador trouxer a
sua própria paleta, o agente calcula os mesmos pares e ajusta a luminosidade até cumprir.

Tokens: `bg` (fundo) · `surface` (cartões) · `surface-2` (zonas rebaixadas, secções recolhíveis) · `border` (separadores) · `border-strong` (bordas de campos, ≥ 3:1) · `text` ·
`text-2` (secundário) · `accent` · `on-accent` (texto sobre destaque) · `accent-soft` (fundo de seleção/MIT) · `ok` ·
`warn` · `danger` · `focus` (anel de foco).

### 2.1 Estilo Windows 11

Inspirada nos neutros e no azul de destaque por omissão do Windows 11. Tipografia: `"Segoe UI Variable", "Segoe UI",
system-ui, sans-serif`.

| Token | Claro | Escuro |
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

Raios de 4 px (controlos) e 8 px (cartões); sombras muito suaves; cantos e espaçamento ao estilo Fluent.

### 2.2 Grafite (por omissão)

Cinzentos frios e destaque índigo. Tipografia do sistema: `system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans",
sans-serif`; números e datas com `font-variant-numeric: tabular-nums`.

| Token | Claro | Escuro |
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

| Token | Claro | Escuro |
|---|---|---|
| bg / surface | `#FFFFFF` / `#FFFFFF` | `#000000` / `#0A0A0A` |
| surface-2 | `#F0F0F0` | `#161616` |
| border / border-strong | `#000000` | `#FFFFFF` |
| text / text-2 | `#000000` / `#333333` | `#FFFFFF` / `#D6D6D6` |
| accent / on-accent | `#0040C0` / `#FFFFFF` | `#FFD400` / `#000000` |
| accent-soft | `#E0E8FF` | `#332B00` |
| ok / warn / danger | `#006400` / `#7A4A00` / `#B00000` | `#7CFF7C` / `#FFB000` / `#FF6B6B` |
| focus | `#0040C0` | `#FFD400` |

Bordas de 2 px em cartões e campos.

### 2.4 Paleta própria

O utilizador dá 1–3 cores. O agente usa a principal como `accent`, deriva neutros com pouca tinta do mesmo tom, gera
`ok/warn/danger` padrão, verifica todos os pares e mostra uma página de amostra antes de a aplicar.

### 2.5 Tema

`prefers-color-scheme` por omissão, com seletor nas Definições (Automático / Claro / Escuro) lembrado no navegador.
Implementar como variáveis em `:root` e `:root[data-theme="dark"]`.

## 3. Tipografia

- Uma só família (a da paleta), pesos 400/500/600. **Fontes alojadas no repositório ou do sistema; sem CDN.**
- Escala: 13 px (etiquetas), 15 px (corpo no PC), 16–17 px (corpo no telemóvel; evita o zoom do iOS nos campos), 20 px
  (títulos de secção), 24–28 px (MIT e título do ecrã).
- Etiquetas pequenas em maiúsculas com `letter-spacing: .06em` e `text-2`.
- Entrelinha 1,4–1,5.

## 4. Espaçamento, formas e movimento

- Escala de espaçamento de 4 px: 4, 8, 12, 16, 24, 32.
- Raios: controlos 6 px, cartões 10 px, pílulas 999 px (exceto a paleta Windows: 4/8).
- Sombras: uma só, baixa (`0 1px 2px rgb(0 0 0 / .06)`), e outra ao arrastar.
- Movimento 120–300 ms, `ease-out`, sem ressaltos; tudo desativado com `prefers-reduced-motion`.
- Ícones de linha (2 px, pontas arredondadas) de uma biblioteca livre alojada no repositório (p. ex. Lucide). Sem emoji na
  interface: Decidir = triângulo em `warn` + número de dias; cadeado = ícone de cadeado.

## 5. Componentes

| Componente | Notas |
|---|---|
| **Cartão** | `surface`, borda `border`, caixa de concluir à esquerda (≥ 44 px de zona tátil), título, etiquetas (esforço, data, «Decidir · 4 d», pessoa delegada), botão de menu à direita. Concluída: riscada, `text-2`. Com cadeado: ícone e sem pega de arrastar. |
| **MIT** | Cartão destacado com `accent-soft` e título maior. Espaço vazio com borda tracejada: «Escolhe a MIT». |
| **Menu do cartão** | Lista vertical; no telemóvel como folha inferior. Ordem: Editar…, Marcar feita/Reabrir, Hoje, Amanhã, Em espera, MIT, Agendar…, Delegar…, Apagar (em `danger`, pede segundo toque). |
| **Aviso de anular** | Barra inferior com texto curto + «Anular»; não se esconde com foco/rato em cima. |
| **Barra de estado** | Em baixo, discreta: «A guardar N alterações…» / «Última sincronização hh:mm» / aviso do job. |
| **Secção recolhível** | Cabeçalho com resumo («Em espera · 12 · +3 esta semana») e chevron; `surface-2`. |
| **Separadores** | Telemóvel: barra inferior fixa com ícones + texto. PC: barra superior. |
| **Folha / diálogo** | `<dialog>` nativo; foco preso; Esc fecha. |
| **Campos** | Borda `border-strong` (≥ 3:1), etiqueta visível, erro em texto. Seletores com estilo próprio se os nativos falharem no WebKit. |
| **Botão «Hoje»** | Pequeno, secundário, nos cartões de Em espera. |

## 6. Desenho adaptável

- **< 900 px (telemóvel):** uma coluna; separadores em baixo; Fechar o dia em 3 passos; Inbox com folha inferior;
  Histórico como lista por dias.
- **≥ 900 px (PC):** Hoje em duas colunas (principal + lateral com Decidir e adicionar rápido); Fechar o dia num ecrã de
  três colunas; Inbox em dois painéis; Histórico como grelha por semanas.
- Respeitar as zonas seguras do iOS (`env(safe-area-inset-*)`); sem deslocamento horizontal.

## 7. App instalável

Manifesto web, ícone SVG e PNG 180×180 (apple-touch-icon) e 512×512, `theme-color` = `bg`. Ícone simples: uma caixa
marcada sobre a cor de destaque (desenhado pelo agente; nada de logótipos alheios).
