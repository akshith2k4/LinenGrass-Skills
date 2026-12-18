# UI Design & UX Checklist (Folded Design/UX Audit)

Reference guide for `plan-ui` (loaded via `skills/plan-ui/SKILL.md`). Use it twice:

1. **Audit mode** — while observing the running app in the browser (Phase 3) to record existing design patterns and prioritized UX/design gaps on touched/adjacent screens.
2. **Design mode** — while producing the per-screen design proposal (Phase 5) for the new/changed UI.

All findings/design decisions go into the plan's Design spec and Scope split (feature changes / included improvements / deliberately deferred). Do not silently fix unrelated UX debt.

---

## 1. Audit Checklist — Current & Adjacent UI (browser evidence)

Use this while walking the flow in `plan-ui`. Cite the screen/route and evidence for every finding, and prioritize findings as **P1** (blocks task comprehension/safety or breaks flow), **P2** (should fix in scope), **P3** (optional/deferred).

### Visual hierarchy & layout
- [ ] Primary action is visually clear and placed where neighboring pages place it; secondary/destructive actions are distinguishable.
- [ ] Page structure matches established app patterns: title/header, action bar, summary/KPI strip, filter bar, table/cards, drawer/dialog, pagination/footer.
- [ ] Spacing/alignment/density is consistent with neighboring operational screens; no clipped, overlapping, or hidden controls.
- [ ] Long content (tables, forms, drawers, audit trails) scrolls/expands cleanly without losing context or action access.

### Design system & tokens
- [ ] Colors/typography/spacing use `src/theme.js` palette/typography/table overrides and existing utilities rather than one-off hex values.
- [ ] Status/condition chips, buttons, icons, alerts, and dialogs follow existing MUI component variants/styles.
- [ ] New tokens/styles are not introduced without an approved reuse-gate row.

### Consistency & reused patterns
- [ ] List/detail/create/edit layouts mirror adjacent feature pages (e.g., `DataTable` columns/expandable rows/pagination, `FilterPanel` sticky filters, `CustomDrawer`/dialog structure, `ConfirmDialog`, snackbar/toast feedback).
- [ ] Navigation entry placement/order in sidebar follows existing conventions; route/page title matches the nav label.
- [ ] Loading/empty/error/no-permission states reuse existing patterns or a gated reusable state component.
- [ ] Terminology/copy is consistent with the business vocabulary and neighboring screens.

### States coverage
- [ ] **Loading:** initial load and refetch/submit states are clear (spinner/skeleton/disabled controls), not a blank screen or frozen UI.
- [ ] **Empty:** clear explanation plus next action where appropriate; filters/date range visible; role-permitted action offered.
- [ ] **Error:** network/API/validation errors are shown with actionable wording; no swallowed errors or silent failures; retry/recovery path where patterns allow.
- [ ] **No-permission/role-hidden:** hidden/disabled/read-only actions match role rules; unauthorized attempts show clear feedback or are unavailable.
- [ ] **Validation:** required fields/labels, inline errors, error association, server-error mapping, submit blocked until valid.
- [ ] **Submitting/disabled:** pending state prevents duplicate submission and communicates progress.
- [ ] **Success/confirmation:** snackbar/toast/state change makes success visible; destructive/irreversible actions require confirmation with clear consequences.
- [ ] **Partial/missing data:** missing optional data (e.g., expected quantity, linked record) displays gracefully without blocking the flow where business rules allow.

### Interaction & feedback
- [ ] Buttons/labels state the action clearly; icons have accessible names/tooltips where meaning is not obvious.
- [ ] Dialogs/drawers reset/close correctly; unsaved data/confirm-close behavior matches neighboring patterns.
- [ ] Keyboard navigation/focus order/tab traversal works for menus, dialogs, drawers, tables, and forms.
- [ ] Feedback appears near the action or via existing snackbar/toast pattern; failures are never silent.
- [ ] Destructive/read-only/locked states are visually obvious and follow existing patterns (e.g., VOID/closed record read-only).

