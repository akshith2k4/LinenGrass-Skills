# Mobile Plan Document Template

Use for `docs/plans/YYYY-MM-DD-<task-slug>.md`. Keep it tight: describe what changes and where, not full implementations. Short pseudo-code or a 2-3 line snippet is allowed only where the approach would be ambiguous without it. The sections `## Phases`, `## Progress log`, `## Deviations`, `## Blocking questions`, `## Deferred / open points`, and reuse proof (`## UI & state reuse proof`) are required by `implement`.

```markdown
# [Task Name]: Mobile Implementation Plan

**Problem statement:** [1-2 sentences]  
**Mobile understanding brief:** `docs/understanding/<area>-mobile.md` (full discovery Mode B, or small grill Mode A on top of a handoff)  
**Backend frontend handoff (if backend-driven):** `<actual located handoff path>` (usually `docs/handoffs/<area>-frontend.md`): Final/Draft, backend commit `<hash>`  
**Confirmed user/UX flow:** `docs/understanding/<area>-mobile.md` -> Final User Flow (+ handoff business flow in Mode A)  
**Business/UX decisions (from understand-mobile):** [path or inline table]  
**Existing business brief (if any):** `docs/understanding/<area>.md`  
**Technical/design decisions (settled in this plan):** [inline table or section below]  
**Target app / device context:** `linengrass-app` (Expo SDK 54, React Native 0.81, Android-first); observed on <emulator/device, Android version, screen size>  
**Complexity:** Simple / Medium / Complex  
**Goal:** [one sentence, expanded under Success criteria]  
**Mobile UI/design approach:** [2-3 sentences on the design and technical approach]  

## Confirmed user/UX flow (from understand-mobile)

[Short numbered flow summary across every relevant pipeline/sub-pipeline stage: users/roles -> trigger -> step-by-step journey -> Android states (permission denied, offline, back, restart) -> exceptions -> physical & commercial handoffs/document boundary; mark In Scope / Deferred, or link the brief's Final User Flow.]

## Business/UX decisions carried from understand-mobile

| # | Decision | Source | Status |
|---|---|---|---|
| UD1 | ... | User answer to Q2 | Settled |
| UD2 | ... | Recommended, accepted | Settled |

## Technical/design decisions settled in this plan

| # | Decision | Evidence / gate row | Source |
|---|---|---|---|
| TD1 | ... | ... | Developer-approved / audit+device-grounded |

## Existing module impact (from brief)

| Existing module / screen | Brief classification | Plan classification | What changes there | Alignment (match / narrowing approved by developer) | Owner | Android check IDs |
|---|---|---|---|---|---|---|
| ... | changes in module / display-only / untouched / deferred | ... | ... | ... | ... | ... |

## Design & visual approval

- **Approved design assets:** [Figma link / design docs / none]
- **Mockup-first:** [Yes: Phase 0 artifact `docs/mockups/<slug>.html`, approved before Phase 1 / No: code-only approved by developer]
- **Review sign-off:** [date / pending: approval required before code phases]

## Out of scope

- ...

## Success criteria (Definition of Done)

**Plan ready to implement when:**
- [ ] All required inputs are recorded with their sources
- [ ] Android UI flow observation is recorded with device evidence (or approved code-only fallback documented)
- [ ] Design spec is complete for every affected screen/sheet (layout, components, tokens, states including permission/offline, fields/validation, interaction, device behavior, accessibility, copy, data/permission source)
- [ ] Every task has exact paths, TC IDs, and a verification step
- [ ] Every task belongs to exactly one phase, and every phase is session-sized
- [ ] Every AC names the check that proves it
- [ ] UI & state reuse proof is complete: every new screen/route/shared component/pattern/token/permission/native module/dependency has gate evidence and a three-way reuse decision
- [ ] Screen & Route Impact Map is complete for every affected screen/surface
- [ ] Every existing-module touchpoint from the brief is classified in `## Existing module impact` matching the brief (no confirmed-flow touchpoint silently only in Out of scope or narrowed without developer approval)
- [ ] Design assets checked; `## Design & visual approval` records mockup-first / Phase 0 approval gate before code phases when required
- [ ] Confirmed user/UX flow and all major design/technical changes are approved by the developer
- [ ] Developer sign-off is recorded and `## Blocking questions` is empty

**Change successful when:**

| ID | Criterion | Verified by |
|---|---|---|
| AC-1 | [observable, binary outcome] | `command` / Android check -> expected result |

