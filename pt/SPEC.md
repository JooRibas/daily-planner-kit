# SPEC · Planeador diário

Especificação funcional e técnica. Descreve **o quê** a aplicação faz e **porquê**; o **como** (linguagem, armazenamento,
alojamento, autenticação) depende das respostas de `ONBOARDING.md`. Os nomes dos campos estão em inglês (`snake_case`)
para que as três versões do kit partilhem o mesmo modelo. Os textos que o utilizador vê são traduzidos para a sua língua
(ver §11).

---

## 1. O que é e para quê

Uma web privada, para uma só pessoa, para planear o dia em cerca de **5 minutos** e depois segui-lo.

Princípios:
- **Amanhã começa em branco.** O que não se faz hoje não passa sozinho para amanhã: vai para *Em espera* e todas as
  tardes se decide de novo o que entra.
- **Uma única tarefa mais importante (MIT) por dia.**
- **Nada se perde nem se esconde.** Tudo o que está aberto está numa coluna; o antigo é assinalado para decidir.
- **O armazenamento manda.** A web é só o ecrã: os dados vivem no Notion, no AppFlowy ou numa base local (segundo o
  questionário). Se o armazenamento não responde, a web nunca finge ter guardado.
- **Rápida no telemóvel e no PC.** Uma única web adaptável; no telemóvel pode ser instalada no ecrã principal.

## 2. Conceitos

| Conceito | Definição |
|---|---|
| **Dia lógico** | O dia muda a uma hora configurável (por omissão **04:00**), não à meia-noite, para se poder fechar o dia depois das 00:00. Calcula-se no fuso horário do utilizador. |
| **Dia útil** | Dia da semana configurado (por omissão segunda a sexta) que **não** é feriado nem dia livre. |
| **Próximo dia útil** | O primeiro dia útil depois de hoje. O separador «Amanhã» leva o seu nome quando não é o dia seguinte (à sexta chama-se «Segunda»). |
| **Dia útil anterior** | O último dia útil antes de hoje. As janelas «(dia útil anterior, hoje]» apanham o que caiu no fim de semana ou num feriado. |
| **Feriado** | Feriado de um ou vários calendários país + região escolhidos pelo utilizador (biblioteca offline, p. ex. `holidays` em Python ou `date-holidays` em JS). |
| **Dia livre** | Intervalo de datas próprio (férias, feriados municipais que a biblioteca não traz). Máx. 92 dias por intervalo. |
| **MIT** | *Most Important Task*: a tarefa mais importante de uma data. Uma por data. |
| **Decidir (⚠)** | Sinal numa tarefa Em espera, não agendada, que está lá há **≥ 3 dias** (sem contar feriados nem dias livres; os fins de semana contam). |
| **Agendada** | Tarefa aberta com `due` no futuro que não está em Hoje nem em Amanhã. |
| **Delegada** | Tarefa com `status = blocked`, `delegated_to` e `follow_up` (data em que volta a Hoje). |
| **Cadeado** | Uma delegada que voltou a Hoje pelo seu seguimento aparece com cadeado: não se pode mover, só concluir ou reabrir. |

## 3. Modelo de dados

### 3.1 Tarefa (`tasks`)

