# AGENTS · How to build the planner with this kit

Instructions for the AI agent (Claude Code, Codex, Cursor…) that will build the app for its user.

## Working rules

1. **Questionnaire first** (`ONBOARDING.md`). Write no code before `DECISIONS.md` is approved.
2. **Phases and gates.** At the start of each phase, show what you will do, what can't be undone and the open questions.
   Wait for the user's **"proceed"** before running it.
3. **Never show secrets** (tokens, passwords, keys) in chat, logs, command output or versioned files. Store them in 600
   files outside git; in chat, just say "configured".
4. **Don't delete data** in the user's store. Before changing the schema or migrating: backup + a *dry-run* shown to the
   user.
5. **Outward-facing actions** (creating cloud resources, publishing a domain, changing DNS, opening ports) need explicit
   confirmation, one at a time.
6. **Logs without task content.** Every new log line is reviewed against this rule.
7. **Independent review** before closing each major phase: another agent (or subagent) without the implementation context
   reviews against `SPEC.md`, `TESTS.md` and security, and reports; fixes are agreed with the user.
8. **Document** in the project's `BLUEPRINT.md`: architecture, inventory (no secrets), rules, API, operations, recovery,
   decisions (date, decision, reason, alternative) and change log.
9. If something in the spec doesn't fit reality (API or device limits), **ask**; don't invent behaviour.
10. **Kit version.** Record the one in `VERSION` in `DECISIONS.md` and `BLUEPRINT.md`. Don't edit the kit files (root
    files, `.github/`, `docs/`, `en/`, `es/`, `pt/`): the app's code, README and extra ignores go in `app/`, and project
    notes in `DECISIONS.md` and `BLUEPRINT.md`. On a conflict in a kit file, keep the kit's version.
11. **Updating the kit.** When the user brings in a new version (`git pull --no-rebase --no-edit kit main`), read `CHANGELOG.md` from the
    recorded version to the new one, propose a plan with only what changes in their app (with tests) and wait for
    "proceed". Then update the recorded version.

## Recommended stack

Adjustable during onboarding; this one is known to work:
- Backend: Python 3.12 + FastAPI + uvicorn; `httpx` for the store; the `holidays` library.
- Frontend: HTML + CSS + JavaScript, no framework or build step; SortableJS for dragging; everything hosted in the repo
  (no CDN).
- Tests: pytest (unit, with an injectable clock) and Playwright (E2E WebKit + Chromium).
- Deployment: one Docker image and two containers (web and job) with `docker compose`.

## Phases

| Phase | Content | Gate (wait for "proceed") |
|---|---|---|
| **0 · Onboarding** | Questionnaire, `DECISIONS.md`, inspection of the existing store (read-only). | Decision summary approved. |
| **1 · Schema** | Create databases/tables and columns (`SPEC.md` §3) in the chosen store. With existing data: backup, migration plan and dry-run. | Before writing to the store; then after seeing the dry-run. |
| **2 · Core** | Configuration, clock/calendar, model, pure rules, adapter + fake store, unit tests 1.1–1.3 and 1.6. | Tests green twice. |
| **3 · API and job** | Authentication, anti-CSRF, headers, routes of `SPEC.md` §8, nightly job, local state, alerts, usage log. Tests 1.4–1.5. | Tests green; security review. |
| **4 · Frontend** | Screens, undo and sending, close the day, Inbox, History, Settings, chosen palette, accessibility. E2E from `TESTS.md` §2. | E2E green twice, screenshots of both profiles shown. |
| **5 · Deployment** | Hardened image, compose, secrets in files, healthchecks (`/livez`), backups. **Protection (authentication) first, then the public route.** Check from outside that you can't get in without a session. | Before publishing the domain or opening external access. |
| **6 · Independent review** | Full review (functional, security, privacy, accessibility). Report `REVIEW-YYYY-MM-DD.md`; fixes approved and applied. | User approves the report and the fixes. |
| **7 · Pilot** | 2–4 weeks of real use; then analyse the usage log (`ux_report`) and propose data-driven improvements. | Each improvement with its own plan and "proceed". |

## Definition of done

- Every test in `TESTS.md` green twice in a row.
- Secret scan of the repo with no findings (e.g. `gitleaks` or `git grep` for token patterns).
- `BLUEPRINT.md` up to date.
- The user has tried the full flow on their devices.
