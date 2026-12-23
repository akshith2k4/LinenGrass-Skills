---
name: linengrass-mobile-engineering-guidelines
description: Apply Linengrass mobile (Android, React Native, Expo) architecture, reuse, state/data, platform, UX, and testing guidelines while designing UI implementation plans. Must be consulted by plan-mobile-ui before proposing UI/design solutions, file changes, or phases.
metadata:
  author: LinenGrass
  tags:
    - mobile
    - android
    - react-native
    - architecture
    - engineering-standards
    - ui-design
---

# Linengrass Mobile Engineering Guidelines

## 1. Purpose

These guidelines define how AI should understand, design, and propose changes to the Linengrass customer mobile app (`linengrass-app`). The objective is to keep mobile UI work consistent with existing patterns, reuse shared components, repositories, and hooks before building new ones, and make implementations easier to test, review, and verify on Android.

These guidelines must be consulted whenever `plan-mobile-ui` prepares a mobile implementation plan.

**Scope (current):** Linengrass Customer App, `linengrass-app` (Expo SDK 54, React Native 0.81, React 19.1, expo-router 6, React Native Paper 5, Zustand 5 with AsyncStorage, @gorhom/bottom-sheet 5, react-native-reanimated 4 with New Architecture, expo-image-picker, TypeScript strict, Jest via ts-jest, ESLint `expo lint`, Android-first, iOS/web not verified by the mobile track). Other React Native apps get their own guidelines/references when added; do not assume these rules apply unchanged to them.

**Important:** The codebase is not uniformly conformant. Distinguish between the intended architecture and what is currently implemented. Do not assume every existing screen already follows these guidelines, and do not force unrelated legacy code to conform.

**Reference snapshot (verify paths before citing):**
- Routes: `app/_layout.tsx` (root Stack, providers: GestureHandlerRootView, SafeAreaProvider, PaperProvider, BottomSheetModalProvider), `app/(tabs)/_layout.tsx` (Home + Explore tabs), screens `app/orders.tsx`, `app/order-details.tsx`, `app/create-order.tsx`, `app/help-support.tsx`, `app/inventory-stats.tsx`, `app/profile.tsx`, `app/login.tsx`, `app/index.tsx`, `app/modal.tsx`.
- Shared components: `components/` (`bottom-sheet-wrapper.tsx`, `app-button.tsx`, `primary-action-button.tsx`, `app-text-field.tsx`, `otp-input.tsx`, `image-preview.tsx`, `data-table-section.tsx`, `badge.tsx`, `check-balance-card.tsx`, `customer-logo.tsx`, `loading-screen.tsx`, `loading-bar.tsx`, `loading-spinner.tsx`, `loader-overlay.tsx`, `themed-text.tsx`, `themed-view.tsx`, `haptic-tab.tsx`, `parallax-scroll-view.tsx`, `external-link.tsx`) and `components/ui/` (`collapsible.tsx`, `icon-symbol.tsx`, `icon-symbol.ios.tsx`).
- Feature modules: `features/<domain>/components/` and `features/<domain>/hooks/` (for example `features/issues/components/`: `issue-creation-bottom-sheet.tsx`, `issue-form.tsx`, `image-uploader.tsx`, `issue-card.tsx`, `order-issues-strip.tsx`, `product-selector.tsx`, `quantity-input.tsx`, `issue-step-header.tsx`, `help-support-empty-state.tsx`; `features/issues/hooks/`: `use-issue-form.ts`, `use-order-issues.ts`).
- Hooks: `hooks/` (`useOrderDetails.ts`, `use-color-scheme.ts`, `use-theme-color.ts`, `use-mounted-ref.ts`).
- API modules: `api/` (`client.ts`, `auth.ts`, `orders.ts`, `issues.ts`, `inventory.ts`, `products.ts`).
- Repositories and helpers: `lib/` (`OrderRepository.ts`, `session.ts`, `issues.ts`, `orders.ts`, `inventory.ts`, `inventory-utils.ts`, `product-order.ts`, `phone.ts`, `date-utils.ts`).
- State: `store/` (Zustand where used) plus persisted session via `lib/session.ts` + AsyncStorage.
- Theme and constants: `constants/theme.ts` (`Colors` light/dark, `Fonts`), `constants/brand-colors.ts` (`BRAND_BLUE #3855e6`, tint, soft), `constants/motion.ts` (`rootStackMotion`, `tabMotion`), `constants/timing.ts`, `constants/customer-assets.ts`.
- Types: `types/` (`orders.ts`, `issues.ts`, `inventory.ts`, etc.).

---

## 2. Architectural direction

