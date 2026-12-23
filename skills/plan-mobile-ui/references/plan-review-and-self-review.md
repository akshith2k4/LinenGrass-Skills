# Plan Review Gate & Self-Review Checklist (Mobile)

Reference guide for `plan-mobile-ui` (see `skills/plan-mobile-ui/SKILL.md`). Use both sections during Phase 5.7 and Phase 7.

---

## 1. Mandatory Interactive Gate Prompt (Phase 5.7)

Before locking the plan, present **only the critical UX/edge cases, business-critical test/Android cases, and consequential design/technical decisions** that need developer attention. Omit generic/boilerplate cases and routine details while keeping the full matrix and proof in the plan document. Also present the design spec summary, success criteria, phase breakdown, reuse/state-fit proof summary, and blocking/deferred split:

```text
Here are the critical UX/edge test & Android cases for review (plus <N> standard cases in the full matrix), the design summary, and the definition of done:

Critical/user-facing test & Android cases:
- TC-<id> (State / Role / Edge / Permission, <screen or test file>): <scenario> -> <expected result>
- ...

Design summary:
- Screens/sheets/routes: <list with entry points, roles, and Android back behavior>
- Layout/components/tokens: <reused vs new components + theme/motion tokens>
- States covered: <loading / empty / error / offline / no-permission / permission denied / validation / submitting / success>
- Device & accessibility: <safe areas, keyboard, font scaling, TalkBack labels, 48dp targets, contrast>

Reuse & state-fit proof (concise, new vs. reused):
- UI reality map: <screens/sheets/roles/states observed on Android device/emulator>
- New screens/routes/shared components/patterns/permissions/native modules/dependencies: <item + closest existing + exact grep usage count + why extension/composition failed, or "None: reused/extended existing only">
- Reused/extended components/states: <existing components, state patterns, tokens, hooks/repositories/APIs>
- APIs/repositories/hooks (provider-language check): <existing API module functions/repositories/hooks reused or contract blocker/mock>
- State ownership: <repository+hook server state / screen / form / Zustand / AsyncStorage-session; business vs OS permissions>
- Capability / future variation: <credible related cases and reusable props/variants/config, or "not applicable">
- Consequential decisions needing developer approval: <design/reuse/state/API/navigation/permission decisions with large blast radius, or "None">
- Existing-module impact & visual approval: <modules changing vs display-only/untouched/deferred per brief; approved design or mockup-first Phase 0 + sign-off gate>

Success criteria:
- AC-1: <observable outcome> -> verified by <command/Android check>

Phases (implement runs one per session):
- Phase 1: <name>: Task 1, Task 2 -> checkpoint: <command/Android check>
- Phase 2: <name>: Task 3 -> checkpoint: <command/Android check>

Blocking questions (must be empty before implement):
- None | <question>

Deferred / open points (implement will not stop for these):
- <item>: <why it does not block>

Plan ready when <readiness checks pass>; change successful when all AC are met and all TC/Android cases pass with verification green.

Do these critical cases, design summary, success criteria, phases, reuse/state-fit proof, consequential decisions, and the blocking/deferred split look right, or would you like to add, remove, or adjust any?
```

Keep the gate generic and evidence-based; never hardcode feature-specific questions. Routine details resolvable from guidelines/code are decided in the plan, not asked. This is the **last stage where questions are asked**: anything unresolved becomes blocking; everything else must be deferred so `implement` can run without discussion.

Incorporate feedback and record confirmation under `## Testing strategy & Developer Sign-Off` and `## Success criteria`.

---

## 2. Plan Self-Review Checklist (Phase 7)

Run this checklist against the written plan. If any item fails, fix the plan before presenting it.

