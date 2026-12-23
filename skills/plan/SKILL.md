---
name: plan
description: Use when you have a problem statement plus the confirmed business understanding brief, Final User Flow, and business decisions from understand, and need technical discovery, reuse audit, technical decision questioning, domain modeling, and a concrete phased file-level implementation plan before touching code. Read-only on source — produces a plan document only. Do not use for single-line fixes or when the problem statement or business flow is still ambiguous.
allowed-tools: "Read Grep Glob Bash(git:, ls:, find:, cat:)"
metadata:
  author: LinenGrass
  tags:
    - architecture
    - planning
    - execution
---

# Plan a Linengrass Code Change

## Overview
Turn a problem statement + the business understanding brief, confirmed Final User Flow, and Business Decisions Table from `understand` into a neat, executable implementation plan. `plan` is the **builder/engineer** stage: it owns all technical discovery, reuse and extension checks, technical questions, and domain modeling — invoking `entity-domain-design` as a sub-skill when backend domain modeling is required. The plan must be specific enough that an engineer with zero context can execute it task by task, list every test case, define what success looks like, and trace every change to a stated problem, confirmed business decision, or settled technical decision.

`plan` asks **all technical questions** and gets explicit developer approval for any **major change** — new entity/table/optional child table, new endpoint/route, new lifecycle state, new module/ownership boundary, shared API/contract change, significant cross-module refactor, commercial/billing boundary impact, or anything that conflicts with a settled business decision — before locking tasks. Routine implementation details grounded in existing guidelines/code are decided inside the plan.

The plan must also be **phased** and **resumable**. `implement` executes one phase per run and stops at the boundary, so every phase has to be independently implementable, verifiable, and small enough to fit one agent session. The plan carries the state that makes resuming possible: a progress log, a deviations log, and an explicit split between *blocking questions* (which stop implementation) and *deferred / open points* (which never do).

Read-only on source. Do not create, edit, delete, move, or copy source files. Do not install packages. Do not change git state. The only permitted write is the plan document at `docs/plans/YYYY-MM-DD-<task-slug>.md`.

## When to Use
- The understand skill has produced `docs/understanding/<area>.md` with a confirmed Final User Flow and Business Decisions Table
- A problem statement exists in 1–2 sentences
- The change touches multiple files, has sequencing constraints, or needs coordination
- Technical feasibility, entity/table reuse, architecture, or domain modeling must be settled

Do not use for: single-file edits with a known fix, exploratory spikes where the approach is unknown (use a spike task instead), or when the problem statement or business flow is still ambiguous — route back to `understand` first. `plan` owns technical questions; `understand` owns business questions.

## Input Contract (Gate — Do This Before Anything Else)
A plan is only as good as the context it rests on. Validate every required input. If any are missing, stop and say which skill to run first — do not fill the gap with assumptions.

| Input | Where it comes from | If missing |
| :--- | :--- | :--- |
| **Problem statement** (1–2 sentences) | User, or the understanding brief | Ask for it in one sentence. Do not proceed. |
| **Understanding brief** | `docs/understanding/<area>.md` | Run `understand` on the target area first. |
| **Confirmed business flow & decisions** | `understand` output: Final User Flow + Business Decisions Table (Q → decision → status) | Run `understand` first. |
| **Explicit out-of-scope** | Problem statement or `understand` business decisions | Ask once. If it is still unclear but does not change what gets built, record it as a deferred open point and continue. Stop only if it is a genuine blocking question. |
| **Domain model** *(conditional: backend changes adding/modifying entities, relationships, lifecycles, balances, or domain boundaries)* | Produced inside `plan` by invoking `entity-domain-design` as its domain-modeling sub-skill, including the completed **Reality & Reuse Gate** (`skills/entity-domain-design/references/reality-and-reuse-gate.md`), the **AI Domain Context Check** against `linengrass-ai-domain-context.md`, and developer approval | Invoke `entity-domain-design` during technical discovery/Phase 3 (it syncs/reads the AI domain context from `skills/entity-domain-design/references/linengrass-ai-domain-context.md` into `docs/linengrass-ai-domain-context.md` if absent), complete the gate and context check, and get approval before locking tasks in Phase 4. |
| **AI domain context** *(conditional: backend changes involving entities, lifecycles, relationships, or module boundaries)* | `docs/linengrass-ai-domain-context.md` (or repo-root `linengrass-ai-domain-context.md`; if missing, `entity-domain-design` syncs it from its `references/linengrass-ai-domain-context.md`) | Read in Phase 3 and hand to `entity-domain-design`/domain modeling. It is mandatory orientation with evidence labels, **not code proof** — verify its claims in source before relying on them. |