The mobile app is a feature/domain-oriented Expo Router application moving gradually toward modular `features/<domain>/` folders alongside the existing domain component folders.

### 2.1 Surfaces and responsibilities

#### Routes, shell and navigation (`app/_layout.tsx`, `app/(tabs)/_layout.tsx`, screen files under `app/`)

- Own route registration (expo-router file routes), root providers (GestureHandlerRootView, SafeAreaProvider, PaperProvider, BottomSheetModalProvider), root Stack screen options and motion (`constants/motion.ts`), tab bar configuration and safe-area insets (`app/(tabs)/_layout.tsx`), deep-link scheme (`linengrassapp` in `app.config.js`), and screen titles/headers.
- Own screen-level composition: page state (filters, selected item, sheet visibility), hook/data wiring, dialogs/sheets, snackbar/feedback, loading/empty/error/offline presentation.
- Keep screens thin: delegate API/data to hooks and repositories, pure rules/mapping to `lib/` and `types/`, and reusable widgets to `components/`.
- Mirror neighboring screen patterns (for example `app/order-details.tsx`, `app/help-support.tsx`, `app/create-order.tsx`) before inventing new layout or navigation patterns.

#### Feature modules (`features/<domain>/components/`, `features/<domain>/hooks/`)

- Presentational and feature-interaction components: sheets, forms, cards, pickers, uploaders, step headers, domain summaries.
- Receive data/callbacks via props; keep local interaction state only (open/closed, active step, draft input). No direct API calls from presentational components, no duplicated business rules, no global state copies.
- Split large sheets/screens into focused subcomponents when one file mixes several distinct responsibilities (follow `features/issues/components/` as the reference).

#### Shared components (`components/`, `components/ui/`)

- Reusable, domain-agnostic building blocks: `BottomSheetWrapper`, `AppButton`, `PrimaryActionButton`, `AppTextField`, `OtpInput`, `ImagePreview`, `DataTableSection`, `Badge`, `LoadingScreen`, `LoadingBar`, `LoadingSpinner`, `LoaderOverlay`, `ThemedText`, `ThemedView`, `HapticTab`, `ParallaxScrollView`, and `components/ui/*` primitives (collapsible, icon symbol).
- **Provider-language rule:** shared components expose generic props, variants, slots, and callbacks, never feature-specific flags, feature names, or caller-specific calculations (no `if (feature == 'issues')` inside a shared widget).
- Prefer extending an existing shared component with an optional prop/variant/slot (preserving defaults for existing callers) or composing it with a thin feature wrapper before creating a parallel component.

#### Hooks (`hooks/`, `features/<domain>/hooks/`)

- Own reusable React logic and server-state orchestration: data loading, cache access through repositories, derived selectors, form state helpers, and reusable effects/subscriptions.
- Hooks call API modules and repositories; presentational components call hooks or receive callbacks. Do not fetch directly inside presentational components.
- Follow existing hook patterns (`useOrderDetails` combines repository cache reads with `api/orders` fetches and `startTransition`; `use-issue-form` owns the issue draft shape).

#### API modules (`api/`)

- All HTTP goes through `api/client.ts`: base URL resolution (`EXPO_PUBLIC_API_BASE_URL`), development host handling, auth/session headers from `lib/session.ts`, sensitive-key redaction in logs, and error handling. One domain module per backend resource (`orders.ts`, `issues.ts`, `inventory.ts`, `products.ts`, `auth.ts`).
- Document endpoints/contracts in the plan; the mobile app consumes backend contracts and never invents endpoints or fields. If a contract is missing, record a blocking question or a developer-approved mock/fixture fallback.
- Never hardcode secrets, tokens, or real personal data in code, fixtures, or logs.

#### Repositories, models, constants, utils (`lib/`, `types/`, `constants/`)

- Pure mobile business/UI rules: payload mapping, normalizers, cache ownership (`OrderRepository`), enums/labels, status transitions, date/number/phone formatting, validation helpers, transformers.
- Keep pure logic free of React Native UI imports where possible so it is unit-testable with the existing Jest/ts-jest setup.
- Reuse existing helpers/types before adding new ones; keep naming contextual and domain-specific (`issueMapper`, `orderNormalizer`), not generic (`data`, `helper`).
- Do not duplicate backend rules blindly: prefer API-provided permissions/statuses/values; where UI needs display or validation rules, centralize them in `lib/`/`constants/`/`types/` and state clearly which are display-only.

#### State and storage (`store/`, `lib/session.ts`, AsyncStorage, screen state)

