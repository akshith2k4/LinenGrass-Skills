---
name: frontend-handoff
description: >-
  Use in the backend repo after understand -> plan -> implement ->
  verify-backend when the change affects frontend UI. Compiles one
  self-contained frontend handoff document (business context, decisions,
  API endpoints/bodies/structures, statuses/enums, permissions, existing
  module impact) that the developer pastes into the frontend repo before
  the web track (understand-frontend small grill -> plan-ui mock HTML + UI
  plan -> implement -> verify-frontend) or the Android React Native track
  (understand-mobile small grill -> plan-mobile-ui phone-frame mockup +
  mobile UI plan -> implement -> verify-mobile).
allowed-tools: "Read Grep Glob Bash(git:, ls:, find:, cat:)"
metadata:
  author: LinenGrass
  tags:
    - handoff
    - frontend
    - api-contract
    - workflow
---

# Frontend Handoff — Compile the Backend → Frontend Handoff Document

## Overview

Run this skill in the **backend repo** after the backend skills (`understand` → `plan` → `implement` → `verify-backend`) finish for a feature that has frontend/UI impact — or after `plan` only if the developer explicitly asks for an early draft.

It compiles a **single self-contained handoff document** that the developer copies manually into the frontend repo. This document is the context the frontend workflow starts from:
- **Web:** `understand-frontend` (small grill mode) → `plan-ui` (mock HTML + UI plan) → `implement` → `verify-frontend`
- **Android React Native (Expo):** `understand-mobile` (small grill mode) → `plan-mobile-ui` (phone-frame HTML mockup + mobile UI plan) → `implement` → `verify-mobile`

The frontend must not need to re-discover the business flow or re-ask decisions and API shapes already settled in the backend.

Read-only on source. The only permitted write is the handoff document at `docs/handoffs/<area>-frontend.md`.

## When to Use

- Backend `understand` → `plan` → `implement` → `verify-backend` are done (or `plan` is done and the developer explicitly asks for an early draft) and the change affects frontend screens/UI.
- Before starting frontend work for a backend-driven feature (e.g., a new guest-facing module that also changes existing Trips / Wash Requests / Warehouse Jobs screens).
- Not for frontend-only tasks — there the frontend runs `understand-frontend` (web) or `understand-mobile` (Android React Native) directly without a handoff document.

## Inputs (Gate)

| Input | Where it comes from | If missing |
| :--- | :--- | :--- |
| **Backend understanding brief** | `docs/understanding/<area>.md` | Run `understand` first. Stop. |
| **Backend implementation plan** | `docs/plans/YYYY-MM-DD-<slug>.md` (contracts, statuses/lifecycles, API endpoints, module impact, existing-module scope, deviations) | Run `plan` first. Stop. |
| **Backend implementation & verification** | Plan's `## Progress log`, `## Deviations`, verify-backend report, implemented code (controllers / request & response DTOs / services / enums / mappers), git log | If implement/verify-backend is not done, only produce a clearly marked **Draft — APIs not verified** handoff when the developer explicitly asks; otherwise complete backend first. |

Never read or include `.env` values, secrets, tokens, passwords, credentials, or real personal data. Use synthetic sample data only.

## Instructions

### Phase 1 — Read the backend source of truth

Read the backend brief, plan, `## Progress log` and `## Deviations`, the verify-backend report, and the **implemented** code for the endpoints/DTOs/enums the UI will use (use Grep to confirm actual paths, HTTP methods, request/response fields, validation, error shapes). Where plan and implemented code differ, the verified implemented code / verify-backend evidence wins — record the difference under **Backend deviations & known limitations**.

### Phase 2 — Extract business context & settled decisions

From the brief + plan, in business language only (no backend internals):