All AC are met, all TC and Android verification cases pass, verification commands are green, out-of-scope is untouched, and there are no regressions. If a criterion fails, change the code; never the criterion.

## Engineering & design

- **Android flow observation:**
  - Device/emulator, Android version, screen size/density, app build/dev client, role/session used
  - Screens/sheets walked, states observed (loading/empty/error/offline/permission denied), screenshots/UI dump/logcat evidence (path or summary)
  - Gaps/roles not observable and how they are handled

- **Screen & Route Impact Map:**

| Screen / sheet / route | Current responsibility | Existing components / hooks / repositories | Surfaces affected | Change needed | Cross-feature dependency | Consistency / migration note |
|---|---|---|---|---|---|---|
| ... | ... | ... | route/shell, screen, feature components, shared components, hook, API, repository, state/store, constants/theme | ... | ... | ... |

- **Mobile UI design spec (per screen):**
  - Route/placement, purpose, pipeline/sub-pipeline stage, roles & visibility, entry/exit/handoff, Android hardware back behavior
  - Layout (phone-frame wireframe blocks or ASCII sketch)
  - Component map: element | reused/extended/new component + path/gate row | props/variant/callback notes
  - Design tokens & styling: colors/typography/spacing/motion from `constants/Colors.ts` / `theme.ts`, `constants/brand-colors.ts`, Paper theme, StyleSheet patterns
  - States table: loading (initial/refetch), empty, error, offline/no network, no-permission, OS permission denied/blocked, validation, submitting/disabled, success/confirmation, partial/missing data. Display, copy, actions, derivation/verification
  - Fields & validation table: field | label | control/type | required | default | validation/constraints | error message | notes
  - Interaction & feedback: bottom sheet open/close/reset/snap points, confirmations, snackbar/toast, haptics, keyboard type/avoidance, Android back, deep links
  - Device behavior: safe areas, font scaling, small/large screens, orientation, background/resume/restart, offline assumptions
  - Accessibility: accessibilityLabel/role, TalkBack reading/focus order, 48dp touch targets, contrast/color-not-only, error association, font scaling
  - Copy & terminology
  - Folded UX/design audit findings (P1/P2/P3) with included vs deferred decision

- **State & data flow:** [repository cache/hooks, screen/local state, Zustand stores, AsyncStorage/session, form state, derived helpers, business permission source (API authoritative vs display-only) and OS runtime permission flow]
- **API contract & mock decision:** [existing API module functions/endpoints/fields, repository/hook behavior, missing contract blockers, approved mock/fixture + contract/cleanup, error shapes]
- **Platform changes:** [runtime permissions, Expo config/app config changes, native modules, dev build rebuild requirements, or "None"]
- **Scope split:**
  - *Feature changes:* [changes required for the feature]
  - *Included improvements:* [small improvements in scope, or "None"]
  - *Deliberately deferred:* [existing UX/design/architecture issues intentionally left unchanged]
- **Consequential decisions for approval:** [alternatives/trade-offs/recommendation, or "None"]

## UI & state reuse proof

> Required. Summarize the completed **Mobile UI Reuse & State Gate** (see `references/mobile-ui-reuse-and-state-gate.md`) and link any supporting gate artifact. Missing or empty proof blocks implementation.

- **UI reality map:** [Android-observed screens/sheets, device/emulator + Android version, roles, states, handoffs, physical/commercial boundary]
- **Android evidence:** [screens walked + screenshot/UI dump/logcat path or summary]
- **Gate artifact:** [path/section or "included below"]

| UI/state need | Existing candidate(s) checked (theme/Paper, shared/feature component, route/screen, hook, API, repository/helper, store/state) | Usage/call-site count (`grep` `file:line`) | 3-pattern check (Pass/Fail) | Three-way decision (Extend / Small change / New) | Evidence / why reuse failed |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

- **Routes/navigation seams:** [existing screens/tabs/sheets/deep links checked; any new route/screen/sheet + proof]
- **APIs / repositories / hooks (provider language):** [existing API module functions/repositories/hooks reused or extended; missing contract blockers/approved mock]
- **Shared component APIs (provider language):** [generic props/variants/callbacks; confirm no caller feature leakage]
- **State ownership:** [single owner per state; repository+hook server state, screen/form/route state, Zustand stores, AsyncStorage/session; where derived values are computed]
- **Reusable UI states:** [loading/empty/error/offline/no-permission/permission-denied/validation/submitting/success components/patterns reused or new gate row]
- **Permissions:** [API business permissions authoritative vs display-only fallback; Android runtime permission flow and denied/blocked recovery; backend enforcement notes/blockers]
- **Capability / future variation:** [credible related cases and reusable props/variants/config/composition, or "not applicable"]
- **Consequential decisions approved at gate:** [list or "None"]

