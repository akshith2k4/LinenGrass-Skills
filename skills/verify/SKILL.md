---
name: verify
description: >-
  Universal live end-to-end verification for any project or platform without
  touching secrets. Understands recent changes (with or without git), drafts a
  tailored verification plan, checks available tools/MCPs (asking the user to
  add missing ones), confirms the plan with the user, executes live checks, and
  iterates on fixes up to 3 attempts. Use when the user asks to verify,
  live-test, or smoke-test changes.
---

# Verify Changes Live

Perform live, end-to-end verification of recent changes in **any project or platform** (web, backend, database, mobile/Android, CLI, desktop, etc.) — **without ever reading, asking for, or handling raw secrets**.

## Core Rules

- **Tools hold their own secrets**: Never read `.env`, `printenv`, `echo $SECRET`, or ask the user to paste passwords, tokens, API keys, or connection strings in chat.
  - Use **connected tools/MCPs** (Browser, API/Postman MCP, DB MCP, emulator/device tools, Docker, etc.) that already hold their own credentials or sessions.
  - If a service, build, or migration needs private credentials to run, ask the user to start or run it in their own terminal.
- **Ask when unsure**: If you do not understand how to verify the change or what the expected behavior is, stop and ask the user instead of guessing.
- **Ask for missing tools**: If verification requires a tool or MCP that is not available in your tool list, stop and ask the user to add or connect it rather than improvising a workaround that touches secrets.
- **User-guided verification**: Present what you understood from the changes, your verification plan, and the tools you will use. Confirm with the user before running stateful or destructive tests.
- **Real execution only**: Do not mock away the behavior being verified. Report only directly observed results; never claim an unrun or skipped check passed.
- **Production safety**: Never run destructive actions (migrations, seeds, truncates, writes) against production without explicit user confirmation.

---

## Workflow

### Phase 1 — Understand the Changes & Draft a Plan

1. **Detect the change set & intent**:
   - **Git repository**: run `git status --short`, `git diff --stat`, and `git diff` (or `git diff HEAD~1` if already committed).
   - **Not a git repository**: use the scope the user describes, or inspect recently modified files (excluding `node_modules`, `dist`, build caches) and note in the report that detection was file-based.
   - Check any linked plan, issue, or conversation context so you verify the **intended behavior**, not just what the code currently does.
2. **Run fast static pre-flight checks** (if configured in the repo, e.g., `lint`, `typecheck`, `build`, `test`):
   - Fix or report pre-flight failures before starting live verification.
3. **Draft a Verification Plan**:
   - Summarize what changed and list concrete scenarios to prove live:
     - **Happy path**: core behavior works end-to-end.
     - **Persistence / state**: changes survive reload or read-after-write.
     - **Boundary / negative cases**: invalid input, missing state, or unauthorized access fails cleanly.
   - Identify the **tools/MCPs**, **running targets**, and **cleanup/rollback steps** (so test data does not pollute the environment).
   - If you are unsure how to verify any part of the change, note the question and ask the user.

---

### Phase 2 — Check Tools & Confirm with User

1. **Check available tools & running targets**:
   - Inspect your live tool list for the tools/MCPs required by the plan.
   - **If a required tool/MCP is missing**: tell the user which tool/MCP is needed and ask them to add/connect it before proceeding.
   - Check if the target app, server, emulator, or device is already running; if it requires private credentials to start, ask the user to start it in their terminal.
2. **Confirm with the user (keep it brief and scannable)**:
   - Present the Verification Plan, target URL/device/environment, tools to be used, and cleanup plan.
   - Ask for clarification on anything you weren't sure how to verify.
   - Confirm any stateful or destructive steps (creating/deleting test records, applying migrations, seeding).

---

### Phase 3 — Execute Live Verification

Run the confirmed Verification Plan using the available tools/MCPs:
- **Verify real outcomes**: Confirm actual responses, UI/device state, read-after-write persistence, and clean logs/console (watch for silent errors or unhandled warnings).
- **Frontend / UI authentication**: Never pass passwords or secrets into a browser or UI tool. If login is required and no active authenticated session exists, pause at the login screen and ask the user to log in manually before continuing.
- **Keep test state clean**: Clean up or roll back (`ROLLBACK` for SQL) any test data created during verification.

---

### Phase 4 — Fix & Re-Verify Loop (Max 3 Attempts)

If any scenario in Phase 3 fails:
1. **Classify the failure first**:
   - **Environment / auth block** (server down, expired session, missing migration/credentials): **do not edit code** — stop and ask the user to resolve or re-authenticate.
   - **Code bug**: proceed to diagnose and fix.
2. **Diagnose**: Inspect app/device logs, console/network output, API responses, or DB/storage state to pinpoint the root cause. If a failure is flaky or timing-dependent, fix the underlying race/wait rather than retrying until it passes once.
3. **Check boundaries before editing**:
   - **Auto-fix** clear implementation bugs within the current change's scope.
   - **Stop and ask the user** if the fix requires a schema/migration change, touches unrelated modules, or changes a public contract/design.
   - **Never** weaken, skip, or relax a verification check to make it pass.
4. **Fix & pre-flight**: Apply the fix, then re-run static checks (`lint`, `typecheck`, `build`). If the target needs a user-side restart/rebuild with credentials, ask the user to restart it.
5. **Re-verify**: Re-run the failed scenario **plus** the affected scenarios from the Verification Plan to confirm no regressions.
6. **Retry cap**: Repeat up to **3 attempts** per issue. If it still fails after 3 attempts, stop and report the failure and what was tried.

---

### Phase 5 — Cleanup and Report

1. **Cleanup**: Delete or roll back any test records created during verification, and stop any temporary secret-free dev processes you started.
2. **Report**:
   - **Scope verified**: files, features, endpoints, screens, or commands covered.
   - **Tools & environment used**: target environment/device and tools/MCPs used (confirming no secrets were accessed or exposed).
   - **Results table**: scenario, `PASS`/`FAIL`, attempts taken, and observed evidence.
   - **Fixes applied** (if any): what failed initially, what was changed, and confirmation that the re-test passed.
   - **Issues remaining**: exact reproduction steps and observed errors/logs for any unresolved failures.