- [ ] Every task names exact file paths (and line ranges where known)
- [ ] Every change traces to the problem statement, a confirmed UX/business decision from `understand-mobile`, or a settled technical/design decision recorded in this plan
- [ ] No task says "audit", "investigate", or "determine"; those are done
- [ ] No placeholder code ("add validation here") and no full-file dumps
- [ ] Every task has a verification step (command + expected result / Android check)
- [ ] Every planned test and Android case is enumerated (ID, scenario/input, expected result); no "etc." or implied cases
- [ ] Task <-> TC mapping is complete in both directions
- [ ] Every AC is observable, binary, and names its proving check
- [ ] Plan readiness and change completion are defined, with developer sign-off
- [ ] Every referenced skill exists in the repo
- [ ] Out-of-scope is explicit, not implied
- [ ] No unresolved business/UX or technical/design dependency is silently guessed
- [ ] Complexity tier matches plan length (Simple != 3 pages)
- [ ] Every task belongs to exactly one phase, and no phase depends on a later phase
- [ ] Every phase is session-sized and names the check that proves it is done
- [ ] `## Blocking questions` is empty, and every unresolved item sits in `## Deferred / open points` with a reason it does not block
- [ ] `## Progress log` and `## Deviations` sections exist and are initialized
- [ ] **Android flow observation recorded** with device/emulator, Android version, role/session, screens/sheets, states, and evidence (screenshots/UI dump/logcat), or explicit approved code-only fallback
- [ ] **Mobile UI Reuse & State Gate complete:** every relevant surface/layer inspected (theme/tokens and Paper components, shared components, feature components, routes/navigation, hooks, API modules, repositories/helpers, Zustand/AsyncStorage state)
- [ ] Every need has a three-way reuse decision recorded (extend existing / small reusable change / new with proof)
- [ ] Every proposed new screen/route/shared component/state pattern/token/permission/native module/dependency references its gate row and explains why reuse/extend failed; quantitative `grep` usage count and 3-pattern check included
- [ ] Every new shared component/route/pattern/permission/native module/dependency was explicitly approved by the developer with alternatives, trade-offs, recommendation, and per-item sign-off
- [ ] **Every existing module/touchpoint from the brief appears with a classification matching the brief** (changes in module / display-only / untouched / deferred); no confirmed-flow touchpoint sits silently in `## Out of scope` or is narrowed without developer approval
- [ ] **Design assets checked:** `## Design & visual approval` recorded; if mockup-first, Phase 0 mockup path + owner review gate precedes code phases
- [ ] Every `changes in module` existing module has test/Android rows verifying the new entries/actions there (and the cross-module handoff)
- [ ] **Design spec complete** for every affected screen/sheet: layout, components, tokens, states table (including offline and OS permission denied), fields/validation, interaction/feedback, device behavior, accessibility, copy, data/permission source
- [ ] All user-visible states covered (loading, empty, error, offline, no-permission, OS permission denied, validation, submitting, success) and reusable representation identified
- [ ] State ownership explicit and single-owner: server state in repositories/hooks, screen/form/navigation state reused, cross-cutting Zustand stores and AsyncStorage session respected; no duplicated server state or parallel storage keys
- [ ] Existing API module/repository/hook contracts checked before proposing new ones; no invented endpoints; missing contract blockers/mock decisions recorded
- [ ] Shared components/APIs use provider-language generic props/variants; no feature-specific branches/props leaked
- [ ] Android platform changes (permissions, Expo config, native modules, dev build rebuild) are approved, classified, and have verification rows
- [ ] Credible future related cases checked: reusable props/variants/config/composition planned instead of copy-pasted components or `if (feature == X)` branches
- [ ] All consequential decisions with large blast radius are settled or blocking; gate questions are generic (not feature-specific) and routine decisions were not pushed to the developer
- [ ] Plan complies with `references/linengrass-mobile-engineering-guidelines.md` (layer boundaries, reuse-first change surface, generic shared components, incremental evolution, decision ownership, explicit split between feature changes, small included improvements, deferred legacy issues)

If a task depends on an unanswered business/UX question, stop and route back to `understand-mobile` with that one question; if it depends on an unresolved technical/design decision or unapproved major change, resolve it in `plan-mobile-ui` before locking tasks. Do not fill it in yourself.
