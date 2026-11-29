# ONBOARDING · Initial questionnaire

The agent asks these questions **before writing any code**, one at a time or in short blocks, and saves the answers in
the new project's `DECISIONS.md` (no secrets). Each answer changes the plan as described. If the user doesn't know, use
the option marked **(default)**.

---

## 1. Data store

**Q1. Where do you want to keep your tasks?**

| Option | What it means |
|---|---|
| **A. Local database (SQLite)** **(default if they use no tool)** | Simplest and fastest; no accounts or API limits. Data is only seen and edited from this app. The Inbox becomes its own table with a capture form in the app (`POST /api/inbox`) and, optionally, a shortcut (iOS Shortcuts / bookmarklet) that sends a note. **Backups** are required (daily consistent copy with `sqlite3 .backup` or `VACUUM INTO` to another disk). Job step h isn't needed. |
| **B. Notion** | Tasks can also be seen and edited in Notion. Needs an internal integration with access **only** to the Tasks and Inbox databases, and the columns of `SPEC.md` §3. Limit of ~3 requests/s and eventual consistency. |
| **C. AppFlowy** (cloud or self-hosted) | Like Notion, but open source/self-hostable. Check the API limitations of their version (see §8). |

Follow-up questions:
- B/C: **Do you already have task and Inbox databases?** If yes, the agent inspects them (read-only), proposes which
  columns to add and runs a migration *dry-run* before touching anything. **Never delete** existing data.
- A: **Do you want to import tasks from elsewhere (CSV, Todoist, Notion…)?** If yes, add an import phase with a dry-run.

## 2. Hosting

**Q2. Where will it run?**
- **Own server / NAS with Docker** **(default)**: two containers (web and job) from the same image.
- **VPS**: same, but with a firewall and no ports open beyond the proxy/tunnel.
- **Their PC**: possible, but the job only runs while the PC is on (it catches up at start until 12:00) and there's no
  access from the phone outside home without a tunnel/VPN.

**Q3. How is it reached from outside?** Tunnel (Cloudflare Tunnel, Tailscale Funnel) · reverse proxy with a domain
(Caddy, Traefik, nginx) · local network or VPN only (Tailscale, WireGuard). With a tunnel, **no published ports**.

## 3. Authentication

**Q4. How do you want to sign in?**
- **Identity proxy** (Cloudflare Access with an email code, Authelia, Authentik, oauth2-proxy) **(default with a
  Cloudflare tunnel)**: the app validates the JWT/header and the allow-list of users.
- **Own username and password**: login in the app (Argon2/bcrypt, secure cookie session, lockout after 10 failures).
- **VPN / local network only**: still a password in the app (defence in depth).

**Q5. Who can sign in?** One person (one or two email addresses or usernames). The app is single-user.

## 4. Language, country and time

- **Q6. Interface language:** Spanish, English, Portuguese (Portugal or Brazil) or other. (See the terms table in `SPEC.md` §11.)
- **Q7. Country and region for holidays** (can be several: e.g. where they live and where they work). Local holidays the
  library lacks → days off in Settings.
- **Q8. Time zone** (IANA, e.g. `Europe/Berlin`, `America/New_York`).
- **Q9. Workdays** **(default Mon–Fri)** and **day change time** **(default 04:00)**. The job runs 5 min later.

## 5. Devices

**Q10. Where will you use it?** iPhone/iPad (Safari), Android (Chrome), PC (Chrome/Edge/Firefox), Mac (Safari).
- With iPhone: "Install as an app" tip and 180×180 icon; E2E with WebKit.
- With Android: installable app manifest.
- Phone only or PC only: both layouts stay, but E2E tests focus on the one they use.

## 6. Look

**Q11. Which colour palette do you like?** Show the samples from `DESIGN.md` §2 (or a test page with all four):

| Option | Description |
|---|---|
| **1. Windows 11 style** | Light/dark system neutrals and the classic blue accent; Segoe UI on Windows. |
| **2. Graphite** **(default)** | Cool greys and an indigo accent; understated. |
| **3. High contrast** | Black and white with a single accent; maximum legibility. |
| **4. Your own** | The user gives 1–3 colours (hex) or an image; the agent generates the tokens and checks contrast. |

**Q12. Light, dark or automatic theme?** **(default automatic, following the system)**

## 7. Alerts and extras

- **Q13. Where do you want failure alerts** (nightly job, store down)? ntfy, Telegram, email, Discord… or none (only
  shown in the app).
- **Q14. Backups:** to which disk or service? (mandatory with a local DB; recommended for `data/`).

All features in `SPEC.md` are core: Today, Tomorrow, Waiting, Decide, MIT, Delegated & scheduled, Inbox, Close the day,
History with Upcoming, Edit, recurring tasks, holidays/days off/time zone and the content-free usage log.

## 8. Storage adapter pattern

Business rules (`rules`) are **pure functions** that take tasks and return operations `(id, {field: value})`. Only the
adapter talks to the store. Common interface:

```text
interface Store
  query(db: "tasks"|"inbox", filter?, sort?) -> list[Row]   # filters: and/or; select =, ≠, empty, not empty;
                                                            # date =, ≥; relation not empty; last_edited ≥
  get(id, consistent=true) -> Row                           # direct read (not the cached query)
  create(db, fields) -> Row                                 # do NOT retry after timeout/5xx
  update(id, fields) -> Row
  archive(id)                                               # status = archived / trash
  health() -> "ok"|"error"
errors: StoreError(status, code)   # 0 = network/timeout, 4xx = rejected, 5xx = down
```

- An internal `Task` model with the fields of `SPEC.md` §3; the adapter translates names and types (`day` ↔ the "Day"
  select…). Visible column names in Notion/AppFlowy are chosen in the user's language and mapped in configuration.
- Retries with exponential backoff on 429 (honouring `Retry-After`) and on 5xx/network, **except** for `create`.
- Its own request rate limit in the adapter.
- Never log the token or the content.
- **In-memory fake store** with the same interface for tests (and E2E mode).

Notes per store (check against the current version of each API):
- **SQLite:** a `tasks` table and an `inbox` table (relation via `inbox_source`), versioned migrations, `WAL`, one
  connection per process and the same write lock. "Consistency" is immediate.
- **Notion:** API with *data sources* (version `2025-09-03` or later); one internal integration with access to the two
  databases only; ~3 requests/s; queries may not immediately see a just-made change (hence the consistent `get` before
  moving when closing); "delete" = move to trash (`in_trash`). Fields: select, date, rich_text, number, relation (dual,
  so Inbox has the inverse side).
- **AppFlowy:** in recent versions the REST API **cannot delete rows** (use `status = archived`), **relations can only
  be set when creating** the row, and the row detail may not include the relation (read it separately and cache it; it
  never changes). Select options must exist before being used. With a small database, reading all rows and filtering in
  memory is acceptable.

## 9. Onboarding result

Before continuing, the agent shows the user a summary: store, hosting, access, authentication, language, holidays, time
zone, workdays, day change time, devices, palette and theme, alerts and backups. It saves it in `DECISIONS.md` and waits
for **"proceed"** for Phase 1 of `AGENTS.md`.