Record the source of each input in the plan header so the plan is auditable. If a business decision from `understand` is marked **Blocking**, stop and route back to `understand` before proceeding.

## The Process

### Phase 1 — Inventory Existing Skills
Before designing tasks, find out what Linengrass already knows how to do. This prevents the plan from re-solving problems that an existing skill already covers, and lets each task name the skill it should use at execution time.

#### Step 1.1 — Discover skills
Use Glob to find every skill manifest:
```bash
skills/*/SKILL.md
```
Read the `name` and `description` frontmatter of each. Do not read the full body — the description is enough to decide relevance, and it keeps context small.

#### Step 1.2 — Map skills to likely plan steps
Build a short table:

| Skill | Use in this plan? | Where it applies |
| :--- | :--- | :--- |
| understand | Yes / No | Onboarding to an unfamiliar module |
| entity-domain-design | Yes / No | Backend changes introducing or modifying entities, lifecycles, or domain boundaries |
| linengrass-api-validation | Yes / No | Adding validation to new endpoints |
| ... | ... | ... |

Rules:
- Only reference skills that actually exist in `skills/`. Never invent a skill name.
- If a skill is referenced, name it in the relevant task as the sub-skill to use at execution time — do not invoke it during planning, **except** `entity-domain-design`, which `plan` invokes directly as its domain-modeling sub-skill when backend entity/domain modeling is required before locking tasks.
- If no existing skill fits, say so explicitly; the task is then done without a skill.

### Phase 2 — Triage Complexity and Scope
Calibrate the plan to the size of the change. Over-planning a one-file change is as harmful as under-planning a migration.

| Tier | Scope | Plan shape |
| :--- | :--- | :--- |
| **Simple** | < 1 hour, one file or a few lines | Short plan: what changes, where, one test case, one verification step. One phase. |
| **Medium** | 1 hour–1 day, several files | File map + numbered tasks grouped into 2–4 phases + testing section |
| **Complex** | Multi-day, migrations, new service, cross-cutting | Full template below, phased tasks, risks, rollback. One phase per session-sized chunk of work. |

If the problem statement spans multiple independent subsystems, split into separate plans — one per subsystem — and say so.

Phases are mandatory for Medium and Complex plans. A single unphased task list forces `implement` to build everything in one session, which exhausts the context budget and leaves no resume point if the session dies mid-way.

### Phase 3 — Verify Codebase Facts, Audit Reuse & Invoke Domain Modeling
The understanding brief is a business snapshot; the code may have moved and its technical shape must be audited here. Re-verify every file path and line reference the plan will rely on, and map the business vocabulary from the brief onto actual repo entities/tables.

**Do:**
- Read the exact files named in the understanding brief; re-verify the confirmed Final User Flow and business rules against the current code
- Grep for the symbols and patterns the change will touch
- `git log --follow <file>` for files whose history explains constraints
- Confirm that every "modify" target still exists at the stated path
- Read the existing **Request and Response DTOs** and type/discriminator/extension fields of every endpoint/controller the change may touch **before proposing any new route**. Record whether the existing polymorphic endpoint can be extended and prove why a feature-prefixed route is needed if not.
- Verify the **Reality & Reuse Gate** evidence against the current code: inspect every existing lifecycle-stage entity across all 4 layers (Entity + Repository + Service + `grep` caller count), record the three-way reuse decision for each need (**extend existing / small change to make reusable / build new with proof**), include actual `grep` blocking call-site counts and `file:line` references plus the 3-pattern small-change check results (not prose), and confirm existing shared `*Api` methods/DTOs follow provider-language naming.
- Locate/read the **Linengrass AI domain context** (`docs/linengrass-ai-domain-context.md` or repo-root `linengrass-ai-domain-context.md`; see its evidence labels in §1, domain distinctions §3, module map/boundaries §4, entity reference §5, workflows §6, guardrails §7, open decisions §8). Honor its labels and verify its current-implementation claims against source.
- **Invoke `entity-domain-design` sub-skill (conditional):** For backend changes adding/modifying entities, relationships, lifecycles, balances, or domain boundaries, invoke `entity-domain-design` now as `plan`'s domain-modeling sub-skill, passing the business brief and AI domain context. Complete its Stages A–I, the **Reality & Reuse Gate**, and its mandatory **AI Domain Context Check**, present its standalone "New Table / New Entity" approval table (including context entry + evidence label per entity), and obtain explicit developer approval before locking tasks in Phase 4.
- Read [linengrass-engineering-guidelines.md](./references/linengrass-engineering-guidelines.md) before proposing technical solutions, file-level changes, or implementation phases; inspect the relevant existing code to identify affected modules, architectural layers (Controller, Service, Repository, Domain), and any existing architectural violations relevant to the task
- **Build a mandatory Module & Layer Impact Map before designing tasks.** Inspect the codebase module structure (current modular monolith vs. target architecture) and record for every affected module:

  | Module | Current responsibility | Existing `*Api` / entry points | Layer(s) affected | Change needed | Cross-module dependency | Target-architecture note |
  |---|---|---|---|---|---|---|
  | ... | ... | ... | ... | ... | ... | ... |

  - Include unchanged-but-affected provider modules and every module whose `*Api`, DTO, endpoint, or lifecycle contract is touched.
  - State whether the change respects layer boundaries and module ownership, or is a deliberate incremental migration step with any existing legacy violation recorded explicitly.
  - Treat this map as the input to Step 4.0 architecture questions and Step 4.1 file mapping; every new or changed cross-module edge must use a provider-language `*Api` contract.

