---
name: linengrass-frontend-engineering-guidelines
description: Apply Linengrass frontend architecture, reuse, state/data, UX, and testing guidelines while designing UI implementation plans. Must be consulted by plan-ui before proposing UI/design solutions, file changes, or phases.
metadata:
  author: LinenGrass
  tags:
    - frontend
    - architecture
    - engineering-standards
    - ui-design
---

# Linengrass Frontend Engineering Guidelines

## 1. Purpose

These guidelines define how AI should understand, design, and propose changes to Linengrass frontend applications. The objective is to keep UI work consistent with existing patterns, reuse shared components and state patterns before building new ones, and make implementations easier to test, review, and verify in the browser.

These guidelines must be consulted whenever `plan-ui` prepares a frontend implementation plan.

**Scope (current):** FLASH web admin — `linengrass-laundry-erp` (React 19, Vite 6, MUI v7, React Router v7, TanStack React Query v5, axios via `apiService`, formik/yup plus react-hook-form in parts of the app, Vitest/jsdom, ESLint, JS/JSX). Other frontend apps get their own guidelines/references when added; do not assume these rules apply unchanged to them.

**Important:** The current codebase has not completely transitioned to a single target structure. The AI must distinguish between the intended architecture and what is currently implemented. Do not assume every existing component/page already follows these guidelines, and do not force unrelated legacy code to conform.

---

## 2. Architectural direction

The frontend is a feature/domain-oriented React application moving gradually toward modular feature folders alongside the existing domain component folders.

### 2.1 Surfaces and responsibilities

#### Route, shell and navigation (`src/App.jsx`, `src/components/layout/`)

- Own route registration (lazy-loaded pages inside `ProtectedRoute`), auth guard/redirect, global providers (`ThemeProvider`, `LocalizationProvider`, React Query/Agent providers), layout shell, sidebar (`Sidebar.jsx`), warehouse switch (`DcidContext`/`WarehousePill`), and remount-on-warehouse-change behavior (`Layout` `outletKey`).
- Own sidebar entries/order and page-level error/loading boundaries where established.
- Do not put business workflows, forms, or data rules here.

#### Page layer (`src/components/<domain>/<X>Page.jsx` or `src/modules/<feature>/pages/`)

- Compose a screen: page state (filters/pagination/selected record), queries/mutations wiring, dialogs/drawers, snackbar/feedback, loading/empty/error presentation.
- Keep pages thin: delegate API/data to hooks/services, pure business/UI rules to models/constants/utils, and reusable widgets to shared components.
- Mirror neighboring page composition patterns (e.g., `components/discrepancies/DiscrepancyPage.jsx`, `components/trips/TripManagement.jsx`, `modules/packing/pages/PackingJobsPage.jsx`).
- **UI capture location is not ownership:** a screen may capture service type, pricing, priority, status, quantities, or permissions, but the rule/derivation must live in the owning model/helper/API contract — not be re-invented inline across pages.

#### Feature/domain components (`src/components/<domain>/` or `src/modules/<feature>/components/`)

- Presentational and feature-interaction components: filters, summaries/KPI strips, tables, drawers, dialogs, form sections, uploaders.
- Receive data/callbacks via props; keep local interaction state only (open/closed, active tab, draft input). No direct axios/api calls, no duplicated business rules, no global state copies.
- Split large dialogs/drawers/pages into focused subcomponents when one file mixes several distinct responsibilities (follow existing examples like `components/discrepancies/details/*`, `modules/packing/components/*`).

#### Shared components (`src/components/common/` and shared dashboard/table widgets)

- Reusable, domain-agnostic building blocks such as `DataTable`, `FilterPanel`, `ConfirmDialog`, `CustomDrawer`, `ImageUploadPanel`, `StatusChip`, `ConditionChip`, `TabsHeader`, `GreenButton`, table helpers (`DemoTable`/`DataRow`/`TableCell` as applicable), `MetricCard`, and existing state components (e.g., `dashboard/EmptyState`, `dashboard/ErrorState` — verify current location/capability before reuse).
- **Provider-language rule:** shared components expose generic props, variants, slots, and callbacks — never feature-specific flags, feature names, or caller-specific calculations (no `if (feature == 'discrepancies')` inside a shared widget).
- Prefer extending an existing shared component with an optional prop/variant/slot (preserving defaults for existing callers) or composing it with a thin feature wrapper before creating a parallel component.

#### Hooks (`src/hooks/use*.js`, `src/modules/<feature>/hooks/use*.js`)

- Own reusable React logic and server state: React Query `useQuery`/`useMutation`, query keys, invalidation, derived selectors, reusable effects/subscriptions.
- Keep query-key naming consistent with existing hooks (e.g., `const DISCREPANCY_QUERY_KEY = "discrepancies"`, keys like `[domain, "search", filters]`, domain invalidation on mutations).
- Hooks call services; components call hooks. Do not fetch directly inside presentational components.

