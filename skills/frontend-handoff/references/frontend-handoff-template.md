# Frontend Handoff: <Area Name>

- **Generated:** YYYY-MM-DD
- **Status:** Final — verified against backend implementation/verify-backend · `<commit>` | Draft — APIs unverified
- **Backend sources (for traceability only):** `docs/understanding/<area>.md`, `docs/plans/<plan>.md`
- **Backend commit:** `<hash>` · **Backend verification:** `<verify-backend report / date>`
- **Intended frontend path after paste:** `docs/handoffs/<area>-frontend.md`

> This document is self-contained: the frontend repo does not have the backend code or docs. Everything needed by the web frontend track (`understand-frontend` small grill and `plan-ui`) or the Android React Native track (`understand-mobile` small grill and `plan-mobile-ui`) is here.

## 1. What this change is

One paragraph in business/user terms: the problem and the outcome the UI must support.

## 2. Business context & final operational flow

1. [Actor / trigger] → [action / business state] → [handoff to next stage]
2. ...
- **Physical & commercial handoffs:** who hands what to whom, identification/separation (bag tags, photos, counts), fungible vs. non-fungible, evidence captured
- **Commercial / document boundary:** shared vs. separate annexure/invoice/billing cycle, if relevant

## 3. Business vocabulary

| Term | Meaning for the UI |
|---|---|
| ... | ... |

## 4. Actors, roles & permissions

| Role | Backend-authoritative capabilities (permissions/role checks) | Notes for screen-level visibility (frontend small grill) |
|---|---|---|
| ... | ... | ... |

## 5. Statuses, enums & labels

| Field | Values returned by API | Business label / meaning | Notes |
|---|---|---|---|
| ... | ... | ... | e.g., derived flags such as `overdue`, credit pending |

- **Allowed transitions:** ...
- **Derived/computed values:** ... (e.g., overdue derived when promise passed and not delivered)

## 6. Business rules, validations & exceptions

| Rule / constraint | Applies to | Backend behavior / error | Frontend-relevant consequence |
|---|---|---|---|
| ... | ... | ... | ... |

## 7. Business decisions (from understand + plan)

| # | Decision | Status (Settled / Deferred) | Source |
|---|---|---|---|
| D1 | ... | Settled | brief Q2 / plan TD3 |

## 8. Existing module impact

| Module / screen | Backend module changed? | Frontend change expected | What users see / do there | Notes |
|---|---|---|---|---|
| ... (e.g., Trips, Wash Requests, Warehouse Jobs, Billing) | Yes/No | Changes in module / display-only / untouched / deferred | ... | ... |

## 9. API contract

### 9.1 Conventions

- **Base path:** `/...`
- **Auth / request context:** headers/scope the frontend must send (e.g., company, warehouse/dcid, route) — no secret values
- **Content types:** JSON / multipart form-data
- **Pagination / list envelope:** shape of list responses (`[]` vs `{ content, totalElements, ... }`)
- **Dates/times:** format, timezone, null behavior
- **IDs:** types (string/number), nullability

### 9.2 Endpoint summary

| # | Method | Path | Purpose | Auth / roles | Status |
|---|---|---|---|---|---|
| 1 | `GET` | `/...` | ... | ... | Implemented / Deferred |

### 9.3 Endpoint details

#### 1. `GET /...` — <business purpose>

- **Auth / roles:** ...
- **Path params:** ...
- **Query params:** name | type | required | default | allowed values | notes
- **Request body:** *(if any)*

| Field | Type | Required | Validation / constraints | Example |
|---|---|---|---|---|
| ... | string | Yes | ... | ... |

- **Response `200`:**

| Field | Type | Description | Example |
|---|---|---|---|
| ... | ... | ... | ... |

- **Example response:**

```json
{
  "...": "..."
}
```

- **Errors:**

| HTTP | Code / shape | When it occurs | Frontend-relevant message / action |
|---|---|---|---|
| 400 | ... | ... | ... |

*(repeat for every endpoint)*

### 9.4 Deferred / not-implemented / missing endpoints

| Intended action | Endpoint (if planned) | Status | Notes for frontend |
|---|---|---|---|
| ... | ... | Deferred / Missing | Do not build against it until provided; log as blocker |

### 9.5 File upload / download & realtime *(if applicable)*

- Upload: endpoint, multipart field name, accepted types/limits, returned URL/metadata
- Realtime/socket/polling: event names, payload shape

## 10. Sample data & state examples *(synthetic data only)*

- Happy path example(s)
- Empty state example
- Error/partial-state example

## 11. Backend deviations & known limitations

- Differences between plan and implemented behavior (from plan `## Deviations` / verify-backend)
- Known limitations, unimplemented items, or backend assumptions the UI must handle

## 12. Open questions for the frontend small grill (UI-only)

Leave unanswered here — `understand-frontend` / `plan-ui` (web) or `understand-mobile` / `plan-mobile-ui` (Android React Native) settles these:

- Screen entry points and navigation placement (web sidebar/route; mobile stack screen, tab, bottom sheet, deep link), layout/information hierarchy
- Screen-level role visibility, hidden/disabled actions, confirmation dialogs
- Loading/empty/error/no-network/no-permission/OS permission denied/validation/submitting copy and states
- Approved design assets? If none, visual mockup must be approved before frontend code
- Any existing-module UI change not already fixed by the backend contract
- For mobile only where not settled by the backend: device/runtime-permission expectations, offline/retry behavior, and hardware back behavior the UI must expose

## 13. Frontend workflow (after paste)

1. Paste this file into the frontend repo at `docs/handoffs/<area>-frontend.md`.
2. Run the target track's discovery in handoff / small-grill mode → `docs/understanding/<area>-ui.md` (web) or `docs/understanding/<area>-mobile.md` (mobile).
3. Run `plan-ui` (web mock HTML + UI plan) or `plan-mobile-ui` (mobile phone-frame mockup + UI plan).
4. Run `implement` → `verify-frontend` (web) or `verify-mobile` (Android React Native).