| Campo | Tipo | Significado |
|---|---|---|
| `id` | texto (UUID ou id do armazenamento) | Identificador. |
| `title` | texto ≤ 500 | Título. |
| `status` | select: `not_started`, `doing`, `blocked`, `completed`, `archived` | Estado. `archived` = apagada a partir da web (a linha não se apaga). |
| `day` | select: `today`, `tomorrow`, `waiting` ou vazio | Coluna. **`waiting` e vazio significam o mesmo** (Em espera) e as regras tratam-nos igual; agendar e delegar deixam-no vazio, criar põe `waiting` (ou `today` se `due` = hoje). |
| `waiting_since` | data | Põe-se ao entrar em Em espera; apaga-se ao sair. Base do Decidir (se faltar, `created`). |
| `mit_of` | data | Data de que é MIT. Única por data. |
| `due` | data | Prazo / data agendada. |
| `effort` | select: S, M, L | Esforço (S = 0,5 h, M = 1,5 h, L = 3 h; vazio = M). Mostra-se como etiqueta. |
| `delegated_to` | texto ≤ 100 | Pessoa a quem se delegou. |
| `follow_up` | data | Dia em que a delegada volta a Hoje. |
| `inbox_source` | relação → Inbox | Nota de onde saiu a tarefa. |
| `created` | data-hora | Criação (escrita pela app se o armazenamento não a der). |
| `completed_on` | data | Dia **lógico** em que foi marcada feita; apaga-se ao reabrir. |
| `postponed` | número | +1 sempre que a tarefa sai de Hoje sem ser feita (ao fechar o dia ou no passo a do job). |
| `last_edited` | data-hora | Dada pelo armazenamento; usada no passo h. |

Campos livres opcionais do armazenamento (prioridade, contexto, etiquetas, projeto) podem ser mostrados, mas a lógica não
depende deles.

### 3.2 Nota do Inbox (`inbox`)

| Campo | Tipo | Significado |
|---|---|---|
| `id`, `title`, `notes` | texto | A nota. |
| `status` | select: `to_triage`, `archived`, … ou vazio | Mostram-se as `to_triage` **e as que não têm estado**. |
| `created` | data-hora | Criação. |
| `tasks` | relação inversa de `inbox_source` | Tarefas que saíram da nota. |

A web **nunca arquiva nem apaga notas**; só cria tarefas ligadas. Uma nota pode dar várias tarefas.

### 3.3 Estado local (`data/`)

Ficheiros pequenos num volume da app (não no armazenamento), escritos de forma atómica (escrever num temporário +
renomear) e com trinco entre processos:

- `state.json`: `installed` (data da primeira instalação), `closed` (último dia lógico fechado), `job` (data, passos
  feitos, tentativas, erro, caducado), `carried` (ids que o passo a tirou de Hoje), `recur` ({modelo: tarefa e data
  criada}), `auto_tomorrow` (ids já movidos para Amanhã ao abrir o fecho nesse dia).
- `settings.json`: fuso horário, calendários de feriados, dias livres, modelos repetitivos.
- `heartbeat`: marca temporal do job.
- `events/AAAA-MM.jsonl`: registo de uso (§9).

Permissões 600 / pasta 700. Se um ficheiro estiver corrompido ou faltar, usam-se os valores por omissão da configuração.

## 4. Colunas e ordem

Classificação de cada tarefa (não arquivada):

1. `day = today` → **Hoje** (as concluídas, riscadas em baixo).
2. `day = tomorrow` → **Amanhã**.
3. Concluída e sem coluna → não se mostra (só no Histórico).
4. `status = blocked` com `follow_up` → **Delegadas**.
5. Tudo o resto aberto → **Em espera**.

Ordem de **Em espera**: primeiro as de Decidir (mais dias em cima); depois por `due` ascendente (sem data no fim; em caso
de empate, as mais antigas em cima; depois por título); no fim as agendadas. Recolhida se tiver mais de 8.

Ecrã **Hoje**, de cima para baixo:
1. Aviso «Não fechaste o dia anterior» (se o passo a moveu algo e o utilizador ainda não o recolocou) com «Trazer para
   Hoje» e «Deixá-las em Em espera» (isto último fica lembrado no navegador).
2. **MIT** de hoje.
3. **Para começar**: se Hoje não tem nada pendente e o dia **não** está fechado, as 3 primeiras de Em espera com botão
   «Hoje». Desaparece assim que houver algo pendente em Hoje.
4. **Decidir** (no PC vai na coluna lateral).
5. **Programadas hoje**: `due` = hoje e delegadas com cadeado.
6. **Resto** de Hoje; concluídas riscadas no fim.
7. Adicionar rápido.
8. Secção recolhível **«Delegadas e agendadas · N · próxima: <data>»**: delegadas por data de seguimento e agendadas por
   data.