#### Services / API layer (`src/services/*Service.jsx`, `src/modules/<feature>/api/*Service.jsx`, `src/services/apiService.jsx`)

- All HTTP goes through `apiService` (axios instance): base URL, `Authorization`, `X-Company-ID`, `dcId` injection via `meta: { includeDcid: true }`, auth error redirect, and `responseType: 'blob'` / `FormData` conventions.
- One domain-oriented service per backend resource/feature; normalize/map payloads through models or transformer helpers where existing patterns do.
- Document endpoints/contracts in the plan; the frontend consumes backend contracts and never invents endpoints or fields. If a contract is missing, record a blocking question or a developer-approved mock/fixture fallback.
- Existing mock-facade pattern (env flag resolver in constants + service facade switching REST/mock, e.g., discrepancy service) is acceptable only when approved in the plan and kept isolated/removable.

#### Models, constants, utils (`src/models/`, `src/constants/`, `src/utils/`)

- Pure frontend business/UI rules: enums, labels, status transitions, date windows, validation rules/sign rules, permissions fallback, payload mapping, formatters, export builders, transformers.
- Keep pure logic free of React/MUI imports so it is unit-testable with Vitest.
- Reuse existing constants/models/utils before adding helpers; keep naming contextual and domain-specific (`discrepancyService`, `statusUtils`), not generic (`data`, `helper`).
- Do not duplicate backend rules blindly: prefer API-provided permissions/statuses/resolution values; where UI needs display/validation rules, centralize them in models/constants and state clearly which are display-only.

#### State and context (`src/state/`, `src/context/`, React Query cache, URL, form state)

- **Server state:** React Query/hooks own fetched data and cache invalidation. Never copy server data into local `useState` or a duplicate store, and never refetch manually in effects when a query/hook pattern exists.
- **Cross-cutting client state:** current warehouse (`dcid`) via `useDcid()`/`state/dcidStore.js`; auth/current user via existing `localStorage` helpers/`utils/currentUser.js` patterns; do not introduce a new global state store without approval. Remember `Layout` remounts pages when warehouse changes.
- **URL/page state:** route params and page/filter state follow existing patterns; keep filters/pagination state in the page or URL where neighboring screens do.
- **Form state:** use the neighboring/existing form library pattern (formik/yup or react-hook-form where already used); keep form draft state local and validation in reusable schema/helpers.
- **Derived state:** compute from props/query data/model helpers; avoid state + sync effects for derived values.

#### Theme and styling (`src/theme.js`, MUI `sx`, existing shared style patterns)

- Use the MUI theme palette/typography/spacing/table overrides (`primary`, `secondary`, `success`, `warning`, `error`, `info`, `background`, `customGray`, `customLightBlue`, table header `primary.lighter`). Avoid hardcoded hex values when a theme token exists; adding a new token/theme override is a design decision requiring plan approval.
- Follow existing MUI component conventions (dialogs, drawers, tables, chips, snackbars/toasts) and responsive `sx` breakpoints (`xs`, `sm`, `md`); mirror neighboring pages before inventing new layout patterns.
- Reuse existing status/color utilities (`utils/statusUtils.js`, constants color maps) rather than one-off color logic.

---

## 3. Reuse-first, provider language, and ownership

**Reuse-first three-way decision:** Before proposing any new route/page, shared component, state pattern, design token, helper, service, or dependency, inspect the existing surfaces (theme/shared components, feature components, routes/nav, hooks, services, models/constants, state/context) and complete the **UI Reuse & State Gate** (see `references/ui-reuse-and-state-gate.md`). For each need record an explicit decision:

1. **Extend existing** — the existing component/service/pattern already supports the case through props, variant, slot, column config, policy flag, or hook option. Prefer this.
2. **Small change to make reusable** — no extension exists yet, but a small, safe change makes the existing capability reusable for this and credible related cases (preserving existing callers/defaults). Prefer this over a parallel copy.
3. **Build new** — allowed only when neither works; require written proof (exact `grep` usage count of closest candidate, 3-pattern small-change check, browser evidence, credible future cases), and explicit developer approval for new shared components/routes/patterns/tokens/dependencies.

Extending existing shared seams is the smallest change surface. Adding a parallel feature-specific component/service/state is a larger long-term surface and requires gate proof. Do not read "minimize change surface" as "do not touch existing code — add a copy beside it."

**Provider-language rule:** Shared module/component APIs, hooks, and helpers use their provider domain's generic language. Do not leak caller feature names or caller-specific calculations into shared widgets/services/utilities. The caller passes generic data/classification and computes its own values.

