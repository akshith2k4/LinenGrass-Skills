# Mobile Design & UX Checklist (Android / React Native)

Reference guide for `plan-mobile-ui` (loaded via `skills/plan-mobile-ui/SKILL.md`). Use it twice:

1. **Audit mode:** while observing the running Android app on an emulator/device (Phase 3) to record existing design patterns and prioritized UX/design gaps on touched/adjacent screens.
2. **Design mode:** while producing the per-screen design proposal (Phase 5) for the new/changed mobile UI.

All findings/design decisions go into the plan's Design spec and Scope split (feature changes / included improvements / deliberately deferred). Do not silently fix unrelated UX debt.

---

## 1. Audit Checklist: Current & Adjacent UI (Android evidence)

Use this while walking the flow on the device in `plan-mobile-ui`. Cite the screen/sheet and evidence (screenshot, UI dump, logcat, device) for every finding, and prioritize findings as **P1** (blocks task comprehension/safety or breaks flow), **P2** (should fix in scope), **P3** (optional/deferred).

### Visual hierarchy & layout
- [ ] Primary action is visually clear, reachable one-handed, and placed where neighboring screens/sheets place it; secondary and destructive actions are distinguishable.
- [ ] Screen structure matches established app patterns: header/title, content blocks, cards/lists, bottom sheet, dialog, sticky footer/CTA.
- [ ] Spacing/alignment/density is consistent with neighboring screens; no clipped, overlapping, or hidden controls, including behind the keyboard or system bars.
- [ ] Long content (forms, lists, audit trails) scrolls cleanly without losing context or action access.

### Design system & tokens
- [ ] Colors/typography/spacing use `constants/Colors.ts` / `theme.ts`, `constants/brand-colors.ts`, the Paper theme, and existing StyleSheet patterns rather than one-off hex values.
- [ ] Badges, buttons, inputs, cards, icons, and dialogs follow existing Paper/shared component variants and styles.
- [ ] Motion uses existing `constants/motion.ts` / `constants/timing.ts` conventions; haptics follow existing patterns; no new tokens/styles without an approved reuse-gate row.

### Consistency & reused patterns
- [ ] List/detail/form/sheet layouts mirror adjacent feature screens (for example the existing issue sheet flow: `BottomSheetWrapper`, `ImageUploader`, `QuantityInput`, `ProductSelector`, `AppButton`).
- [ ] Navigation entry placement/order in the stack or tabs follows existing conventions; title matches the entry label; back behavior is consistent.
- [ ] Loading/empty/error/offline/permission states reuse existing patterns or a gated reusable state component.
- [ ] Terminology/copy is consistent with the business vocabulary and neighboring screens.

### States coverage
- [ ] **Loading:** initial load and refetch/submit states are clear (spinner/skeleton/disabled controls), not a blank screen or frozen UI.
- [ ] **Empty:** clear explanation plus next action where appropriate; role-permitted action offered.
- [ ] **Error:** network/API/validation errors are shown with actionable wording; no swallowed errors or silent failures; retry/recovery path where patterns allow.
- [ ] **Offline / no network:** clear feedback, draft safety where required, retry path, and no duplicate submissions.
- [ ] **OS permission denied / blocked:** rationale before request where relevant, clear denial guidance, Open settings path, and any fallback (for example gallery picker) preserved.
- [ ] **No-permission / role-hidden:** hidden/disabled/read-only actions match role rules; unauthorized attempts show clear feedback or are unavailable.
- [ ] **Validation:** required fields/labels, inline errors, error association, server-error mapping, submit blocked until valid.
- [ ] **Submitting/disabled:** pending state prevents duplicate submission and communicates progress.
- [ ] **Success/confirmation:** snackbar/toast/state change makes success visible; destructive/irreversible actions require confirmation with clear consequences.
- [ ] **Partial/missing data:** missing optional data displays gracefully without blocking the flow where business rules allow.

### Interaction & feedback
- [ ] Buttons/labels state the action clearly; icons have accessible names where meaning is not obvious.
- [ ] Bottom sheets open/close/reset correctly; unsaved data/confirm-close behavior matches neighboring patterns; snap points behave sensibly.
- [ ] Android hardware back follows the confirmed flow (closes sheet, returns to previous screen, or asks to discard dirty input).
- [ ] Keyboard type matches input (number/quantity, phone, email, OTP); keyboard does not cover the active field or primary CTA.
- [ ] Feedback appears near the action or via existing snackbar/toast/haptic pattern; failures are never silent.
- [ ] Destructive/locked/read-only states are visually obvious and follow existing patterns.