9. Secção recolhível **«Em espera · N · +M esta semana»** (M = entradas desde segunda, por `waiting_since` ou `created`).
   Os cartões de Em espera (não agendados) têm um botão **«Hoje»** de um toque.
10. Secção recolhível **«Feitas esta semana»** (por `completed_on` desde segunda), carregada ao abrir.

As secções recolhíveis lembram em cada navegador se estavam abertas (armazenamento local, sem dados de tarefas).

## 5. Ações

Todas a partir de um menu no cartão (um toque) e, quando faz sentido, arrastando. O menu começa por **Editar…** e
**Marcar feita / Reabrir**.

| Ação | Efeito nos dados |
|---|---|
| **Mover para Hoje / Amanhã / Em espera** | `day`; ao entrar em Em espera põe-se `waiting_since = hoje` (se não o tinha); ao sair apaga-se. Mover à mão uma delegada para fora de Hoje devolve-a a `not_started`. |
| **Fazer** (a partir de Decidir) | Igual a mover para Amanhã. |
| **Agendar** (data) | `due = data`, `day` vazio, apaga `waiting_since`. Se a data é hoje → `day = today`. |
| **Delegar** (nome, data) | `status = blocked`, `delegated_to`, `follow_up`, `day` vazio (ou `today` se a data é hoje), apaga `waiting_since`. |
| **Concluir / Reabrir** | `status = completed` + `completed_on = hoje lógico` / `status = not_started` + apaga `completed_on`. Funciona também com cadeado. |
| **MIT** (data) | `mit_of = data` e tira `mit_of` a qualquer outra tarefa com essa data. Se a data é hoje, move a tarefa para Hoje; se é o próximo dia útil, para Amanhã (e, se era delegada, passa a `not_started`); outra data só põe `mit_of`. |
| **Tirar MIT** | Apaga `mit_of`. |
| **Editar…** | Título e `due` (vazio tira-a). Guarda-se logo, sem anular, e **não** muda a coluna. |
| **Apagar** | Pede um segundo toque. `status = archived` (ou lixo do armazenamento). Recuperável a partir do armazenamento. |
| **Adicionar rápido** | Enter → cria em Em espera (`waiting_since = hoje`, `not_started`). Botão «Hoje» → cria em Hoje. O campo esvazia-se antes de redesenhar e mantém o foco. |
| **Criar com `due` = hoje** | Vai para Hoje. |
| **Inbox → tarefa** | Ficha com a nota como referência: título obrigatório, data e esforço opcionais. Cria em Em espera com `inbox_source`. A nota fica. |

### 5.1 Anular e envio

- Cada ação vê-se **de imediato** e envia-se ao servidor ao fim de **2 s** se não for anulada. Anular não envia nada (não
  há escritas inversas).
- Enquanto o aviso de anular tem o rato ou o foco, não se esconde nem envia.
- Os envios vão **em série e pela ordem em que foram feitos**.
- Ao esconder ou fechar a página, o pendente envia-se num **lote ordenado** (`POST /api/batch` com `keepalive`): o
  confirmado fica feito; o que falha volta ao seu lugar com aviso; o que não foi confirmado em 15 s descarta-se ao voltar
  e recarrega-se do armazenamento (com aviso).
- Se o armazenamento falhar ou demorar mais de **20 s**, o cartão volta ao seu lugar e aparece um aviso de uma linha.
- A barra inferior diz «A guardar N alterações…» enquanto há envios e «Última sincronização hh:mm» se não.
- Recarrega ao voltar ao separador e a cada 60 s, **sem perder o que se está a escrever**. Ganha a última escrita.

### 5.2 Tarefas acabadas de criar

Até o armazenamento devolver o id real, a tarefa tem um id provisório (`tmp-…`). As ações sobre ela esperam pela criação
e usam o id real (no lote, a criação leva um campo `tmp` e as ações seguintes referenciam-no). Se a criação falhar ou for
anulada, as ações dependentes descartam-se sem aviso.

