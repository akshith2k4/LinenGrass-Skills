# Mobile UI Reuse & State Gate

> **Mandatory gate:** Complete this before approving a mobile UI design or proposing any new screen/route/tab, shared component, reusable state pattern, theme token, hook, repository, API service, permission, native module, or dependency. It applies to every mobile feature in the same generic way. Do not tailor the gate to one feature name.

## How to use

1. Complete **Section 1: UI reality map** from the Android emulator/device walk in `plan-mobile-ui` and the `understand-mobile` brief. If anything is unclear, ask; do not assume.
2. Complete **Sections 2-4** during `plan-mobile-ui` and carry the evidence into the plan's technical/design decisions, approval gate, and `## UI & state reuse proof` section.
3. Every proposed new screen/route, shared component, reusable state pattern, token, permission, native module, or service must reference a completed row below. Missing or empty proof blocks approval.
4. Keep the language generic. Describe capabilities, patterns, and policies, not a single feature name.

---

## Section 1: UI reality map (Android-observed)

Describe what users actually see and do end to end, as observed on the running Android app (emulator or physical device) and confirmed in the understanding brief.

| Step | Actor / role | Screen / sheet / route observed | Receives (information shown) | Action / decision | Hands off / next screen | Evidence (screenshot / UI dump / logcat) | Notes |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Answer explicitly:

- **Device and session context:** device/emulator name, Android version, screen size/density (`wm size`, `wm density`), signed-in role/account, dev build vs Expo Go, Metro running. Which roles could not be observed?
- **Entry points and navigation:** Where does the flow start (tab, stack screen, header action, bottom sheet, notification, deep link)? What adjacent screens does it touch or return to? What does Android hardware back do at each step?
- **Roles and visibility:** What can each role see/do; what is hidden, read-only, disabled, or confirmation-gated? Which permissions are backend business permissions vs. Android runtime permissions?
- **Existing component/theme patterns observed:** Which shared components, Paper components, bottom sheets, lists, forms, buttons, badges, motion constants, and theme tokens does the existing UI visibly use?
- **States observed:** loading (initial/refetch), empty, error, offline/no network, no-permission, OS permission denied/blocked, validation, submitting/disabled, success/confirmation, partial/missing data. Note gaps on adjacent screens.
- **Device behavior observed:** safe areas, keyboard avoidance, font scaling, small screen, orientation, back navigation, background/resume, app restart.
- **Physical and commercial handoff evidence in the UI:** how users identify/separate items (bag tags, barcodes/RFID, photos, counts, weights, delivery challans), fungible vs. non-fungible items, evidence captured, and whether the flow feeds an invoice/annexure/billing cycle/commercial document boundary. Do not infer from IDs or DB links.
- **Exceptions and destructive flows:** cancellations, partial completion, retries, void/reopen, confirmations, audit/read-only states.
- **UX/design pain points on adjacent screens:** prioritized observations for the design spec/audit, included only if in scope.

**Open questions:** List any unanswered reality/commercial/role/state/device question as a blocking question for the developer; do not fill it with an assumption.

---

## Section 2: Existing UI/component/state inventory and three-way reuse decision

Inspect the existing mobile surfaces for **every relevant layer**, not only the first matching component. Typical surfaces include:

- Theme/tokens and Paper components (`constants/Colors.ts` / `theme.ts`, `constants/brand-colors.ts`, `constants/motion.ts`, existing StyleSheet patterns)
- Shared components (`components/`, `components/ui/`)
- Feature/domain components (`features/<domain>/components/`)
- Routes/screens/navigation (`app/_layout.tsx`, `app/(tabs)/_layout.tsx`, screen files under `app/`, deep links)
- Hooks (`hooks/`, `features/<domain>/hooks/`)
- API modules (`api/client.ts`, `api/*` modules)
- Repositories/models/constants/types (`lib/*Repository.ts`, `lib/`, `constants/`, `types/`)
- State/storage (`store/*` Zustand where used, `lib/session.ts` + AsyncStorage, screen-local state, form state)

| UI/state need | Existing candidate(s) inspected (`file:line` + device evidence) | Usage/call-site count (`grep` `file:line`) | Extension seam found (props/variant/slot/config/token/hook option/registry key)? | 3-pattern small-change check (Pass/Fail) | Decision (Extend / Small change / New) | Evidence / why |
|---|---|---|---|---|---|---|
| | | | | | | |

Apply this **three-way decision** to every need:

1. **Extend existing:** the existing component/service/pattern already supports this case through props, variant, slot, config, policy flag, hook option, or token. Prefer this.
2. **Small change to make reusable:** no extension exists yet, but a small, safe change makes the existing capability reusable for this case and credible future ones (preserving defaults for existing callers). Prefer this over a parallel copy.
3. **Build new:** allowed only when neither 1 nor 2 works **and** the row proves it using the 4-Layer Inspection Rule and 3-Pattern Small-Change Exhaustion Test below (qualitative claims without exact `grep` usage counts fail the gate). Record:
   - why extending is not safe/possible (with exact usage/call-site count and `file:line` references + device evidence),
   - why a small reusable change is not appropriate (results of all 3 small-change patterns),
   - credible future related cases considered.

Also record if the existing thing has extension capability but extending would be wrong for business/design reasons; explain the alternative rather than silently building beside it.

**4-Layer Inspection Rule (mandatory before deciding):** For every need, inspect all four surfaces before choosing `Build new`:

1. **Component/props/tokens:** existing component props, variants, slots, Paper component API, theme tokens/styles, motion constants, icon/shared visuals.
2. **Hook/repository/API method:** existing data hook, repository/cache method, API module function, payload mapping, validation helper.
3. **Shared pattern/state/store:** existing reusable state pattern/components (loading/empty/error/permission widgets, bottom sheets, confirm dialogs, uploaders, badges), existing state owner (repository/hook, Zustand store, AsyncStorage/session, form state, screen state), shared utilities/constants/types.
4. **Callers/usages:** an actual `grep` across the app source counting every usage/call site that would be affected or that enforces a suspected blocker, with `file:line` references, plus Android observation where relevant.

**3-Pattern Small-Change Exhaustion Test:** `Build new` is **prohibited** unless you prove that **none** of these three standard small reusable changes solves the need cleanly:

1. **Additive prop/variant/slot extension:** add optional prop(s)/variant/slot/children to the existing shared component while preserving defaults for existing callers (for example an optional footer or snap point on `BottomSheetWrapper`).
2. **Extend shared pattern/config/token:** extend an existing config/hook option/theme token/helper/registry option so it covers the new case and credible related cases (for example an optional flag on an existing hook or a helper in `lib/`).
3. **Compose existing pieces:** build the new UI as a thin feature wrapper/composition of existing shared components/hooks/helpers (including child components) instead of copying or forking them.

**Large Legacy Screen/Component != New Shared Component Rule:** The fact that an existing screen or component is large or messy is **never** valid proof to duplicate shared components, hooks, repositories, or state patterns. Reuse the canonical shared pieces and place feature-specific composition in a clean, focused feature component (or extract a focused subcomponent) within scope.

### New screen/route/shared component/pattern/permission/dependency approval table

Never bury proposed new shared pieces inside a general summary. Present a standalone table listing **every** proposed new shared component, reusable pattern, theme token/change, new screen/route/tab/deep link, new runtime permission, new native module/Expo config change, or new dependency alongside:

1. Closest existing component/pattern/route/service/permission in the repo,
2. Quantitative reuse diff size (exact `grep` usage/call-site count and `file:line` evidence, from the gate row),
3. Why all 3 small-change patterns (additive prop/variant/slot, extend shared pattern/config/token, compose existing pieces) failed, and
4. Explicit developer sign-off per item.

---

## Section 3: Existing seam inventory

### Routes, screens and navigation

Read the actual `app/_layout.tsx`, `app/(tabs)/_layout.tsx`, and screen files before proposing a new route/screen/tab/deep link.

| Existing screen / sheet / route file | Entry / tab / deep link | Current responsibility | Can carry new case? | Decision / why |
|---|---|---|---|---|
| | | | | |

Never propose a new screen/route/tab/deep link until this table proves the existing screens/routes and their patterns cannot be extended cleanly. Also list every existing module/screen the confirmed flow touches from the brief's `Existing module impact` table, marking `changes in module` vs. `display-only reference` vs. `reused unchanged` vs. `deferred (developer-approved)`, consistent with the brief. A flow action that happens in an existing screen cannot silently be marked untouched; include the screen change or raise it as a Blocking question.

### APIs, repositories, hooks and contracts

Read the actual API module functions, repository methods, hook signatures, cache behavior, and error shape before proposing new calls.

| Provider/service | Existing method / hook / repository function | Request/response shape / contract | Can carry new case? | Decision / why (reuse/extend/blocker) |
|---|---|---|---|---|
| | | | | |

- Mobile **never invents** backend endpoints or fields. If the existing contract cannot carry the case, ask the developer as a blocking question or get explicit approval for a documented mock/fixture fallback.
- Check existing `api/client.ts` behavior (base URL resolution, auth/session headers, error and redaction conventions, multipart uploads) so the plan reuses the established conventions.
- Check `lib/*Repository` cache/normalizer behavior so the plan reuses cache ownership and invalidation instead of creating duplicate fetches.

### Shared component APIs

