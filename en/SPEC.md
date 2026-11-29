# SPEC · Daily planner

Functional and technical specification. It describes **what** the app does and **why**; the **how** (language, storage,
hosting, authentication) depends on the answers in `ONBOARDING.md`. Field names are in English (`snake_case`) so the
three versions of the kit share one model. User-facing text is translated into the user's language (see §11).

---

## 1. What it is and why

A private web app, for one person, to plan the day in about **5 minutes** and then follow that plan.

Principles:
- **Tomorrow starts blank.** What isn't done today doesn't roll over by itself: it goes to *Waiting*, and every evening
  you decide again what goes in.
- **One most important task (MIT) per day.**
- **Nothing gets lost or hidden.** Every open task is in some column; old ones are flagged for a decision.
- **The store is the source of truth.** The web app is just the screen: data lives in Notion, AppFlowy or a local
  database (per the questionnaire). If the store doesn't answer, the app never pretends to have saved.
- **Fast on phone and PC.** One responsive app; on mobile it can be installed to the home screen.

## 2. Concepts

| Concept | Definition |
|---|---|
| **Logical day** | The day changes at a configurable time (default **04:00**), not at midnight, so you can close the day after 00:00. Computed in the user's time zone. |
| **Workday** | A configured weekday (default Monday–Friday) that is **not** a holiday or day off. |
| **Next workday** | The first workday after today. The "Tomorrow" tab takes its name when it isn't the next calendar day (on Friday it is called "Monday"). |
| **Previous workday** | The last workday before today. Windows "(previous workday, today]" pick up what fell on a weekend or holiday. |
| **Holiday** | A public holiday from one or more country + region calendars chosen by the user (offline library, e.g. `holidays` in Python or `date-holidays` in JS). |
| **Day off** | A personal date range (vacation, local holidays the library lacks). Max 92 days per range. |
| **MIT** | *Most Important Task* of a date. One per date. |
| **Decide (⚠)** | Flag on a Waiting task, not scheduled, that has been there **≥ 3 days** (holidays and days off don't count; weekends do). |
| **Scheduled** | Open task with a future `due` that is not in Today or Tomorrow. |
| **Delegated** | Task with `status = blocked`, `delegated_to` and `follow_up` (date it comes back to Today). |
| **Lock** | A delegated task that came back to Today through its follow-up shows a lock: it can't be moved, only completed or reopened. |

## 3. Data model

### 3.1 Task (`tasks`)

| Field | Type | Meaning |
|---|---|---|
| `id` | text (UUID or store id) | Identifier. |
| `title` | text ≤ 500 | Title. |
| `status` | select: `not_started`, `doing`, `blocked`, `completed`, `archived` | State. `archived` = deleted from the app (the row is kept). |
| `day` | select: `today`, `tomorrow`, `waiting` or empty | Column. **`waiting` and empty mean the same** (Waiting) and the rules treat them alike; scheduling and delegating leave it empty, creating sets `waiting` (or `today` if `due` = today). |
| `waiting_since` | date | Set on entering Waiting; cleared on leaving. Basis for Decide (falls back to `created`). |
| `mit_of` | date | Date this task is the MIT of. Unique per date. |
| `due` | date | Deadline / scheduled date. |
| `effort` | select: S, M, L | Effort (S = 0.5 h, M = 1.5 h, L = 3 h; empty = M). Shown as a tag. |
| `delegated_to` | text ≤ 100 | Person it was delegated to. |
| `follow_up` | date | Day the delegated task comes back to Today. |
| `inbox_source` | relation → Inbox | Note the task came from. |
| `created` | datetime | Creation (written by the app if the store doesn't provide it). |
| `completed_on` | date | **Logical** day it was marked done; cleared when reopened. |
| `postponed` | number | +1 each time the task leaves Today undone (closing the day or job step a). |
| `last_edited` | datetime | From the store; used by step h. |

Optional free fields in the store (priority, context, tags, project) may be shown, but the logic doesn't depend on them.

### 3.2 Inbox note (`inbox`)

| Field | Type | Meaning |
|---|---|---|
| `id`, `title`, `notes` | text | The note. |
| `status` | select: `to_triage`, `archived`, … or empty | Notes `to_triage` **and those with no status** are shown. |
| `created` | datetime | Creation. |
| `tasks` | inverse relation of `inbox_source` | Tasks created from the note. |

The app **never archives or deletes notes**; it only creates linked tasks. One note can produce several tasks.

### 3.3 Local state (`data/`)

Small files in an app volume (not in the store), written atomically (write to temp + rename) and locked across
processes:

- `state.json`: `installed` (first install date), `closed` (last closed logical day), `job` (date, steps done, attempts,
  error, expired), `carried` (ids step a took out of Today), `recur` ({template: task and date created}),
  `auto_tomorrow` (ids already moved to Tomorrow when opening the close flow that day).
- `settings.json`: time zone, holiday calendars, days off, recurring templates.
- `heartbeat`: job timestamp.
- `events/YYYY-MM.jsonl`: usage log (§9).

Permissions 600 / folder 700. If a file is corrupt or missing, configuration defaults apply.

## 4. Columns and order

Classification of each (non-archived) task:

1. `day = today` → **Today** (completed ones struck through at the bottom).
2. `day = tomorrow` → **Tomorrow**.
3. Completed with no column → hidden (History only).
4. `status = blocked` with `follow_up` → **Delegated**.
5. Everything else open → **Waiting**.

**Waiting** order: Decide first (most days on top); then by `due` ascending (no date last; ties: oldest on top; then
title); scheduled at the end. Collapsed if more than 8.

**Today** screen, top to bottom:
1. Notice "You didn't close the previous day" (if step a moved something the user hasn't placed yet) with "Bring to
   Today" and "Leave in Waiting" (the latter remembered in the browser).
2. Today's **MIT**.
3. **Get started**: if Today has nothing pending and the day is **not** closed, the first 3 Waiting tasks with a "Today"
   button. Disappears as soon as Today has something pending.
4. **Decide** (side column on PC).
5. **Scheduled today**: `due` = today and locked delegated tasks.
6. **Rest** of Today; completed struck through at the end.
7. Quick add.
8. Collapsible **"Delegated & scheduled · N · next: <date>"**: delegated by follow-up date, scheduled by date.
9. Collapsible **"Waiting · N · +M this week"** (M = entries since Monday, by `waiting_since` or `created`). Waiting cards
   (not scheduled) have a one-tap **"Today"** button.
10. Collapsible **"Done this week"** (by `completed_on` since Monday), loaded when opened.

Collapsibles remember in each browser whether they were open (local storage, no task data).

## 5. Actions

All from a card menu (one tap) and, where it makes sense, by dragging. The menu starts with **Edit…** and **Mark done /
Reopen**.

| Action | Effect on data |
|---|---|
| **Move to Today / Tomorrow / Waiting** | `day`; entering Waiting sets `waiting_since = today` (if absent); leaving clears it. Manually moving a delegated task out of Today returns it to `not_started`. |
| **Do** (from Decide) | Same as moving to Tomorrow. |
| **Schedule** (date) | `due = date`, `day` empty, clear `waiting_since`. If the date is today → `day = today`. |
| **Delegate** (name, date) | `status = blocked`, `delegated_to`, `follow_up`, `day` empty (or `today` if the date is today), clear `waiting_since`. |
| **Complete / Reopen** | `status = completed` + `completed_on = logical today` / `status = not_started` + clear `completed_on`. Works on locked tasks too. |
| **MIT** (date) | `mit_of = date` and remove `mit_of` from any other task with that date. If the date is today, moves the task to Today; if it is the next workday, to Tomorrow (and a delegated task becomes `not_started`); any other date only sets `mit_of`. |
| **Remove MIT** | Clear `mit_of`. |
| **Edit…** | Title and `due` (empty removes it). Saved immediately, no undo, and does **not** change the column. |
| **Delete** | Requires a second tap. `status = archived` (or the store's trash). Recoverable from the store. |
| **Quick add** | Enter → creates in Waiting (`waiting_since = today`, `not_started`). "Today" button → creates in Today. The field is cleared before re-rendering and keeps focus. |
| **Create with `due` = today** | Goes to Today. |
| **Inbox → task** | Form with the note as reference: title required, date and effort optional. Creates in Waiting with `inbox_source`. The note stays. |

### 5.1 Undo and sending

- Each action shows **instantly** and is sent to the server after **2 s** if not undone. Undo sends nothing (no inverse
  writes).
- While the undo toast has mouse hover or focus, it neither hides nor sends.
- Sends go **serially, in the order they were made**.
- When the page is hidden or closed, pending actions are sent in **one ordered batch** (`POST /api/batch` with
  `keepalive`): confirmed ones are done; failed ones go back with a notice; those still unconfirmed after 15 s are
  discarded on return and reloaded from the store (with a notice).
- If the store fails or takes longer than **20 s**, the card goes back and a one-line notice appears.
- The bottom bar says "Saving N changes…" while sending and "Last sync hh:mm" otherwise.
- Reload when returning to the tab and every 60 s, **without losing what is being typed**. Last write wins.

### 5.2 Newly created tasks

Until the store returns the real id, the task has a provisional id (`tmp-…`). Actions on it wait for the creation and
use the real id (in the batch, the creation carries a `tmp` field that later actions reference). If the creation fails
or is undone, dependent actions are silently dropped.

**Create is not retried** after a timeout or 5xx (it could duplicate the task); only if it surely wasn't processed (429
or connection failure).

## 6. Close the day

Flow (mobile: 3 steps; PC: one screen with three columns "Left from today · Tomorrow · Waiting" and a delete zone):

1. **Open** (`POST /api/close/start`): what is due the next workday (`due` in (today, next workday]) goes into Tomorrow,
   **only once per task and day** (`auto_tomorrow`), so what the user removed isn't put back.
2. **Step 1:** Today's pending tasks, all marked for Waiting by default; the user drags or picks Tomorrow / Waiting /
   Delete.
3. **Step 2:** slot for tomorrow's MIT, Tomorrow list (no limit), Waiting collapsed.
4. **Step 3:** confirmation with the week's completed MITs (Mon–Fri).
5. **Close** (`POST /api/close`): pending Today tasks leave Today (delegated → Delegated; the rest → Waiting with
   `waiting_since`), `postponed + 1` on each, and `closed = logical day` is saved.

Rules:
- Before closing, everything pending in undo is sent. Closing has no undo.
- The client sends **which logical day it is closing**. If the server is already on another day (after 04:00 or
  yesterday's tab): **409**, and the app returns to Today with a notice.
- Before moving each task it is **re-read** (consistent read) in case the query doesn't yet reflect a just-sent change.
- API writes go through a **lock** (serial) so two simultaneous MITs can't both stick.

## 7. Nightly job

A separate process (same code, different entry point) that runs at the configured time (default **04:05** local),
**only on workdays**. Idempotent: it records in `state.json` which steps it completed and resumes from the one that
failed.

With T = today, P = previous workday, N = next workday:

| Step | What it does |
|---|---|
| **a** | If the last workday wasn't closed: Today's pending tasks leave Today (as when closing: delegated → Delegated, rest → Waiting, `postponed + 1`). Records ids in `carried`. |
| **b** | Tomorrow → Today. Completed tasks sitting in Tomorrow: clear `day`. |
| **c** | Open tasks with `due` in (P, T] not in Today → Today. What was due on a weekend or holiday appears the next workday. |
| **d** | Delegated with `follow_up` in (P, T] → Today (locked). Monday picks up the weekend's. |
| **e** | Completed: clear `day`. |
| **f** | Open, non-delegated, with `due` in (T, N] and not in Today or Tomorrow → Tomorrow (on Friday it already prepares Monday). Records their ids in `auto_tomorrow` so opening the close flow doesn't put back what the user removes. |
| **r** | Recurring: creates in Today the templates due in window (P, T]. Doesn't create another if the previous one from that template is still open. `recur` avoids duplicates on retries. |
| **h** | Completed without `completed_on` (done by hand in the store): set it to the day of `last_edited`. (Not needed with a local DB.) |

Job rules:
- **Overdue** items that didn't come in through c (before P) do **not** move up by themselves: they stay in Waiting sorted
  by date.
- **Catch-up:** if the process was down, on start it runs the pending day, **only until 12:00** (configurable). After
  that it marks the day `expired` and doesn't apply it (step b would overwrite the day's plan).
- **First install:** the `installed` marker prevents running the job on deployment day.
- **Retries:** 5 min for the first three, 15 min for the next two, then every 30 min (always 30 if the store rejects
  the request, 4xx).
- **Alerts:** if not finished by 04:20 the app shows it ("Last night's automatic close didn't complete"); at 04:30, an
  alert through the configured channel (§8.5).
- **Redo the day** manually: `--rerun-today` command, which also works after 12:00 (steps b–f are safe to repeat; a
  only acts if the day wasn't closed).
- Writes `heartbeat` after each write and on every loop iteration.

### 7.1 Recurring tasks

Templates `{id, title, freq, weekday?, day?}` in `settings.json`:
- `workday`: every workday.
- `weekly`: on weekday X.
- `monthly`: on day N; 31 means the last day of the month.
What falls on a weekend or holiday appears the next workday.

### 7.2 Holidays, days off and time zone

- The time zone (IANA) moves the day change and the job time. Without a setting, the configured one.
- A date is a holiday if it is one in **any** of the chosen calendars.
- A holiday or day off works like a weekend: no job, "Tomorrow" skips it and follow-ups are picked up the next workday.
- Decide doesn't count holidays or days off; the browser subtracts the same dates (`off_dates` in the board).

## 8. API

JSON over HTTPS. All `/api/*` routes require an authenticated user (§10). Responses with `Cache-Control: no-store`.
Errors: 400 invalid input · 403 unauthenticated or CSRF · 404 · 409 logical day changed · 502 store down · 503 can't
validate authentication.

| Method and route | Input | Output |
|---|---|---|
| `GET /livez` (no auth) | — | `{"ok":true}`; no I/O (container healthcheck). |
| `GET /health` (no auth) | — | `{"ok":true,"store":"ok\|error\|unknown"}`, cached 60 s. |
| `GET /api/me` | — | `{"user"}` |
| `GET /api/board` | — | `today`, `next`, `next_label`, `closed`, `tasks[]` (with `col`, `decidir`, `scheduled`, `locked`, `section`), `week` (MIT Mon–Fri), `carried`, `off_dates`, `job` (status). |
| `GET /api/inbox` | — | Notes to show with their linked tasks. |
| `POST /api/inbox` | `{title, notes?}` | Created note (**local DB only**, which has no other way to capture). |
| `POST /api/tasks` | `{title, due?, effort?, inbox_id?, to?: "today"}` | Created task. |
| `POST /api/tasks/{id}` | `{op: "move", to}` · `{op: "complete", done}` · `{op: "mit", date}` · `{op: "unmit"}` · `{op: "schedule", date}` · `{op: "delegate", name, date}` · `{op: "edit", title, due}` · `{op: "delete"}` | `{ok}` |
| `POST /api/batch` | `{ops: [{kind: "act", id, body} \| {kind: "create", tmp, body}]}` (≤ 50) | `{results: [{ok, id?}…]}`; in order, each independent. |
| `POST /api/close/start` | `{date}` | Board (409 if the day changed). |
| `POST /api/close` | `{date}` | Board (409 if the day changed). |
| `GET /api/done` | — | Completed since Monday. |
| `GET /api/history?weeks=4\|2` | — | See §8.1. |
| `GET /api/settings` | — | Settings, effective zone, upcoming holidays, list of countries/regions. |
| `POST /api/settings` | `{tz, calendars:[{country, subdiv}], days_off:[{from,to,label}], recurring:[…]}` | Same as GET. |
| `POST /api/events` | `{events:[…]}` (≤ 200) | `{stored}` (§9). |

Validation: ids in the store's format; the task must belong to the tasks database (and `inbox_id` to Inbox); title ≤ 500,
name ≤ 100; ISO dates between today −1 year and +5 years; effort S/M/L; `op` and `to` from closed lists.

### 8.1 History

Its own tab: what was finished on each workday (Mon–Fri) of the last **4 weeks** (2 as an option, remembered in the
browser).
- PC: grid by week (current on top). Mobile: list by day, most recent first.
- What was finished on a weekend appears on the previous Friday with the day's label; a completed MIT is tagged "MIT".
- **Upcoming:** one more row with next week (and the remaining days of this one): scheduled (`due`), delegated
  (`follow_up`, with the name) on the workday they'll return to Today, and what is already in Tomorrow on the next
  workday. In italics with "→". Today's cell also shows what's pending in Today ("Pending"), which turns into ✓ when
  done. A delegated task whose `due` is before its `follow_up` appears on the `due` date. Anything further out or
  undated is not shown. On mobile, "Upcoming" goes first.
- **Carried over:** open tasks with `postponed ≥ 3`, most postponed first, at most 15.

Output: `{weeks, from, today, total, days:[{date, off, future, tasks:[{id,title,mit,weekend}], upcoming:[{id,title,kind: scheduled|delegated|tomorrow|today, who}]}], dragged:[…]}`.

### 8.2 Other screens

- **Tabs:** Today · Tomorrow (named after the next workday; shows MIT, tasks and whether the day is closed, with the
  same menu) · Inbox · History · Settings (icon).
- **Inbox:** PC: list on the left, note on the right with its tasks and the form. Mobile: list and bottom sheet.
- **Settings:** time zone, holiday calendars (country + region), days off, recurring tasks, upcoming holidays.
- **Keyboard shortcuts (PC):** H (Today), M (Tomorrow), N (new), C (close), I (Inbox). Disabled while typing. (Adapt the
  letters to the UI language if needed.)
- **"Install as an app" tip** in Safari on iPhone/iPad: how to add it to the home screen (and that sign-in may be asked
  once more). "Got it" hides it forever in that browser.

### 8.3 Dragging

Mouse on PC; long-press on touch (delay ~220 ms so it doesn't fight iOS scrolling). Use a library with a *fallback* mode
(e.g. SortableJS) so mouse and finger behave the same. The menu is always the alternative.

### 8.4 Accessibility

Touch targets ≥ 44 px; contrast ≥ 4.5:1; visible focus ring; `prefers-reduced-motion`; announcements in a separate live
region; focus returns to the card (or the one taking its place) after each action and when closing the menu.

### 8.5 Alerts

The job sends alerts **only on state change** (failing / recovered) to a configurable channel (generic webhook: ntfy,
Telegram, email, Discord…; URL and token in a secret file). Keys:
- `job`: at 04:30 on a workday the job hasn't finished, or it expired.
- `store`: store unreachable for 30 min.
- `auth`: identity provider keys unavailable for 30 min (if applicable).
With no channel configured, alerts are off and the app still shows the status.

## 9. Usage log (no content)

So an agent can analyse real usage and propose improvements. The app sends its events every 15 s and when hidden to
`POST /api/events`; the server stores them in `data/events/YYYY-MM.jsonl` (600, kept 6 months).

- **Closed list of fields** with max lengths (in brackets): `ev` (40), `sid` (16), `scr` (20), `dev` (10), `el` (60),
  `op`, `via`, `kind`, `from`, `to` (20), `k` (4), `os` (10), `code` (40) (text)
  and `ts, x, y, dur_ms, age_ms, n, actions, vw, vh, step, standalone` and counts (numbers). Any other field is dropped
  by the server. `ev` must match `^[a-z0-9_:.\-]{1,40}$`.
- Events: `session` (device, size, installed as app, counts), `click` (control described by a `data-ev` attribute, e.g.
  `menu:tomorrow`, and position in % of the screen; `none` = tap on a dead zone), `action` (type and channel: checkbox,
  menu, drag, decide, quick, inbox), `undo`, `drag_end`, `close_open/close_step/close_done/close_abandon` (duration and
  actions), `save_fail`, `error_shown`, `sync_fail`, `key`.
- **Never** titles, notes, names or ids.
- Console report (`ux_report --days 7`): close time against the 5-minute goal, drag vs menu, undo use, errors, most used
  controls and dead-tap zones.

## 10. Security

- **Authentication in front**, and checked **again** in the app (defence in depth). Options in `ONBOARDING.md`: identity
  proxy (Cloudflare Access, Authelia, Authentik, oauth2-proxy…) whose token/JWT the app validates (signature, `aud`,
  `iss`, user in allow-list), or built-in login (Argon2/bcrypt hash, `HttpOnly`, `Secure`, `SameSite=Lax` session cookie;
  10 failures → IP blocked 15 min). If identity arrives in a header, accept it **only** from the trusted proxy.
- **Publish the protection first, then the public route**: the domain must never be open.
- **Anti-CSRF:** writes (POST) only with `Content-Type: application/json` and same origin (`Origin` / `Sec-Fetch-Site`);
  otherwise 403.
- **Headers:** CSP `default-src 'self'` with no inline scripts or styles, `X-Frame-Options: DENY`, `nosniff`,
  `Referrer-Policy: no-referrer`, `Permissions-Policy`, COOP. Libraries and fonts hosted in the repo (no CDN).
- **Secrets** (store tokens, alert channel, keys) in files with 600 permissions mounted into the container, outside git
  and the image; never in logs, command output or the agent's chat.
- **Logs** to stdout as `[event] key=value`, **without task titles or content** (`task_action op=…`,
  `job_step date=… step=… changed=…`, `job_expired`, `alert key=… state=…`, `auth_denied reason=…`, `csrf_denied`). The
  access log skips `/livez` and `/health`.
- **Containers:** no published ports when behind a tunnel; non-root user, read-only filesystem, `/tmp` tmpfs `noexec`,
  no capabilities, `no-new-privileges`, process limit, `init`.
- **Test mode** (fake store, test keys, `/_ctl/*` routes) only when an explicit variable enables it; never in production.

## 11. Text and language

All UI text in one strings file per language. Reference terms:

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

Dates in the chosen language's format (not the browser's). For Brazilian Portuguese, adjust the vocabulary (celular,
tela, configurações…).

## 12. Out of scope

Multiple users, teams, push notifications, calendar, editing Inbox notes, productivity statistics.
