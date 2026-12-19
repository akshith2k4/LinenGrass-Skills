---
name: verify-frontend
description: >-
  Use when verifying frontend UI changes live in a browser without touching
  secrets, with screenshot, console, and network evidence and up to 3
  fix-and-reverify attempts.
metadata:
  author: LinenGrass
  tags:
    - verification
    - frontend
    - browser
---

# Verify Frontend Changes Live

## Purpose

Perform live, end-to-end verification of frontend UI changes in a real browser using **predefined tools** — a connected **browser automation tool/MCP** and the running app's **dev server** — **without ever reading, asking for, or handling raw secrets**. Record screenshots, console messages, and network evidence, fix clear code bugs, and re-verify (max 3 attempts).

## Prerequisites

- **Browser automation tool/MCP connected** (Playwright MCP, Chrome DevTools MCP, or the harness's built-in browser) with a usable logged-in session/profile.
- Target frontend repo checked out with dependencies installed and a dev server/build command (`npm run dev`, `npm run build`, etc.).
- App running locally or in a reachable test environment. If it needs private credentials/env to start and is not already running, the **user starts it** in their own terminal (never inspect `.env` or ask for secrets).
- Optional linked plan (`docs/plans/*.md`) and understanding brief (`docs/understanding/*-ui.md`) to verify the intended contract and UI/browser matrix.
- If screenshots are saved, use `.tmp/verify-frontend/` only when `.tmp/` is gitignored in the target repo; never stage/commit evidence.

## Predefined Tool Policy (Strict)

- **UI interaction → connected browser tool/MCP ONLY.** Always use the connected browser automation tool/MCP (which holds the real session/profile). **Never** fall back to `curl`, `httpie`, ad-hoc `fetch` scripts, or DOM-only/unit tests to claim live UI verification.
- **Dev server → user-started when credentials are needed.** If the app is not running and requires private env/credentials, ask the user to start it in their own terminal. Never read `.env`, `printenv`, or ask the user to paste secrets.
- **Console/network/screenshot evidence → browser tool/devtools only.** Capture evidence through the browser tool; never fabricate or infer results.
- **Missing tools:** If the browser automation tool is missing from your live tool list, **stop and ask the user to connect it** before proceeding.

## Core Rules

- **Zero secret exposure:** Never read `.env`, run `printenv`, `echo $TOKEN`, or ask the user to paste passwords, tokens, API keys, cookies, or DB URLs in chat. Use the already-authenticated browser profile/session; ask the user to sign in themselves in the browser if needed.
- **User-started services:** If the dev server or login requires private credentials and is not running, ask the user to start/sign in in their own environment.
- **Ask when unsure:** If you do not understand an expected screen, state, role, payload, or cleanup path, stop and ask the user instead of guessing.
- **Real execution only:** Do not mock away the behavior being verified. Report only directly observed results; never claim an unrun or skipped check passed.
- **Production safety:** Never run destructive actions (deletes, resets, submissions with real data) against production without explicit user confirmation. Prefer local/dev/test environments; confirm any stateful test records and clean up via the UI/API.
- **Read-only browser observation is not enough:** Actually exercise the planned flows/states within the approved scope; do not mark scenarios pass from reading code alone.

---

## Instructions

Follow Phases 1–5 in order.

### Phase 1 — Understand Changes & Draft Verification Plan

1. **Detect the change set & intent:**
   - **Git repository**: run `git status --short`, `git diff --stat`, and `git diff` (or `git diff HEAD~1` if already committed).
   - **Not a git repository**: use the scope the user describes, or inspect recently modified files (excluding `node_modules`, `dist`, build caches) and note in the report that detection was file-based.
   - Check any linked plan (`docs/plans/*.md`), understanding brief (`docs/understanding/*-ui.md`), issue, or conversation context so you verify the **intended UI contract**, design spec, and browser verification matrix.
   - Compare the brief's `Existing module impact` table against the plan's impact map: every module the brief marks `changes in module` must be verified live in that module (new rows/cards/actions + cross-module handoff), and `untouched` modules must be regression-checked. If the plan defers/omits a confirmed-flow touchpoint without recorded developer approval, report it as a scope mismatch instead of silently passing.
2. **Run fast static pre-flight checks** (if configured in the repo, e.g., `npm run build`, `npm run test:run`, scoped ESLint on changed paths):
   - Fix or report pre-flight failures before starting live verification.
   - Record any pre-existing repo-wide lint/test baseline separately; do not attribute unrelated legacy failures to this change.
3. **Draft a Verification Plan:**
   - Affected routes/screens, flows, roles, states, and design-spec expectations.
   - Concrete scenarios:
     - **Happy path:** expected screen/flow, visible result, success feedback.
     - **Auth & permissions:** unauthenticated redirect/login behavior; role-based visibility/disabled/hidden actions per configured browser session (note display-only vs backend authoritative).
     - **Validation & boundary cases:** required/missing/invalid inputs, min/max/date windows, disabled/submitting states, missing expected data fallback.
     - **UI states:** loading (initial/refetch), empty, error/network failure, no-permission, partial data, success/confirmation.
     - **Responsive & accessibility:** supported breakpoints/viewport (sidebar collapse, table/dialog/drawer behavior), keyboard/focus/labels/contrast smoke.
     - **Console & network:** no new console errors/unhandled rejections/warnings from changed flow; no unexpected failed requests.
     - **Existing-module touchpoints:** for every module marked `changes in module` in the brief/plan, exercise the new entries/actions and the cross-module handoff there (e.g., Trips visit pickup/return, Warehouse Jobs reconciliation/QC, Wash Requests guest tab) — not only the new section.
     - **Regression:** adjacent existing screens/flows the change could affect, including modules marked `untouched`.
   - **Evidence & cleanup/rollback plan** for any test records created via the UI (delete/undo via UI/API, or note if no delete path exists).

---

### Phase 2 — Check Predefined Tools & Confirm with User

1. **Verify required tools & server state:**
   - Confirm the **browser automation tool/MCP** is present in your live tool list. If missing, stop and ask the user to connect/authenticate it.
   - Check whether the target app is already running (ask user or navigate to the confirmed URL via browser). If not running and it needs credentials to start, ask the user to start it in their terminal and share the URL.
   - Confirm which browser session/role is signed in; ask the user to sign in or switch roles themselves if needed — never ask for credentials.
2. **Confirm with the user (keep it brief and scannable):**
   - Present the Verification Plan: target URL/environment, routes/screens/flows, roles/states/viewports, evidence to capture, and cleanup plan.
   - Ask for clarification on any unclear expected behavior, roles, seed data, or test records.
   - Confirm any stateful or destructive steps (creating/deleting test records) before executing.

---

### Phase 3 — Execute Live Verification

1. **Browser checks (via browser tool/MCP):**
   - Execute the planned flows using the browser tool; record exact observed results per scenario.
   - Capture screenshots as evidence (save under `.tmp/verify-frontend/` only if `.tmp/` is gitignored; otherwise reference the observed screen/notes; never commit evidence).
   - Exercise all planned roles/states/viewports; where a role/session cannot be accessed, stop and ask the user or mark the scenario `NOT VERIFIED` with the reason (never pass it silently).
2. **Console & network checks (via browser tool/devtools):**
   - Check browser console for errors, unhandled rejections, React warnings, failed requests, or unexpected requests caused by the changed flow.
   - Verify UI state matches the expected data/result and that errors/failures are surfaced to the user (no silent failures/blank screens).
3. **States, responsive & accessibility checks:**
   - Verify loading/empty/error/no-permission/validation/submitting/success behavior per the plan's browser matrix.
   - Resize/viewport targets; verify sidebar/layout/table/dialog/drawer behavior and keyboard/focus/labels/contrast smoke checks.
4. **Cleanup:**
   - Delete/roll back any test records created during verification via the UI or approved API path; note any records that could not be cleaned up.

---

### Phase 4 — Fix & Re-Verify Loop (Max 3 Attempts)

If any scenario in Phase 3 fails:

1. **Classify the failure first:**
   - **Environment / auth / tool block** (dev server down, expired login session, missing browser tool, no backend/seed data): **do not edit code** — stop and ask the user to resolve it.
   - **Code bug**: proceed to diagnose and fix.
2. **Diagnose:** Inspect the browser state/screenshot, DOM, console errors, network responses, and code to pinpoint the root cause. Fix timing/race issues at the root rather than retrying flaky checks.
3. **Check boundaries before editing:**
   - **Auto-fix** clear implementation bugs within the current change's scope.
   - **Stop and ask the user** if the fix requires an API/backend contract change, a new dependency/library, a new shared component/design-system/state decision, touches unrelated modules, changes permissions/business rules, or changes the approved design spec.
   - **Never** weaken, skip, or relax a verification check or browser scenario to make it pass.
4. **Fix & pre-flight:** Apply the fix, then re-run static checks (`lint`, `build`, tests). If the dev server does not hot-reload and needs credentials to restart, ask the user to restart it.
5. **Re-verify:** Re-run the failed scenario **plus** affected scenarios from the Verification Plan to confirm no regressions.
6. **Retry cap:** Repeat up to **3 attempts** per issue. If it still fails after 3 attempts, stop and report the failure and what was tried.

---

### Phase 5 — Cleanup and Report

1. **Cleanup:** Delete or roll back any test records created during verification; confirm the app is left in a clean state.
2. **Report:**
   - **Scope verified:** files, routes/screens, roles, states, viewports, and flows covered.
   - **Tools & environment used:** browser automation tool/MCP, URL/environment, logged-in role/session (confirming zero secret exposure).
   - **Results table:** scenario (including UI matrix IDs where applicable), `PASS`/`FAIL`/`NOT VERIFIED`, attempts taken, and observed evidence (screenshot path/summary, console/network summary, visible result).
   - **Fixes applied** (if any): what failed initially, what was changed, and confirmation that the re-test passed.
   - **Issues remaining:** exact reproduction steps, observed errors/logs/screenshots for any unresolved failures or unverified roles/checks.

## Examples

```text
Scenario UI-3 (Discrepancies list, Supervisor, empty state, desktop):
1. Browser: navigate http://localhost:5173/discrepancies with existing Supervisor session.
2. Set date range with no records → Apply.
3. Observed: empty-state message with active range + "Log Discrepancy" action; console clean;
   no failed network requests. Screenshot: .tmp/verify-frontend/ui-3-empty.png. → PASS
```

```text
Scenario UI-5 (Create discrepancy validation):
Fill product/log fields, leave required photo missing → Save.
Observed inline validation error on the line; Save disabled; console clean. → PASS
```

## Limitations

- Cannot start servers or sign in when private credentials are required; the user must start the app/session in their own environment.
- Never falls back to `curl`, `httpie`, ad-hoc fetch scripts, DOM-only tests, or `.env` inspection if the browser tool is unavailable.
- Auto-fix loop is capped at 3 attempts per issue and excludes unapproved API/contract, design-system, dependency, or business-rule changes.
- Frontend live verification does not replace `verify-backend` when changes also touch backend APIs/DB; use both for full-stack changes.
- Scenarios requiring a role, account, or seed data not accessible in the browser session are reported `NOT VERIFIED`; they are never assumed to pass.

## Troubleshooting

- **Error:** Browser automation tool/MCP is missing from the live tool list.  
  **Cause:** Required plugin/MCP server is not connected or authenticated.  
  **Solution:** Stop and ask the user to connect/authenticate the browser tool before proceeding.
- **Error:** App shows login page / redirects to `/login`, or connection refused.  
  **Cause:** Expired session/token or dev server not running.  
  **Solution:** Classify as an environment/auth block, do not edit code, and ask the user to sign in or start the dev server.
- **Error:** A scenario needs a role or seeded record the current session cannot access.  
  **Cause:** Browser session/profile lacks that role or no test data exists.  
  **Solution:** Ask the user to provide a session/role/seed; otherwise mark the scenario `NOT VERIFIED` with the reason — never pass it silently.
- **Error:** Screenshot/evidence files appear in `git status`.  
  **Cause:** `.tmp/` is not gitignored or evidence was saved elsewhere.  
  **Solution:** Save evidence only under a gitignored `.tmp/verify-frontend/` (or keep notes only), remove untracked artifacts, and never stage evidence files.