**Criar não se repete** depois de um timeout ou 5xx (poderia duplicar a tarefa); só se for certo que não foi processado
(429 ou falha ao ligar).

## 6. Fechar o dia

Fluxo (telemóvel: 3 passos; PC: um ecrã com três colunas «Resta de hoje · Amanhã · Em espera» e zona de apagar):

1. **Abrir** (`POST /api/close/start`): o que vence no próximo dia útil (`due` em (hoje, próximo dia útil]) entra em
   Amanhã, **uma só vez por tarefa e dia** (`auto_tomorrow`), para não voltar a meter o que o utilizador tirou.
2. **Passo 1:** pendentes de Hoje, todas marcadas para Em espera por omissão; o utilizador arrasta ou escolhe Amanhã /
   Em espera / Apagar.
3. **Passo 2:** espaço para a MIT de amanhã, lista de Amanhã (sem limite), Em espera recolhida.
4. **Passo 3:** confirmação com as MIT cumpridas da semana (seg–sex).
5. **Fechar** (`POST /api/close`): o pendente de Hoje sai de Hoje (delegadas → Delegadas; o resto → Em espera com
   `waiting_since`), `postponed + 1` em cada uma, e guarda-se `closed = dia lógico`.

Regras:
- Antes de fechar envia-se tudo o que está pendente do anular. Fechar não tem anular.
- O cliente envia **que dia lógico fecha**. Se no servidor já for outro dia (passadas as 04:00 ou separador de ontem):
  **409**, e a web volta a Hoje com um aviso.
- Antes de mover cada tarefa ela é **relida** (leitura consistente) caso a consulta ainda não veja uma alteração acabada
  de enviar.
- As escritas da API passam por um **trinco** (em série) para que duas MIT simultâneas não fiquem as duas.

## 7. Job noturno

Processo à parte (mesmo código, outro ponto de entrada) que corre à hora configurada (por omissão **04:05** locais),
**só em dias úteis**. Idempotente: guarda em `state.json` que passos fez e continua a partir do que falhou.

Com T = hoje, P = dia útil anterior, N = próximo dia útil:

| Passo | O que faz |
|---|---|
| **a** | Se o último dia útil não foi fechado: o pendente de Hoje sai de Hoje (como ao fechar: delegadas → Delegadas, resto → Em espera, `postponed + 1`). Anota os ids em `carried`. |
| **b** | Amanhã → Hoje. As concluídas que estavam em Amanhã: tirar `day`. |
| **c** | Abertas com `due` em (P, T] que não estejam em Hoje → Hoje. O que vencia no fim de semana ou num feriado aparece no próximo dia útil. |
| **d** | Delegadas com `follow_up` em (P, T] → Hoje (com cadeado). A segunda-feira apanha as do fim de semana. |
| **e** | Concluídas: tirar `day`. |
| **f** | Abertas, não delegadas, com `due` em (T, N] que não estejam em Hoje nem em Amanhã → Amanhã (à sexta já prepara a segunda). Anota os ids em `auto_tomorrow` para que abrir o fecho não volte a meter o que o utilizador tirar. |
| **r** | Repetitivas: cria em Hoje os modelos que tocam na janela (P, T]. Não cria outra se a anterior desse modelo continuar aberta. `recur` evita duplicados nas novas tentativas. |
| **h** | Concluídas sem `completed_on` (feitas à mão no armazenamento): põe o dia do seu `last_edited`. (Com base local não é preciso.) |

Regras do job:
- O **vencido** que não entrou por c (anterior a P) **não** sobe sozinho: fica em Em espera ordenado por data.
- **Pôr-se em dia:** se o processo estava parado, ao arrancar executa o dia pendente, **só até às 12:00** (configurável).
  Depois marca o dia como `expired` e não o aplica (o passo b pisaria o plano do dia).