- **Server state:** owned by repositories/cache + data hooks (`lib/*Repository.ts`, `hooks/`, `features/*/hooks/`), not copied into Zustand or duplicate `useState` unless an existing pattern requires it. Follow `useOrderDetails` caching conventions where the domain already has them.
- **Cross-cutting client state:** use existing Zustand stores under `store/` only when a store pattern already exists for that state. Do not introduce a new global store without approval.
- **Persisted session/auth:** `lib/session.ts` with AsyncStorage keys and existing helpers; do not add parallel storage keys or token locations.
- **Screen/local state:** sheet visibility, active step, draft inputs, filters, pagination live in the screen/feature component or its hook.
- **Form state:** existing local-state + validation helper pattern (`use-issue-form`, `lib/issues.ts`, `lib/product-order.ts`); do not add a form library without approval.
- **Derived state:** compute from props/data with pure helpers; avoid state + sync effects for derived values.

#### Theme and styling (`constants/theme.ts`, `constants/brand-colors.ts`, React Native Paper, StyleSheet)

- Use `constants/Colors.ts`/`theme.ts` light/dark colors, `constants/brand-colors.ts` brand tokens, Paper theme components, and existing `StyleSheet` patterns. Avoid hardcoded hex values when a token exists; adding a new token/theme change is a design decision requiring plan approval.
- Use existing motion constants (`constants/motion.ts`, `constants/timing.ts`) instead of ad-hoc animation timings.
- Prefer Paper and shared components over raw `TouchableOpacity`/custom controls where equivalents exist; keep touch targets at least 48dp and respect safe areas.

---

## 3. Reuse-first, provider language, and ownership

**Reuse-first three-way decision:** Before proposing any new screen/route, shared component, state pattern, design token, helper, service, repository, permission, native module, or dependency, inspect existing surfaces and complete the **Mobile UI Reuse & State Gate** (see `references/mobile-ui-reuse-and-state-gate.md`). For each need record an explicit decision:

1. **Extend existing:** the existing component/service/pattern already supports the case through props, variant, slot, config, policy flag, or hook option. Prefer this.
2. **Small change to make reusable:** no extension exists yet, but a small, safe change makes the existing capability reusable for this and credible related cases (preserving existing callers/defaults). Prefer this over a parallel copy.
3. **Build new:** allowed only when neither works; require written proof (exact `grep` usage count of closest candidate, 3-pattern small-change check, device evidence, credible future cases), and explicit developer approval for new shared components/routes/patterns/tokens/permissions/native modules/dependencies.

Extending existing shared seams is the smallest change surface. Adding a parallel feature-specific component/service/state is a larger long-term surface and requires gate proof. Do not read "minimize change surface" as "do not touch existing code; add a copy beside it."

**Provider-language rule:** Shared components, hooks, and helpers use generic UI/domain language. Do not leak caller feature names or caller-specific calculations into shared widgets/utilities. The caller passes generic data/classification and computes its own values.

**Ownership rules:**

- **Server data** is owned by repositories + data hooks; **cross-cutting client state** by existing Zustand stores; **session/auth** by `lib/session.ts` + AsyncStorage; **form state** by the screen/feature hook; **navigation/sheet state** by the route/screen; **derived display values** by pure helpers in `lib/`.
- **Business permissions vs OS permissions:** backend-provided role/permission data is authoritative when present; UI role checks are display-only fallbacks. OS permissions (camera, media, notifications) are device runtime state; plan rationale, request timing, granted/denied/blocked behavior, and recovery explicitly. Never present UI hiding as security enforcement, and never treat a granted OS permission as backend authorization.
- **Business facts vs UI:** keep domain rules/labels/enums/transitions/mappers in `lib/`, `constants/`, and `types/` (or consume API-provided values), not scattered across components.
- **Feature logic stays in the feature:** shared components stay generic; feature-specific rules live in the feature, hook, or pure helper.

---

## 4. Data fetching, forms, routing, and navigation

