# TESTS · Test scenarios

Scenarios in prose for the agent to implement. All run **against the in-memory fake store** behind the real adapter (or
the same interface), never against real data. With a **frozen clock** (injectable) in the configured time zone. Goal:
everything green **twice in a row** before each gate.

## 1. Unit

### 1.1 Clock and calendar
1. At 03:59 the logical day is still yesterday; at 04:00, today.
2. Friday → next workday = Monday and the Tomorrow tab label is "Monday".
3. With a holiday on Monday, Friday's next workday is Tuesday.
4. A days-off range is skipped like a holiday.
5. DST change (last Sunday of March and October in Europe): logical day and job time are correct.
6. Previous workday of a Monday = Friday (or earlier if Friday was a holiday).
7. Several calendars: a date is a holiday if it is in any of them.
8. Another time zone in Settings moves the day change and the job time.

### 1.2 Rules
9. Classification: `day=today` → Today; `tomorrow` → Tomorrow; blocked+follow_up → Delegated; completed with no column →
   hidden; the rest → Waiting.
10. Decide: 3 days in Waiting → yes; 2 → no; scheduled → no; without `waiting_since` it uses `created`.
11. Decide doesn't count holidays or days off, but does count weekends.
12. Waiting order: Decide (most days on top), `due` ascending, undated last, oldest on top, scheduled at the end.
13. Moving to Waiting sets `waiting_since`; leaving clears it; moving within doesn't change it.
14. Schedule for today → Today; for the future → no column.
15. Delegate sets blocked, person and follow-up; manually moving a delegated task out of Today → `not_started`.
16. Unique MIT: setting the MIT for a date removes it from another task with that date; tomorrow's MIT on a delegated
    task → `not_started`.
17. Complete sets `completed_on` = logical day (also at 02:00 the next calendar day); reopen clears it.
18. Close the day: pending Today → Waiting (delegated → Delegated) with `postponed + 1`; completed untouched.

### 1.3 Nightly job
19. Each step a, b, c, d, e, f separately on a prepared snapshot of tasks.
20. Step a only if the day wasn't closed; records `carried`.
21. Step c on Monday picks up Saturday's and Sunday's `due`; something overdue since the previous Thursday does **not**
    move up.
22. Step d on Monday picks up the weekend's follow-ups.
23. Step f on Friday puts tasks scheduled for Monday into Tomorrow; not delegated ones; it does move those with `day = waiting`.
24. Step r: `workday`, `weekly` (day X), `monthly` (day 31 in a 30-day month → day 30; February); no duplicate while the
    previous one is open; no duplicate on a retry.
25. Step h sets `completed_on` on tasks completed by hand (Notion/AppFlowy).
26. Idempotency: running the job twice leaves the same result.
27. Resume: a failure in step c → the retry continues from c.
28. Catch-up: a start at 09:00 runs the day; at 12:01 it marks it `expired`.
29. First install: doesn't run on deployment day.
30. Weekends and holidays: no job.
31. Retries: 5, 5, 5, 15, 15, 30, 30… min; 30 if the store answers 4xx.
32. `--rerun-today` redoes the day after 12:00.

### 1.4 API
33. No authentication → 403; token/JWT with wrong `aud`, `iss` or signature → 403; user not on the allow-list → 403; keys
    can't be downloaded → 503.
34. POST without `Content-Type: application/json` or from another origin → 403 (CSRF).
35. Validation: title > 500, name > 100, out-of-range date, invalid effort, unknown `op`, id from another database → 400.
36. `close` with a date that is no longer the logical day → 409; with the right date → moves and saves `closed`.
37. `close` re-reads each task before moving it (the fake store returns a stale query).
38. `close/start` puts into Tomorrow what is due the next workday only once per task and day.
39. `batch`: actions in order, one failing doesn't block the others; a creation with `tmp` and actions referencing it.
40. Create is not retried after timeout/5xx; it is after 429.
41. Two simultaneous `mit` for the same date → only one remains.
42. Store down → 502 and `/health` = `error`; `/livez` stays `ok`.
43. Security headers and `Cache-Control: no-store` on every `/api` response.
44. History: 4 and 2 weeks; weekend on Friday; MIT tagged; Upcoming with scheduled, delegated (return day), Tomorrow and
    today's Pending; "Carried over" with `postponed ≥ 3`.
