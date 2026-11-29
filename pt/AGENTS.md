# AGENTS · Como construir o planeador com este kit

Instruções para o agente de IA (Claude Code, Codex, Cursor…) que vai construir a aplicação para o seu utilizador.

## Regras de trabalho

1. **Primeiro o questionário** (`ONBOARDING.md`). Não escrevas código antes de ter o `DECISIONS.md` aprovado.
2. **Plano por fases e portas.** No início de cada fase, mostra o que vais fazer, o que não se pode desfazer e as
   perguntas em aberto. Espera pelo **«proceed»** do utilizador antes de a executar.
3. **Nunca mostres segredos** (tokens, palavras-passe, chaves) no chat, em logs, na saída de comandos nem em ficheiros
   versionados. Guarda-os em ficheiros 600 fora do git; no chat, diz só «configurado».
4. **Não apagues dados** do armazenamento do utilizador. Antes de mudar o esquema ou migrar: cópia de segurança + *dry-run*
   mostrado ao utilizador.
5. **As ações para fora** (criar recursos na nuvem, publicar um domínio, mudar DNS, abrir portas) pedem confirmação
   explícita, uma a uma.
6. **Logs sem conteúdo de tarefas.** Qualquer linha de log nova é revista com esta regra.
7. **Revisão independente** antes de dar por terminada cada fase grande: outro agente (ou subagente) sem o contexto da
   implementação revê contra `SPEC.md`, `TESTS.md` e a segurança, e informa; as correções são acordadas com o utilizador.
8. **Documenta** no `BLUEPRINT.md` do projeto: arquitetura, inventário (sem segredos), regras, API, operação,
   recuperação, decisões (data, decisão, motivo, alternativa) e registo de alterações.
9. Se algo da especificação não encaixar na realidade (limites da API, do dispositivo), **pergunta**; não inventes
   comportamento.
10. **Versão do kit.** Regista a do `VERSION` no `DECISIONS.md` e no `BLUEPRINT.md`. Não edites os ficheiros do kit
    (ficheiros da raiz, `.github/`, `docs/`, `en/`, `es/`, `pt/`): o código, o README e os ignores próprios da app vão
    para `app/`, e as notas do projeto para `DECISIONS.md` e `BLUEPRINT.md`. Se houver conflito num ficheiro do kit,
    fica com a versão do kit.
11. **Atualizar o kit.** Quando o utilizador trouxer uma versão nova (`git pull --no-rebase --no-edit kit main`), lê o `CHANGELOG.md` desde a
    versão registada até à nova, propõe um plano só com o que muda na app (com testes) e espera pelo «proceed». Depois atualiza a versão registada.

## Pilha recomendada

Ajustável no onboarding; esta é a que já se sabe que funciona:
- Backend: Python 3.12 + FastAPI + uvicorn; `httpx` para o armazenamento; biblioteca `holidays` para os feriados.
- Frontend: HTML + CSS + JavaScript sem framework nem passo de compilação; SortableJS para arrastar; tudo alojado no
  repositório (sem CDN).
- Testes: pytest (unitários, com relógio injetável) e Playwright (E2E WebKit + Chromium).
- Implantação: uma imagem Docker e dois contentores (web e job) com `docker compose`.

## Fases

| Fase | Conteúdo | Porta (espera pelo «proceed») |
|---|---|---|
| **0 · Onboarding** | Questionário, `DECISIONS.md`, inspeção do armazenamento existente (só leitura). | Resumo de decisões aprovado. |
| **1 · Esquema** | Criar bases/tabelas e colunas (`SPEC.md` §3) no armazenamento escolhido. Se houver dados: cópia, plano de migração e dry-run. | Antes de escrever no armazenamento; depois, ao ver o dry-run. |
| **2 · Núcleo** | Configuração, relógio/calendário, modelo, regras puras, adaptador + armazenamento falso, testes unitários 1.1–1.3 e 1.6. | Testes verdes duas vezes. |
| **3 · API e job** | Autenticação, anti-CSRF, cabeçalhos, rotas de `SPEC.md` §8, job noturno, estado local, avisos, registo de uso. Testes 1.4–1.5. | Testes verdes; revisão de segurança. |
| **4 · Frontend** | Ecrãs, anular e envio, fechar o dia, Inbox, Histórico, Definições, paleta escolhida, acessibilidade. E2E de `TESTS.md` §2. | E2E verdes duas vezes, capturas dos dois perfis mostradas. |
| **5 · Implantação** | Imagem endurecida, compose, segredos em ficheiros, healthchecks (`/livez`), cópias. **Primeiro a proteção (autenticação) e depois a rota pública.** Verificar de fora que sem sessão não se entra. | Antes de publicar o domínio ou abrir acesso externo. |
| **6 · Revisão independente** | Revisão completa (funcional, segurança, privacidade, acessibilidade). Relatório `REVISAO-AAAA-MM-DD.md`; correções aprovadas e aplicadas. | O utilizador aprova o relatório e as correções. |
| **7 · Piloto** | 2–4 semanas de uso real; depois, analisar o registo de uso (`ux_report`) e propor melhorias com dados. | Cada melhoria, com o seu próprio plano e «proceed». |

## Definição de terminado

- Todos os testes de `TESTS.md` verdes duas vezes seguidas.
- Procura de segredos no repositório sem resultados (p. ex. `gitleaks` ou `git grep` de padrões de token).
- `BLUEPRINT.md` atualizado.
- O utilizador experimentou o fluxo completo nos seus dispositivos.
