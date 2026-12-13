---
name: plan
description: Use when you have a problem statement and settled context from the understand and grill-me-all-at-once skills, and need a concrete, phased, file-level implementation plan before touching code. Read-only on source — produces a plan document only. Do not use for single-line fixes or when the problem statement is still ambiguous.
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
Turn a problem statement + understanding brief + settled grilling decisions into a neat, executable implementation plan. The plan must be specific enough that an engineer with zero context can execute it task by task, list every test case, define what success looks like, and trace every change to a stated problem or confirmed decision.

The plan must also be **phased** and **resumable**. `implement` executes one phase per run and stops at the boundary, so every phase has to be independently implementable, verifiable, and small enough to fit one agent session. The plan carries the state that makes resuming possible: a progress log, a deviations log, and an explicit split between *blocking questions* (which stop implementation) and *deferred / open points* (which never do).

Read-only on source. Do not create, edit, delete, move, or copy source files. Do not install packages. Do not change git state. The only permitted write is the plan document at `docs/plans/YYYY-MM-DD-<task-slug>.md`.

## When to Use
- The understand skill has produced `docs/understanding/<area>.md`
- The grill-me-all-at-once skill has produced settled answers or a decisions table
- A problem statement exists in 1–2 sentences
- The change touches multiple files, has sequencing constraints, or needs coordination

Do not use for: single-file edits with a known fix, exploratory spikes where the approach is unknown (use a spike task instead), or when the problem statement is still ambiguous — route back to grill-me-all-at-once first.

## Input Contract (Gate — Do This Before Anything Else)
A plan is only as good as the context it rests on. Validate all four inputs. If any are missing, stop and say which skill to run first — do not fill the gap with assumptions.

| Input | Where it comes from | If missing |
| :--- | :--- | :--- |
| **Problem statement** (1–2 sentences) | User, or the grill session | Ask for it in one sentence. Do not proceed. |
| **Understanding brief** | `docs/understanding/<area>.md` | Run understand on the target area first. |
| **Settled decisions** | Grill answers table (Q → decision) | Run grill-me-all-at-once first. |
| **Explicit out-of-scope** | Problem statement or grill answers | Ask once. If it is still unclear but does not change what gets built, record it as a deferred open point and continue. Stop only if it is a genuine blocking question. |
| **Domain model** *(conditional: backend changes adding/modifying entities, relationships, lifecycles, balances, or domain boundaries)* | Approved output from `entity-domain-design` | Run `entity-domain-design` first and get user approval before Phase 4. |

Record the source of each input in the plan header so the plan is auditable.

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
- If a skill is referenced, name it in the relevant task as the sub-skill to use at execution time — do not invoke it during planning, **except** pre-technical-design skills like `entity-domain-design` when backend entity/domain modeling is required before Phase 4.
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

### Phase 3 — Verify Codebase Facts
The understanding brief is a snapshot; the code may have moved. Re-verify every file path and line reference the plan will rely on.

**Do:**
- Read the exact files named in the understanding brief
- Grep for the symbols and patterns the change will touch
- `git log --follow <file>` for files whose history explains constraints
- Confirm that every "modify" target still exists at the stated path
- Check the target module and touched files against [coding-standards.md](./references/coding-standards.md) (module isolation, Controller/Service/Domain/Repository layering, single responsibility, and naming) and assess the blast radius of any existing violations

**Do not:**
- Trust remembered line numbers without re-reading
- Include an "audit the codebase" step in the plan — the audit happens now, and the plan contains its results

If a fact contradicts the understanding brief, surface the contradiction and update the brief or route back to understand. Do not quietly plan around it.

### Phase 4 — Design the Change
Design before decomposing. Lock down the shape of the change so tasks fall out naturally rather than being invented ad hoc.

#### Step 4.1 — File structure first
Map every file to be created, modified, or deleted, and give each one a single responsibility following [coding-standards.md](./references/coding-standards.md):

- **Module scope:** Keep changes confined to the target module; do not modify other modules unless an API interface change is explicitly required.
- **Layering & naming:** Assign each file to its proper layer (Controller, Service, Domain, Repository) with a single responsibility, and do not rename existing methods or variables unless they violate coding standards.
- **Blast radius & incremental refactoring:** When existing code in the target module violates [coding-standards.md](./references/coding-standards.md), evaluate the **blast radius** (the scope and risk of the cleanup) before planning changes:
  - **Small blast radius:** Low-risk, localized cleanups within the immediate code being modified can be folded directly into the plan.
  - **Large blast radius:** Do **not** silently plan a sweeping refactor. Surface the issue in Step 4.8 and present the user with **2–3 scoped options** so only the coding-standards cleanup changes the user selects are included in the plan:
    1. **Minor (Minimal Scope):** Change only what is strictly required for the current task; leave surrounding legacy code untouched.
    2. **Medium (Incremental Alignment):** Apply targeted standards fixes to the touched area without a full module rewrite *(practical default when bandwidth is limited)*.
    3. **Full (Complete Cleanup):** Refactor the entire module to bring it into full compliance with these standards.
  - **Progressive improvement principle:** Because teams rarely have bandwidth for full rewrites on every task, favor small or medium incremental improvements so existing modules steadily converge toward full compliance over successive changes without unnecessary risk or delivery delays.

| Action | Path | Responsibility |
| :--- | :--- | :--- |
| Modify | `src/routes/orders.ts:42-88` | Add validation before handler |
| Create | `src/schemas/order.schema.ts` | Zod schema + inferred type |
| Modify | `tests/orders.test.ts` | Add 400-path coverage |
| Delete | `src/legacy/order-validator.ts` | Superseded by schema |