45. Settings: invalid zone, unknown country, range > 92 days → 400; corrupt file → defaults.

### 1.5 Privacy
46. `/api/events` drops fields outside the list and overly long values; invalid `ev` ignored; > 200 events → 400.
47. No log contains titles, notes, names or tokens (capture logs in a test that creates, edits and delegates a task with
    a sentinel title and search for it).
48. Retention: event files older than 6 months are deleted.

### 1.6 Adapter
49. Round-trip translation of every field type (select, date, text, number, relation).
50. Supported filters and sorting.
51. 429 with `Retry-After` honoured; 5xx retried; common `StoreError`.
52. (AppFlowy) archive instead of delete; relation only on create. (SQLite) migrations from scratch and from the previous
    version.

## 2. E2E (real browser)

With Playwright in two profiles: **iPhone** (WebKit, 390×844, touch) and **PC** (Chromium, 1280×800). The app starts in
test mode with the fake store, some test-only control routes (`/_ctl/seed`, `/_ctl/fail`, `/_ctl/pages`) and test
authentication keys. Screenshots of every scenario in both profiles.

1. Open Today: MIT, Scheduled, Rest, collapsibles with their summaries.
2. Quick add with Enter → appears in Waiting; the field is empty and focused. "Today" button → appears in Today.
3. Complete with the checkbox and undo within 2 s → nothing reaches the store.
4. Complete and wait → it arrives; reload → still completed.
5. Move to Tomorrow via the menu; the Tomorrow tab shows it.
6. Drag from Waiting to Today (PC with mouse; iPhone with long-press).
7. "Today" button on a Waiting card.
8. Decide: a 4-day task → flag; "Do" moves it to Tomorrow.
9. Schedule for 3 days ahead → leaves Waiting and appears in "Delegated & scheduled".
10. Delegate → collapsible with the person and date.
11. MIT: pick one, pick another for the same date → only one.
12. Edit title and date → the card stays in its column.
13. Delete needs a second tap; after it, it disappears and the store has it archived.
14. Action on a just-created task before it exists in the store → applied to the real one.
15. Store failure (`/_ctl/fail`) → the card goes back and a one-line notice appears.
16. Hide the page with pending changes → an ordered batch arrives; on return, the state matches.
17. Periodic reload without losing what was typed in the field.
18. Full close of the day (mobile in 3 steps; PC in three columns): pending to Waiting, tomorrow's MIT, final screen.
19. Close when the logical day has already changed → notice and back to Today.
20. "Get started" shows with Today empty and disappears when a task moves to Today; not shown when the day is closed.
21. "You didn't close the previous day" notice: Bring to Today / Leave in Waiting (remembered).
22. Inbox → task: creates in Waiting, linked; the note stays.
23. History: 4 ↔ 2 weeks (remembered); Upcoming; on mobile, Upcoming on top.
24. Settings: change zone, add a calendar and days off, a recurring task; reflected in the board.
25. Shortcuts H, M, N, C, I on PC; inactive while typing.
26. Accessibility: keyboard-only navigation, visible focus, focus returned after each action, live region announces, no
    axe-core violations.
27. Light/dark theme and contrast of the chosen palette.
28. iPhone: "Install as an app" tip and "Got it" hides it forever.
29. Usage log: the batch sent to `/api/events` contains neither the sentinel title nor ids.
30. No browser console errors and no requests to external domains (CSP).

## 3. Manual test (pilot)

On the user's real devices: sign in, install to the home screen, drag on the real iPhone, a full close-the-day cycle and
check the next morning that the job moved what was expected.