**Do not:**
- Trust remembered line numbers without re-reading
- Include an "audit the codebase" step in the plan — the audit happens now, and the plan contains its results
- Design a cross-module change without completing the Module & Layer Impact Map first
- Change a settled business rule, flow, scope, or commercial boundary silently — if code contradicts the business brief or makes the confirmed flow impossible, surface the contradiction and route back to `understand` (or ask the developer) before proceeding.

### Phase 4 — Design the Change & Technical Decisions
Design before decomposing. Lock down the shape of the change so tasks fall out naturally rather than being invented ad hoc.

#### Step 4.0 — Technical Question & Major-Change Gate (Ask the Developer)
`plan` owns all technical questions. After the Phase 3 code/reuse/domain audit, map the technical design tree and present the complete **technical questionnaire upfront in one message** together with a draft technical approach — do not wait for answers between questions. Cover at minimum:
- **Technical & Integration Constraints** — external systems, sync vs. async behavior, hard SLAs, failure modes
- **Data, Entities & Reuse** — extend vs. small reusable change vs. build new with exact `grep` counts and 3-pattern results; lifecycle ownership; capability/future variation; AI domain context alignment (context entry + evidence label, §3/§7 boundary or guardrail respected, open decisions resolved or raised)
- **Architecture & Boundaries** — module ownership, layer boundaries, shared `*Api` contracts, provider-language naming, endpoint/DTO seams — grounded in the completed **Module & Layer Impact Map**
- **Technical Risks, Trade-offs & Edge Cases** — what could break, retries/partial failures/concurrency/load/error boundaries

For every question use four fields: **Question**, **Recommended answer** (grounded in the Phase 3 audit), **Why this matters**, **Depends on**. Resolve answers in one follow-up: check dependency conflicts, fill non-dependent blanks with recommendations (except any un-audited reuse/new-entity hint, which stays **Pending audit** until gate evidence exists), capture skipped items as `Deferred`, and ask only genuinely blocked questions.

**Major-change escalation (ask the developer):** Whenever technical discovery or design changes any major thing — new entity/table/optional child table, new endpoint/route, new lifecycle state, new module/ownership boundary, shared API/contract change, significant cross-module refactor, commercial/billing document boundary impact, or conflict with a settled business decision — **stop and ask the developer** with alternatives, trade-offs, and a recommendation before locking it into tasks. For any proposed new table/entity, show the closest existing entity, exact `grep` blocking call-site count, why all 3 small-change patterns failed, and require explicit per-entity sign-off. Routine implementation details resolved from the guidelines and existing code are decided in the plan without asking.

Record every technical decision with status:

| Status | Meaning |
| :--- | :--- |
| **Settled** | Answered and grounded in audit evidence — implement exactly this |
| **Pending audit** | Reuse/architecture hint not yet proven by the Reality & Reuse Gate — must be audited and resolved before handoff |
| **Blocking** | Unanswered and implementation cannot proceed without it — plan cannot hand off while unresolved |
| **Deferred** | Deliberately out of scope for this plan — recorded as a non-blocking open point |