- **Data loading:** follow existing patterns: API module (`api/*`) -> repository/cache (`lib/*Repository`) -> hook (`hooks/` or `features/*/hooks/`). Reuse cache/normalizer behavior where the domain has it (`OrderRepository`), avoid duplicate fetches, and keep loading/error/empty state derived from the hook.
- **Errors and feedback:** render explicit loading, empty, error, offline, and permission states; show user-actionable errors (inline, snackbar, or alert matching neighboring patterns); never swallow errors or leave a blank screen. Network failures and retries must not create duplicate submissions.
- **Forms:** reuse existing input components and validation helpers; mark required fields, show field-level validation errors, keep submit disabled/pending, confirm destructive/irreversible actions, map server validation errors to fields, block duplicate submits. Use appropriate Android keyboards (`keyboardType`, `inputMode`), masks/OTP patterns (`OtpInput`), and preserve drafts on failure where the confirmed flow requires it.
- **Routing/navigation:** screens are files under `app/` registered in the root Stack (`app/_layout.tsx`) or tabs (`app/(tabs)/_layout.tsx`); add a route/tab/deep link only after the reuse gate proves an existing screen/route cannot carry the case. Prefer a bottom sheet (`BottomSheetWrapper`) for in-context tasks when neighboring flows do. Define header/title/back behavior and Android hardware back handling explicitly (dirty-form discard confirmation where needed). New routes require developer approval.
- **Role/company context:** reuse session helpers (`lib/session.ts`) and existing API headers/scoping; do not build parallel session/token storage.
- **Mocks/fallbacks:** only after explicit approval, with an isolated service/module facade or documented fixture, a clear contract in the plan, and a cleanup/deferred item if temporary.

---

## 5. Android platform, accessibility, and UX states

- **Android back and lifecycle:** plan hardware back behavior for screens and bottom sheets (close sheet, then screen; confirm discard on dirty forms if confirmed); avoid breaking screen cleanup or form state on navigation; account for app background/resume where a flow depends on it.
- **Runtime permissions:** use Expo config plugins/permissions already declared where possible. Request at the moment of user action, explain the need before/after denial, handle denied and permanently denied ("Open settings") states, and keep a fallback path (e.g., gallery when camera is denied). Adding a new permission or native module is a major platform change requiring developer approval and a dev build rebuild.
- **Offline and slow networks:** treat network loss and slow/flaky mobile networks as first-class states. Show offline/retry feedback, keep drafts safe where required, prevent duplicate submissions, and never assume connectivity.
- **Layout on device:** respect safe areas (`react-native-safe-area-context`), keyboard avoidance, small screens, long text, font scaling, and edge-to-edge enabled config. Primary actions stay reachable; no clipped or overlapping controls.
- **States are first-class:** every data-driven screen defines loading (initial/refetch), empty, error, offline, no-permission, OS permission denied, validation, submitting/disabled, success/confirmation, and partial/missing-data behavior. Prefer reusable state components/patterns already in the repo rather than one-off widgets per screen; if a new reusable state pattern is needed, gate/approve it.
- **Accessibility:** every input has an accessible label; icon-only buttons have accessible names (`accessibilityLabel`); touch targets are at least 48dp; status is not communicated by color alone; contrast follows theme tokens; TalkBack reading order is sensible; errors are associated with fields; respect font scaling. Use Paper/shared component semantics where available rather than custom pressables.
- **Confirmations and destructive actions:** destructive or irreversible actions require confirmation with clear consequence wording, disabled/pending state, and completion/failure feedback. Follow existing patterns for locked/read-only states.
- **Copy and terminology:** use repository business vocabulary (Order, Issue, Product, Inventory, Session, etc.), not raw enum/code names unless existing UI shows them via labels. Keep labels/messages consistent with neighboring screens.
- **Haptics:** reuse existing `expo-haptics` conventions where neighboring interactions already use them; do not introduce decorative haptics without reason.

---

## 6. Testing and verification

- **Unit tests (Jest/ts-jest, node env):** pure logic in `lib/` (repositories, normalizers, mappers, formatters, validation, payload builders) and API modules should have focused tests near the covered code (`*.test.ts`, following the existing config). Confirm `npm test` works; if no test script exists in the repo, name the exact command (`npx jest <path>`) or record the gap in the plan.
- **Component and E2E tests:** only if the repo already has an approved setup/pattern; do not add a new test library or dependency without approval. React Native UI behavior is verified live on Android, not simulated in jsdom.
- **Android verification matrix is first-class:** every plan enumerates an Android verification matrix (screen/sheet, role, device/state including permission and network state, action, expected result, evidence method: screenshot / UI dump / logcat / Metro log). Live verification is executed with `verify-mobile` after implementation.
- **Static checks:** `npx tsc --noEmit` and `npm run lint` (ESLint via `expo lint`). Repo-wide lint may have a pre-existing baseline; record the baseline separately and ensure changed paths do not add new errors; do not clean unrelated files opportunistically.
- **Test integrity:** never weaken/skip/delete assertions or Android checks to make a failing behavior pass; if a test/spec disagrees, stop and ask the developer.
- **Evidence hygiene:** save evidence only under a gitignored `.tmp/` folder (`.tmp/plan-mobile-ui/`, `.tmp/verify-mobile/`) and never stage/commit it; never capture secrets or real OTP/credential screens in logs.