### Accessibility
- [ ] Inputs/selects have associated labels; icon buttons/actions have accessible names (`aria-label`/text).
- [ ] Heading structure/landmarks are meaningful; tables have clear headers/row semantics.
- [ ] Focus is managed on dialog/drawer open/close and not lost on navigation/update.
- [ ] Status/errors are not communicated by color alone (labels/icons/text).
- [ ] Color contrast follows theme tokens; interactive/touch targets are usable on supported viewports.
- [ ] Custom clickable elements are keyboard-accessible (prefer MUI components/buttons over clickable `div`s).

### Responsive & device reality
- [ ] Desktop and narrow breakpoints behave intentionally: sidebar temporary/permanent, content not clipped, tables scroll/expand, dialogs/drawers fit.
- [ ] Warehouse/ops screen assumptions (scanning input with keyboard-wedge Enter, counts, photo upload, touch targets) are covered where relevant.
- [ ] Fixed widths/heights or inline layouts do not break at supported MUI breakpoints (`xs`, `sm`, `md`).

### Forms & data entry
- [ ] Required/optional indicators, defaults, placeholders vs. labels, helper text, units, and formatting match existing patterns.
- [ ] Number/quantity/date inputs enforce constraints appropriately (min/max, date windows, timezone/date boundary handling, scan/Enter capture where used).
- [ ] Disabled/read-only fields are clearly distinguished; auto-filled vs. manual-entry behavior is explicit.
- [ ] Unsaved-changes/close behavior and validation timing (blur/submit/change) match neighboring screens.

### Copy, terminology & performance perception
- [ ] Labels/statuses/actions use business vocabulary; raw enum/code names are not shown where a label mapping pattern exists.
- [ ] Messages (empty/error/confirmation/helper) are concise, actionable, and consistent in tone/casing.
- [ ] Filter/search changes use existing loading-preserve patterns (`keepPreviousData`/placeholder) where neighbors do; no unnecessary layout jumps or blocking spinners.
- [ ] Browser console has no new errors/warnings from the changed flow (missing keys, controlled/uncontrolled inputs, failed requests, unhandled rejections).

---

## 2. Design Spec Template (per screen / surface)

Produce this in the `plan-ui` plan document for every affected screen, route, dialog/drawer, or shared component surface.

```markdown
### Screen: <product/screen name>
- **Route / placement:** `<route>` — sidebar/menu entry, order, active state (or "no new route — existing screen at ...")
- **Pipeline / sub-pipeline stage:** <from understanding brief>
- **Purpose:** <one sentence>
- **Roles & visibility:** <role — allowed actions; hidden/disabled/read-only; permission source (API permissions vs display fallback)>
- **Entry / exit / handoff:** <how users arrive, what next screen/handoff occurs, cancel/back path>

#### Layout (wireframe-level)
<ASCII sketch or structured block description: header/title, action bar, summary/KPI strip, filter bar, tabs, table/card sections, drawer/dialog, footer/pagination>

#### Component map
| Element | Component (reuse / extend / new) | Path or gate row | Notes (props/variant/callback) |
|---|---|---|---|
| ... | ... | ... | ... |

#### Design tokens & styling
- Palette/typography/spacing/table styles from `src/theme.js` + existing pattern references (no hardcoded one-off values when tokens exist)

#### States
| State | Display / layout | Copy / message | Actions available | How derived / verified |
|---|---|---|---|---|
| Loading (initial/refetch) | ... | ... | ... | ... |
| Empty | ... | ... | ... | ... |
| Error (network/API) | ... | ... | ... | ... |
| No permission / role-hidden | ... | ... | ... | ... |
| Validation error | ... | ... | ... | ... |
| Submitting / disabled | ... | ... | ... | ... |
| Success / confirmation | ... | ... | ... | ... |
| Partial / missing data | ... | ... | ... | ... |

#### Fields & validation
| Field | Label | Type / control | Required | Default | Validation / constraints | Error message | Notes |
|---|---|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... | ... |

#### Interaction & feedback
- <dialogs/drawers open-close-reset, confirmations, snackbar/toast, keyboard/focus behavior, scan/Enter capture>

#### Responsive behavior
- <breakpoints: sidebar behavior, table overflow/columns, dialog/drawer width, touch targets>

#### Accessibility
- <labels/names, heading structure, keyboard/focus, contrast/color-not-only, error association, ARIA where needed>

#### Copy & terminology
- <labels, statuses, messages, empty/error/confirmation copy aligned with business vocabulary>

#### Data & permissions source
- <query hooks/keys, service methods/contracts, form schema, derived model helpers, permission source, mock/fixture if approved>
```

