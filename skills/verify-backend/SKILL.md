---
name: verify-backend
description: >-
  Use when verifying backend API or MySQL DB changes live via Postman and MySQL
  MCP without touching secrets, with up to 3 fix-and-reverify attempts.
metadata:
  author: LinenGrass
  tags:
    - verification
    - backend
    - api
    - mysql
---

# Verify Backend Changes Live

## Purpose

Perform live, end-to-end verification of backend API and MySQL database changes using **predefined tools** — **Postman** for API execution and **MySQL MCP** for read-only database verification — **without ever reading, asking for, or handling raw secrets**.

## Prerequisites

- **Postman** tool/MCP connected (with configured base URLs, headers, and auth tokens).
- **MySQL MCP** tool connected (with read-only query access).
- Target backend server running locally or in a reachable test environment.

## Predefined Tool Policy (Strict)

- **API Calls → Postman ONLY**: Always use the connected **Postman** tool/MCP (which already holds base URLs, headers, and auth tokens). **Never** fall back to `curl`, `httpie`, or ad-hoc `fetch` scripts.
- **Database Checks → MySQL MCP ONLY**: Always use the connected **MySQL MCP** tool (which already holds its own connection credentials and runs read-only queries). **Never** run raw `mysql` CLI commands with connection strings or passwords.
- **Missing Tools**: If Postman or the MySQL MCP is not available in your live tool list, **stop and ask the user to add/connect it** before proceeding.

## Core Rules

- **Zero secret exposure**: Never read `.env`, `printenv`, `echo $SECRET`, or ask the user to paste passwords, tokens, API keys, or DB URLs in chat.
- **User-started services**: If the backend server or a migration requires private credentials to start/run and is not already running, ask the user to start/run it in their own terminal.
- **Ask when unsure**: If you do not understand how to verify an endpoint, payload, or expected DB state, stop and ask the user instead of guessing.
- **Real execution only**: Do not mock away the behavior being verified. Report only directly observed results; never claim an unrun or skipped check passed.
- **Production safety**: Never run destructive actions (migrations, seeds, truncates, deletes) against production without explicit user confirmation.

---

## Instructions

Follow Phases 1–5 in order.

### Phase 1 — Understand Changes & Draft Verification Plan

1. **Detect the change set & intent**:
   - **Git repository**: run `git status --short`, `git diff --stat`, and `git diff` (or `git diff HEAD~1` if already committed).
   - **Not a git repository**: use the scope the user describes, or inspect recently modified files (excluding `node_modules`, `dist`, build caches) and note in the report that detection was file-based.
   - Check any linked plan, issue, or conversation context so you verify the **intended contract**.
2. **Run fast static pre-flight checks** (if configured in the repo, e.g., `lint`, `typecheck`, `build`, `test`):
   - Fix or report pre-flight failures before starting live verification.
