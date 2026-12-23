---
name: plan-mobile-ui
description: >-
  Use when a confirmed mobile frontend brief exists to observe the running
  Android app on an emulator or device, audit React Native (Expo)
  component/state reuse, propose mobile UI design, and write a phased
  plan. Read-only on source.
metadata:
  author: LinenGrass
  tags:
    - mobile
    - android
    - react-native
    - expo
    - ui-design
    - planning
    - reuse
---

# Plan a Linengrass Mobile Change: Android-Observed UI Design & Reuse Plan

## Purpose

Turn a confirmed mobile understanding brief (`docs/understanding/<area>-mobile.md`) into an executable Android/React Native implementation plan. `plan-mobile-ui` is the mobile **builder/engineer + UI designer** stage:

1. **Opens the running app on an Android emulator or device and observes the real flow first**: navigation, bottom sheets, layout, components, OS permission prompts, states, and adjacent screens, with device evidence.
2. Runs the mandatory **Mobile UI Reuse & State Gate** so components, states, theme tokens, hooks, repositories, API modules, and Zustand stores are reused or extended before anything new is built.
3. Proposes the **mobile UI and design**: layout, component hierarchy, device behavior, states, copy, navigation/back behavior, accessibility.
4. Asks every technical/design question upfront, gets approval for major changes, and writes a phased, resumable, file-level plan.

The plan must be specific enough that an engineer with zero context can execute it task by task, list every test and Android verification case, define observable success criteria, and trace every change to a stated problem, confirmed UX decision, or settled technical decision.

Read-only on source. Do not create, edit, delete, move, or copy source files. Do not install packages. Do not change git state. The only permitted writes are the plan document at `docs/plans/YYYY-MM-DD-<task-slug>.md`, optional device evidence under `.tmp/plan-mobile-ui/` when `.tmp/` is gitignored, and, only when mockup-first is approved, a self-contained visual mockup artifact under `docs/mockups/<slug>.html` (never under `app/`, `components/`, or `features/`).

## When to Use

- `understand-mobile` produced `docs/understanding/<area>-mobile.md` with a confirmed Final User Flow and decisions table (Mode B full discovery) or small-grill mobile UX decisions on top of a backend handoff (Mode A)
- A backend `frontend-handoff` document has been pasted somewhere in this repo (backend-driven feature; usually `docs/handoffs/<area>-frontend.md`); locate it with Grep for `# Frontend Handoff:` and treat it as the authoritative business/API contract for the plan
- A mobile feature, screen, tab, bottom sheet, form, dialog, deep link, permission flow, or navigation change needs a UI design and implementation plan
- Component/state/theme reuse, API/repository usage, or a technical approach must be settled before implementation

Do not use for: single-line styling/text edits with a known fix, exploratory spikes, backend/API-only changes, or when user/role/flow decisions are still ambiguous. Route back to `understand-mobile` first. `plan-mobile-ui` owns technical, mobile UI reuse, and visual design questions; `understand-mobile` owns business/UX questions.

## Prerequisites

- **Confirmed mobile understanding brief** at `docs/understanding/<area>-mobile.md` (Final User Flow + Roles & Visibility + decisions table, no unresolved `Blocking` business/UX decision). If missing, run `understand-mobile` first.
- **Existing business brief** at `docs/understanding/<area>.md` when present: read it as authoritative business context.
- **Android observation setup:** a running dev build of the app installed on an Android emulator or physical device reachable via `adb` (`adb devices` shows the device), the Metro/Expo dev server running, and a signed-in test session. The developer starts the dev server and signs in on the device themselves; never read `.env`, ask for credentials, or handle OTPs. If no device/emulator is reachable, stop and ask the developer to start one; code-only fallback requires explicit developer approval and must be recorded as a limitation. Expo web preview is not equivalent (no native permissions, gestures, or safe-area/back behavior) and is allowed only with explicit developer approval.
- **Reference files (read before proposing solutions):**
  - [linengrass-mobile-engineering-guidelines.md](./references/linengrass-mobile-engineering-guidelines.md)
  - [mobile-ui-reuse-and-state-gate.md](./references/mobile-ui-reuse-and-state-gate.md)
  - [mobile-design-and-ux-checklist.md](./references/mobile-design-and-ux-checklist.md)
  - [mobile-plan-template.md](./references/mobile-plan-template.md)
  - [plan-review-and-self-review.md](./references/plan-review-and-self-review.md)

## Input Contract (Gate: Do This Before Anything Else)

A plan is only as good as the context it rests on. Validate every required input; if missing, stop and say which skill to run first. Do not fill gaps with assumptions.

