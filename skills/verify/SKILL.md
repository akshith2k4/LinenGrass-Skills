---
name: verify
description: >-
  General-purpose live end-to-end verification for any repository. Understands
  recent changes (with or without git), drafts a tailored verification plan,
  checks required secrets in secretspec.toml (asking the user to set missing
  ones via secretspec), confirms the plan with the user, and verifies UI,
  backend/API, database, CLI, or full-stack flows live using SecretSpec-injected
  commands. Use when the user asks to verify, live-test, or smoke-test changes.
---

# Verify Changes Live

Perform live, end-to-end verification of recent changes in **any repository** across **frontend UI**, **backend APIs/services**, **database/schema**, **CLI/workers**, or **full-stack** flows.

## Core Rules

- **Zero secret exposure**: Never read, print, log, echo, or ask the user to paste secret values in chat, scripts, or reports.
  - **Forbidden**: `secretspec get`, `secretspec export`, `printenv`, `echo $SECRET`, `cat .env`, `grep .env`, `curl -v` (dumps auth headers), and passing passwords/secrets in subagent prompts.
  - **Allowed**: reading `secretspec.toml` (declarations and profile names only), reading `.env.example`, `secretspec check` (presence only), and `secretspec run -- <cmd>` (injects secrets into the child process environment).
  - Never place a secret in a command argument, URL, log line, or report. Child processes must read secrets from environment variables.
- **SecretSpec reason policy**: Pass `--reason "<purpose>"` to `secretspec check` and `secretspec run` (required by SecretSpec's default `"agents"` audit policy).
- **User-guided verification**: Present what you understood from the changes, the target environment/profile, and your verification plan. Let the user confirm or adjust scenarios before running stateful or destructive tests.
- **Real execution only**: Do not mock away the behavior being verified. Report only directly observed results.
- **Production safety**: Never run destructive actions (migrations, seeds, truncates, writes) against production without explicit user confirmation.

---

## Workflow

### Phase 1 — Understand the Changes & Draft a Plan

1. **Detect the change set**:
   - **Git repository**: run `git status --short`, `git diff --stat`, and `git diff` (or `git diff HEAD~1` if already committed).
   - **Not a git repository**: use the scope the user describes, or inspect recently modified files (excluding `node_modules`, `dist`, build caches) and note in the report that detection was file-based.
2. **Classify the scope** (one or more):
   - **Frontend / UI**: components, pages, routes, hooks, styles, client services.
   - **Backend / API**: endpoints, controllers, middleware, services, auth, webhooks.
   - **Database / schema**: schema definitions, migrations, SQL, constraints, indexes, seed scripts.
   - **CLI / background worker**: scripts, queues, cron/job handlers.
   - **Full-stack**: combined UI + backend/database changes.
3. **Run fast static pre-flight checks** (using the repo's own scripts, e.g. `lint`, `typecheck`, `build`, `test`):
   - Fix or report pre-flight failures before starting live verification.
4. **Draft a Verification Plan**:
   - Identify what changed, what needs to be started/targeted (URL, port, CLI command), and what concrete scenarios to test (happy path, validation/error cases, auth/permissions, persistence, edge cases).
   - Identify which environment variables / secrets are needed to run and test the change.

---

### Phase 2 — Check Secrets (`secretspec`) & Confirm with User

1. **Inspect `secretspec.toml`** (if present):
   - Read profile names and declared secret keys (never read or echo any secret values).
   - Compare the secrets required by the changed code (from code/config/`.env.example`) against `secretspec.toml`.
   - Run a value-free presence check:
     ```bash
     secretspec check --reason "Verify <scope> in <profile>" --profile <profile> --json
     ```
     (`--json` is value-free and never prompts; a non-zero exit means required secrets are missing.)
2. **If secrets are missing or undeclared**:
   - If a needed key is not in `secretspec.toml`, ask the user to declare it (e.g. `secretspec add <KEY>`) or confirm the key name.
   - If `secretspec check` reports missing values, ask the user to run `secretspec set <KEY>` in their own terminal. Never accept secret values in chat.
3. **If there is no `secretspec.toml`**:
   - Ask how secrets are supplied in this repo (or offer to initialize `secretspec.toml` if appropriate). Still never read or print secret values.
4. **Confirm the Plan with the user**:
   - Target profile/environment, URL/port, and test scenarios.
   - Any stateful or destructive steps (creating/deleting test records, running migrations, seeding).
   - Let the user guide you on specific test data, edge cases, or flows they want verified.

---

### Phase 3 — Start or Target Services

- **Backend / Worker**: if not already running, start it in the background with secrets injected:
  ```bash
  secretspec run --reason "Verify <scope> in <profile>" --profile <profile> -- <start-command>
  ```
  Wait for its health endpoint or ready log.
- **Frontend**: start the dev/preview server if not already running and note the URL/port.

---

### Phase 4 — Execute Live Verification

#### A. Frontend / UI
- Delegate to the browser subagent (`invoke_subagent` with `TypeName: "browser"`).
- **Never** pass passwords or secrets to the browser subagent. If login is required and no active session exists, instruct it to pause at the login screen so the user can log in manually, then resume.
- Verify rendered UI, interactive flows (forms, filters, modals, navigation), browser console errors, and network requests/responses.

#### B. Backend / API
- Execute live requests via `secretspec run` so credentials stay in environment variables:
  ```bash
  secretspec run --reason "Verify <scope> in <profile>" --profile <profile> \
    -- bash -c 'curl -sS -w "\nHTTP %{http_code}\n" -H "Authorization: Bearer $API_TOKEN" http://localhost:PORT/...'
  ```
  Never use `curl -v` or print `$API_TOKEN`.
- Verify:
  - **Happy path**: status code, response schema, headers.
  - **Auth & permissions**: `401` unauthenticated, `403` wrong role.
  - **Validation & edge cases**: `400`/`422` invalid input, `404` missing resource, `409` conflicts.
  - **Persistence**: read-after-write check to confirm state updated, then clean up test records.

#### C. Database / Schema (when schema or migrations changed)
- Confirm a migration exists for schema edits (generate only with user approval).
- Apply migrations via `secretspec run --reason "..." --profile <profile> -- <migrate-command>`, and verify idempotency on a second run.
- Inspect the live schema or test constraints/persistence through the app or a secret-injected read-only/transactional (`ROLLBACK`) check without ever printing connection strings.

#### D. CLI / Workers
- Run the CLI command or trigger the job inside `secretspec run --reason "..." --profile <profile> -- <command>` and verify exit code, output, and side effects.

#### E. Full-Stack
1. Verify backend/API behavior first (Phase 4B).
2. Drive the UI end-to-end (Phase 4A) and confirm UI state, network responses, and persisted data match.

---

### Phase 5 — Cleanup and Report

1. **Cleanup**: stop any temporary servers you started, delete or roll back test records created during verification, and note anything intentionally left behind.
2. **Report**:
   - **Scope verified**: files, routes/endpoints, UI flows, or schema objects covered.
   - **Environment & secrets**: profile used and confirmation that no secrets were exposed.
   - **Results table**: scenario, `PASS`/`FAIL`, and observed evidence (HTTP status, UI state, console/network state, or command output).
   - **Issues found**: exact reproduction steps and observed errors for any failures.
