# UI Reuse & State Gate

> **Mandatory gate:** Complete this before approving a UI design or proposing any new route/page, shared component, reusable state pattern, design token/theme change, hook/service, or dependency. It applies to every frontend feature in the same generic way — do not tailor the gate to one feature name.

## How to use

1. Complete **Section 1 — UI reality map** from the browser walk in `plan-ui` and the `understand-frontend` brief. If anything is unclear, ask; do not assume.
2. Complete **Sections 2–4** during `plan-ui` and carry the evidence into the plan's technical/design decisions, approval gate, and `## UI & state reuse proof` section.
3. Every proposed new route, shared component, reusable state pattern, token, or service must reference a completed row below. Missing or empty proof blocks approval.
4. Keep the language generic. Describe capabilities, patterns, and policies — not a single feature name.

---

## Section 1 — UI reality map (browser-observed)

Describe what users actually see and do end to end, as observed in the running UI and confirmed in the understanding brief.

| Step | Actor / role | Screen / route observed | Receives (information shown) | Action / decision | Hands off / next screen | Evidence (screenshot / notes) | Notes |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Answer explicitly:

- **Entry points & navigation:** Where does the flow start (sidebar item, route, button/link, dialog/drawer)? What adjacent screens does it touch or return to?
- **Roles & visibility:** Which role/session was observed? What can each role see/do; what is hidden, read-only, disabled, or confirmation-gated? Which roles could not be observed?
- **Existing component/theme patterns observed:** Which shared components, layouts, tables, filters, dialogs/drawers, chips, buttons, and theme tokens does the existing UI visibly use?
- **States observed:** loading (initial/refetch), empty, error, no-permission, validation, submitting/disabled, success/confirmation, partial/missing data. Note any gaps on adjacent screens.
- **Physical & commercial handoff evidence in the UI:** how staff identify/separate items (bag tags, barcodes/RFID, photos, counts, weights, delivery challans), fungible vs. non-fungible items, evidence captured, and whether the flow feeds an invoice/annexure/billing cycle/commercial document boundary. Do not infer from IDs or DB links.
- **Exceptions & destructive flows:** cancellations, partial completion, retries, void/reopen, confirmations, audit/read-only states.
- **Responsive/device context:** viewport/device assumed (desktop back-office, warehouse screen, tablet/mobile), sidebar behavior, table overflow, dialog/drawer widths.
- **UX/design pain points on adjacent screens:** prioritized observations for the design spec/audit — included only if in scope.

**Open questions:** List any unanswered reality/commercial/role/state question as a blocking question for the developer; do not fill it with an assumption.

---

## Section 2 — Existing UI/component/state inventory & three-way reuse decision

Inspect the existing frontend surfaces for **every relevant layer** — not only the first matching component. Typical surfaces include:

- Design tokens/theme/MUI component styles (`src/theme.js`, status/color utilities)
- Shared components (`src/components/common/`, shared tables/dashboard widgets)
- Feature/domain components (`src/components/<domain>/...`, `src/modules/<feature>/components/...`)
- Routes/pages/navigation (`src/App.jsx`, `src/components/layout/Layout.jsx`, `Sidebar.jsx`)
- Hooks (`src/hooks/`, `src/modules/<feature>/hooks/`)
- Services/API (`src/services/`, `src/modules/<feature>/api/`, `apiService.jsx`)
- Models/constants/utils (`src/models/`, `src/constants/`, `src/utils/`)
- State/context (`src/context/`, `src/state/`, query cache, form state patterns)

| UI/state need | Existing candidate(s) inspected (`file:line` + browser) | Usage/call-site count (`grep` `file:line`) | Extension seam found (props/variant/slot/config/token/query key/helper)? | 3-pattern small-change check (Pass/Fail) | Decision (Extend / Small change / New) | Evidence / why |
|---|---|---|---|---|---|---|
| | | | | | | |

Apply this **three-way decision** to every need:

1. **Extend existing** — the existing component/service/pattern already supports this case through props, variant, slot, columns/config, policy flag, query option, or token. Prefer this.
2. **Small change to make reusable** — no extension exists yet, but a small, safe change makes the existing capability reusable for this case and credible future ones (preserving defaults for existing callers). Prefer this over a parallel copy.
3. **Build new** — allowed only when neither 1 nor 2 works **and** the row proves it using the 4-Layer Inspection Rule and 3-Pattern Small-Change Exhaustion Test below (qualitative claims without exact `grep` usage counts fail the gate). Record:
   - why extending is not safe/possible (with exact usage/call-site count and `file:line` references + browser evidence),
   - why a small reusable change is not appropriate (results of all 3 small-change patterns),
   - credible future related cases considered.