### Accessibility (Android / TalkBack)
- [ ] Inputs/controls have associated labels; icon buttons/actions have accessible names (`accessibilityLabel`, `accessibilityRole`).
- [ ] Touch targets are at least 48dp; adjacent targets are not cramped.
- [ ] Reading/focus order is sensible for TalkBack; focus moves sensibly on sheet/dialog open/close and is not lost on update.
- [ ] Status/errors are not communicated by color alone (labels/icons/text).
- [ ] Color contrast follows theme tokens; text remains readable with Android font scaling enabled.
- [ ] Custom pressables prefer Paper/shared components or expose proper roles and states.

### Device & platform reality
- [ ] Safe areas (status bar, notch, navigation bar/gesture area) are respected; edge-to-edge config in `app.config.js` does not clip content.
- [ ] Small screens and large font sizes do not clip content or hide actions; layout behaves intentionally on tablets/landscape if supported.
- [ ] Camera and media permission flows are handled at the point of user action, with denial and permanent-denial recovery.
- [ ] App background/resume and restart behavior is considered where the flow depends on it (for example session or draft state).
- [ ] Expo Go vs dev build constraints are respected (native module or config changes need a dev build).

### Forms & data entry
- [ ] Required/optional indicators, defaults, placeholders vs. labels, helper text, units, and formatting match existing patterns.
- [ ] Number/quantity/date inputs enforce constraints appropriately (min/max, date windows, timezone/date boundary handling); photo upload limits and removal are clear.
- [ ] Disabled/read-only fields are clearly distinguished; auto-filled vs. manual-entry behavior is explicit.
- [ ] Unsaved-changes/close behavior and validation timing (blur/submit/change) match neighboring screens.

### Copy, terminology & performance perception
- [ ] Labels/statuses/actions use business vocabulary; raw enum/code names are not shown where a label mapping pattern exists.
- [ ] Messages (empty/error/confirmation/helper) are concise, actionable, and consistent in tone/casing.
- [ ] Transitions/animations use existing motion constants and do not delay perceived actions; no unnecessary blocking spinners.
- [ ] Logcat (ReactNativeJS / AndroidRuntime) and Metro logs show no new errors or warnings from the changed flow.

---

## 2. Design Spec Template (per screen / surface)

Produce this in the `plan-mobile-ui` plan document for every affected screen, bottom sheet, dialog, or shared component surface.

```markdown
### Screen: <product/screen name>
- **Route / placement:** `app/<file>.tsx` stack screen / tab / bottom sheet opened from <screen> (or "no new route, existing screen at ...")
- **Pipeline / sub-pipeline stage:** <from understanding brief>
- **Purpose:** <one sentence>
- **Roles & visibility:** <role: allowed actions; hidden/disabled/read-only; permission source (API permissions vs display fallback)>
- **Entry / exit / handoff:** <how users arrive, what next screen/sheet/handoff occurs, cancel/back path, Android hardware back behavior>

#### Layout (phone-frame wireframe)
<ASCII sketch or structured block description: header, content blocks, form fields, list, bottom sheet or screen, sticky CTA, keyboard behavior>

#### Component map
| Element | Component (reuse / extend / new) | Path or gate row | Notes (props/variant/callback) |
|---|---|---|---|
| ... | ... | ... | ... |

#### Design tokens & styling
- Colors/typography/spacing/motion from `constants/Colors.ts` / `theme.ts`, `constants/brand-colors.ts`, Paper theme, existing StyleSheet patterns (no hardcoded one-off values when tokens exist)

#### States
| State | Display / layout | Copy / message | Actions available | How derived / verified |
|---|---|---|---|---|
| Loading (initial/refetch) | ... | ... | ... | ... |
| Empty | ... | ... | ... | ... |
| Error (network/API) | ... | ... | ... | ... |
| Offline / no network | ... | ... | ... | ... |
| No permission / role-hidden | ... | ... | ... | ... |
| OS permission denied / blocked | ... | ... | ... | ... |
| Validation error | ... | ... | ... | ... |
| Submitting / disabled | ... | ... | ... | ... |
| Success / confirmation | ... | ... | ... | ... |
| Partial / missing data | ... | ... | ... | ... |

#### Fields & validation
| Field | Label | Type / control | Required | Default | Validation / constraints | Error message | Notes |
|---|---|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... | ... |

#### Interaction & feedback
- <sheet open/close/reset, snap points, confirmations, snackbar/toast, haptics, keyboard type/avoidance, Android back, deep links>

#### Device behavior
- <safe areas, font scaling, small/large screen, orientation, background/resume/restart, offline assumptions>

#### Accessibility
- <accessibilityLabel/role, TalkBack reading/focus order, 48dp touch targets, contrast/color-not-only, error association, font scaling>

#### Copy & terminology
- <labels, statuses, messages, empty/error/permission/confirmation copy aligned with business vocabulary>

#### Data & permissions source
- <API module/repository/hook, cache/invalidation, form state owner, derived helpers, permission source (API vs OS), mock/fixture if approved>
```