## File map

| Action | Path | Responsibility |
|---|---|---|
| Create | ... | ... |
| Modify | ... | ... |
| Delete | ... | ... |

## Phases

> `implement` executes one phase per run and stops at the boundary. Each phase must be independently implementable, independently verifiable, and small enough to fit one agent session.

### Phase 0: Visual mockup & owner review *(only when mockup-first is approved; remove otherwise)*
**Goal:** `docs/mockups/<slug>.html` reviewed and approved: every affected screen/sheet and existing-module change is visible in phone frames.
**Tasks:** Create the self-contained mockup artifact; record review sign-off in the Progress log
**Checkpoint:** Owner/developer approval recorded -> Phase 1 may start
**Depends on:** none

### Phase 1: [Name]
**Goal:** [what is true when this phase is done]  
**Tasks:** Task 1, Task 2  
**Checkpoint:** `command` / Android check -> expected result  
**Depends on:** none

### Phase 2: [Name]
**Goal:** ...  
**Tasks:** Task 3  
**Checkpoint:** `command` / Android check -> expected result  
**Depends on:** Phase 1

## Tasks

### Task 1: [Component / Screen / Hook / Helper]
**Phase:** 1  
**Skill:** [existing skill name, or "none"]  
**Test cases:** TC-1, TC-4  
**Files:**
- Create: `exact/path`
- Modify: `exact/path:lines`
- Test: `exact/path`

- [ ] Step 1: [single action, 2-5 min]  
      Verify: `command` / Android check -> expected result  
- [ ] Step 2: ...  
- [ ] Step 3: Stage for review: `git add <files>` (commit only if the developer explicitly asks)

### Task 2: ...

## Testing strategy & Developer Sign-Off

### Test case matrix

| ID | Level | Test file / surface | Scenario / input | Expected result |
|---|---|---|---|---|
| TC-1 | Unit | `path/to/test.ts` | [input] | [expected output/state] |
| TC-2 | Repository/Hook | `path/to/test.ts` | [flow] | [expected output/state] |
| TC-3 | Edge case | `path/to/test.ts` | [boundary/error input] | [expected output/state] |
| TC-4 | Regression | `path/to/test.ts` | [existing behavior] | [unchanged] |

### Android verification matrix

| ID | Screen / sheet | Role | Device / state (emulator/device, permission, network, font scale, orientation) | Action | Expected result | Evidence method |
|---|---|---|---|---|---|---|
| UI-1 | `app/<screen>.tsx` | Customer | loaded / normal network | ... | ... | screenshot + UI dump + logcat |
| UI-2 | `<sheet>` | Customer | camera permission denied | ... | ... | screenshot |
| UI-3 | `<sheet>` | Customer | airplane mode / offline | ... | ... | screenshot + logcat |

- **Excluded:** [case: reason and manual check, or "None"]
- **Verify:** `npx tsc --noEmit`, `npm run lint`, `npm test` (if configured), developer-run dev build / `npm run android` -> `verify-mobile` live Android pass (expected: all pass)
- **Developer sign-off:** Confirmed (YYYY-MM-DD): design spec, test/Android scope, and success criteria

## Risks and rollback

| Risk | Detection | Mitigation / rollback |
|---|---|---|
| ... | ... | ... |

## Skills leveraged

| Skill | Applied to |
|---|---|
| ... | ... |

## Blocking questions

> Implementation cannot start while anything is listed here. Every entry must be resolved and removed before handoff.
- [ ] None: every dependency is settled.

## Deferred / open points (non-blocking)

> Known items deliberately left out of this plan. `implement` must execute around these and must never stop to ask about them.

| # | Item | Why it does not block | Revisit when |
|---|---|---|---|
| O1 | ... | ... | ... |

## Progress log

> Written by `implement` at the end of every run. A fresh session resumes from this table alone.

| Phase | Status | Date | Verification result |
|---|---|---|---|
| Phase 1: [Name] | not started | - | - |

## Deviations

> Appended by `implement` whenever the code differs from the plan. Never edit the plan silently.

| # | Phase | Planned | Actual | Why |
|---|---|---|---|---|
| - | - | - | - | - |
```