- **Primeira instalação:** o marcador `installed` evita executar o job no dia da instalação.
- **Novas tentativas:** 5 min nas três primeiras, 15 min nas duas seguintes e depois a cada 30 min (sempre 30 se o
  armazenamento rejeitar o pedido, 4xx).
- **Avisos:** se às 04:20 não terminou, a web mostra-o («O fecho automático desta noite não terminou»); às 04:30, aviso
  pelo canal configurado (§8.5).
- **Refazer o dia** manualmente: comando `--rerun-today`, que funciona também depois das 12:00 (os passos b–f são seguros
  de repetir; o a só atua se o dia não foi fechado).
- Escreve `heartbeat` depois de cada escrita e em cada volta do ciclo.

### 7.1 Repetitivas

Modelos `{id, title, freq, weekday?, day?}` em `settings.json`:
- `workday`: todos os dias úteis.
- `weekly`: no dia da semana X.
- `monthly`: no dia N; 31 vale como último dia do mês.
O que cai no fim de semana ou num feriado aparece no próximo dia útil.

### 7.2 Feriados, dias livres e fuso horário

- O fuso horário (IANA) move a mudança de dia e a hora do job. Sem definição, o da configuração.
- É feriado se o for em **qualquer** dos calendários escolhidos.
- Um feriado ou dia livre funciona como um fim de semana: não há job, «Amanhã» salta-o e os seguimentos são apanhados no
  próximo dia útil.
- Decidir não conta feriados nem dias livres; o navegador desconta as mesmas datas (`off_dates` do quadro).

## 8. API

JSON sobre HTTPS. Todas as rotas `/api/*` exigem utilizador autenticado (§10). Respostas com `Cache-Control: no-store`.
Erros: 400 entrada inválida · 403 sem autenticação ou CSRF · 404 · 409 o dia lógico mudou · 502 armazenamento em baixo ·
503 não é possível validar a autenticação.

| Método e rota | Entrada | Saída |
|---|---|---|
| `GET /livez` (sem auth) | — | `{"ok":true}`; sem E/S (healthcheck do contentor). |
| `GET /health` (sem auth) | — | `{"ok":true,"store":"ok\|error\|unknown"}`, em cache 60 s. |
| `GET /api/me` | — | `{"user"}` |
| `GET /api/board` | — | `today`, `next`, `next_label`, `closed`, `tasks[]` (com `col`, `decidir`, `scheduled`, `locked`, `section`), `week` (MIT seg–sex), `carried`, `off_dates`, `job` (estado). |
| `GET /api/inbox` | — | Notas a mostrar com as suas tarefas ligadas. |
| `POST /api/inbox` | `{title, notes?}` | Nota criada (**só com base local**, que não tem outra forma de captar). |
| `POST /api/tasks` | `{title, due?, effort?, inbox_id?, to?: "today"}` | Tarefa criada. |
| `POST /api/tasks/{id}` | `{op: "move", to}` · `{op: "complete", done}` · `{op: "mit", date}` · `{op: "unmit"}` · `{op: "schedule", date}` · `{op: "delegate", name, date}` · `{op: "edit", title, due}` · `{op: "delete"}` | `{ok}` |
| `POST /api/batch` | `{ops: [{kind: "act", id, body} \| {kind: "create", tmp, body}]}` (≤ 50) | `{results: [{ok, id?}…]}`; por ordem, cada uma independente. |
| `POST /api/close/start` | `{date}` | Quadro (409 se o dia mudou). |
| `POST /api/close` | `{date}` | Quadro (409 se o dia mudou). |
| `GET /api/done` | — | Concluídas desde segunda. |
| `GET /api/history?weeks=4\|2` | — | Ver §8.1. |
| `GET /api/settings` | — | Definições, fuso efetivo, próximos feriados, lista de países/regiões. |
| `POST /api/settings` | `{tz, calendars:[{country, subdiv}], days_off:[{from,to,label}], recurring:[…]}` | Igual ao GET. |
| `POST /api/events` | `{events:[…]}` (≤ 200) | `{stored}` (§9). |