#### Step 4.1 — File structure first
Start from the completed **Module & Layer Impact Map** and map every file to be created, modified, or deleted, and give each one a single responsibility following [linengrass-engineering-guidelines.md](./references/linengrass-engineering-guidelines.md):

- **Module & layer alignment:** Identify affected modules, interface APIs, and layer responsibilities (Controller, Service, Repository, Domain). Keep Controller request/response objects within the Controller/Service boundary (use Mapper classes), reuse/extend existing Domain/Repository functionality using the three-way reuse decision, and keep files and methods focused on a single responsibility with contextual naming.
- **Incremental architectural evolution:** Follow the intended architecture for new functionality and make small, safe architectural improvements within the touched scope, while **not** forcing complete refactoring of unrelated legacy code. Minimize change surface and regression risk by **extending existing seams first** — a parallel feature-specific copy is a larger long-term change surface.
- **Decision ownership:** Make routine implementation decisions independently using the guidelines and existing codebase. Only seek developer approval (with alternatives, trade-offs, and a recommendation) for consequential architectural decisions (new boundary/microservice, module ownership change, shared interface/contract change, new entity/table/endpoint/lifecycle state/shared API without an existing seam extension, commercial/billing document boundary change, significant cross-module refactoring, or conflict with an established decision).

| Action | Path | Responsibility |
| :--- | :--- | :--- |
| Modify | `src/routes/orders.ts:42-88` | Add validation before handler |
| Create | `src/schemas/order.schema.ts` | Zod schema + inferred type |
| Modify | `tests/orders.test.ts` | Add 400-path coverage |
| Delete | `src/legacy/order-validator.ts` | Superseded by schema |

#### Step 4.2 — Interface and data-flow changes
- **For frontend-consuming APIs:** make the contract explicit in the plan — full method + path, auth/role requirements, request fields/types/required/validation, response bodies + list envelope, statuses/enums/labels, error responses, pagination/filtering, upload/realtime details. After `implement` + `verify-backend`, the `frontend-handoff` skill compiles these into `docs/handoffs/<area>-frontend.md`; gaps here become frontend blockers.
- New or changed function signatures (before → after)
- Request/response contracts and error shapes
- Database or config changes, with migration path
- Backward-compatibility decision (breaking vs. non-breaking)
- For module `*Api` methods and command DTOs: confirm provider-language naming — no caller feature name or caller-specific calculation leaked into another module's API or shared generator.

#### Step 4.3 — Consider alternatives
For Medium/Complex plans, name at least one alternative you rejected and why. This prevents the plan from looking inevitable when it is actually a choice. For any proposed new entity/table, endpoint, lifecycle state, or shared API, the rejected alternative must include the reuse/extend option and why the three-way reuse decision did not allow it (or why a small reusable change was not appropriate).

#### Step 4.4 — Risk and rollback
- What could break, and what detects it
- Whether the change is reversible, and how
- Any dependency on another team, service, or external system

#### Step 4.5 — Enumerate Every Test Case
The plan must state every case it will test, not a summary of test levels.

1. **Build a test case matrix** with an ID, level, test file, scenario/input, and expected result for each case (see template). Cover at minimum:
   - **Happy paths** — every behavior the change adds or alters.
   - **Boundaries** — empty, minimum, maximum, off-by-one, unicode/whitespace.
   - **Invalid/null inputs** — missing fields, wrong types, malformed payloads.
   - **Error paths** — network failures, timeouts, database errors, partial failures.
   - **Authorization** — unauthenticated and unauthorized actors.
   - **UI states** — empty, loading, error, success.
   - **Regressions** — existing behavior the change could break.

   No "etc.", "similar scenarios", or "cover the edge cases": write out every case. A case that cannot be automated is still listed, marked excluded with the reason and how it is verified manually.

2. **Map cases to tasks.** Every task names its TC IDs; every TC maps to a task.

3. **Name the exact verification commands** (e.g. `npm test -- tests/orders.test.ts`) and expected pass counts.

#### Step 4.6 — Define Success Criteria (Definition of Done)
Define both:

- **Plan readiness** — the document is complete enough to implement: all required inputs recorded with sources; every task has exact paths, TC IDs, and a verification step; every AC names its proving check; developer sign-off recorded; self-review passes with no open questions.
- **Change completion** — the implementation is successful when every AC is met, every TC passes (none skipped or weakened), verification commands exit 0, out-of-scope is untouched, and no existing test regresses.

  | ID | Criterion | Verified by |
  | :--- | :--- | :--- |
  | AC-1 | [observable, binary outcome — not an activity] | `command` → expected result |

  "Works correctly" is not a criterion; "an invalid `items` payload returns `400` and writes no order row" is.

#### Step 4.7 — Group Tasks into Phases

`implement` runs one phase per session and stops at the boundary. Group the tasks so each phase is a safe stopping point:

- **Independently implementable** — no phase depends on a task scheduled in a later phase.
- **Independently verifiable** — each phase names the command that proves it is done (typecheck, focused tests, migration check).
- **Session-sized** — a phase should fit comfortably in one agent session. If a phase would take more than ~40% of a session's budget, split it.
- **Ordered by dependency** — foundational work (types, schemas, migrations, shared helpers) lands in earlier phases; consumers and integration come later.
- **Every task belongs to exactly one phase.** No orphans, no duplicates.

Then classify every unresolved item so implementation is never blocked by something that is not actually blocking:

| Classification | Meaning | Effect on `implement` |
| :--- | :--- | :--- |
| **Blocking question** | Implementation cannot proceed without an answer | Hard stop — resolve in `plan` (technical) or route back to `understand` (business) before handoff |
| **Deferred / open point** | Known, deliberately out of scope for this plan, to be revisited later | No effect — implement executes around it and must not raise it |

If you are unsure whether an item blocks, ask the developer in Step 4.8 rather than guessing. Recording a deferred idea as a blocking question stalls implementation for no reason; recording a real blocker as deferred ships broken code.

#### Step 4.8 — Mandatory Interactive Gate (Ask the Developer)
Before locking the plan, present **only the critical edge cases, business-critical test cases, and consequential architectural decisions** that need the developer's attention — omit generic/boilerplate cases (standard happy paths, routine type/null validation) and routine implementation details from the prompt, while keeping the full matrix and proof in the plan document. Also present the success criteria, the phase breakdown, the reuse/domain-fit proof summary, and the blocking/deferred split:

```text
Here are the critical business & edge test cases for review (plus <N> standard cases in the full matrix) and the definition of done:

Critical & business test cases:
- TC-<id> (Business / Edge, <test file>): <scenario> → <expected result>
- ...

Reuse & domain-fit proof (concise — new vs. reused):
- Reality map: <confirmed handoffs, identification/separation, fungible vs. non-fungible, commercial/billing boundary>
- AI domain context: <path; every affected/proposed entity mapped to its §5 entry + evidence label, §3/§7 boundary/guardrail preserved; context OPEN decisions affecting design resolved or listed>
- New entities: <new table/entity + exact grep blocking-caller count on closest existing entity + why discriminator scoping / optional child table / legacy-gating could not work, or "None — reused existing only">
- Reused/extended entities: <existing entities/tables extended or reused>
- Endpoints: <existing polymorphic endpoints extended (Request/Response DTO/discriminator) vs. new route + proof existing DTO could not handle it>
- Module APIs (provider-language check): <provider modules, domain-agnostic method/DTO names, no caller-feature leakage>
- Lifecycle ownership: <single owner per state; upstream Order macro status only; progress derived at read time>
- Capability / future variation: <credible related cases and trait/config parameterization, or "not applicable">
- Consequential decisions needing developer approval: <flow/ownership/commercial/reuse/lifecycle decisions with large blast radius, or "None">

Success criteria:
- AC-1: <observable outcome> — verified by <command/observation>
- ...

Phases (implement runs one per session):
- Phase 1 — <name>: Task 1, Task 2 — checkpoint: <command>
- Phase 2 — <name>: Task 3 — checkpoint: <command>

Blocking questions (must be empty before implement):
- None | <question>

Deferred / open points (implement will not stop for these):
- <item> — <why it does not block>

Plan ready when <readiness checks pass>; change successful when all AC are met and all TC pass with verification green.

Do these critical cases, success criteria, phases, reuse/domain-fit proof, consequential decisions, and the blocking/deferred split look right, or would you like to add, remove, or adjust any?
```

Keep the gate generic and evidence-based: ask only about decisions that materially change flow, ownership, commercial/boundary structure, reuse-vs-new, lifecycle, or have large blast radius — never hardcode feature-specific questions. If a routine implementation detail can be resolved from the guidelines and existing code, decide it in the plan rather than asking the developer.