**Ownership rules:**

- **Server data** is owned by React Query/hooks; **cross-cutting client state** by existing context/stores; **form state** by the form; **URL/page state** by the page/route; **derived display values** by models/selectors. Each state has one owner — no copies or sync effects duplicating it.
- **Permissions:** API-provided `permissions` fields are authoritative when present; client role checks are display-only fallbacks. Never present UI hiding as security enforcement; note backend authorization as a dependency/blocker where relevant.
- **Business facts vs. UI:** keep domain rules/labels/enums/transitions in models/constants/utils (or consume API-provided values), not scattered across components.
- **Feature logic stays in the feature:** shared components stay generic; feature-specific rules/branches live in the feature/model/service.

---

## 4. Data fetching, forms, routing, and navigation

- **Queries:** follow existing React Query patterns — stable query keys, `keepPreviousData`/placeholder data for paginated/filtered lists where neighbors use it, `enabled` guards for conditional fetches, loading/error states from query result, mutations with `onSuccess` invalidation of the domain query key. Preserve existing retry/error conventions rather than inventing new ones.
- **Errors & feedback:** render explicit loading, empty, error, and no-permission states; show user-actionable errors (snackbar/toast/inline/alert matching neighboring patterns); never swallow errors or leave a blank screen. Error text should say what failed and what to do next where patterns allow.
- **Forms:** reuse existing libraries/validation patterns; mark required fields, show field-level validation errors, keep submit disabled/pending state, confirm destructive/irreversible actions, handle server validation errors, and prevent duplicates on submit. Follow existing date/time/units/number formatting conventions and document any timezone/date-window rule in the plan.
- **Routing/navigation:** new pages are lazy-imported and registered inside the existing protected route structure in `src/App.jsx`; add the sidebar entry in `Sidebar.jsx` in the appropriate order and update any divider indices/active-route logic. Do not add a new route/sidebar item until the reuse gate proves an existing screen/route cannot carry the case. Warehouse-scoped pages rely on existing `dcid` injection and `Layout` remount behavior — do not build parallel warehouse selectors.
- **Mocks/fallbacks:** only after explicit approval, with an isolated service facade/env flag resolver or documented fixture, a clear contract in the plan, and a cleanup/deferred item if temporary.

---

## 5. Accessibility, responsiveness, and UX states

- **States are first-class:** every data-driven screen defines loading (initial/refetch), empty, error, no-permission/role-hidden, validation, submitting/disabled, success/confirmation, and partial/missing-data behavior. Prefer reusable state components/patterns (`EmptyState`, `ErrorState`, spinners/skeletons, chips) rather than one-off widgets per page; if a new reusable state pattern is needed, gate/approve it.
- **Accessibility:** every input has an associated label; icon-only buttons have accessible names; keyboard/focus works for dialogs, drawers, menus, and custom controls; focus moves sensibly; errors are associated with fields; status is not communicated by color alone; contrast follows theme tokens; headings/landmarks are meaningful. Rely on MUI semantics where available rather than custom `div` click handlers.
- **Responsive:** the app is desktop-first back-office but must work at supported MUI breakpoints (sidebar temporary/permanent behavior, table overflow/expandable columns, dialog/drawer widths, touch targets for warehouse/tablet use). Do not hardcode fixed widths that clip content without a documented responsive rule.
- **Confirmations & destructive actions:** destructive/irreversible actions require confirmation (`ConfirmDialog`/existing pattern), clear consequence wording, disabled/pending state, and feedback on completion/failure. Follow existing patterns for read-only/locked/VOID states.
- **Copy & terminology:** use repository business vocabulary (Agreement, Order, Packing Job, Trip, Visit, Discrepancy, Wash Request, WFR, QC, Billing Cycle, etc.), not internal enum names unless existing UI shows them via labels. Keep labels/messages consistent with neighboring screens.

---

## 6. Testing and verification

- **Unit tests (Vitest/jsdom):** pure logic/models/constants/utils, service facades/mock logic, transformers/formatters/exports should have focused tests near the covered code (`*.test.js`/`*.test.jsx`, e.g., `models/Discrepancy.test.js`, `constants/discrepancies.test.js`, `utils/discrepancyDraft.test.js`). Use `npm run test:run` when configured.
- **Component tests:** only if the repo/feature already has a component-testing setup/pattern approved in the plan; do not add a new test library/dependency without approval.
- **Browser/manual verification matrix is first-class:** because most UI behavior is integration-level, every plan enumerates a browser verification matrix (route/screen, role, state/viewport, action, expected result, evidence method). Live browser verification is executed with `verify-frontend` after implementation.
- **Static checks:** `npm run build` and scoped ESLint on changed paths (`npx eslint <changed paths>`). Repo-wide lint may have a pre-existing baseline — record the baseline separately and ensure changed paths do not add new errors; do not clean unrelated files opportunistically.
- **Test integrity:** never weaken/skip/delete assertions or browser checks to make a failing behavior pass; if a test/spec disagrees, stop and ask the developer.