---

## 3. Linengrass App Design Reference (verify before citing)

These are examples of existing patterns to inspect in `linengrass-app` during `plan-mobile-ui`. Confirm current paths/props before referencing them in a plan.

| Area | Existing pattern / location |
|---|---|
| Theme / tokens | `constants/Colors.ts` / `theme.ts` (light/dark `Colors`, `Fonts`), `constants/brand-colors.ts` (`BRAND_BLUE #3855e6`, tint, soft), `constants/motion.ts` (`rootStackMotion`, `tabMotion`), `constants/timing.ts` |
| Shell / navigation | `app/_layout.tsx` (GestureHandlerRootView, SafeAreaProvider, PaperProvider, BottomSheetModalProvider, root Stack); `app/(tabs)/_layout.tsx` (Home + Explore tabs, safe-area tab bar, `HapticTab`); `app.config.js` (scheme `linengrassapp`, portrait, edge-to-edge, New Architecture) |
| Shared components | `components/` (`BottomSheetWrapper`, `AppButton`, `PrimaryActionButton`, `AppTextField`, `OtpInput`, `ImagePreview`, `DataTableSection`, `Badge`, `LoadingScreen`, `LoadingSpinner`, `LoaderOverlay`, `ThemedText`, `ThemedView`, `HapticTab`, `ParallaxScrollView`), `components/ui/` (`collapsible.tsx`, `icon-symbol.tsx`) |
| Feature patterns | `features/issues/` (`issue-creation-bottom-sheet.tsx`, `issue-form.tsx`, `image-uploader.tsx`, `product-selector.tsx`, `quantity-input.tsx`, `issue-card.tsx`, `order-issues-strip.tsx`, `help-support-empty-state.tsx`; hooks `use-issue-form.ts`, `use-order-issues.ts`) |
| Data / API conventions | `api/client.ts` (base URL, session headers, redaction), domain modules `api/orders.ts`, `api/issues.ts`, `api/inventory.ts`, `api/products.ts`, `api/auth.ts`; repositories/cache `lib/OrderRepository.ts`; data hooks `hooks/useOrderDetails.ts`, `features/issues/hooks/use-order-issues.ts` |
| State / storage | `store/` (Zustand where used); `lib/session.ts` (AsyncStorage session keys + helpers) |
| Pure helpers / types | `lib/issues.ts`, `lib/orders.ts`, `lib/inventory.ts`, `lib/inventory-utils.ts`, `lib/product-order.ts`, `lib/phone.ts`, `lib/date-utils.ts`, `types/` |
| Permissions / media | `features/issues/components/image-uploader.tsx` (`ImagePicker.requestCameraPermissionsAsync`, denial message, haptics), `app.config.js` plugins/permissions |
| Tests | Jest via `ts-jest` (`jest.config.js`, node env) for pure logic; no component test library configured; static checks `npx tsc --noEmit`, `npm run lint`; `npm test` only if configured |

---

## 4. Design Approval Checklist

Before locking the plan:

- [ ] Every affected screen/sheet has a design spec: layout, component map, tokens, states table (including offline and OS permission states), fields/validation, interaction/feedback, device behavior, accessibility, copy, data/permission source.
- [ ] Every UI state (loading, empty, error, offline, no-permission, OS permission denied, validation, submitting, success, partial) is covered with copy and action.
- [ ] Every reused/extended/new component/token/pattern/permission has a Mobile UI Reuse & State Gate row and approval where required.
- [ ] Existing design-system patterns/tokens were verified on the Android device and in code.
- [ ] Folded UX/design audit findings are prioritized and either included in scope or explicitly deferred with rationale.
- [ ] Copy/terminology matches business vocabulary and neighboring screens.
- [ ] No purely aesthetic/unrelated changes outside scope are included.
- [ ] Android verification matrix has a case for every screen, role, state, permission, and device target in the design spec.

## Limitations

- This checklist supports mobile design planning and UX review; it is not a substitute for user research or accessibility certification.
- Visual fidelity depends on the Android emulator/device screenshot capability and the signed-in session; roles/data that cannot be observed are recorded as gaps for `verify-mobile`.
- Current scope is the Linengrass Customer App (`linengrass-app`, Expo/React Native, Android-first); other React Native apps (and iOS behavior) need their own design references before applying this checklist.
