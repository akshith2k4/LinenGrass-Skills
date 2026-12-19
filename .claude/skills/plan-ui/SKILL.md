---
name: plan-ui
description: Use when a confirmed frontend brief exists to observe the running UI in a browser, audit component/state reuse, propose design, and write a phased plan. Read-only on source.
metadata:
  author: LinenGrass
  tags:
    - frontend
    - ui-design
    - planning
    - reuse
---

# Plan a Linengrass Frontend Change — Browser-Observed UI Design & Reuse Plan

## Purpose

Turn a confirmed frontend understanding brief (`docs/understanding/<area>-ui.md`) into an executable frontend implementation plan. `plan-ui` is the frontend **builder/engineer + UI designer** stage:

1. **Opens the running app in a browser and observes the real flow first** — navigation, layout, components, states, and adjacent screens.
2. Audits the codebase with the mandatory **UI Reuse & State Gate** so components, states, design tokens, hooks, and services are reused or extended before anything new is built.
3. Proposes the **UI and design** — layout, component hierarchy, states, copy, responsive behavior, and accessibility.
4. Asks every technical/design question upfront, gets approval for major changes, and writes a phased, resumable, file-level plan.

The plan must be specific enough that an engineer with zero context can execute it task by task, list every test and browser case, define observable success criteria, and trace every change to a stated problem, confirmed UX decision, or settled technical decision.

Read-only on source. Do not create, edit, delete, move, or copy source files. Do not install packages. Do not change git state. The only permitted writes are the plan document at `docs/plans/YYYY-MM-DD-<task-slug>.md`, optional browser evidence under `.tmp/plan-ui/` when `.tmp/` is gitignored, and — only when mockup-first is approved — a self-contained visual mockup artifact under `docs/mockups/<slug>.html` (never under `src/`).

## When to Use

- `understand-frontend` produced `docs/understanding/<area>-ui.md` with a confirmed Final User Flow and decisions table (Mode B full discovery) or small-grill UX decisions on top of a backend handoff (Mode A)
- A backend `frontend-handoff` document has been pasted somewhere in this repo (backend-driven feature; usually `docs/handoffs/<area>-frontend.md`) — locate it with Grep for `# Frontend Handoff:` and treat it as the authoritative business/API contract for the plan
- A frontend feature, screen, flow, form, table, dialog/drawer, or navigation change needs a UI design and implementation plan
- Component/state/design-system reuse, API/service usage, or technical approach must be settled before implementation

Do not use for: single-line styling/text edits with a known fix, exploratory spikes, or when user/role/flow decisions are still ambiguous — route back to `understand-frontend` first. `plan-ui` owns technical, UI reuse, and visual design questions; `understand-frontend` owns business/UX questions.

## Prerequisites