---

## 3. FLASH Design System Reference (verify before citing)

These are examples of existing patterns to inspect in `linengrass-laundry-erp` during `plan-ui`; confirm current paths/props before referencing them in a plan.

| Area | Existing pattern / location |
|---|---|
| Theme / tokens | `src/theme.js` — MUI palette (`primary` #2196f3, `secondary` #ff9800, `success` #4caf50, `warning` #ff9800, `error` #f44336, backgrounds, `customGray`, `customLightBlue`), table overrides (`primary.lighter` header), typography/spacing |
| Shell / navigation | `src/App.jsx` (lazy routes, `ProtectedRoute`, redirects), `src/components/layout/Layout.jsx` (permanent/temporary drawer, `outletKey` warehouse remount), `Sidebar.jsx` (`menuItems` flat list, avatar/logout) |
| Shared components | `src/components/common/` — `DataTable` (+ `tables/`), `FilterPanel`, `ConfirmDialog`, `CustomDrawer`, `ImageUploadPanel`, `StatusChip`, `ConditionChip`, `TabsHeader`, `GreenButton`; dashboard widgets like `MetricCard`, `EmptyState`, `ErrorState`; verify availability/current API |
| Data / API conventions | `src/services/apiService.jsx` (axios, auth/company headers, `meta.includeDcid`, 401/403 redirect), domain services in `src/services/*Service.jsx`, modular `src/modules/<feature>/api/*Service.jsx` |
| Server state | TanStack React Query hooks (`src/hooks/`, `modules/.../hooks/`); domain query key + invalidation pattern, `keepPreviousData` for filters |
| State / context | `src/context/DcidContext.jsx`, `src/state/dcidStore.js`, `utils/currentUser.js`, `localStorage` current user/token conventions |
| Models / constants / utils | `src/models/`, `src/constants/` (enums, colors, date windows), `src/utils/` (statusUtils, dateUtils, transformers, export helpers) |
| Forms | formik + yup in existing features; react-hook-form where already used — follow neighboring screen pattern |
| Tests | Vitest (`npm run test:run`), tests near code (`*.test.js`/`*.test.jsx`); repo-wide ESLint may have a pre-existing baseline — scope lint to changed paths and record baseline |

---

## 4. Design Approval Checklist

Before locking the plan:

- [ ] Every affected screen has a design spec: layout, component map, tokens, states table, fields/validation, interaction/feedback, responsive, accessibility, copy, data/permission source.
- [ ] Every UI state (loading, empty, error, no-permission, validation, submitting, success, partial) is covered with copy and action.
- [ ] Every reused/extended/new component/token/pattern has a UI Reuse & State Gate row and approval where required.
- [ ] Existing design-system patterns/tokens were verified in the browser and code.
- [ ] Folded UX/design audit findings are prioritized and either included in scope or explicitly deferred with rationale.
- [ ] Copy/terminology matches business vocabulary and neighboring screens.
- [ ] No purely aesthetic/unrelated changes outside scope are included.
- [ ] Browser verification matrix has a case for every screen, role, state, and responsive target in the design spec.

## Limitations

- This checklist supports design planning and UX review; it is not a substitute for user research or accessibility certification.
- Visual fidelity depends on the browser tool/screenshot capability and the logged-in session; roles/data that cannot be observed are recorded as gaps for `verify-frontend`.
- Current scope is FLASH web admin (`linengrass-laundry-erp`); other frontend apps (e.g., Expo mobile) need their own design references before applying this checklist.