Also record if the existing thing has extension capability but extending would be wrong for business/design reasons — explain the alternative rather than silently building beside it.

**4-Layer Inspection Rule (mandatory before deciding):** For every need, inspect all four surfaces before choosing `Build new`:

1. **Component/props/tokens** — existing component props, variants, slots, MUI component API, theme tokens/styles, column/filter configs.
2. **Hook/service/API method** — existing query/mutation hook, service method, endpoint/DTO shape, mock facade, form/validation helpers.
3. **Shared pattern/state/context** — existing reusable state pattern/components (loading/empty/error/chips/confirm/drawer/uploader), existing state owner (React Query/context/URL/form/model), shared utilities/constants/models.
4. **Callers/usages** — an actual `grep` across `src/` counting every usage/call site that would be affected or that enforces a suspected blocker, with `file:line` references, plus browser observation where relevant.

**3-Pattern Small-Change Exhaustion Test:** `Build new` is **prohibited** unless you prove that **none** of these three standard small reusable changes solves the need cleanly:

1. **Additive prop/variant/slot extension:** add optional prop(s)/variant/slot/children to the existing shared component while preserving defaults for existing callers (e.g., an optional `minWidth` on `MetricCard`, configurable columns on `DataTable`).
2. **Extend shared pattern/config/token:** extend an existing schema/config/column/filter/hook option/theme token/page pattern so it covers the new case and credible related cases (e.g., add a status color mapping, optional filter, query-key option).
3. **Compose existing pieces:** build the new UI as a thin feature wrapper/composition of existing shared components/hooks/models/helpers (including child components) instead of copying or forking them.

**Large Legacy Page/Component ≠ New Shared Component Rule:** The fact that an existing page or component is large or messy is **never** valid proof to duplicate shared components, hooks, services, or state patterns. Reuse the canonical shared pieces and place feature-specific composition in a clean, focused feature component (or extract a focused subcomponent) within scope.

### New shared component / pattern / route approval table

Never bury proposed new shared components/patterns/routes inside a general summary. Present a standalone table listing **every** proposed new shared component, reusable pattern, design token/theme change, new route, or new dependency alongside:

1. Closest existing component/pattern/route/service in the repo,
2. Quantitative reuse diff size (exact `grep` usage/call-site count and `file:line` evidence, from the gate row),
3. Why all 3 small-change patterns (additive prop/variant/slot, extend shared pattern/config/token, compose existing pieces) failed, and
4. Explicit developer sign-off per item.

---

## Section 3 — Existing seam inventory

### Routes, pages and navigation

Read the actual routes (`src/App.jsx`), layout/sidebar entries, and page components before proposing a new route/screen.

| Existing route / screen | Page component | Sidebar / navigation entry | Layout/shell or warehouse behavior | Can carry new case? | Decision / why |
|---|---|---|---|---|---|
| | | | | | |

Never propose a new route or sidebar item until this table proves the existing screen/route and its patterns cannot be extended cleanly. Also list every existing module/screen the confirmed flow touches from the brief's `Existing module impact` table, marking `changes in module` vs `display-only reference` vs `reused unchanged` vs `deferred (developer-approved)` — consistent with the brief. A flow action that happens in an existing module (e.g., driver acts in Trips, warehouse acts in Warehouse Jobs) cannot silently be marked untouched; include the module change or raise it as a Blocking question.

### APIs, services, hooks and contracts

Read the actual existing service methods, endpoint paths, request/response field usage, hooks/query keys, and error shape before proposing new calls.

| Provider/service | Existing method / hook / query key | Request/response shape / contract | Can carry new case? | Decision / why (reuse/extend/blocker) |
|---|---|---|---|---|
| | | | | |

- Frontend **never invents** backend endpoints or fields. If the existing contract cannot carry the case, ask the developer as a blocking question or get explicit approval for a documented mock/fixture fallback.
- Check existing `apiService` behavior (auth token, `X-Company-ID`, `dcid` via `includeDcid`, blob/FormData handling) so the plan reuses the established conventions.

### Shared component APIs