Validações: ids no formato do armazenamento; a tarefa tem de pertencer à base de tarefas (e `inbox_id` à do Inbox);
título ≤ 500, nome ≤ 100; datas ISO entre hoje −1 ano e +5 anos; esforço S/M/L; `op` e `to` de listas fechadas.

### 8.1 Histórico

Separador próprio: o que foi terminado em cada dia útil (seg–sex) das últimas **4 semanas** (2 como opção, lembrada no
navegador).
- PC: grelha por semanas (a atual em cima). Telemóvel: lista por dias, do mais recente para trás.
- O que foi terminado ao fim de semana aparece na sexta anterior com a etiqueta do dia; a MIT cumprida leva «MIT».
- **Próximas:** mais uma linha com a semana que vem (e os dias que faltam desta): agendadas (`due`), delegadas
  (`follow_up`, com o nome) no dia útil em que voltarão a Hoje, e o que já está em Amanhã no próximo dia útil. Em itálico
  e com «→». A casa de hoje mostra também o pendente de Hoje («Pendente»), que passa a ✓ ao ser concluído. O que está
  mais longe ou sem data não aparece. Uma delegada cujo `due` é anterior ao seu `follow_up` aparece na data do `due`. No
  telemóvel, «Próximas» vai no início.
- **Arrastadas:** abertas com `postponed ≥ 3`, das mais adiadas para as menos, máximo 15.

Saída: `{weeks, from, today, total, days:[{date, off, future, tasks:[{id,title,mit,weekend}], upcoming:[{id,title,kind: scheduled|delegated|tomorrow|today, who}]}], dragged:[…]}`.

### 8.2 Outros ecrãs

- **Separadores:** Hoje · Amanhã (com o nome do próximo dia útil; mostra MIT, tarefas e se o dia está fechado, com o
  mesmo menu) · Inbox · Histórico · Definições (ícone).
- **Inbox:** PC: lista à esquerda, nota à direita com as suas tarefas e o formulário. Telemóvel: lista e folha inferior.
- **Definições:** fuso horário, calendários de feriados (país + região), dias livres, repetitivas, próximos feriados.
- **Atalhos de teclado (PC):** H (Hoje), M (Amanhã), N (nova), C (fechar), I (Inbox). Desativados enquanto se escreve.
  (Adaptar as letras à língua da interface se for preciso.)
- **Aviso «Tem-na como app»** no Safari do iPhone/iPad: como adicioná-la ao ecrã principal (e que pode pedir outra vez o
  início de sessão). «Entendido» esconde-o para sempre nesse navegador.

### 8.3 Arrastar

Rato no PC; manter premido no ecrã tátil (com atraso ~220 ms para não lutar com o scroll do iOS). Usar uma biblioteca com
modo *fallback* (p. ex. SortableJS) para que rato e dedo se comportem igual. O menu é sempre a alternativa.

### 8.4 Acessibilidade

Alvos táteis ≥ 44 px; contraste ≥ 4,5:1; anel de foco visível; `prefers-reduced-motion`; anúncios numa região viva à
parte; o foco volta ao cartão (ou ao que ocupa o seu lugar) depois de cada ação e ao fechar o menu.

### 8.5 Avisos

O job envia avisos **só quando o estado muda** (falha / recuperado) para um canal configurável (webhook genérico: ntfy,
Telegram, email, Discord…; URL e token num ficheiro secreto). Chaves:
- `job`: às 04:30 de um dia útil o job não terminou, ou caducou.
- `store`: sem armazenamento durante 30 min.
- `auth`: não é possível obter as chaves do fornecedor de identidade durante 30 min (se aplicável).
Sem canal configurado, os avisos ficam desativados e a web continua a mostrar o estado.

## 9. Registo de uso (sem conteúdo)

Para que um agente analise o uso real e proponha melhorias. A web envia os seus eventos a cada 15 s e ao esconder-se para
`POST /api/events`; o servidor guarda-os em `data/events/AAAA-MM.jsonl` (600, guardados 6 meses).