This is the **last stage where questions are asked**. Anything left unresolved here becomes a blocking question; everything else must be classified as deferred so `implement` can run without discussion.

Incorporate the feedback and record confirmation under `## Testing strategy & Developer Sign-Off` and `## Success criteria`.

### Phase 5 — Write the Plan Document
Save to `docs/plans/YYYY-MM-DD-<task-slug>.md` using the template below. Keep it tight: describe what changes and where, not full implementations. Short pseudo-code or a 2–3 line snippet is allowed only where the approach would be ambiguous without it.

### Phase 6 — Self-Review Before Handoff
Run this checklist against the written plan. If any item fails, fix the plan before presenting it.

- [ ] Every task names exact file paths (and line ranges where known)
- [ ] Every change traces to the problem statement, a confirmed business decision from `understand`, or a settled technical decision recorded in this plan
- [ ] No task says "audit", "investigate", or "determine" — those are done
- [ ] No placeholder code ("add validation here") and no full-file dumps
- [ ] Every task has a verification step (command + expected result)
- [ ] Every planned test case is enumerated (ID, scenario/input, expected result) — no "etc." or implied cases
- [ ] Task ↔ TC mapping is complete in both directions
- [ ] Every AC is observable, binary, and names its proving check
- [ ] Plan readiness and change completion are defined, with developer sign-off
- [ ] Every referenced skill exists in `skills/*/SKILL.md`
- [ ] Out-of-scope is explicit, not implied
- [ ] No unresolved business or technical decision dependency is silently guessed
- [ ] Complexity tier matches plan length (Simple ≠ 3 pages)
- [ ] Every task belongs to exactly one phase, and no phase depends on a later phase
- [ ] Every phase is session-sized and names the check that proves it is done
- [ ] `## Blocking questions` is empty, and every unresolved item sits in `## Deferred / open points` with a reason it does not block
- [ ] `## Progress log` and `## Deviations` sections exist and are initialized
- [ ] Reality map is complete and confirmed: handoffs, identification/separation method, fungible vs. non-fungible classification, and commercial/billing boundary
- [ ] Every existing lifecycle stage in the relevant pipeline was inspected — not just the first matching entity — and every need has a three-way reuse decision recorded (extend existing / small reusable change / new with proof)
- [ ] Every proposed new entity/table, endpoint, state, or shared API references its gate row and explains why reuse/extend failed; no unproven parallel construct exists
- [ ] Every proposed new table/entity carries a quantitative `grep` coupling audit of the closest existing entity (Entity + Repository + Service + Callers) and passed the 3-pattern small-change exhaustion test
- [ ] The mandatory **Module & Layer Impact Map** is complete for every affected module (including unchanged provider modules and touched `*Api`/DTO contracts), layer/module boundaries are respected, and every new/changed cross-module edge uses provider-language `*Api` contracts
- [ ] Any technical decision marked **Pending audit** was resolved via the Reality & Reuse Gate and approved before implementation was declared unblocked
- [ ] All major technical changes (new entity/table/endpoint/state/module/shared API/lifecycle/boundary) were explicitly approved by the developer with alternatives, trade-offs, recommendation, and per-new-entity sign-off
- [ ] Existing Request/Response DTOs and discriminators were read before proposing any new route; proactive preference is to extend existing polymorphic endpoints, with zero unnecessary feature-prefixed routes
- [ ] Shared module `*Api` method/DTO names use the **provider module's** domain language — no caller feature names or caller-specific formulas
- [ ] Upstream `Order` entities do not duplicate downstream fulfillment/processing/QC/packing/visit state machines; each lifecycle state has one owning entity and progress is derived at read time
- [ ] Credible future related cases were checked: where a sibling case would require copy-pasted tables or `if (type == X)` branches, a trait/config capability is planned instead of a hardcoded vertical name
- [ ] All consequential decisions with large blast radius are settled or listed as blocking before implementation; gate questions are generic (not feature-specific) and routine decisions were not pushed to the developer
- [ ] `linengrass-ai-domain-context.md` was located/read, its evidence labels honored, and every relied-upon claim verified in source; the **AI Domain Context Check** maps every affected/proposed entity to its §5 entry, evidence label, §3/§7 guardrail, source verification, and open-decision status, with no context `OPEN DECISION` silently chosen and any context/brief/code conflict surfaced
- [ ] Context guardrails are respected (CIR only for Linen Leasing, never Short-Term Rental; no commercial/processing intent in pure logistics entities; upstream `Order` has macro status only; observation/claim separate from stock/financial mutation; physical movement separate from reservation accounting) and module boundaries from context §4 use owning-module `*Api` (no cross-module repository/entity access or table joins; missing API proposed)
- [ ] Plan complies with [linengrass-engineering-guidelines.md](./references/linengrass-engineering-guidelines.md) (module/layer boundaries, reuse-first change surface, provider-language APIs, incremental evolution, decision ownership, and explicit split between feature changes, small included improvements, and deferred legacy violations)