- Area summary: what changes for users and why.
- Final end-to-end operational/user flow with stage order, including where existing modules are touched.
- Business vocabulary (repository nouns: Agreement, Order, Wash Request, Warehouse Jobs, Trip, Visit, Invoice, etc.).
- Actors/roles and permissions: which rules are enforced by the backend (permissions fields returned by API / role checks) vs. which are UI-display only.
- Business rules, validations, thresholds, limits, exceptions and their user-facing error semantics.
- Statuses, enums, labels and allowed transitions; values returned by API vs derived values (e.g., OVERDUE, credit pending).
- Billing/channel/document boundary (shared vs. separate annexure/invoice/billing cycle), if relevant.
- Business decisions table: Settled vs. Deferred.
- **Existing-module impact:** backend modules changed + the frontend modules/screens expected to change for this flow vs. reused untouched / display-only / explicitly deferred (from the plan's module impact and business touchpoints — e.g., Trips, Wash Requests, Warehouse Jobs, Billing).

Do **not** include implementation internals (tables/schema/columns, classes/entities/repositories, architecture, framework details, file maps) or anything the UI does not consume.

### Phase 3 — Document the API contract the frontend will consume

From the **implemented code and verified responses** (never imagined), cover every endpoint required by the UI flows:

- Method + full path, business purpose, auth/role required
- Path params; query params / filters / pagination / sorting (name, type, default, allowed values)
- Request body: field | type | required | validation/constraint | example
- Response body: field | type | description | example; list envelope shape (e.g., array vs. `content`/`data`/`items`, totals/pagination metadata) and detail shape
- Error responses: HTTP status | error code/shape | when it occurs | validation field mapping
- File/photo upload/download: content type, multipart field name, limits, returned URL/metadata
- Realtime/socket/polling: event names and payload shapes, if any
- One concise worked example per endpoint (happy path + key error)
- **Not implemented / Deferred / Missing** endpoints: mark explicitly; never invent them. List missing UI-needed endpoints as open items for backend follow-up / frontend small grill.

Also include response conventions the frontend needs: base path, auth headers/scope (company/dcid/etc. as documented without secrets), date/time format, ID types.

### Phase 4 — Identify what stays for the frontend small grill (do NOT answer it)

List frontend-only open questions for `understand-frontend` / `plan-ui` (web) or `understand-mobile` / `plan-mobile-ui` (Android React Native):

- Screen entry points, navigation placement (web sidebar/route; mobile stack screen, tab, bottom sheet, deep link), layouts, information hierarchy
- Screen-level role visibility, buttons hidden/disabled, confirmation dialogs
- Loading / empty / error / no-network / no-permission / OS permission denied / validation / submitting copy and states
- How derived/enum statuses are displayed and formatted
- Whether approved design assets exist; if none, visual mockup must be approved before frontend code
- Any existing-module UI change not fully settled in the handoff
- For mobile only where not settled by the backend: Android device/runtime-permission expectations, offline/retry behavior, and hardware back behavior the UI must expose

Do not decide UI layout, design, mockups, or component reuse here — those belong to frontend planning.

### Phase 5 — Write the handoff document

Write `docs/handoffs/<area>-frontend.md` using [the template](./references/frontend-handoff-template.md).

- Must be **self-contained** for a manual copy/paste into the frontend repo — do not require backend file paths or backend code to understand it.
- Header must record: generated date, backend commit hash, source doc paths, status (`Final — verified` vs `Draft — APIs unverified`), intended frontend path (`docs/handoffs/<area>-frontend.md`).
- Use tables and one worked example per endpoint; keep it concise but complete enough to build the UI.
- Redact secrets/credentials; synthetic sample data only.

### Phase 6 — Self-review before reporting

- [ ] Every UI flow step's endpoint is documented with method/path/auth/params/request/response/errors/examples
- [ ] Request/response shapes verified against implemented code or verify-backend evidence (or clearly marked Draft + unverified)
- [ ] Statuses, enums, labels, transitions and derived flags (overdue, credit pending, etc.) complete
- [ ] Roles/permissions separated into backend-authoritative vs UI-display notes
- [ ] Existing-module impact table lists every module that changes vs. stays untouched/deferred
- [ ] Deferred/unimplemented endpoints and backend deviations listed — nothing invented
- [ ] No secrets, credentials, or real personal data; no internal backend plumbing that the UI doesn't need
- [ ] Frontend-only open questions listed; no UI layout/design decisions taken
- [ ] File written to `docs/handoffs/<area>-frontend.md`

## Handoff

After saving, tell the developer:

1. **Handoff path:** `docs/handoffs/<area>-frontend.md` — short summary (endpoint count, modules impacted, Draft vs Final).
2. **Manual paste:** copy/paste this document into the frontend repo — preferred `docs/handoffs/<area>-frontend.md`, but since paste is manual it may land anywhere; keep the first heading `# Frontend Handoff: <Area Name>` intact and tell the developer the frontend skills locate it via Grep for that heading across the codebase.
3. **Then in the target frontend repo:**
   - **Web:** `understand-frontend` (handoff / small-grill mode, UI-only questions) → `plan-ui` (mock HTML + UI plan) → `implement` → `verify-frontend`
   - **Android React Native (Expo):** `understand-mobile` (handoff / small-grill mode, UI-only questions) → `plan-mobile-ui` (phone-frame HTML mockup + mobile UI plan) → `implement` → `verify-mobile`
4. Stop here — do not make frontend code changes from the backend session.

## Anti-Patterns

- **Do not include implementation internals or secrets.** No tables/schema/classes/architecture, no `.env`/tokens/credentials, no real customer/guest personal data.
- **Do not invent endpoints or DTO fields.** Only document implemented/verified contracts; mark missing/deferred items explicitly.
- **Do not decide UI layout/design or mockups here.** UI layout and visual design belong to the frontend track (`plan-ui` for web, `plan-mobile-ui` for Android React Native).
- **Do not reference backend-only files as required reading.** The handoff must stand alone after manual paste into the frontend repo.
- **Do not write a Final handoff from plan alone** without verification — mark it `Draft — APIs unverified` when implement/verify-backend hasn't been completed.