| Shared component / hook / helper | Proposed/observed prop/method/variant | Uses generic provider/design-system language? | Caller feature name or caller formula leaked? | Generic provider-language alternative |
|---|---|---|---|---|
| | | | | |

**Provider-language rule:** shared components, hooks, repositories, and helpers must be named and shaped in generic UI/domain language. Do not put a caller's feature name or feature-specific calculation into a shared component/hook/repository/helper. The caller computes its own values and passes generic data/classification/callbacks.

---

## Section 4: State ownership and future variation

### State and fact ownership

| State / fact / concept | Kind (server state / screen state / form state / cross-cutting store / persisted session / derived display / UI-local) | Single owning location (repository+hook, screen, hook/form, Zustand store, AsyncStorage/session helper, pure lib helper) | Evidence it does not belong elsewhere |
|---|---|---|---|
| | | | |

Rules:

- **Single owner per state.** Server data lives in repositories + data hooks; do not copy it into Zustand or duplicate `useState` without an existing pattern reason. Screen/sheet state lives in the screen or feature hook. Cross-cutting client state, where needed, lives in the existing Zustand store pattern under `store/`. Session/auth lives in `lib/session.ts` + AsyncStorage. Derived display values come from pure helpers in `lib/`.
- **No duplicate state components:** loading, empty, error, offline, no-permission, OS permission denied, validation, submitting, success/confirmation, and partial-data presentation should reuse existing reusable components/patterns (or a gated new reusable one), not one-off widgets per screen.
- **Permissions:** distinguish backend business permissions (authoritative API-provided values; client role checks are display-only fallbacks) from Android runtime permissions (device state; plan request timing, rationale, denied/blocked recovery). Document what the UI hides/disables vs. what the backend must enforce; backend authorization gaps are release blockers where relevant.
- **Business rules/UI rules:** keep constants/enums/status mappings/validation/derivations in `lib/`, `constants/`, `types/` (or consume API-provided values) rather than embedding them in multiple components.

### Lifecycle/state representation

| UI state (loading / empty / error / offline / no-permission / OS permission denied / validation / submitting / success / disabled / destructive) | Reusable representation (existing component/pattern or new + gate row) | Single owner / how derived | How verified (Android matrix / test) |
|---|---|---|---|
| | | | |

### Capability vs. vertical and future variation

List credible, basic related use cases or UI variations that may arrive later (do not invent speculative frameworks).

| Credible related case / variation | Would supporting it require copy-pasted components or `if (feature == X)` branches? | Reusable prop/variant/config/composition to model instead |
|---|---|---|
| | | |

Rule: if a sibling case (another list screen, form sheet, uploader, summary card, permission flow) would require copy-pasted components and feature-specific branches, model a reusable capability via generic props/variants/slots/config or a shared hook/helper rather than hardcoding the first feature into shared widgets. Keep future-use-case analysis basic and credible, not speculative.

---

## Pass/fail checklist

- [ ] UI reality map complete with Android evidence: device/emulator + Android version, role/session, screens/sheets walked, states observed (permission/offline included), handoffs, physical/commercial boundary (if relevant).
- [ ] Android flow observed on the running app (or explicit developer-approved code-only fallback recorded; Expo web preview not treated as Android).
- [ ] Every relevant surface/layer was inspected (theme/tokens and Paper components, shared components, feature components, routes/navigation, hooks, API modules, repositories/helpers, Zustand/AsyncStorage state), not just the first matching component.
- [ ] Every need has a three-way reuse decision recorded: extend existing / small change to make reusable / new with proof.
- [ ] Every proposed new screen/route/tab/shared component/pattern/token/permission/native module/dependency has evidence why reuse failed: exact `grep` usage/call-site count, all 3 small-change patterns failed, credible future cases, and explicit per-item developer sign-off.
- [ ] Every route/navigation placement checked against existing screens/tabs/deep links before adding a new one.
- [ ] Every existing-module touchpoint from the brief has an explicit change/untouched/deferred decision consistent with the brief; no flow action in an existing module is silently marked untouched.
- [ ] Existing API modules/repositories/hooks/contracts checked; no invented endpoints/fields; missing-contract blockers or approved mock/fixture decisions recorded.
- [ ] Shared component/hook/repository/helper APIs speak generic provider language; no feature-specific names/branches/formulas leaked.
- [ ] Every UI state has a single owner and a reusable representation; server state is not duplicated into local state or manual fetch effects.
- [ ] Business permissions (API authoritative vs display-only) and Android runtime permissions are both explicit.
- [ ] Credible future variations were checked for reusable props/variants/config/composition.
- [ ] No gate instruction is hardcoded to one feature name.

If any item fails or is empty, stop and ask the developer / revise the design before approval.
