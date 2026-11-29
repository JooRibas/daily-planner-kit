# Daily Planner Kit

**v0.1.0** (testing · en pruebas · em testes) · [CHANGELOG](CHANGELOG.md)

**EN** · A kit for your AI coding agents to build a private daily planner web app: plan your day in 5 minutes, one most
important task (MIT), a "waiting" list that asks you to decide, a nightly job that starts tomorrow with a clean slate,
and an evening "close the day" ritual. Your data lives in Notion, AppFlowy or a local SQLite database — your choice.
Start with [`en/AGENTS.md`](en/AGENTS.md).

**ES** · Un kit para que tus agentes de IA construyan una web privada de planificación diaria: planifica el día en
5 minutos, una tarea más importante (MIT), una lista «En espera» que te pide decidir, un job nocturno que empieza mañana
en blanco y el ritual de «Cerrar el día». Los datos viven en Notion, AppFlowy o una base SQLite local: tú eliges.
Empieza por [`es/AGENTS.md`](es/AGENTS.md).

**PT** · Um kit para os teus agentes de IA construírem uma web privada de planeamento diário: planeia o dia em 5 minutos,
uma tarefa mais importante (MIT), uma lista «Em espera» que te pede para decidir, um job noturno que começa amanhã em
branco e o ritual de «Fechar o dia». Os dados vivem no Notion, no AppFlowy ou numa base SQLite local: tu escolhes.
Começa por [`pt/AGENTS.md`](pt/AGENTS.md).

## Screenshots · Capturas · Capturas de ecrã

*Mockup with made-up data and the default "Graphite" palette. Your agent builds its own version with the palette you choose.*
*Maqueta con datos inventados y la paleta «Grafito» por defecto. Tu agente hace su propia versión con la paleta que elijas.*
*Maqueta com dados inventados e a paleta «Grafite» por omissão. O teu agente faz a sua própria versão com a paleta que escolheres.*

| Today · PC | Close the day · PC |
|---|---|
| ![Today on PC](docs/screenshots/today-pc.png) | ![Close the day on PC](docs/screenshots/close-pc.png) |

| Today · iPhone (light) | Today · iPhone (dark) |
|---|---|
| <img src="docs/screenshots/today-mobile.png" alt="Today on iPhone, light theme" width="300"> | <img src="docs/screenshots/today-mobile-dark.png" alt="Today on iPhone, dark theme" width="300"> |

## Getting started · Cómo empezar · Como começar

### EN

You need: a computer (or a small home server) where the app will run, ideally with Docker; a coding agent such as
**Claude Code** (paid Claude plan or API key), or Codex, Cursor, Gemini CLI…; and `git` with your name and e-mail set
(`git config --global user.name "…"` and `user.email "…"`), or the agent's first commit fails. On Windows, use WSL.
The agent installs the rest (Python, Playwright…) when it gets there.

1. **Install Claude Code** (see the official docs at docs.claude.com) and sign in by running `claude` once. The
   first time you open a folder it asks whether you trust it: say yes for your project folder.
2. **Copy the kit into a new folder** for your project. Renaming the remote to `kit` keeps the link only for pulling
   new kit versions; your code and secrets are never sent here:
   ```bash
   git clone https://github.com/JooRibas/daily-planner-kit.git my-planner
   cd my-planner
   git remote rename origin kit
   ```
3. **Start the agent** in that folder and give it the first instruction:
   ```bash
   claude
   ```
   > Read AGENTS.md and start with the onboarding.
4. **Answer the questionnaire** (about 15 minutes: language, where your data lives, hosting, login, holidays, palette…).
   The agent writes your answers to `DECISIONS.md`; read it and say **"proceed"** if it's right.
5. **Go phase by phase.** Before each phase the agent tells you what it will do and waits for your "proceed". It will
   ask before anything that can't be undone or that faces the internet. Typical total: a few sessions over 1–2 weeks.
6. **Use it for 2–4 weeks**, then ask the agent to review the usage log and suggest improvements.
7. **New kit version?** Run `git pull --no-rebase --no-edit kit main` and tell the agent: *"The kit was updated; read CHANGELOG.md and
   propose what to change."*

Other agents: Codex and Cursor read `AGENTS.md` by themselves; with any other, start by telling it to
read `AGENTS.md`. If you later want your own copy on GitHub, create a **private** repo and add it as `origin` (`git remote add origin …` and `git push -u origin main`); keep `kit` for updates.

### ES

Necesitas: un ordenador (o un pequeño servidor en casa) donde correrá la app, mejor con Docker; un agente de
programación como **Claude Code** (plan de pago de Claude o clave de API), o Codex, Cursor, Gemini CLI…; y `git` con tu
nombre y correo configurados (`git config --global user.name "…"` y `user.email "…"`), o fallará el primer commit del
agente. En Windows, usa WSL. El resto (Python, Playwright…) lo instala el agente cuando toque.

1. **Instala Claude Code** (guía oficial en docs.claude.com) e inicia sesión ejecutando `claude` una vez. La primera
   vez que abras una carpeta te preguntará si confías en ella: di que sí en la de tu proyecto.
2. **Copia el kit en una carpeta nueva** para tu proyecto. Renombrar el remoto a `kit` mantiene el enlace solo para
   traer versiones nuevas del kit; tu código y tus secretos nunca se envían aquí:
   ```bash
   git clone https://github.com/JooRibas/daily-planner-kit.git mi-planificador
   cd mi-planificador
   git remote rename origin kit
   ```