- **Confirmed frontend understanding brief** at `docs/understanding/<area>-ui.md` (Final User Flow + Roles & Visibility + decisions table, no unresolved `Blocking` business/UX decision). If missing, run `understand-frontend` first.
- **Existing business brief** at `docs/understanding/<area>.md` when present — read it as authoritative business context.
- **Running app + connected browser tool** — a browser automation tool/MCP (Playwright MCP, Chrome DevTools MCP, or the harness's built-in browser) and a reachable app URL/dev server. If the app needs private credentials to start, ask the developer to start it in their own terminal. If no browser tool is available, stop and ask the developer to connect one; code-only fallback requires explicit developer approval and must be recorded as a limitation.
- **Reference files (read before proposing solutions):**
  - [linengrass-frontend-engineering-guidelines.md](./references/linengrass-frontend-engineering-guidelines.md)
  - [ui-reuse-and-state-gate.md](./references/ui-reuse-and-state-gate.md)
  - [ui-design-and-ux-checklist.md](./references/ui-design-and-ux-checklist.md)
  - [frontend-plan-template.md](./references/frontend-plan-template.md)

## Input Contract (Gate — Do This Before Anything Else)

A plan is only as good as the context it rests on. Validate every required input; if missing, stop and say which skill to run first — do not fill gaps with assumptions.

| Input | Where it comes from | If missing |
| :--- | :--- | :--- |
| **Problem statement** (1–2 sentences) | User, or the understanding brief | Ask for it in one sentence. Do not proceed. |
| **Frontend understanding brief** | `docs/understanding/<area>-ui.md` (full discovery Mode B, or small-grill Mode A on top of a handoff) | Run `understand-frontend` on the target area first. |
| **Backend frontend-handoff document** *(backend-driven features)* | Typically `docs/handoffs/<area>-frontend.md` — produced by backend `frontend-handoff` and **manually pasted somewhere into this repo**; locate it by checking that path first, then **Grep the whole codebase for `# Frontend Handoff:`** (and/or Glob `**/*handoff*.md`) and pick the matching area/feature document. Record its actual located path in the plan header. If several/ambiguous, ask the developer which file. | Ask the developer to copy the handoff document from the backend repo / tell you where it was pasted (or confirm this is a frontend-only task). Never invent the API contract it should contain. |
| **Confirmed user flow & UX decisions** | `understand-frontend` output (+ handoff's business flow/decisions when Mode A): Final User Flow + Roles & Visibility + decisions table | Run `understand-frontend` first. |
| **Existing-module impact list + design/review expectation** | Understanding brief: `Existing module impact` table and `Design & review expectation` | Run `understand-frontend` first. Do not proceed on prose-only touchpoints — every existing module the flow touches must be classified. |
| **Existing business brief** *(optional)* | `docs/understanding/<area>.md` | Proceed with `-ui` brief; read business docs directly if needed. |
| **Explicit out-of-scope** | Problem statement or decisions table | Ask once. If still unclear but does not change what gets built, record as a deferred open point. Stop only for genuine blockers. |
| **UI & state reuse proof + design/UX spec** *(produced inside this skill)* | Completed **UI Reuse & State Gate** + design proposal + developer approval | Complete during Phases 3–5 and get approval before locking tasks in Phase 5. |
| **Browser access & running app** | Connected browser tool + app URL / user-started dev server | Stop and ask the developer to start the app or connect the browser tool; record approved code-only fallback if explicitly allowed. |

Record the source of each input and the handoff's **actual located path** in the plan header so the plan is auditable. When a backend frontend-handoff document exists, it is the authoritative source for business flow, rules, statuses/enums, permissions and the API contract; the `-ui` brief is the frontend small-grill addendum on top of it. If a business/UX decision from `understand-frontend` is marked **Blocking**, stop and route back to `understand-frontend` before proceeding.

## Browser Tool Policy (Strict)

- **UI observation → connected browser tool/MCP only.** Use the browser tool to navigate, view, inspect, and capture evidence. Never substitute `curl`/ad hoc HTML scraping for seeing the running UI.
- **Read-only actions only during planning.** Navigate, open menus/dialogs/drawers, search/filter, and inspect existing records read-only. Do **not** create, edit, delete, or submit records or run destructive actions. If a flow needs seeded data, ask the developer.
- **Zero secret exposure.** Never read `.env`, `printenv`, or ask the developer to paste credentials, tokens, or passwords in chat. Use the developer's already logged-in browser session/profile; ask them to sign in themselves if needed.
- **Missing browser tool / app not running:** If the browser tool is missing from the live tool list, or the app requires private credentials and is not running, stop and ask the developer to connect/start it before proceeding. Code-only fallback only with explicit approval, recorded in the plan.

## Instructions

### Phase 1 — Inventory Existing Skills

Before designing tasks, find out what LinenGrass already knows how to do. Prevent the plan from re-solving problems an existing skill covers, and let each task name the skill to use at execution time.

- Use Glob to find `skills/*/SKILL.md` in the repository or installed project. Read `name` and `description` frontmatter only.
- Build a short table: Skill | Use in this plan? | Where it applies.
- Rules: only reference skills that actually exist; never invent skill names. Name a referenced skill in the relevant task as a sub-skill to use at execution time — do not invoke it during planning. If no skill fits, say so.

### Phase 2 — Triage Complexity and Scope

| Tier | Scope | Plan shape |
| :--- | :--- | :--- |
| **Simple** | < 1 hour, one component/small UI change | Short plan: what changes, where, design snippet, one test/browser check, one verification step. One phase. |
| **Medium** | 1 hour–1 day, several components/files | File map + numbered tasks grouped into 2–4 phases + design spec + testing/browser matrix |
| **Complex** | Multi-day, new page/module, cross-feature flow | Full template, phased tasks, risks, rollback, design spec per screen. One phase per session-sized chunk. |

If the problem spans multiple independent screens/subsystems, split into separate plans — one per subsystem — and say so. Phases are mandatory for Medium and Complex plans.

### Phase 3 — Observe the Running UI in the Browser (Hard Gate)

Do this **before** designing or locking tasks. The understanding brief is a product snapshot; the running UI and code are the source of truth for current patterns.

#### Step 3.1 — Establish the app / route context
- Determine the target app and URL (local dev server or test environment) from the developer, repo `package.json`/`README`, or existing docs. Do not read `.env` or secrets.
- Confirm the browser tool and a logged-in session. Ask the developer to start the dev server or sign in if needed.
- Note which role/account the current session represents; record any role you cannot observe so the plan marks it for confirmation/verification.

#### Step 3.2 — Walk existing and adjacent flows
Navigate the app and observe, for every pipeline/sub-pipeline stage named in the understanding brief and every adjacent screen/touchpoint the change may affect:

- **Navigation & entry points:** sidebar/menu structure and order, route path, breadcrumbs/tabs, where the flow starts, back/cancel/exit paths.
- **Screen layout & patterns:** page header/title, action buttons, summary/KPI cards, filter bar, table/card layout, drawers/dialogs, expandable sections, pagination, empty/loading/error presentation, toast/snackbar feedback.
- **Components & tokens in use:** identify which shared vs. feature components and theme styles are visibly used (confirm in code in Phase 4).
- **Interaction & states:** how filters/search/apply/reset work, form field behavior/validation, disabled/submitting states, confirmation dialogs, destructive-action protection, permission/role effects.
- **Responsive behavior:** observe desktop and, where relevant, narrower viewport/sidebar collapse behavior via the browser.
- **Console & network observations:** note visible errors/warnings, failed requests, or slow/blank states (read-only).
- **UX/design gaps on adjacent screens:** capture pain points and inconsistencies for the design proposal/audit — do not fix unrelated issues opportunistically.

#### Step 3.3 — Capture evidence
- Record routes walked, screens observed, roles used, key screenshots, and observed states. Use screenshots as evidence in the plan or save them under `.tmp/plan-ui/` only when `.tmp/` is confirmed gitignored; never stage/commit evidence files.
- Note anything that could not be observed (e.g., role not available, new screen doesn't exist yet) so the plan records the gap.

#### Step 3.4 — Re-verify the understanding brief against the UI
- Re-check the confirmed Final User Flow, roles, and business rules against what the UI and code actually show. If the UI contradicts the brief or the confirmed flow is impossible, surface the contradiction and route back to `understand-frontend` (or ask the developer) before proceeding.

### Phase 4 — Codebase Audit, UI/State Reuse Gate & API Contract Check

#### Step 4.1 — Re-verify codebase facts
- Read the exact files and symbols the change will touch; re-verify every path/line reference. Confirm "modify" targets still exist.
- Inspect routes/entry (`src/App.jsx`), layout/sidebar (`src/components/layout/`), theme (`src/theme.js`), shared components (`src/components/common/`), feature/domain components (`src/components/<domain>/`), modular feature folders (`src/modules/<feature>/`), hooks, services/API (`src/services/`, `modules/.../api/`, `apiService.jsx`), contexts/state (`src/context/`, `src/state/`), models/constants/utils (`src/models/`, `src/constants/`, `src/utils/`), and existing tests.
- `git log --follow <file>` for files whose history explains constraints.
- Record observations with `file:line` evidence; never trust remembered line numbers.

#### Step 4.2 — Read the frontend engineering guidelines
Read [linengrass-frontend-engineering-guidelines.md](./references/linengrass-frontend-engineering-guidelines.md) in full before proposing technical solutions, file-level changes, or phases. Apply its layer responsibilities, reuse-first rules, state/data patterns, naming, testing, and decision ownership.

#### Step 4.3 — Complete the mandatory UI Reuse & State Gate
Complete [ui-reuse-and-state-gate.md](./references/ui-reuse-and-state-gate.md):
- **UI reality map** from the browser walk: actors/roles, routes/screens observed, visible actions, handoffs, states, evidence.
- **Existing UI/component inventory & three-way reuse decision** across all surfaces (theme/tokens, shared components, feature components, routes/nav, hooks, services/API, models/constants/utils, state/context). Record actual `grep` usage counts with `file:line` references + browser evidence and the 3-pattern small-change test results.
- **Three-way decision for every need:** extend existing / small change to make reusable / build new with proof. Any new route, shared component, state pattern, design token, or dependency requires proof why reuse failed and explicit developer approval.
- **Existing seams:** routes/screens/nav table, existing API service methods/hooks table, shared component provider-language check (no feature-specific branches/props leaked into shared components).
- **State ownership & reusable states:** single owner per state (server state in React Query, URL/page state, form state, existing context/stores), reusable loading/empty/error/permission/submitting states, permissions display-only vs backend authoritative.
- **Capability / future variation:** credible related cases checked for reusable props/variants/config/composition rather than copy-pasted components or `if (feature == X)` branches.

#### Step 4.4 — Build the mandatory Screen & Route Impact Map
Record for every affected screen/route/surface:

| Route / screen | Current responsibility | Existing components / hooks / services | Surfaces affected | Change needed | Cross-feature dependency | Consistency / migration note |
|---|---|---|---|---|---|---|
| ... | ... | ... | route/shell, page, feature components, shared components, hook, service/API, state/context, model/constants, theme | ... | ... | ... |

- Include unchanged-but-affected shared components, hooks, services, or neighboring screens whose contract/appearance is touched.
- State whether the change respects layer boundaries and existing patterns, or is a deliberate incremental improvement with any legacy inconsistency recorded explicitly.
- Treat this map as input to the technical/design questions and the file map. Every new or changed shared seam must stay generic/provider-language.
- **Existing-module change gate:** every existing module/screen named in the brief's `Existing module impact` must appear here with an explicit classification: `changes in module` / `display-only reference` / `reused unchanged` / `deferred (developer-approved)`. The plan rows must match the brief's classification. If a flow step is executed in that module (e.g., driver acts in Trips, warehouse acts in Warehouse Jobs, partner return recorded in Wash Requests), the plan cannot mark it untouched or put it only in `## Out of scope`: either include the change (reuse gate + API contract + tests/browser rows for that module) or raise a **Blocking** question and route back to `understand-frontend` / ask the developer. Any narrowing of a confirmed-flow touchpoint to display-only/no-change requires explicit developer sign-off recorded in the decisions/Deferred points, never silently in `Out of scope`.

#### Step 4.5 — API contract & data-layer check
- **Locate and read the backend frontend-handoff document first** (check `docs/handoffs/<area>-frontend.md`; if not there, **Grep the whole codebase for `# Frontend Handoff:`** / Glob `**/*handoff*.md` since manual paste may put it in another folder; use the match for this area and record its actual path): its endpoints, request/response bodies, statuses/enums, permissions, error shapes and existing-module impact are the **authoritative contract** for `plan-ui`. Map every UI action/field to the documented endpoint/field; do not invent endpoints/fields and do not plan a mock-only UI when the real contract is provided.
- If a UI action needs an endpoint/field missing from the handoff (or marked Deferred/Missing), raise a **Blocking** question (ask the developer/backend to update the handoff) or propose a documented mock/fixture fallback **only** with explicit approval and a clear contract/cleanup path.
- Inspect existing service methods, endpoint paths, request/response field usage, error shapes, and hooks the screens already use (`apiService` interceptors, auth token, `X-Company-ID`, `dcid` scoping via `meta: { includeDcid: true }` or current pattern) and compare them with the handoff contract.
- Frontend consumes backend contracts; **never invent a backend endpoint or field**.
- Record query keys/invalidation, form schemas/validation, derived display values, and error presentation in the plan.

#### Step 4.6 — Design assets & mockup-first check
- Check repo/docs for approved designs (Figma links, design docs, screenshots) covering every affected screen/module. Record the result in the plan.
- If the brief's `Design & review expectation` says mockup-first — or no approved design exists and the change touches UI — confirm with the developer before locking tasks: (a) approved design/link provided, (b) produce a visual mockup for review & sign-off **before** implementation (mockup-first), or (c) code-only with explicit approval.
- If mockup-first: add a **Phase 0 — Visual mockup & owner review** ahead of all code phases. Produce a clickable HTML mockup (self-contained, offline-safe) at `docs/mockups/<slug>.html` covering every affected screen and every existing-module change (the new rows/cards/actions must be visible there), using the app's observed look/patterns and annotated changed areas. Record the mockup path and the approval status/gate in the plan; implementation phases start only after that approval is recorded.

#### Step 4.7 — Do not
- Trust remembered line numbers without re-reading
- Include an "audit the codebase" task in the plan — the audit happens now
- Design without completing the Screen & Route Impact Map and UI Reuse & State Gate
- Change a settled business/UX rule, flow, or scope silently — surface contradictions and route back to `understand-frontend` or ask the developer
- Put a module named as a confirmed-flow touchpoint into `## Out of scope` without explicit developer sign-off and an updated brief
- Skip the design-assets check or start code phases without the agreed visual mockup approval
- Ignore a provided frontend-handoff document (wherever it was pasted/located) or build a mock-only UI when the real backend contract is available
- Assume the manually pasted handoff is only at `docs/handoffs/` — locate it with Grep across the whole codebase and record the actual path

### Phase 5 — Design the UI, Technical Decisions & Approvals

#### Step 5.1 — Design proposal (UI & visual design)
Using [ui-design-and-ux-checklist.md](./references/ui-design-and-ux-checklist.md), produce a per-screen design spec grounded in the browser observation and existing design system. Each affected screen/surface must cover: purpose/flow position and roles; wireframe-level layout (header, actions, KPI/summary, filters, table/cards, dialogs/drawers, pagination); component map (reused/extended with `file:line` + new with gate proof); design tokens/styling from `src/theme.js`; full states table (loading, empty, error, no-permission, validation, submitting, success/confirmation, partial data) with copy/actions; fields and validation; interaction/feedback/destructive confirmations; responsive breakpoints; accessibility (labels, keyboard/focus, contrast, error association); copy/terminology; data/permission source; and prioritized folded UX/design audit findings (P1/P2/P3) for included vs deferred scope.

#### Step 5.2 — Technical/design question & major-change gate (ask the developer)
After Phases 3–4 and the design proposal, present the complete **technical/design questionnaire upfront in one message** together with the draft approach — do not wait for answers between questions. Cover at minimum:
- **UI/design & interaction** — layout/pattern choices, states/copy, destructive confirmations, responsive/a11y decisions with multiple viable options
- **Components, states & reuse** — extend vs. small reusable change vs. new with exact `grep` counts and 3-pattern results; state ownership; capability/future variation
- **Data, API & mock** — existing service/endpoint contract, missing contract blockers, mock/fixture approval, query keys/invalidation, form validation approach
- **Architecture & boundaries** — surfaces/layers affected, shared component APIs (provider-language), navigation/sidebar/route placement, cross-feature dependencies — grounded in the Screen & Route Impact Map
- **Cross-module impact & visual scope** — confirm every existing module the flow touches (changes in module vs. display-only vs. untouched vs. deferred) matching the brief; confirm the mockup-first/approved-design decision and mockup sign-off flow. Any narrowing of a brief touchpoint or skipping the agreed mockup is a Blocking question, never a silent default
- **Technical risks, trade-offs & edge cases** — what could break, regressions, error boundaries, slow/failing APIs, permission/role gaps, responsive constraints

For every question use four fields: **Question**, **Recommended answer** (grounded in audit/browser evidence), **Why this matters**, **Depends on**. Resolve answers in one follow-up: check dependency conflicts, fill non-dependent blanks with recommendations (except any un-audited reuse/new hint, which stays **Pending audit** until gate evidence exists), capture skipped items as `Deferred`, and ask only genuinely blocked questions.

**Major-change escalation (ask the developer):** Whenever discovery/design changes any major thing — new route/page, new shared component/design pattern/design token/theme change, new dependency/library, new state-management approach, new API contract/mock fallback, navigation/layout change, significant cross-feature refactor, conflict with a settled business/UX decision, re-classifying a confirmed-flow touchpoint to display-only/out-of-scope, or skipping a required mockup-first review — **stop and ask the developer** with alternatives, trade-offs, and a recommendation before locking it into tasks. For any proposed new shared component/route/pattern, show the closest existing component/pattern, exact `grep` usage count, why all 3 small-change patterns failed (add prop/variant/slot; extend shared pattern/config/token; compose existing pieces), and require explicit per-item sign-off. Routine implementation details resolved from the guidelines and existing code are decided in the plan without asking.

Record every technical/design decision with status:

| Status | Meaning |
| :--- | :--- |
| **Settled** | Answered and grounded in audit/browser evidence — implement exactly this |
| **Pending audit** | Reuse/architecture hint not yet proven by the UI Reuse & State Gate — must be audited and resolved before handoff |
| **Blocking** | Unanswered and implementation cannot proceed without it — plan cannot hand off while unresolved |
| **Deferred** | Deliberately out of scope for this plan — recorded as a non-blocking open point |

#### Step 5.3 — File structure, data flow, alternatives, risks
- **File map first:** every file to be created/modified/deleted with a single responsibility:
  | Action | Path | Responsibility |
- **Layer/pattern alignment & evolution:** follow frontend guidelines (page/feature/shared components, hooks, services, models, state, theme); keep API calls in services/hooks; extend existing seams with three-way reuse decisions; make small safe improvements in touched scope, record deferred legacy issues, do not force unrelated refactors.
- **Interfaces & data flow:** component props/events, hook/service signatures, query keys/invalidation, route params, form schemas/validation, API request/response mapping, error shapes, mock switch, backward compatibility.
- **Alternatives:** for Medium/Complex plans, name at least one rejected alternative and why (for any new shared component/route/pattern, include the reuse/extend option and why the three-way decision did not allow it).
- **Risk and rollback:** what could break and what detects it; reversibility; dependencies on backend/API/other teams.

#### Step 5.4 — Enumerate every test and browser verification case
1. **Test case matrix:** ID | Level | Test file/surface | Scenario/input | Expected result. Cover at minimum:
   - **Happy paths** — every behavior the change adds/alters.
   - **Boundaries** — empty, minimum/maximum, off-by-one, unicode/whitespace, date windows.
   - **Invalid/missing inputs** — required fields, wrong types, malformed payloads, disabled submits.
   - **Error paths** — API failures, timeouts, partial failures, missing expected data.
   - **Authorization/roles** — unauthenticated/redirect, role-hidden/disabled actions, display-only vs backend authoritative notes.
   - **UI states** — loading, empty, error, no-permission, submitting/disabled, success.
   - **Regressions** — existing behavior/screens the change could break.
   No "etc.", "similar scenarios", or "cover the edge cases": write out every case. A case that cannot be automated is still listed, marked excluded with reason and how it is verified manually (or in the browser matrix).
2. **UI / browser verification matrix:** ID | Route/screen | Role | State / viewport | Action | Expected result | Evidence method (screenshot/console/network). Cover every screen, role, state, and responsive target — including every existing module marked `changes in module` in the Screen & Route Impact Map (verify the new rows/cards/actions there and the cross-module handoff), plus regression rows for adjacent `untouched` modules.
3. Map cases to tasks: every task names its TC IDs; every TC maps to a task.
4. Name exact verification commands and expected results (e.g., `npm run build`, `npx eslint <changed paths>`, `npm run test:run` if configured, `npm run dev` + browser check).

#### Step 5.5 — Define Success Criteria (Definition of Done)
- **Plan readiness:** all required inputs recorded with sources; every task has exact paths, TC IDs, and verification steps; every AC names its proving check; reuse/design proof complete; developer sign-off recorded; self-review passes with no blocking questions.
- **Change completion:** every AC is met, every TC/browser case passes (none skipped/weakened), verification commands exit 0, out-of-scope is untouched, no existing test regresses.

  | ID | Criterion | Verified by |
  | :--- | :--- | :--- |
  | AC-1 | [observable, binary outcome — e.g., "empty filter result shows the empty state with Reset and no console errors"] | `command` / browser check → expected result |

#### Step 5.6 — Group Tasks into Phases
`implement` runs one phase per session and stops at the boundary. When mockup-first is approved, **Phase 0 — Visual mockup & owner review** precedes all code phases and must record approval before Phase 1 starts; the mockup phase is independently verifiable (artifact path + review approval recorded). Each phase must be:
- **Independently implementable** — no dependency on a later phase
- **Independently verifiable** — names the command/browser check that proves it done
- **Session-sized** — fits comfortably in one agent session; split if >~40% of a budget
- **Dependency-ordered** — models/constants/services/hooks/shared components before consumers/integration
- Every task belongs to exactly one phase; no orphans/duplicates.

Classify every unresolved item so implementation is never blocked by something non-blocking:

| Classification | Meaning | Effect on `implement` |
| :--- | :--- | :--- |
| **Blocking question** | Implementation cannot proceed without an answer | Hard stop — resolve in `plan-ui` (technical) or route back to `understand-frontend` (business/UX) before handoff |
| **Deferred / open point** | Known, deliberately out of scope for this plan | No effect — implement executes around it and must not raise it |

#### Step 5.7 — Mandatory Interactive Gate (Ask the Developer)
Before locking the plan, present **only the critical UX/edge cases, business-critical test/browser cases, and consequential design/technical decisions** that need developer attention — omit generic/boilerplate cases and routine details while keeping the full matrix and proof in the plan document. Also present the design spec summary, success criteria, phase breakdown, reuse/state-fit proof summary, and blocking/deferred split.

Use the exact gate prompt in [plan-review-and-self-review.md](./references/plan-review-and-self-review.md) (Section 1 — Mandatory Interactive Gate Prompt). Keep the gate generic and evidence-based; never hardcode feature-specific questions. Routine details resolvable from guidelines/code are decided in the plan, not asked. This is the **last stage where questions are asked** — anything unresolved becomes blocking; everything else must be deferred so `implement` can run without discussion.

Incorporate feedback and record confirmation under `## Testing strategy & Developer Sign-Off` and `## Success criteria`.

### Phase 6 — Write the Plan Document

Save to `docs/plans/YYYY-MM-DD-<task-slug>.md` using [frontend-plan-template.md](./references/frontend-plan-template.md). Keep it tight: describe what changes and where, not full implementations. Short pseudo-code or a 2–3 line snippet is allowed only where the approach would be ambiguous without it. The template keeps the exact sections `implement` depends on: phases, progress log, deviations, blocking questions, deferred points, and reuse proof (`## UI & state reuse proof`).

### Phase 7 — Self-Review Before Handoff

Run the full self-review checklist in [plan-review-and-self-review.md](./references/plan-review-and-self-review.md) (Section 2 — Plan Self-Review Checklist) against the written plan. If any item fails, fix the plan before presenting it.

At minimum, confirm:
- [ ] Every task names exact file paths, TC IDs, and a verification step; no "audit/investigate/determine" tasks or placeholders
- [ ] Every test and browser case is enumerated and mapped to tasks; every AC is observable, binary, and names its proving check
- [ ] Every task belongs to exactly one session-sized phase; no phase depends on a later phase
- [ ] `## Blocking questions` is empty; unresolved items sit in `## Deferred / open points` with a reason; progress log and deviations exist
- [ ] Browser flow observation is recorded with evidence (or explicit approved code-only fallback)
- [ ] UI Reuse & State Gate is complete with three-way reuse decisions, `grep` counts, 3-pattern checks, and developer approval for every new route/shared component/pattern/token/dependency
- [ ] Design spec is complete for every affected screen (layout, components, tokens, states, fields/validation, interaction, responsive, accessibility, copy, data/permission source)
- [ ] State ownership is single-owner; states are covered and reusable; API contracts checked with no invented endpoints
- [ ] Every existing module/touchpoint from the brief appears in the Screen & Route Impact Map with an explicit classification matching the brief; no confirmed-flow touchpoint sits silently in `## Out of scope`
- [ ] Design assets / mockup-first decided and recorded; if mockup-first, Phase 0 mockup path + approval gate exists before code phases
- [ ] Plan complies with [linengrass-frontend-engineering-guidelines.md](./references/linengrass-frontend-engineering-guidelines.md)

If a task depends on an unanswered business/UX question, stop and route back to `understand-frontend` with that one question; if it depends on an unresolved technical/design decision or unapproved major change, resolve it in `plan-ui` before locking tasks — do not fill it in yourself.

## Examples

```text
Phase 3 (browser):
- Opened http://localhost:5173 with the existing Supervisor session.
- Walked Sidebar → Trips → Trip Details → Discrepancy-related reconciliation;
  observed list filters (7-day default), FilterPanel, DataTable expandable rows,
  MetricCard KPI strip, CustomDrawer details, ConfirmDialog for VOID, snackbar feedback.
- Recorded routes walked, states observed (loading/empty/error), and screenshots
  under .tmp/plan-ui/ (gitignored).

Phase 4 (gate row):
- Need: five KPI cards on the new page.
  Candidate checked: src/components/common/MetricCard.jsx (used by 2 existing pages)
  + impact on callers (grep count: 6); extension seam: optional minWidth prop.
  Decision: Extend existing (additive optional prop, defaults unchanged).
```

## Limitations

- Read-only on source — does not implement, stage, or commit changes; only writes the plan document, optional gitignored `.tmp/plan-ui/` evidence, and (when mockup-first is approved) `docs/mockups/<slug>.html`.
- Requires a reachable running app and connected browser tool for flow observation; cannot start servers needing private credentials and cannot observe roles/screens without a matching logged-in session or seeded data.
- FLASH web admin (`linengrass-laundry-erp`, React/Vite/MUI) is the primary target of the frontend guidelines; other frontend apps may be added later with their own guidelines/references.
- Design proposals are implementation-ready layout/component/state/UX specs, not pixel-perfect high-fidelity mockups; visual checks are completed in `verify-frontend`.

## Troubleshooting

- **Error:** Browser automation tool is missing from the live tool list.
  **Cause:** Required MCP/browser tool is not connected or authenticated.
  **Solution:** Stop and ask the developer to connect/authenticate the browser tool. If they explicitly approve, fall back to code-only audit and record the limitation in the plan.
- **Error:** App is not running or requires private credentials.
  **Cause:** Dev server needs `.env`/credentials or has not been started.
  **Solution:** Ask the developer to start it in their own terminal and provide the URL. Never read `.env` or ask for secrets.
- **Error:** The understanding brief contradicts what the running UI shows.
  **Cause:** UI/code is stale or brief changed without UI follow-up.
  **Solution:** Record the contradiction and route back to `understand-frontend` (or ask the developer) before locking tasks.
- **Error:** A required backend endpoint/service does not exist.
  **Cause:** Frontend change depends on a new/changed backend contract.
  **Solution:** Do not invent a contract. Ask the developer as a blocking question or get explicit approval for a documented mock/fixture fallback.
- **Error:** Target screen/role cannot be observed in the browser.
  **Cause:** Logged-in session lacks that role or no seed data exists.
  **Solution:** Ask the developer to provide a session/role/seed or mark the screen/state as unobserved and verify it explicitly in the plan's browser matrix.

## Anti-Patterns

- **Do not plan UI without observing the running app** (unless the developer explicitly approved code-only fallback and it is recorded).
- **Do not copy backend planning language mechanically** — no entity/table/domain-model gates; use the UI Reuse & State Gate, Screen & Route Impact Map, and design spec.
- **Do not propose a new shared component/route/token/dependency without gate proof and approval.** Extend existing seams first.
- **Do not duplicate state or services.** No server data copied to local state, no API calls in components, no parallel loading/empty/error widgets.
- **Do not invent backend endpoints or DTO fields.** Frontend consumes contracts.
- **Do not skip states, roles, responsive, or accessibility** in the design spec/browser matrix.
- **Do not perform mutating browser actions** during planning or read `.env`/secrets.
- **Do not ask routine details** resolved by guidelines/code; escalate only consequential decisions with alternatives, trade-offs, and a recommendation.
- **Do not leave unresolved items for implementation.** Blocking questions must be empty and deferred items explicitly classified.
- **Do not quietly convert a confirmed-flow touchpoint (existing-module change) into "display-only", "no change", or `Out of scope`.** If the module must change for the flow to work, include it or raise it as a Blocking question / route back.
- **Do not start planning implementation tasks when no approved design exists without asking whether a visual mockup must be approved first.**
- **Do not invoke `implement` automatically** — wait for the developer's explicit request.

## Handoff

After saving and self-review, tell the developer:

- The plan path and its design spec, test/browser matrix, and success criteria as the contract for "done".
- The phase list and confirm `## Blocking questions` is empty — implementation may start.
- That `implement` executes one phase per run, stages changes for review, and resumes from the plan's progress log; live UI verification follows with `verify-frontend`.
- Do not invoke `implement` or begin implementation; wait for an explicit request.