---

## 7. Incremental architectural evolution

- Do not attempt to correct every architectural violation encountered in legacy screens/components. Do not rewrite entire screens/modules just to conform to these guidelines.
- Follow the intended architecture for new functionality and make small, safe improvements in touched scope (e.g., extract a pure mapping into `lib/`, split an oversized sheet into focused components, reuse a shared widget instead of copying).
- Preserve existing behavior unless the requirement explicitly changes it. Avoid unrelated cleanup/refactors.
- Minimize change surface while extending existing seams: fewer touched files, fewer affected flows, preserved contracts, easier independent verification, easier review, lower regression risk. Record deferred legacy violations explicitly in the plan (Scope split).
- Use the feature folder pattern (`features/<domain>/{components,hooks}`) for a new self-contained feature where it fits the direction without forcing unrelated migrations.

---

## 8. Decision-making during planning

When preparing a mobile plan, the AI must:

1. Understand these guidelines and the intended mobile architecture.
2. Observe the running Android app first, then inspect how the relevant screens/components/hooks/repositories/state are currently implemented.
3. Identify differences between current implementation and intended architecture.
4. Apply the reuse-first three-way decision and complete the **Mobile UI Reuse & State Gate** before proposing any new screen/route, shared component, state pattern, token, helper, service, permission, native module, or dependency.
5. Determine the appropriate surface/layer/component for the new functionality.
6. Prefer existing approved patterns where appropriate; consider small architectural/UX improvements within scope.
7. Avoid broad refactoring unless explicitly required; design the UI/design spec and Android verification matrix.
8. Identify significant decisions requiring developer approval.

### Decision ownership

The AI decides routine implementation details independently when guidelines and existing code give sufficient direction. Seek **explicit developer approval** (with alternatives, trade-offs, and a recommendation) when a decision:

- Introduces a new screen/route/tab/deep link, navigation placement, or layout shell change.
- Introduces a new shared component, reusable pattern, design token/theme change, new dependency/library, new native module, or new runtime permission/Expo config change.
- Changes an important shared contract (component props/API, hook/repository/API contract, cache behavior).
- Introduces a new state-management/storage approach or duplicates/relocates state ownership.
- Requires a new/changed backend API contract or a mock/fixture fallback.
- Requires significant cross-feature refactoring or conflicts with an established architecture/business decision.
- Has substantial implications for maintainability, consistency, accessibility, Android permissions, offline behavior, or future mobile evolution.

Do not ask the developer to decide routine implementation details resolvable from these guidelines and existing code.

---

## 9. Mandatory instructions for `plan-mobile-ui`

Before producing a plan, `plan-mobile-ui` must:

1. Read these guidelines in full.
2. Observe the running app on Android (emulator/device via ADB, or explicit approved code-only fallback recorded).
3. Inspect the relevant existing routes, shell/navigation, theme/tokens, shared components, feature components, hooks, API modules, repositories, state/stores, and tests.
4. Identify the affected surfaces/layers and complete the mandatory **Screen & Route Impact Map**.
5. Complete/verify the **Mobile UI Reuse & State Gate**: inspect every relevant surface, record three-way reuse decisions with exact `grep` usage counts and 3-pattern checks, check existing routes/API seams, confirm state ownership and provider-language shared components.
6. Read and fill the **Mobile Design & UX Checklist**: audit current/adjacent screens and produce the per-screen design spec (layout, components, tokens, states including permission/offline, fields/validation, interaction, device behavior, accessibility, copy, data/permission source).
7. Ensure the plan includes: design spec, file map, phases, enumerated test and Android matrices, observable ACs, risks/rollback, blocking vs deferred, progress log, deviations, and explicit approval records for consequential decisions.
8. Ensure the implementation plan minimizes unnecessary changes and regression risk while extending existing seams.

The generated plan must distinguish between:

- Changes necessary for the feature.
- Small UI/architecture improvements included in the feature.
- Broader improvements deliberately deferred.

**The implementation must follow the approved plan. Improvements outside its scope must not be introduced opportunistically during implementation.**

---

## 10. Guiding principle

Build toward the mobile architecture and design system we want, while respecting the app we have today. Prefer clear responsibilities, reusable shared components and state patterns, meaningful names, accessible and consistent Android UX, and small reviewable changes that extend existing seams rather than adding parallel feature-specific copies.

Before adding anything new, prove why existing screens, components, tokens, hooks, repositories, API modules, and state patterns cannot be extended or made reusable with a small change. If a new construct is truly required, record the evidence and get approval upfront.