| Input | Where it comes from | If missing |
| :--- | :--- | :--- |
| **Problem statement** (1-2 sentences) | User, or the understanding brief | Ask for it in one sentence. Do not proceed. |
| **Mobile understanding brief** | `docs/understanding/<area>-mobile.md` (full discovery Mode B, or small-grill Mode A on top of a handoff) | Run `understand-mobile` on the target area first. |
| **Backend frontend-handoff document** *(backend-driven features)* | Typically `docs/handoffs/<area>-frontend.md`, produced by backend `frontend-handoff` and **manually pasted somewhere into this repo**; locate it by checking that path first, then **Grep the whole codebase for `# Frontend Handoff:`** (and/or Glob `**/*handoff*.md`) and pick the matching area/feature document. Record its actual located path in the plan header. If several/ambiguous, ask the developer which file. | Ask the developer to copy the handoff document from the backend repo / tell you where it was pasted (or confirm this is a mobile-only task). Never invent the API contract it should contain. |
| **Confirmed user flow & UX decisions** | `understand-mobile` output (+ handoff's business flow/decisions when Mode A): Final User Flow + Roles & Visibility + decisions table | Run `understand-mobile` first. |
| **Existing-module impact list + design/review expectation** | Understanding brief: `Existing module impact` table and `Design & review expectation` | Run `understand-mobile` first. Do not proceed on prose-only touchpoints; every existing screen/tab/sheet the flow touches must be classified. |
| **Existing business brief** *(optional)* | `docs/understanding/<area>.md` | Proceed with the `-mobile` brief; read business docs directly if needed. |
| **Explicit out-of-scope** | Problem statement or decisions table | Ask once. If still unclear but does not change what gets built, record as a deferred open point. Stop only for genuine blockers. |
| **UI & state reuse proof + design/UX spec** *(produced inside this skill)* | Completed **Mobile UI Reuse & State Gate** + design proposal + developer approval | Complete during Phases 3-5 and get approval before locking tasks in Phase 5. |
| **Android device/emulator + running app** | `adb` reachable emulator or device + installed dev build + Metro dev server + signed-in session | Stop and ask the developer to start the emulator/device, dev build, and sign in; record approved code-only fallback only if explicitly allowed. |

Record the source of each input and the handoff's **actual located path** in the plan header so the plan is auditable. When a backend frontend-handoff document exists, it is the authoritative source for business flow, rules, statuses/enums, permissions and the API contract; the `-mobile` brief is the mobile small-grill addendum on top of it. If a business/UX decision from `understand-mobile` is marked **Blocking**, stop and route back to `understand-mobile` before proceeding.

## Android Observation Tool Policy (Strict)

- **UI observation: Android emulator/device via `adb` or a connected Android MCP only.** Use screenshots (`adb exec-out screencap -p`), UI hierarchy (`adb shell uiautomator dump`), `adb logcat`, and app logs to inspect running behavior. Never substitute `curl`, ad hoc HTML scraping, or Expo web preview for seeing the running Android UI.
- **Read-only actions only during planning.** Navigate, open tabs/sheets, inspect existing records read-only. Do not create, edit, delete, or submit records or run destructive actions. Do not change OS settings (permissions, network, font scale) during planning. If a flow needs seeded data, ask the developer.
- **Zero secret exposure.** Never read `.env`, local env files, `printenv`, or ask the developer to paste credentials, tokens, OTPs, or passwords in chat. Use the developer's already signed-in app session; ask them to sign in on the device if needed.
- **Missing device or app not running:** If `adb devices` shows no device/emulator, or the dev build/dev server is not running, stop and ask the developer to start it. Code-only fallback only with explicit approval, recorded in the plan. Expo web preview only with explicit approval and a recorded limitation.
- **Restore the device.** If you inspect anything device-state dependent, leave the emulator/device as you found it (no lingering permission changes or network toggles).

## Instructions

### Phase 1: Inventory Existing Skills

Before designing tasks, find out what LinenGrass already knows how to do. Prevent the plan from re-solving problems an existing skill covers, and let each task name the skill to use at execution time.

- Use Glob to find `skills/*/SKILL.md` in the repository or installed project. Read `name` and `description` frontmatter only.
- Build a short table: Skill | Use in this plan? | Where it applies.
- Rules: only reference skills that actually exist; never invent skill names. Name a referenced skill in the relevant task as a sub-skill to use at execution time; do not invoke it during planning. If no skill fits, say so.

### Phase 2: Triage Complexity and Scope

| Tier | Scope | Plan shape |
| :--- | :--- | :--- |
| **Simple** | < 1 hour, one component/small UI change | Short plan: what changes, where, design snippet, one test/device check, one verification step. One phase. |
| **Medium** | 1 hour-1 day, several components/files | File map + numbered tasks grouped into 2-4 phases + design spec + testing/Android verification matrix |
| **Complex** | Multi-day, new screen/module, cross-feature flow | Full template, phased tasks, risks, rollback, design spec per screen. One phase per session-sized chunk. |

If the problem spans multiple independent screens/subsystems, split into separate plans (one per subsystem) and say so. Phases are mandatory for Medium and Complex plans.

### Phase 3: Observe the Running Android App (Hard Gate)

Do this **before** designing or locking tasks. The understanding brief is a product snapshot; the running app on Android and the code are the source of truth for current patterns.

#### Step 3.1: Establish the app / device context
- Determine the target app, Expo build/dev client, and how the developer runs it (local emulator, physical device over USB/Wi-Fi, dev build vs Expo Go). Note the Android version and screen size from `adb shell getprop ro.build.version.release` and `adb shell wm size` / `wm density`. Do not read `.env` or secrets.
- Confirm the emulator/device is connected (`adb devices`), the app is installed and signed in, and Metro is running. Ask the developer to start the emulator/dev server or sign in if needed (OTP login is user-driven; never ask for the code).
- Note which role/account the current session represents; record any role you cannot observe so the plan marks it for confirmation/verification.

#### Step 3.2: Walk existing and adjacent flows
Navigate the app on the device and observe, for every pipeline/sub-pipeline stage named in the understanding brief and every adjacent screen/touchpoint the change may affect:

- **Navigation and entry points:** stack screens, tab bar structure and order, headers, deep links, bottom sheets and their snap points, where the flow starts, Android hardware back and cancel/exit paths.
- **Screen layout and patterns:** header/title, primary actions, cards/lists, form fields, bottom sheets, dialogs, empty/loading/error/offline presentation, snackbar/toast/haptic feedback.
- **Components and theme in use:** which shared components, React Native Paper components, theme colors (`constants/Colors.ts`, Paper theme), motion constants, and StyleSheet patterns are visibly used (confirm in code in Phase 4).
- **Interaction and states:** input/keyboard behavior, validation, disabled/submitting states, confirmation dialogs and destructive-action protection, OS permission prompts and denied states, role/permission effects, accessibility labels/focus.
- **Device behavior:** safe areas, keyboard avoidance, font scaling, small-screen behavior, orientation, Android back handling, offline/network-loss states, app background/resume/restart as relevant.
- **Console and logs:** `adb logcat` (ReactNativeJS / AndroidRuntime) and Metro logs for visible errors, warnings, failed requests, or slow/blank states (read-only).
- **UX/design gaps on adjacent screens:** capture pain points and inconsistencies for the design proposal/audit; do not fix unrelated issues opportunistically.

#### Step 3.3: Capture evidence
- Record device/emulator used, screens/sheets walked, roles used, key screenshots, UI hierarchy notes, and logcat observations. Save screenshots under `.tmp/plan-mobile-ui/` only when `.tmp/` is confirmed gitignored; never stage/commit evidence files.
- Note anything that could not be observed (e.g., role not available, permission state requiring a fresh install, new screen does not exist yet) so the plan records the gap.

#### Step 3.4: Re-verify the understanding brief against the app
- Re-check the confirmed Final User Flow, roles, permission/offline states, and business rules against what the Android UI and code actually show. If the UI contradicts the brief or the confirmed flow is impossible, surface the contradiction and route back to `understand-mobile` (or ask the developer) before proceeding.

### Phase 4: Codebase Audit, Mobile UI/State Reuse Gate & API Contract Check

#### Step 4.1: Re-verify codebase facts
- Read the exact files and symbols the change will touch; re-verify every path/line reference. Confirm "modify" targets still exist.
- Inspect routes/navigation (`app/_layout.tsx`, `app/(tabs)/_layout.tsx`, screen files under `app/`), screens, shared components (`components/`, `components/ui/`), feature/domain components (`features/<domain>/components/`), hooks (`hooks/`, `features/<domain>/hooks/`), API modules (`api/`), repositories/cache (`lib/*Repository.ts`, `lib/`), state (`store/` Zustand stores, `lib/session.ts` + AsyncStorage), theme/constants/types (`constants/`, `types/`, `lib/`), and existing tests.
- If the repo contains iOS/web-specific files (e.g., `use-color-scheme.web.ts`), confirm the Android path and note platform branches.
- `git log --follow <file>` for files whose history explains constraints.
- Record observations with `file:line` evidence; never trust remembered line numbers.

#### Step 4.2: Read the mobile engineering guidelines
Read [linengrass-mobile-engineering-guidelines.md](./references/linengrass-mobile-engineering-guidelines.md) in full before proposing technical solutions, file-level changes, or phases. Apply its layer responsibilities, reuse-first rules, data/state patterns, Android platform rules, naming, testing, and decision ownership.

#### Step 4.3: Complete the mandatory Mobile UI Reuse & State Gate
Complete [mobile-ui-reuse-and-state-gate.md](./references/mobile-ui-reuse-and-state-gate.md):
- **UI reality map** from the Android walk: device/emulator, role, screens/sheets observed, visible actions, handoffs, permission/offline states, evidence.
- **Existing UI/component inventory and three-way reuse decision** across all surfaces (theme/tokens and Paper components, shared components, feature components, routes/navigation and deep links, hooks, API modules, repositories/models/constants, Zustand/AsyncStorage state). Record actual `grep` usage counts with `file:line` references + device evidence and the 4-layer inspection / 3-pattern small-change test results.
- **Three-way decision for every need:** extend existing / small change to make reusable / build new with proof. Any new route/screen, shared component, state pattern, theme token, permission, native module, or dependency requires proof why reuse failed and explicit developer approval.
- **Existing seams:** routes/screens/navigation table, existing API modules/repository/hook table, shared component provider-language check (no feature-specific branches/props leaked into shared components).
- **State ownership and reusable states:** single owner per state (repository cache/hooks, screen-local state, Zustand + AsyncStorage, form state, derived helpers); reusable loading/empty/error/offline/no-permission/validation/submitting states; business permissions vs OS permissions explicit.
- **Capability / future variation:** credible related cases checked for reusable props/variants/config/composition rather than copy-pasted components or `if (feature == X)` branches.

#### Step 4.4: Build the mandatory Screen & Route Impact Map
Record for every affected screen/sheet/route/surface:

| Screen / sheet / route | Current responsibility | Existing components / hooks / repositories | Surfaces affected | Change needed | Cross-feature dependency | Consistency / migration note |
|---|---|---|---|---|---|---|
| ... | ... | ... | route/shell, screen, feature components, shared components, hook, API, repository, state/store, constants/theme | ... | ... | ... |

- Include unchanged-but-affected shared components, hooks, repositories, or neighboring screens whose contract/appearance is touched.
- State whether the change respects layer boundaries and existing patterns, or is a deliberate incremental improvement with any legacy inconsistency recorded explicitly.
- Treat this map as input to the technical/design questions and the file map. Every new or changed shared seam must stay generic/provider-language.
- **Existing-module change gate:** every existing module/screen named in the brief's `Existing module impact` must appear here with an explicit classification: `changes in module` / `display-only reference` / `reused unchanged` / `deferred (developer-approved)`. The plan rows must match the brief's classification. If a flow step is executed in that module (e.g., customer reports an issue from Order Details, support handles it in Help & Support), the plan cannot mark it untouched or put it only in `## Out of scope`: either include the change (reuse gate + API contract + tests/device rows for that module) or raise a **Blocking** question and route back to `understand-mobile` / ask the developer. Any narrowing of a confirmed-flow touchpoint to display-only/no-change requires explicit developer sign-off recorded in the decisions/Deferred points, never silently in `Out of scope`.

#### Step 4.5: API contract and data-layer check
- **Locate and read the backend frontend-handoff document first** (check `docs/handoffs/<area>-frontend.md`; if not there, **Grep the whole codebase for `# Frontend Handoff:`** / Glob `**/*handoff*.md` since manual paste may put it in another folder; use the match for this area and record its actual path): its endpoints, request/response bodies, statuses/enums, permissions, error shapes and existing-module impact are the **authoritative contract** for `plan-mobile-ui`. Map every UI action/field to the documented endpoint/field; do not invent endpoints/fields and do not plan a mock-only UI when the real contract is provided.
- If a UI action needs an endpoint/field missing from the handoff (or marked Deferred/Missing), raise a **Blocking** question (ask the developer/backend to update the handoff) or propose a documented mock/fixture fallback **only** with explicit approval and a clear contract/cleanup path.
- Inspect existing API modules under `api/`, the `api/client.ts` conventions (base URL, auth/session token, headers, error shape, multipart uploads), repositories under `lib/*Repository.ts`, and hooks under `hooks/` and `features/<domain>/hooks/`. Compare them with the handoff contract.
- Frontend consumes backend contracts; **never invent a backend endpoint or field**.
- Record cache ownership/invalidation, form validation, derived display values, optimistic/retry behavior, and error presentation in the plan.

#### Step 4.6: Design assets and mockup-first check
- Check repo/docs for approved designs (Figma links, design docs, screenshots) covering every affected screen/module. Record the result in the plan.
- If the brief's `Design & review expectation` says mockup-first, or no approved design exists and the change touches UI, confirm with the developer before locking tasks: (a) approved design/link provided, (b) produce a visual mockup for review and sign-off **before** implementation (mockup-first), or (c) code-only with explicit approval.
- If mockup-first: add a **Phase 0: Visual mockup & owner review** ahead of all code phases. Produce a self-contained, offline-safe HTML mockup at `docs/mockups/<slug>.html` rendered inside phone frames, covering every affected screen, bottom sheet, and every existing-module change, using the app's observed look and patterns and annotated changed areas. Record the mockup path and the approval status/gate in the plan; implementation phases start only after that approval is recorded.

#### Step 4.7: Do not
- Trust remembered line numbers without re-reading
- Include an "audit the codebase" task in the plan; the audit happens now
- Design without completing the Screen & Route Impact Map and Mobile UI Reuse & State Gate
- Change a settled business/UX rule, flow, or scope silently; surface contradictions and route back to `understand-mobile` or ask the developer
- Put a module named as a confirmed-flow touchpoint into `## Out of scope` without explicit developer sign-off and an updated brief
- Skip the design-assets check or start code phases without the agreed visual mockup approval
- Ignore a provided frontend-handoff document (wherever it was pasted/located) or build a mock-only UI when the real backend contract is available
- Assume the manually pasted handoff is only at `docs/handoffs/`; locate it with Grep across the whole codebase and record the actual path
- Plan a new native permission, native module, Expo config change, or dependency without developer approval

### Phase 5: Design the UI, Technical Decisions & Approvals

#### Step 5.1: Design proposal (mobile UI and visual design)
Using [mobile-design-and-ux-checklist.md](./references/mobile-design-and-ux-checklist.md), produce a per-screen design spec grounded in the Android observation and existing design patterns. Each affected screen/sheet/surface must cover: purpose/flow position and roles; phone-frame layout (header, content, primary/secondary actions, bottom sheet or screen, dialogs, keyboard); component map (reused/extended with `file:line` + new with gate proof); design tokens/styling from `constants/Colors.ts`, the Paper theme, and existing patterns; full states table (loading, empty, error/network failure, offline, no-permission, OS permission denied, validation, submitting/disabled, success/confirmation, partial data) with copy/actions; fields and validation; interaction and feedback (bottom sheets, haptics, keyboard, Android hardware back, deep links); device behavior (safe areas, font scaling, small/large screens, orientation); accessibility (TalkBack labels/roles, touch target sizes, focus order, contrast, error association); copy/terminology; data/permission source; and prioritized folded UX/design audit findings (P1/P2/P3) for included vs deferred scope.

#### Step 5.2: Technical/design question and major-change gate (ask the developer)
After Phases 3-4 and the design proposal, present the complete **technical/design questionnaire upfront in one message** together with the draft approach; do not wait for answers between questions. Cover at minimum:
- **UI/design and interaction:** layout/pattern choices (new screen vs bottom sheet vs extending existing), states/copy, destructive confirmations, device behavior, accessibility decisions with multiple viable options
- **Components, states and reuse:** extend vs. small reusable change vs. new with exact `grep` counts and 3-pattern results; state ownership; capability/future variation
- **Data, API and mock:** existing API/repository/hook contract, missing contract blockers, mock/fixture approval, cache/invalidation, form validation approach
- **Architecture and boundaries:** surfaces/layers affected, shared component APIs (provider-language), navigation/stack/tab/deep-link placement, cross-feature dependencies, grounded in the Screen & Route Impact Map
- **Android platform changes:** runtime permissions, Expo config/app config changes, native modules, new dependencies, notification/offline/storage behavior, dev build rebuild requirements
- **Cross-module impact and visual scope:** confirm every existing module the flow touches (changes in module vs. display-only vs. untouched vs. deferred) matching the brief; confirm the mockup-first/approved-design decision and mockup sign-off flow. Any narrowing of a brief touchpoint or skipping the agreed mockup is a Blocking question, never a silent default
- **Technical risks, trade-offs and edge cases:** what could break, regressions, error boundaries, slow/failing APIs, permission/role gaps, offline and device constraints

For every question use four fields: **Question**, **Recommended answer** (grounded in audit/device evidence), **Why this matters**, **Depends on**. Resolve answers in one follow-up: check dependency conflicts, fill non-dependent blanks with recommendations (except any un-audited reuse/new hint, which stays **Pending audit** until gate evidence exists), capture skipped items as `Deferred`, and ask only genuinely blocked questions.

**Major-change escalation (ask the developer):** Whenever discovery/design changes any major thing (new route/screen/tab, new shared component/design pattern/theme token, new dependency/library, new native permission or Expo config/native module change, new state-management/storage approach, new API contract/mock fallback, navigation/layout change, significant cross-feature refactor, conflict with a settled business/UX decision, re-classifying a confirmed-flow touchpoint to display-only/out-of-scope, or skipping a required mockup-first review), **stop and ask the developer** with alternatives, trade-offs, and a recommendation before locking it into tasks. For any proposed new shared component/route/pattern, show the closest existing component/pattern, exact `grep` usage count, why all 3 small-change patterns failed (add prop/variant/slot; extend shared pattern/config/token; compose existing pieces), and require explicit per-item sign-off. Routine implementation details resolved from the guidelines and existing code are decided in the plan without asking.

Record every technical/design decision with status:

| Status | Meaning |
| :--- | :--- |
| **Settled** | Answered and grounded in audit/device evidence; implement exactly this |
| **Pending audit** | Reuse/architecture hint not yet proven by the Mobile UI Reuse & State Gate; must be audited and resolved before handoff |
| **Blocking** | Unanswered and implementation cannot proceed without it; plan cannot hand off while unresolved |
| **Deferred** | Deliberately out of scope for this plan; recorded as a non-blocking open point |

#### Step 5.3: File structure, data flow, alternatives, risks
- **File map first:** every file to be created/modified/deleted with a single responsibility:
  | Action | Path | Responsibility |
- **Layer/pattern alignment and evolution:** follow the mobile guidelines (routes in `app/`, shared `components/` + `components/ui/`, feature folders `features/<domain>/`, hooks, `api/` modules, `lib/` repositories/helpers, `store/` Zustand, `constants/`, `types/`); keep API calls in API modules/repositories/hooks; extend existing seams with three-way reuse decisions; make small safe improvements in touched scope, record deferred legacy issues, do not force unrelated refactors.
- **Interfaces and data flow:** component props/events, hook/repository/API signatures, cache invalidation, route params and deep links, form schemas/validation, payload mapping, error shapes, mock switch, backward compatibility.
- **Alternatives:** for Medium/Complex plans, name at least one rejected alternative and why (for any new shared component/route/pattern/permission/dependency, include the reuse/extend option and why the three-way decision did not allow it).
- **Risk and rollback:** what could break and what detects it; reversibility; dependencies on backend/API/other teams; dev build/native rebuild needs.

#### Step 5.4: Enumerate every test and Android verification case
1. **Test case matrix:** ID | Level | Test file/surface | Scenario/input | Expected result. Cover at minimum:
   - **Happy paths:** every behavior the change adds/alters.
   - **Boundaries:** empty, minimum/maximum, off-by-one, unicode/whitespace, date windows, quantity/photo limits.
   - **Invalid/missing inputs:** required fields, wrong types, malformed payloads, disabled submits.
   - **Error paths:** API failures, timeouts, partial failures, missing expected data, offline submit, retry without duplicates.
   - **Authorization/permissions:** unauthenticated/redirect, role-hidden/disabled actions, OS permission granted/denied/blocked, display-only vs backend authoritative notes.
   - **UI states:** loading, empty, error, offline, no-permission, permission-denied, submitting/disabled, success, partial data.
   - **Device behavior:** Android hardware back, app background/resume, app restart, font scaling, small screen, keyboard.
   - **Regressions:** existing behavior/screens the change could break.
   No "etc.", "similar scenarios", or "cover the edge cases": write out every case. A case that cannot be automated is still listed, marked excluded with reason and how it is verified manually (or in the Android verification matrix).
2. **Android verification matrix:** ID | Screen/sheet | Role | Device / state (device/emulator, permission state, network, font scale/orientation) | Action | Expected result | Evidence method (screenshot / UI dump / logcat / Metro log). Cover every screen, role, state, and device target, including every existing module marked `changes in module` in the Screen & Route Impact Map (verify the new rows/cards/actions there and the cross-module handoff), plus regression rows for adjacent `untouched` modules.
3. Map cases to tasks: every task names its TC IDs; every TC maps to a task.
4. Name exact verification commands and expected results (e.g., `npx tsc --noEmit`, `npm run lint`, `npm test` if configured, `npm run android` / developer-run dev build + `verify-mobile` Android pass).

#### Step 5.5: Define Success Criteria (Definition of Done)
- **Plan readiness:** all required inputs recorded with sources; every task has exact paths, TC IDs, and verification steps; every AC names its proving check; reuse/design proof complete; developer sign-off recorded; self-review passes with no blocking questions.
- **Change completion:** every AC is met, every TC/Android verification case passes (none skipped/weakened), verification commands exit 0, out-of-scope is untouched, no existing test regresses.

  | ID | Criterion | Verified by |
  | :--- | :--- | :--- |
  | AC-1 | [observable, binary outcome, e.g., "denied camera shows inline guidance with Open settings and gallery still works"] | `command` / Android check -> expected result |

#### Step 5.6: Group Tasks into Phases
`implement` runs one phase per session and stops at the boundary. When mockup-first is approved, **Phase 0: Visual mockup & owner review** precedes all code phases and must record approval before Phase 1 starts; the mockup phase is independently verifiable (artifact path + review approval recorded). Each phase must be:
- **Independently implementable:** no dependency on a later phase
- **Independently verifiable:** names the command/Android check that proves it done
- **Session-sized:** fits comfortably in one agent session; split if >~40% of a budget
- **Dependency-ordered:** models/constants/API helpers/repositories/hooks/shared components before consumers/integration
- Every task belongs to exactly one phase; no orphans/duplicates.

Classify every unresolved item so implementation is never blocked by something non-blocking:

| Classification | Meaning | Effect on `implement` |
| :--- | :--- | :--- |
| **Blocking question** | Implementation cannot proceed without an answer | Hard stop; resolve in `plan-mobile-ui` (technical) or route back to `understand-mobile` (business/UX) before handoff |
| **Deferred / open point** | Known, deliberately out of scope for this plan | No effect; implement executes around it and must not raise it |

#### Step 5.7: Mandatory Interactive Gate (Ask the Developer)
Before locking the plan, present **only the critical UX/edge cases, business-critical test/Android cases, and consequential design/technical decisions** that need developer attention. Omit generic/boilerplate cases and routine details while keeping the full matrix and proof in the plan document. Also present the design spec summary, success criteria, phase breakdown, reuse/state-fit proof summary, and blocking/deferred split.

Use the exact gate prompt in [plan-review-and-self-review.md](./references/plan-review-and-self-review.md) (Section 1: Mandatory Interactive Gate Prompt). Keep the gate generic and evidence-based; never hardcode feature-specific questions. Routine details resolvable from guidelines/code are decided in the plan, not asked. This is the **last stage where questions are asked**: anything unresolved becomes blocking; everything else must be deferred so `implement` can run without discussion.

Incorporate feedback and record confirmation under `## Testing strategy & Developer Sign-Off` and `## Success criteria`.

### Phase 6: Write the Plan Document

Save to `docs/plans/YYYY-MM-DD-<task-slug>.md` using [mobile-plan-template.md](./references/mobile-plan-template.md). Keep it tight: describe what changes and where, not full implementations. Short pseudo-code or a 2-3 line snippet is allowed only where the approach would be ambiguous without it. The template keeps the exact sections `implement` depends on: phases, progress log, deviations, blocking questions, deferred points, and reuse proof (`## UI & state reuse proof`).

### Phase 7: Self-Review Before Handoff

Run the full self-review checklist in [plan-review-and-self-review.md](./references/plan-review-and-self-review.md) (Section 2: Plan Self-Review Checklist) against the written plan. If any item fails, fix the plan before presenting it.

At minimum, confirm:
- [ ] Every task names exact file paths, TC IDs, and a verification step; no "audit/investigate/determine" tasks or placeholders
- [ ] Every test and Android case is enumerated and mapped to tasks; every AC is observable, binary, and names its proving check
- [ ] Every task belongs to exactly one session-sized phase; no phase depends on a later phase
- [ ] `## Blocking questions` is empty; unresolved items sit in `## Deferred / open points` with a reason; progress log and deviations exist
- [ ] Android flow observation is recorded with evidence (device/emulator, screenshots/UI dump/logcat) or explicit approved code-only fallback
- [ ] Mobile UI Reuse & State Gate is complete with three-way reuse decisions, `grep` counts, 3-pattern checks, and developer approval for every new route/shared component/pattern/token/permission/native module/dependency
- [ ] Design spec is complete for every affected screen (layout, components, tokens, states including permission/offline, fields/validation, interaction, device behavior, accessibility, copy, data/permission source)
- [ ] State ownership is single-owner; states are covered and reusable; API contracts checked with no invented endpoints
- [ ] Every existing module/touchpoint from the brief appears in the Screen & Route Impact Map with an explicit classification matching the brief; no confirmed-flow touchpoint sits silently in `## Out of scope`
- [ ] Design assets / mockup-first decided and recorded; if mockup-first, Phase 0 mockup path + approval gate exists before code phases
- [ ] Plan complies with [linengrass-mobile-engineering-guidelines.md](./references/linengrass-mobile-engineering-guidelines.md)

If a task depends on an unanswered business/UX question, stop and route back to `understand-mobile` with that one question; if it depends on an unresolved technical/design decision or unapproved major change, resolve it in `plan-mobile-ui` before locking tasks. Do not fill it in yourself.

## Examples

```text
Phase 3 (Android device):
- Connected emulator Pixel 8, Android 15, 412x915dp, dev build signed in as customer.
- Walked Home -> Orders -> Order Details -> Need help? -> Report an issue sheet.
- Observed: bottom sheet snap points, ImageUploader camera permission flow, quantity stepper,
  issue form validation, offline spinner state, logcat clean.
- Saved screenshots under .tmp/plan-mobile-ui/ (gitignored).

Phase 4 (gate row):
- Need: quantity stepper for affected items.
  Candidate checked: features/issues/components/quantity-input.tsx (used by issue-form.tsx)
  + call sites (grep count: 2). Extension seam: existing min/max props.
  Decision: Reuse existing (no change).
```

## Limitations

- Read-only on source; does not implement, stage, or commit changes. Only writes the plan document, optional gitignored `.tmp/plan-mobile-ui/` evidence, and (when mockup-first is approved) `docs/mockups/<slug>.html`.
- Requires a reachable Android emulator or device with the dev build and a signed-in session for flow observation; cannot start servers needing private credentials, cannot sign in with OTP, and cannot observe roles/screens without a matching session or seeded data.
- Primary target of the mobile guidelines is the Linengrass Customer App (`linengrass-app`: Expo SDK 54, React Native 0.81, React 19, expo-router 6, React Native Paper 5, Zustand 5, TypeScript). Other React Native apps need their own guidelines/references before applying these unchanged.
- Android-first; iOS behavior is not verified and gets its own references when added.
- Design proposals are implementation-ready layout/component/state/UX specs, not pixel-perfect high-fidelity mockups; live checks are completed in `verify-mobile`.

## Troubleshooting

- **Error:** No Android device/emulator is reachable or the app is not running.
  **Cause:** Emulator not started, USB debugging not authorized, dev build not installed, or Metro not running.
  **Solution:** Stop and ask the developer to start the emulator/device and dev server, then re-check `adb devices`. Code-only fallback or Expo web preview only with explicit developer approval recorded in the plan.
- **Error:** Login screen or OTP prompt blocks observation.
  **Cause:** No signed-in session on the device.
  **Solution:** Ask the developer to sign in on the device themselves; never ask for or handle credentials or OTP codes.
- **Error:** The understanding brief contradicts what the running Android app shows.
  **Cause:** App/code is stale or brief changed without UI follow-up.
  **Solution:** Record the contradiction and route back to `understand-mobile` (or ask the developer) before locking tasks.
- **Error:** A required backend endpoint/service does not exist.
  **Cause:** Mobile change depends on a new/changed backend contract.
  **Solution:** Do not invent a contract. Ask the developer as a blocking question or get explicit approval for a documented mock/fixture fallback.
- **Error:** Target screen/role cannot be observed on the device.
  **Cause:** Signed-in session lacks that role or no seed data exists.
  **Solution:** Ask the developer to provide a session/role/seed or mark the screen/state as unobserved and verify it explicitly in the plan's Android matrix.
- **Error:** A native module or permission change needs a dev build rebuild.
  **Cause:** Expo Go cannot load custom native code (for example a new native module or config change).
  **Solution:** Record the rebuild as a prerequisite in the plan, name who runs it, and treat it as a Blocking dependency until resolved.

## Anti-Patterns

- **Do not plan mobile UI without observing the running Android app** (unless the developer explicitly approved code-only fallback and it is recorded).
- **Do not treat Expo web preview as Android observation or verification.**
- **Do not copy web planning language mechanically.** No MUI tokens, `src/theme.js`, React Router, React Query, or browser checks; use the mobile surfaces and the Mobile UI Reuse & State Gate.
- **Do not propose a new shared component/route/token/permission/native module/dependency without gate proof and approval.** Extend existing seams first.
- **Do not duplicate state or API logic.** No server data copied into local state without reason, no API calls in presentational components, no parallel loading/empty/error widgets.
- **Do not invent backend endpoints or DTO fields.** The mobile app consumes contracts.
- **Do not skip states, roles, permissions, offline, device behavior, or accessibility** in the design spec/Android matrix.
- **Do not perform mutating device actions** during planning or read `.env`/secrets.
- **Do not ask routine details** resolved by guidelines/code; escalate only consequential decisions with alternatives, trade-offs, and a recommendation.
- **Do not leave unresolved items for implementation.** Blocking questions must be empty and deferred items explicitly classified.
- **Do not quietly convert a confirmed-flow touchpoint (existing-module change) into "display-only", "no change", or `Out of scope`.** If the module must change for the flow to work, include it or raise it as a Blocking question / route back.
- **Do not start planning implementation tasks when no approved design exists without asking whether a visual mockup must be approved first.**
- **Do not invoke `implement` automatically.** Wait for the developer's explicit request.

## Handoff

After saving and self-review, tell the developer:

- The plan path and its design spec, test/Android matrix, and success criteria as the contract for "done".
- The phase list and confirm `## Blocking questions` is empty; implementation may start after mockup approval when mockup-first applies.
- That `implement` executes one phase per run, stages changes for review, and resumes from the plan's progress log; live Android verification follows with `verify-mobile`.
- Do not invoke `implement` or begin implementation; wait for an explicit request.
