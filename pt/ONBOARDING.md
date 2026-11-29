# ONBOARDING · Questionário inicial

O agente faz estas perguntas **antes de escrever código**, uma a uma ou em blocos curtos, e guarda as respostas no
`DECISIONS.md` do novo projeto (sem segredos). Cada resposta muda o plano como se indica. Se o utilizador não souber,
usar a opção marcada **(por omissão)**.

---

## 1. Armazenamento de dados

**P1. Onde queres guardar as tarefas?**

| Opção | O que implica |
|---|---|
| **A. Base de dados local (SQLite)** **(por omissão se não usa nenhuma ferramenta)** | O mais simples e rápido; sem contas nem limites de API. Os dados só se veem e editam nesta web. O Inbox passa a ser uma tabela própria com um formulário de captura na web (`POST /api/inbox`) e, se quiser, um atalho (Atalhos do iOS / marcador) que envia uma nota. São precisas **cópias de segurança** (cópia consistente diária com `sqlite3 .backup` ou `VACUUM INTO` para outro disco). O passo h do job não é preciso. |
| **B. Notion** | Pode ver e editar as tarefas também no Notion. Precisa de uma integração interna com acesso **só** às bases Tasks e Inbox, e de criar as colunas de `SPEC.md` §3. Limite de ~3 pedidos/s e consistência eventual. |
| **C. AppFlowy** (nuvem ou alojado por si) | Como o Notion, mas de código aberto/auto-alojável. Verificar as limitações da API da sua versão (ver §8). |

Perguntas seguintes:
- B/C: **Já tens bases de tarefas e Inbox?** Se sim, o agente inspeciona-as (só leitura), propõe que colunas acrescentar
  e faz um *dry-run* da migração antes de tocar em nada. **Nunca apagar** dados existentes.
- A: **Queres importar tarefas de outro sítio (CSV, Todoist, Notion…)?** Se sim, acrescentar uma fase de importação com
  dry-run.

## 2. Alojamento

**P2. Onde vai correr?**
- **Servidor próprio / NAS com Docker** **(por omissão)**: dois contentores (web e job) com a mesma imagem.
- **VPS**: igual, mas com firewall e sem abrir portas para além do proxy/túnel.
- **O seu PC**: possível, mas o job só corre com o PC ligado (põe-se em dia ao arrancar até às 12:00) e não haverá acesso
  pelo telemóvel fora de casa sem túnel/VPN.

**P3. Como se chega de fora?** Túnel (Cloudflare Tunnel, Tailscale Funnel) · proxy inverso com domínio (Caddy, Traefik,
nginx) · só rede local ou VPN (Tailscale, WireGuard). Com túnel, **sem portas publicadas**.

## 3. Autenticação

**P4. Como queres entrar?**
- **Proxy de identidade** (Cloudflare Access com código por email, Authelia, Authentik, oauth2-proxy) **(por omissão se
  houver túnel da Cloudflare)**: a app valida o JWT/cabeçalho e a lista de utilizadores permitidos.
- **Utilizador e palavra-passe próprios**: login na app (Argon2/bcrypt, sessão com cookie segura, bloqueio após 10 falhas).
- **Só VPN / rede local**: mesmo assim, palavra-passe na app (defesa em profundidade).

**P5. Quem pode entrar?** Uma pessoa (um ou dois endereços de email ou utilizadores). A app é monoutilizador.

## 4. Língua, país e tempo

- **P6. Língua da interface:** espanhol, inglês, português (de Portugal ou do Brasil) ou outra. (Ver a tabela de termos em
  `SPEC.md` §11.)
- **P7. País e região para os feriados** (podem ser vários: p. ex. onde vive e onde trabalha). Feriados municipais que a
  biblioteca não traga → dias livres nas Definições.
- **P8. Fuso horário** (IANA, p. ex. `Europe/Berlin`, `America/New_York`).
- **P9. Dias úteis** **(por omissão seg–sex)** e **hora de mudança de dia** **(por omissão 04:00)**. O job corre 5 min
  depois.

## 5. Dispositivos

**P10. Onde o vais usar?** iPhone/iPad (Safari), Android (Chrome), PC (Chrome/Edge/Firefox), Mac (Safari).
- Com iPhone: aviso «Tem-na como app» e ícone de 180×180; E2E com WebKit.
- Com Android: manifesto de app instalável.
- Só telemóvel ou só PC: mantêm-se os dois desenhos, mas os testes E2E centram-se no que usar.