| Shared component / hook / helper | Proposed/observed prop/method/variant | Uses generic provider/design-system language? | Caller feature name or caller formula leaked? | Generic provider-language alternative |
|---|---|---|---|---|
| | | | | |

**Provider-language rule:** shared components, hooks, services, and helpers must be named and shaped in generic UI/domain language. Do not put a caller's feature name or feature-specific calculation into a shared component/hook/service/helper. The caller computes its own values and passes generic data/classification/callbacks.

---

## Section 4 — State ownership & future variation

### State and fact ownership

| State / fact / concept | Kind (server state / URL-page state / form state / cross-cutting context / derived display / UI-local) | Single owning location (query key/hook, route/URL, page, form, context/store, model/helper) | Evidence it does not belong elsewhere |
|---|---|---|---|
| | | | |

Rules:

- **Single owner per state.** Server data lives in React Query/hooks and cache; do not copy it into `useState`, another store, or sync effects. Filters/pagination live in the existing URL/page pattern. Current warehouse (`dcid`) comes from `DcidContext`/`dcidStore`; auth/current user from existing helpers/storage; form state in the existing form library; derived display values computed from props/query data via model/selector helpers.
- **No duplicate state components:** loading, empty, error, no-permission, validation, submitting, success/confirmation, and partial-data presentation should reuse existing reusable components/patterns (or a gated new reusable one), not one-off widgets per page.
- **Permissions:** API-provided permissions are authoritative when present; client role checks are display-only fallbacks. Document what the UI hides/disables vs. what the backend must enforce; backend authorization gaps are release blockers where relevant.
- **Business rules/UI rules:** keep constants/enums/status mappings/validation/derivations in models/constants/utils (or consume API-provided values) rather than embedding them in multiple components.

### Lifecycle/state representation

| UI state (loading / empty / error / no-permission / validation / submitting / success / disabled / destructive) | Reusable representation (existing component/pattern or new + gate row) | Single owner / how derived | How verified (browser matrix / test) |
|---|---|---|---|
| | | | |

### Capability vs. vertical & future variation

List credible, basic related use cases or UI variations that may arrive later (do not invent speculative frameworks).

| Credible related case / variation | Would supporting it require copy-pasted components or `if (feature == X)` branches? | Reusable prop/variant/config/composition to model instead |
|---|---|---|
| | | |

Rule: if a sibling case (another list page, filter bar, drawer, uploader, KPI strip, status badge, warehouse-scoped page, role-gated action) would require copy-pasted components and feature-specific branches, model a reusable capability via generic props/variants/slots/config or a shared hook/helper rather than hardcoding the first feature into shared widgets. Keep future-use-case analysis basic and credible, not speculative.

---

## Pass/fail checklist

- [ ] UI reality map complete with browser evidence: routes/screens walked, roles observed, states observed, handoffs, physical/commercial boundary (if relevant).
- [ ] Browser flow observed in the running app (or explicit developer-approved code-only fallback recorded).
- [ ] Every relevant surface/layer was inspected (theme/tokens, shared components, feature components, routes/nav, hooks, services/API, models/constants/utils, state/context) — not just the first matching component.
- [ ] Every need has a three-way reuse decision recorded: extend existing / small change to make reusable / new with proof.
- [ ] Every proposed new shared component/pattern/route/token/dependency has evidence why reuse failed: exact `grep` usage/call-site count, all 3 small-change patterns failed, credible future cases, and explicit per-item developer sign-off.
- [ ] Every route/navigation placement checked against existing routes/sidebar before adding a new route/item
- [ ] Every existing-module touchpoint from the brief has an explicit change/untouched/deferred decision consistent with the brief; no flow action in an existing module is silently marked untouched.
- [ ] Existing API service methods/contracts checked; no invented endpoints/fields; missing-contract blockers or approved mock/fixture decisions recorded.
- [ ] Shared component/hook/service/helper APIs speak generic provider language; no feature-specific names/branches/formulas leaked.
- [ ] Every UI state has a single owner and a reusable representation; server state is not duplicated into local state or manual fetch effects.
- [ ] Permissions ownership is explicit (API authoritative vs display-only client fallback); backend enforcement gaps noted.
- [ ] Credible future variations were checked for reusable props/variants/config/composition.
- [ ] No gate instruction is hardcoded to one feature name.

If any item fails or is empty, stop and ask the developer / revise the design before approval.