#### Step 4.2 — Interface and data-flow changes
- New or changed function signatures (before → after)
- Request/response contracts and error shapes
- Database or config changes, with migration path
- Backward-compatibility decision (breaking vs. non-breaking)

#### Step 4.3 — Consider alternatives
For Medium/Complex plans, name at least one alternative you rejected and why. This prevents the plan from looking inevitable when it is actually a choice.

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

- **Plan readiness** — the document is complete enough to implement: all four inputs recorded with sources; every task has exact paths, TC IDs, and a verification step; every AC names its proving check; developer sign-off recorded; self-review passes with no open questions.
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
| **Blocking question** | Implementation cannot proceed without an answer | Hard stop — route back to plan/grill |
| **Deferred / open point** | Known, deliberately out of scope for this plan, to be revisited later | No effect — implement executes around it and must not raise it |

If you are unsure whether an item blocks, ask the developer in Step 4.8 rather than guessing. Recording a deferred idea as a blocking question stalls implementation for no reason; recording a real blocker as deferred ships broken code.

#### Step 4.8 — Mandatory Interactive Gate (Ask the Developer)
Before locking the plan, present **only the critical edge cases and business-critical test cases** that need the developer's attention — omit generic/boilerplate cases (standard happy paths, routine type/null validation) from the prompt, while keeping the full matrix in the plan document. Also present the success criteria, the phase breakdown, the blocking/deferred split, and — **whenever large blast-radius violations of [coding-standards.md](./references/coding-standards.md) were found** — the 2–3 refactoring scope options so only the user-approved coding-standards changes are included in the plan:

```text
Here are the critical business & edge test cases for review (plus <N> standard cases in the full matrix) and the definition of done:

Critical & business test cases:
- TC-<id> (Business / Edge, <test file>): <scenario> → <expected result>
- ...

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

Coding-standards refactoring scope (include only if large blast-radius violations exist):
- Minor (Minimal): <change only what is strictly required for the task>
- Medium (Incremental — recommended when bandwidth is limited): <targeted standards fixes in the touched area>
- Full (Complete): <bring the entire module into full compliance>

Plan ready when <readiness checks pass>; change successful when all AC are met and all TC pass with verification green.

Do these critical cases, success criteria, phases, and the blocking/deferred split look right, or would you like to add, remove, or adjust any?
```

This is the **last stage where questions are asked**. Anything left unresolved here becomes a blocking question; everything else must be classified as deferred so `implement` can run without discussion.

Incorporate the feedback and record confirmation under `## Testing strategy & Developer Sign-Off` and `## Success criteria`.

### Phase 5 — Write the Plan Document
Save to `docs/plans/YYYY-MM-DD-<task-slug>.md` using the template below. Keep it tight: describe what changes and where, not full implementations. Short pseudo-code or a 2–3 line snippet is allowed only where the approach would be ambiguous without it.

### Phase 6 — Self-Review Before Handoff
Run this checklist against the written plan. If any item fails, fix the plan before presenting it.

- [ ] Every task names exact file paths (and line ranges where known)
- [ ] Every change traces to the problem statement or a settled grill decision
- [ ] No task says "audit", "investigate", or "determine" — those are done
- [ ] No placeholder code ("add validation here") and no full-file dumps
- [ ] Every task has a verification step (command + expected result)
- [ ] Every planned test case is enumerated (ID, scenario/input, expected result) — no "etc." or implied cases
- [ ] Task ↔ TC mapping is complete in both directions
- [ ] Every AC is observable, binary, and names its proving check
- [ ] Plan readiness and change completion are defined, with developer sign-off
- [ ] Every referenced skill exists in `skills/*/SKILL.md`
- [ ] Out-of-scope is explicit, not implied
- [ ] No unresolved grill dependency is silently guessed
- [ ] Complexity tier matches plan length (Simple ≠ 3 pages)
- [ ] Every task belongs to exactly one phase, and no phase depends on a later phase
- [ ] Every phase is session-sized and names the check that proves it is done
- [ ] `## Blocking questions` is empty, and every unresolved item sits in `## Deferred / open points` with a reason it does not block
- [ ] `## Progress log` and `## Deviations` sections exist and are initialized
- [ ] Plan complies with [coding-standards.md](./references/coding-standards.md) (module-scoped, single-responsibility layers, and any coding-standards refactoring reflects only the user's approved scope)

If a task depends on a grill question that was never answered, stop and route back to grill-me-all-at-once with that one question — do not fill it in yourself.

---

## Plan Document Template

```markdown
# [Task Name] — Implementation Plan

**Problem statement:** [1–2 sentences]  
**Understanding brief:** `docs/understanding/<area>.md`  
**Grill decisions:** [path or inline table]  
**Complexity:** Simple / Medium / Complex  
**Goal:** [one sentence — expanded under Success criteria]  
**Architecture:** [2–3 sentences on the approach]  

## Settled decisions carried into this plan
| # | Decision | Source |
|---|---|---|
| D1 | ... | User answer to Q2 |
| D2 | ... | Recommended, accepted |

## Out of scope
- ...

## Success criteria (Definition of Done)

**Plan ready to implement when:**
- [ ] All four inputs are recorded with their sources
- [ ] Every task has exact paths, TC IDs, and a verification step
- [ ] Every task belongs to exactly one phase, and every phase is session-sized
- [ ] Every AC names the check that proves it
- [ ] Developer sign-off is recorded and `## Blocking questions` is empty

**Change successful when:**

| ID | Criterion | Verified by |
|---|---|---|
| AC-1 | [observable, binary outcome] | `command` → expected result |

All AC are met, all TC pass, verification commands are green, out-of-scope is untouched, and there are no regressions. If a criterion fails, change the code — never the criterion.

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
- Do not invoke `implement` or begin implementation; wait for an explicit request.