## 6. Aspeto

**P11. De que paleta de cores gostas?** Mostrar as amostras de `DESIGN.md` §2 (ou uma página de teste com as quatro):

| Opção | Descrição |
|---|---|
| **1. Estilo Windows 11** | Neutros claros/escuros do sistema e o azul de destaque clássico; tipografia Segoe UI no Windows. |
| **2. Grafite** **(por omissão)** | Cinzentos frios e destaque índigo; sóbria. |
| **3. Alto contraste** | Branco e preto com um único destaque; máxima legibilidade. |
| **4. A tua** | O utilizador dá 1–3 cores (hex) ou uma imagem; o agente gera os tokens e verifica os contrastes. |

**P12. Tema claro, escuro ou automático?** **(por omissão automático, segundo o sistema)**

## 7. Avisos e extras

- **P13. Onde queres os avisos de falha** (job noturno, armazenamento em baixo)? ntfy, Telegram, email, Discord… ou
  nenhum (só se veem na web).
- **P14. Cópias de segurança:** para que disco ou serviço? (obrigatório com base local; recomendável para `data/`).

Todas as funções de `SPEC.md` são básicas: Hoje, Amanhã, Em espera, Decidir, MIT, Delegadas e agendadas, Inbox, Fechar o
dia, Histórico com Próximas, Editar, repetitivas, feriados/dias livres/fuso horário e registo de uso sem conteúdo.

## 8. Padrão de adaptador de armazenamento

As regras de negócio (`rules`) são **funções puras** que recebem tarefas e devolvem operações `(id, {campo: valor})`.
Só o adaptador fala com o armazenamento. Interface comum:

```text
interface Store
  query(db: "tasks"|"inbox", filter?, sort?) -> list[Row]   # filtros: and/or; select =, ≠, vazio, não vazio;
                                                            # data =, ≥; relação não vazia; last_edited ≥
  get(id, consistent=true) -> Row                           # leitura direta (não a consulta em cache)
  create(db, fields) -> Row                                 # NÃO repetir após timeout/5xx
  update(id, fields) -> Row
  archive(id)                                               # status = archived / lixo
  health() -> "ok"|"error"
erros: StoreError(status, code)   # 0 = rede/tempo, 4xx = rejeitado, 5xx = em baixo
```

- Um modelo `Task` interno com os campos de `SPEC.md` §3; o adaptador traduz nomes e tipos (`day` ↔ select «Dia»…). Os
  nomes visíveis das colunas no Notion/AppFlowy escolhem-se na língua do utilizador e mapeiam-se na configuração.
- Novas tentativas com espera exponencial em 429 (respeitando `Retry-After`) e em 5xx/rede, **exceto** em `create`.
- Limite de pedidos próprio no adaptador.
- Nunca registar o token nem o conteúdo.
- **Armazenamento falso em memória** com a mesma interface para os testes (e modo E2E).

Notas por armazenamento (verificar na versão atual de cada API):
- **SQLite:** uma tabela `tasks` e outra `inbox` (relação por `inbox_source`), migrações versionadas, `WAL`, uma ligação
  por processo e o mesmo trinco de escritas. A «consistência» é imediata.
- **Notion:** API com *data sources* (versão `2025-09-03` ou posterior); uma integração interna com acesso só às duas
  bases; ~3 pedidos/s; as consultas podem não ver logo uma alteração acabada de fazer (por isso o `get` consistente antes
  de mover ao fechar); «apagar» = mover para o lixo (`in_trash`). Campos: select, date, rich_text, number, relation (dupla,
  para ter o lado inverso no Inbox).
- **AppFlowy:** em versões recentes a API REST **não apaga linhas** (usar `status = archived`), as **relações só se podem
  pôr ao criar** a linha, e o detalhe da linha pode não trazer a relação (é preciso lê-la à parte e guardá-la em cache;
  não muda). As opções de um select têm de existir antes de serem usadas. Com uma base pequena, ler todas as linhas e
  filtrar em memória é aceitável.

## 9. Resultado do onboarding

Antes de continuar, o agente mostra ao utilizador um resumo: armazenamento, alojamento, acesso, autenticação, língua,
feriados, fuso, dias úteis, hora de mudança, dispositivos, paleta e tema, avisos e cópias. Guarda-o em `DECISIONS.md` e
espera **«proceed»** para a Fase 1 de `AGENTS.md`.