---

## 7. Incremental architectural evolution

- Do not attempt to correct every architectural violation encountered in legacy components/pages. Do not rewrite entire pages or modules just to conform to these guidelines.
- Follow the intended architecture for new functionality and make small, safe improvements in touched scope (e.g., extract a pure rule into a model helper, split an oversized dialog into focused components, reuse a shared widget instead of copying).
- Preserve existing behavior unless the requirement explicitly changes it. Avoid unrelated cleanup/refactors.
- Minimize change surface while extending existing seams: fewer touched files, fewer affected flows, preserved contracts, easier independent verification, easier review, lower regression risk. Record deferred legacy violations explicitly in the plan (Scope split).
- Use the modular feature folder pattern (`modules/<feature>/{api,components,hooks,models,pages}`) for a new self-contained feature where it fits the direction without forcing unrelated migrations.

---

## 8. Decision-making during planning

When preparing a frontend plan, the AI must:

1. Understand these guidelines and the intended frontend architecture.
2. Observe the running UI in the browser first, then inspect how the relevant screens/components/hooks/services/state are currently implemented.
3. Identify differences between current implementation and intended architecture.
4. Apply the reuse-first three-way decision and complete the **UI Reuse & State Gate** before proposing any new route, shared component, state pattern, token, helper, service, or dependency.
5. Determine the appropriate surface/layer/component for the new functionality.
6. Prefer existing approved patterns where appropriate; consider small architectural/UX improvements within scope.
7. Avoid broad refactoring unless explicitly required; design the UI/design spec and browser verification matrix.
8. Identify significant decisions requiring developer approval.

### Decision ownership

The AI decides routine implementation details independently when guidelines and existing code give sufficient direction. Seek **explicit developer approval** (with alternatives, trade-offs, and a recommendation) when a decision:

- Introduces a new route/page, navigation/sidebar placement, or layout shell change.
- Introduces a new shared component, reusable pattern, design token/theme change, or new dependency/library.
- Changes an important shared contract (component props/API, hook/service contract, query-key/cache behavior).
- Introduces a new state-management approach or duplicates/relocates state ownership.
- Requires a new/changed backend API contract or a mock/fixture fallback.
- Requires significant cross-feature refactoring or conflicts with an established architecture/business decision.
- Has substantial implications for maintainability, consistency, accessibility, or future frontend evolution.

Do not ask the developer to decide routine implementation details resolvable from these guidelines and existing code.

---

## 9. Mandatory instructions for `plan-ui`

Before producing a plan, `plan-ui` must:

1. Read these guidelines in full.
2. Observe the running app flow in the browser (or record explicit approved code-only fallback).
3. Inspect the relevant existing routes, shell/navigation, theme/tokens, shared components, feature components, hooks, services, models/constants/utils, state/context, and tests.
4. Identify the affected surfaces/layers and complete the mandatory **Screen & Route Impact Map**.
5. Complete/verify the **UI Reuse & State Gate**: inspect every relevant surface, record three-way reuse decisions with exact `grep` usage counts and 3-pattern checks, check existing routes/API seams, confirm state ownership and provider-language shared components.
6. Read and fill the **UI Design & UX Checklist**: audit current/adjacent screens and produce the per-screen design spec (layout, components, tokens, states, fields/validation, interaction, responsive, accessibility, copy, data/permission source).
7. Ensure the plan includes: design spec, file map, phases, enumerated test & browser matrices, observable ACs, risks/rollback, blocking vs deferred, progress log, deviations, and explicit approval records for consequential decisions.
8. Ensure the implementation plan minimizes unnecessary changes and regression risk while extending existing seams.

The generated plan must distinguish between:

- Changes necessary for the feature.
- Small UI/architecture improvements included in the feature.
- Broader improvements deliberately deferred.

**The implementation must follow the approved plan. Improvements outside its scope must not be introduced opportunistically during implementation.**

---

## 10. Guiding principle

Build toward the frontend architecture and design system we want, while respecting the app we have today. Prefer clear responsibilities, reusable shared components and state patterns, meaningful names, accessible and consistent UX, and small reviewable changes that extend existing seams rather than adding parallel feature-specific copies.

Before adding anything new, prove why existing routes, components, tokens, hooks, services, and state patterns cannot be extended or made reusable with a small change. If a new construct is truly required, record the evidence and get approval upfront.