3. **Draft a Verification Plan**:
   - Affected endpoints/jobs and database tables/columns.
   - Concrete scenarios:
     - **Happy path**: expected HTTP status, response schema, and headers.
     - **Auth & permissions**: `401` unauthenticated, `403` wrong role (using Postman's configured auth/environments).
     - **Validation & boundary cases**: `400`/`422` invalid input, `404` missing resource, `409` conflicts.
     - **Persistence**: read-after-write check via Postman and/or MySQL MCP.
   - **Cleanup / rollback plan** for any test records created via the API.

---

### Phase 2 — Check Predefined Tools & Confirm with User

1. **Verify required tools & server state**:
   - Confirm **Postman** and **MySQL MCP** are present in your live tool list. If either is missing, stop and ask the user to add/connect it.
   - Check whether the target backend server is already running (e.g., `/health` via Postman or user confirmation). If not running and it needs credentials to start, ask the user to start it.
2. **Confirm with the user (keep it brief and scannable)**:
   - Present the Verification Plan, target environment/collection in Postman, MySQL checks, and cleanup plan.
   - Ask for clarification on any unclear payloads, IDs, or expected behavior.
   - Confirm any stateful or destructive steps (creating/deleting test records, running migrations).

---

### Phase 3 — Execute Live Verification

1. **API checks (via Postman)**:
   - Execute the planned requests using Postman and record exact HTTP status codes and response shapes.
2. **Database checks (via MySQL MCP)**:
   - Use read-only `SELECT` / `SHOW` / `DESCRIBE` queries to inspect schema/columns/constraints if DB structure changed, and verify read-after-write persistence.
   - Keep test data clean: delete any test records created during verification via the API/Postman (or note them if no delete endpoint exists).
3. **Logs**:
   - Check available server/container logs for unhandled exceptions or silent warnings.

---

### Phase 4 — Fix & Re-Verify Loop (Max 3 Attempts)

If any scenario in Phase 3 fails:
1. **Classify the failure first**:
   - **Environment / auth / tool block** (server down, expired Postman token, missing migration/credentials): **do not edit code** — stop and ask the user to resolve it.
   - **Code bug**: proceed to diagnose and fix.
2. **Diagnose**: Inspect API responses, server logs, and DB state to pinpoint the root cause. Fix timing/race issues at the root rather than retrying flaky checks.
3. **Check boundaries before editing**:
   - **Auto-fix** clear implementation bugs within the current change's scope.
   - **Stop and ask the user** if the fix requires a schema/migration change, touches unrelated modules, or changes a public API contract.
   - **Never** weaken, skip, or relax a verification check to make it pass.
4. **Fix & pre-flight**: Apply the fix, then re-run static checks (`lint`, `typecheck`, `build`). If the server does not hot-reload and needs credentials to restart, ask the user to restart it.
5. **Re-verify**: Re-run the failed scenario **plus** affected scenarios from the Verification Plan to confirm no regressions.
6. **Retry cap**: Repeat up to **3 attempts** per issue. If it still fails after 3 attempts, stop and report the failure and what was tried.

---

### Phase 5 — Cleanup and Report

1. **Cleanup**: Delete or roll back any test records created during verification.
2. **Frontend handoff (if the change has frontend/UI impact):** after the verification report, run the `frontend-handoff` skill in this backend repo to compile `docs/handoffs/<area>-frontend.md` from verified endpoints/request-response bodies/errors/statuses (use the verified evidence — not the plan alone; mark `Final — verified` with backend commit; note deviations). This document is manually pasted into the frontend repo, then the web frontend runs `understand-frontend` (small grill) → `plan-ui` (mock HTML + UI plan) → `implement` → `verify-frontend`, or the Android React Native app runs `understand-mobile` (small grill) → `plan-mobile-ui` (phone-frame mockup + mobile UI plan) → `implement` → `verify-mobile`.
3. **Report**:
   - **Scope verified**: files, endpoints, and DB tables/objects covered.
   - **Tools & environment used**: Postman environment/collection and MySQL MCP used (confirming zero secret exposure).
   - **Results table**: scenario, `PASS`/`FAIL`, attempts taken, and observed evidence (HTTP status, response summary, MySQL query result).
   - **Fixes applied** (if any): what failed initially, what was changed, and confirmation that the re-test passed.
   - **Issues remaining**: exact reproduction steps and observed errors/logs for any unresolved failures.

## Examples

```sql
-- Phase 3 read-only MySQL MCP verification after a POST/PATCH API call
SELECT id, status, updated_at
FROM orders
WHERE id = 12345;
```

## Limitations

- Cannot start servers or run migrations that require private credentials; the user must run those in their own terminal.
- Never falls back to `curl`, `httpie`, raw `mysql` CLI, or `.env` inspection if Postman or MySQL MCP is unavailable.
- Auto-fix loop is capped at 3 attempts per issue and excludes unapproved schema/contract changes.

## Troubleshooting

- **Error:** Postman or MySQL MCP tool is missing from the live tool list.  
  **Cause:** Required plugin/MCP server is not connected or authenticated.  
  **Solution:** Stop and ask the user to connect/authenticate the missing tool before proceeding.
- **Error:** API returns `401 Unauthorized` or connection refused.  
  **Cause:** Expired Postman auth token or backend server not running.  
  **Solution:** Classify as an environment/auth block, do not edit code, and ask the user to refresh credentials or start the server.