If a task depends on an unanswered business question, stop and route back to `understand` with that one question; if it depends on an unresolved technical decision or unapproved major change, resolve it in `plan` before locking tasks — do not fill it in yourself.

---

## Plan Document Template

```markdown
# [Task Name] — Implementation Plan

**Problem statement:** [1–2 sentences]  
**Understanding brief:** `docs/understanding/<area>.md`  
**Confirmed business flow:** `docs/understanding/<area>.md` → Final User Flow  
**AI domain context:** `docs/linengrass-ai-domain-context.md`  
**Business decisions (from understand):** [path or inline table]  
**Technical decisions (settled in this plan):** [inline table or section below]  
**Complexity:** Simple / Medium / Complex  
**Goal:** [one sentence — expanded under Success criteria]  
**Architecture:** [2–3 sentences on the approach]  

## Confirmed business flow (from understand)
[Short numbered flow summary: trigger → onboarding → step-by-step journey → exceptions → physical & commercial handoffs/document boundary; mark In Scope / Deferred, or link the understanding brief's Final User Flow.]

## Business decisions carried from understand
| # | Decision | Source | Status |
|---|---|---|---|
| BD1 | ... | User answer to Q2 | Settled |
| BD2 | ... | Recommended, accepted | Settled |

## Technical decisions settled in this plan
| # | Decision | Evidence / gate row | Source |
|---|---|---|---|
| TD1 | ... | ... | Developer-approved / audit-grounded |

## Out of scope
- ...

## Success criteria (Definition of Done)

**Plan ready to implement when:**
- [ ] All required inputs are recorded with their sources
- [ ] Every task has exact paths, TC IDs, and a verification step
- [ ] Every task belongs to exactly one phase, and every phase is session-sized
- [ ] Every AC names the check that proves it
- [ ] Reuse & domain-fit proof is complete: every new entity/endpoint/API/state has gate evidence and three-way reuse decision, and the AI Domain Context Check is complete for every affected/proposed entity
- [ ] Module & Layer Impact Map is complete for every affected module and cross-module edge
- [ ] Confirmed business flow and all major technical changes are approved by the developer
- [ ] Developer sign-off is recorded and `## Blocking questions` is empty

**Change successful when:**

| ID | Criterion | Verified by |
|---|---|---|
| AC-1 | [observable, binary outcome] | `command` → expected result |

All AC are met, all TC pass, verification commands are green, out-of-scope is untouched, and there are no regressions. If a criterion fails, change the code — never the criterion.

## Engineering design
- **Module & Layer Impact Map:**

| Module | Current responsibility | Existing `*Api` / entry points | Layer(s) affected | Change needed | Cross-module dependency | Target-architecture note |
|---|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... |

- **Data/object flow & reuse:** [Mapper considerations, Domain/Repository reuse]
- **Scope split:**
  - *Feature changes:* [changes required for the feature]
  - *Included architectural improvements:* [small improvements in scope, or "None"]
  - *Deliberately deferred:* [existing violations intentionally left unchanged]
- **Consequential decisions for approval:** [alternatives/trade-offs/recommendation, or "None"]

## Reuse & domain-fit proof

> Required. Summarize the completed **Reality & Reuse Gate** (`skills/entity-domain-design/references/reality-and-reuse-gate.md`) and link any supporting gate artifact. Missing or empty proof blocks implementation.

- **Reality map:** [confirmed handoffs, identification/separation method, fungible vs. non-fungible, commercial/billing boundary]
- **Gate artifact:** [path/section or "included below"]

| Need | Existing candidate(s) checked (all lifecycle stages) | Blocking call-site count (`grep` `file:line`) | 3-pattern check (Pass/Fail) | Three-way decision (Extend / Small change / New) | Evidence / why reuse failed |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

