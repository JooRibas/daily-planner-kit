# AGENTS (entry point)

You are an AI coding agent asked to build the daily planner described in this kit.

1. Ask the user which language they prefer for this conversation and for the app: **English**, **Español** or
   **Português**.
2. Read the files in that language folder, in this order: `AGENTS.md`, `ONBOARDING.md`, `SPEC.md`, `DESIGN.md`,
   `TESTS.md` (`en/`, `es/` or `pt/`). The three versions describe the same product; if they ever disagree, `es/` wins.
3. Start with the onboarding questionnaire. Do not write code before the user approves the decisions and says
   **"proceed"**.
4. Write the kit version (the `VERSION` file) at the top of `DECISIONS.md` and of `BLUEPRINT.md`.
5. **Don't edit the kit files** (`AGENTS.md`, `CLAUDE.md`, `README.md`, `LICENSE`, `VERSION`, `CHANGELOG.md`,
   `.gitignore`, `.github/`, `docs/`, `en/`, `es/`, `pt/`). Put the app's code, README and extra ignores in an `app/`
   folder, and project notes in `DECISIONS.md` and `BLUEPRINT.md`, so new kit versions merge cleanly. If a kit update
   still conflicts on a kit file, keep the kit's version.
6. **Kit update:** when the user brings in a new version (`git pull --no-rebase --no-edit kit main`), read `CHANGELOG.md` from the version
   recorded in `DECISIONS.md` to the new one, propose a plan with only what changes in their app (with tests) and wait
   for "proceed". Then update the recorded version.