- **Lista fechada de campos** com comprimento máximo (entre parênteses): `ev` (40), `sid` (16), `scr` (20), `dev` (10),
  `el` (60), `op`, `via`, `kind`, `from`, `to` (20), `k` (4), `os` (10), `code` (40) (texto) e `ts, x, y, dur_ms, age_ms, n, actions, vw, vh, step, standalone` e contagens (números). Qualquer outro campo é
  descartado no servidor. `ev` tem de cumprir `^[a-z0-9_:.\-]{1,40}$`.
- Eventos: `session` (dispositivo, tamanho, instalada como app, contagens), `click` (controlo descrito por um atributo
  `data-ev`, p. ex. `menu:tomorrow`, e posição em % do ecrã; `none` = toque em zona morta), `action` (tipo e via: caixa,
  menu, arrastar, decidir, rápido, inbox), `undo`, `drag_end`, `close_open/close_step/close_done/close_abandon` (duração e
  ações), `save_fail`, `error_shown`, `sync_fail`, `key`.
- **Nunca** títulos, notas, nomes nem ids.
- Relatório na consola (`ux_report --days 7`): tempo de fecho face ao objetivo de 5 min, arrastar face a menu, uso do
  anular, erros, controlos mais usados e zonas de toques mortos.

## 10. Segurança

- **Autenticação à frente** e verificada **também** na app (defesa em profundidade). Opções em `ONBOARDING.md`: proxy de
  identidade (Cloudflare Access, Authelia, Authentik, oauth2-proxy…) cujo token/JWT a app valida (assinatura, `aud`,
  `iss`, utilizador na lista permitida), ou início de sessão próprio (hash Argon2/bcrypt, cookie de sessão `HttpOnly`,
  `Secure`, `SameSite=Lax`; 10 falhas → IP bloqueado 15 min). Se a identidade chegar por cabeçalho, aceitá-la **só** do
  proxy de confiança.
- **Publicar primeiro a proteção, depois a rota pública**: o domínio nunca pode ficar aberto.
- **Anti-CSRF:** as escritas (POST) só com `Content-Type: application/json` e da mesma origem (`Origin` /
  `Sec-Fetch-Site`); caso contrário, 403.
- **Cabeçalhos:** CSP `default-src 'self'` sem scripts nem estilos inline, `X-Frame-Options: DENY`, `nosniff`,
  `Referrer-Policy: no-referrer`, `Permissions-Policy`, COOP. Bibliotecas e fontes alojadas no próprio repositório (sem
  CDN).
- **Segredos** (tokens do armazenamento, do canal de avisos, chaves) em ficheiros com permissões 600 montados no
  contentor, fora do git e da imagem; nunca em logs, na saída de comandos nem no chat do agente.
- **Logs** para stdout no formato `[evento] chave=valor`, **sem títulos nem conteúdo de tarefas** (`task_action op=…`,
  `job_step date=… step=… changed=…`, `job_expired`, `alert key=… state=…`, `auth_denied reason=…`, `csrf_denied`). O
  log de acessos omite `/livez` e `/health`.
- **Contentores:** sem portas publicadas se estiver atrás de um túnel; utilizador não root, sistema de ficheiros só de
  leitura, `/tmp` tmpfs `noexec`, sem capabilities, `no-new-privileges`, limite de processos, `init`.
- **Modo de teste** (armazenamento falso, chaves de teste, rotas `/_ctl/*`) só se uma variável explícita o ativar; nunca
  em produção.

## 11. Textos e língua

Todos os textos da interface num ficheiro de strings por língua. Termos de referência:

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

Datas no formato da língua escolhida (não no do navegador). Para português do Brasil, ajustar o vocabulário (celular,
tela, configurações…).

## 12. Fora de âmbito

Vários utilizadores, equipas, notificações push, calendário, edição de notas do Inbox, estatísticas de produtividade.