3. **Arranca el agente** en esa carpeta y dale la primera instrucción:
   ```bash
   claude
   ```
   > Lee AGENTS.md y empieza con el cuestionario.
4. **Responde al cuestionario** (unos 15 minutos: idioma, dónde viven tus datos, alojamiento, acceso, festivos,
   paleta…). El agente guarda tus respuestas en `DECISIONS.md`; léelo y di **«proceed»** si está bien.
5. **Avanza fase a fase.** Antes de cada fase el agente te cuenta qué va a hacer y espera tu «proceed». Te preguntará
   antes de cualquier cosa que no se pueda deshacer o que salga a internet. Lo normal: varias sesiones en 1–2 semanas.
6. **Úsala 2–4 semanas** y luego pide al agente que revise el registro de uso y proponga mejoras.
7. **¿Versión nueva del kit?** Ejecuta `git pull --no-rebase --no-edit kit main` y dile al agente: *«El kit se ha actualizado; lee
   CHANGELOG.md y propón qué cambiar».*

Otros agentes: Codex y Cursor leen `AGENTS.md` solos; con cualquier otro, empieza diciéndole que lea
`AGENTS.md`. Si más adelante quieres tu copia en GitHub, crea un repo **privado** y añádelo como `origin` (`git remote add origin …` y `git push -u origin main`); deja `kit` para las actualizaciones.

### PT

Precisas de: um computador (ou um pequeno servidor em casa) onde a app vai correr, de preferência com Docker; um agente
de programação como o **Claude Code** (plano pago do Claude ou chave de API), ou Codex, Cursor, Gemini CLI…; e `git` com
o teu nome e email configurados (`git config --global user.name "…"` e `user.email "…"`), senão o primeiro commit do
agente falha. No Windows, usa o WSL. O resto (Python, Playwright…) é instalado pelo agente quando for preciso.

1. **Instala o Claude Code** (guia oficial em docs.claude.com) e inicia sessão executando `claude` uma vez. Na
   primeira vez que abrires uma pasta, pergunta se confias nela: diz que sim na do teu projeto.
2. **Copia o kit para uma pasta nova** para o teu projeto. Mudar o nome do remoto para `kit` mantém a ligação só para
   trazer versões novas do kit; o teu código e os teus segredos nunca são enviados para aqui:
   ```bash
   git clone https://github.com/JooRibas/daily-planner-kit.git o-meu-planeador
   cd o-meu-planeador
   git remote rename origin kit
   ```
3. **Arranca o agente** nessa pasta e dá-lhe a primeira instrução:
   ```bash
   claude
   ```
   > Lê o AGENTS.md e começa pelo questionário.
4. **Responde ao questionário** (uns 15 minutos: idioma, onde vivem os teus dados, alojamento, acesso, feriados,
   paleta…). O agente guarda as respostas em `DECISIONS.md`; lê-o e diz **«proceed»** se estiver bem.
5. **Avança fase a fase.** Antes de cada fase o agente diz-te o que vai fazer e espera pelo teu «proceed». Vai
   perguntar antes de qualquer coisa que não se possa desfazer ou que fique exposta à internet. O normal: várias
   sessões em 1–2 semanas.
6. **Usa-a 2–4 semanas** e depois pede ao agente que analise o registo de uso e proponha melhorias.
7. **Versão nova do kit?** Executa `git pull --no-rebase --no-edit kit main` e diz ao agente: *«O kit foi atualizado; lê o CHANGELOG.md e
   propõe o que mudar».*

Outros agentes: o Codex e o Cursor leem o `AGENTS.md` sozinhos; com qualquer outro, começa por lhe dizer que
leia o `AGENTS.md`. Se mais tarde quiseres a tua cópia no GitHub, cria um repo **privado** e adiciona-o como `origin` (`git remote add origin …` e `git push -u origin main`); mantém `kit` para as atualizações.

## Contents · Contenido · Conteúdo

| File | EN | ES | PT |
|---|---|---|---|
| `AGENTS.md` | Phases, review gates, working rules | Fases, puertas de revisión, reglas | Fases, portas de revisão, regras |
| `ONBOARDING.md` | Questions to ask first; storage adapter | Cuestionario inicial; adaptador | Questionário inicial; adaptador |
| `SPEC.md` | Flows, business rules, nightly job, data model, API, security | Flujos, reglas, job, datos, API, seguridad | Fluxos, regras, job, dados, API, segurança |
| `DESIGN.md` | Neutral visual system and palettes | Sistema visual neutro y paletas | Sistema visual neutro e paletas |
| `TESTS.md` | Unit and E2E scenarios (iPhone/PC) | Escenarios unitarios y E2E | Cenários unitários e E2E |
| `VERSION`, `CHANGELOG.md` | Kit version and changes | Versión y cambios del kit | Versão e alterações do kit |
| `docs/screenshots/` | Mockup screenshots | Capturas de la maqueta | Capturas da maqueta |

This kit contains **specifications only**, no code. Your agent writes the code for your setup.

## Support · Apoyo · Apoio

If this kit helped you, you can buy me a coffee · Si te ha servido, puedes invitarme a un café · Se te foi útil, podes pagar-me um café:
[☕ ko-fi.com/jooribas](https://ko-fi.com/jooribas)

## License · Licencia · Licença

[MIT](LICENSE) © 2026 JooRibas