- **Endpoints / DTO seams:** [existing polymorphic endpoints + Request/Response DTOs/discriminators extended; any new route + proof]
- **Module APIs (provider language):** [provider module, method/DTO names; confirm no caller feature leakage]
- **Lifecycle ownership:** [single owner per state; upstream Order macro only; where read-time progress is derived]
- **Capability / future variation:** [credible related cases and trait/config parameterization, or "not applicable"]
- **AI domain context check:** [context path; table mapping each affected/proposed concept or entity → `linengrass-ai-domain-context.md` §5 entry + evidence label → §3/§7 boundary or guardrail preserved → verified in source (`file:line`) → open-decision status/resolution]
- **Consequential decisions approved at Step 4.8:** [list or "None"]

## File map
| Action | Path | Responsibility |
|---|---|---|
| Create | ... | ... |
| Modify | ... | ... |
| Delete | ... | ... |

## Phases

> `implement` executes one phase per run and stops at the boundary. Each phase must be independently implementable, independently verifiable, and small enough to fit one agent session.

### Phase 1 — [Name]
**Goal:** [what is true when this phase is done]  
**Tasks:** Task 1, Task 2  
**Checkpoint:** `command` → expected result  
**Depends on:** none

### Phase 2 — [Name]
**Goal:** ...  
**Tasks:** Task 3  
**Checkpoint:** `command` → expected result  
**Depends on:** Phase 1

## Tasks

### Task 1: [Component]
**Phase:** 1  
**Skill:** [existing skill name, or "none"]  
**Test cases:** TC-1, TC-4  
**Files:**
- Create: `exact/path`
- Modify: `exact/path:lines`
- Test: `exact/path`

- [ ] Step 1: [single action, 2–5 min]  
      Verify: `command` → expected result  
- [ ] Step 2: ...  
- [ ] Step 3: Stage for review — `git add <files>` (commit only if the developer explicitly asks)

### Task 2: ...

## Testing strategy & Developer Sign-Off

### Test case matrix
| ID | Level | Test file | Scenario / input | Expected result |
|---|---|---|---|---|
| TC-1 | Unit | `tests/path.test.ts` | [input] | [expected output/state] |
| TC-2 | Integration | `tests/path.spec.ts` | [flow] | [expected output/state] |
| TC-3 | Edge case | `tests/path.test.ts` | [boundary/error input] | [expected output/state] |
| TC-4 | Regression | `tests/path.test.ts` | [existing behavior] | [unchanged] |

- **Excluded:** [case — reason and manual check, or "None"]
- **Verify:** `command` (expected: all pass)
- **Developer sign-off:** Confirmed (YYYY-MM-DD) — test scope and success criteria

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
- [ ] None — every dependency is settled.

## Deferred / open points (non-blocking)
> Known items deliberately left out of this plan. `implement` must execute around these and must never stop to ask about them.
| # | Item | Why it does not block | Revisit when |
|---|---|---|---|
| O1 | ... | ... | ... |

## Progress log
> Written by `implement` at the end of every run. A fresh session resumes from this table alone.
| Phase | Status | Date | Verification result |
|---|---|---|---|
| Phase 1 — [Name] | not started | — | — |

## Deviations
> Appended by `implement` whenever the code differs from the plan. Never edit the plan silently.
| # | Phase | Planned | Actual | Why |
|---|---|---|---|---|
| — | — | — | — | — |
```

---

## Handoff
After saving and self-review, tell the user the plan path and offer execution:
- Point to the plan's test case matrix and success criteria as the contract for "done".
- State the phase list and confirm that `## Blocking questions` is empty — implementation may start.
- If an execution skill exists in `skills/` (e.g., `implement`), name it and note that it executes **one phase per run**, stages changes for review, and resumes from the plan's progress log.
- If not, recommend human review of the plan before implementation, then execute phase by phase with the plan open.
- **Frontend handoff:** for backend-driven features with UI impact, state that after `implement` → `verify-backend` completes, the `frontend-handoff` skill compiles `docs/handoffs/<area>-frontend.md` for manual paste into the frontend repo, then the web frontend runs `understand-frontend` (small grill) → `plan-ui` (mock HTML + UI plan) → `implement` → `verify-frontend`, or the Android React Native app runs `understand-mobile` (small grill) → `plan-mobile-ui` (phone-frame mockup + mobile UI plan) → `implement` → `verify-mobile`.
- Do not invoke `implement` or begin implementation; wait for an explicit request.
