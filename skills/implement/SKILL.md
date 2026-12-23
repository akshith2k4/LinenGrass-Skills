---
name: implement
description: Use when a plan document from the plan skill exists and you are ready to write code. Executes exactly one plan phase per run, verifies that phase, stages the changes for review instead of committing, and reports in a fixed checklist format. Enforces strict test integrity.
allowed-tools: "Read Grep Glob Write Edit Bash(git:, ls:, find:, cat:, npm:, pnpm:, yarn:, node:, npx:*)"
metadata:
  author: LinenGrass
  tags:
    - implementation
    - coding
    - testing
---

# Implement a Linengrass Plan

## Overview

Execute **one phase of the plan per run** on a dedicated branch, verify that phase, stage the changes for review, and stop.

Why phases: implementing a whole plan in a single session exhausts the context budget, strands work mid-flight when it runs out, and leaves no record of what actually landed. A phase is the unit of review, the unit of resume, and the unit of token budget. The developer always knows which phase is done, which is next, and how to continue in a fresh session.

Each run:

1. **Resume** — read the plan's progress log, pick the first phase that is not finished.
2. **Implement the phase fully** — every task in it, complete, no placeholders.
3. **Verify the phase once** — using the test scope the plan already signed off.
4. **Stage, don't commit** — leave a diff the developer can actually review.
5. **Report in the fixed format** — the report is the review artifact.

Within a phase, this skill still rejects the incremental loop of "small change → test → commit → repeat", which produces minimal, fragile patches that satisfy isolated assertions while obscuring integration defects.

Test integrity is non-negotiable: a test that was weakened, skipped, or mocked into passing is a failed implementation, not a successful one.

## Execution Only — No Discussion

This is the rule that separates implement from every other stage. Business discovery happened in `understand`; technical questions and approvals happened in `plan`. It does not happen here.

- **The plan is the spec.** Execute it. Do not re-open settled decisions, do not re-litigate out-of-scope items, and do not ask the developer to "unblock" something the plan already classified as deferred.
- **A deferred or out-of-scope item is not a blocker.** Execute around it, list it in the report's deferred section, and keep going. Never pause the run for it.
- **Do not ask which tests to run** when the plan already records a signed-off scope.
- **Do not ask for approval** before implementing a task the plan already describes.

There are exactly two legitimate reasons to stop and talk to the developer:

1. The plan's `## Blocking questions` section is non-empty — route back to `plan`.
2. You discover the plan is factually wrong or impossible as written — record it in the plan's `## Deviations` and ask **one** specific question.

Everything else — a nicer approach you would have chosen, an idea for later, an ambiguity you can resolve from the code — gets written into the plan's notes and the run continues.

## Local-Only Policy

Work stays local.

- Never `git push`, open a PR, or merge unless the developer explicitly says to publish this branch in this session.
- **Stage by default. Do not commit.** A commit makes the working tree clean and hides the diff the developer needs to review. Leave changes staged so `git diff --staged` shows them.
- Commit only when the developer explicitly asks for a commit in this session. A commit is not a push request. If unsure, ask.
- Handoff ends at local review.

## When to Use

- A plan document exists at `docs/plans/YYYY-MM-DD-<task>.md`
- The plan groups its tasks into phases (a Simple-tier plan may be a single phase)
- The plan's `## Blocking questions` section is empty
- The developer has explicitly asked to execute the plan

Do not use for: exploratory work (use a spike), planning (use plan), or when the plan still has blocking questions — route back to plan.

## Input Contract (Gate — Before Any Change)

| Input | Where it comes from | If missing |
| :--- | :--- | :--- |
| **Plan document** | `docs/plans/YYYY-MM-DD-<task>.md` | Stop. Run the plan skill first. |
| **Phases defined** | Plan's `## Phases` section | Stop. Route back to plan to group the tasks into phases. |
| **No blocking questions** | Plan's `## Blocking questions` is empty | Stop. Route back to plan. |
| **Reuse proof** (backend: `## Reuse & domain-fit proof`; frontend/mobile: `## UI & state reuse proof`) | Plan's reuse-proof section (Reality & Reuse Gate for backend / UI Reuse & State Gate for web frontend / Mobile UI Reuse & State Gate for mobile) | Stop. Route back to `plan` (backend, or `entity-domain-design` if the gate is missing), `plan-ui` (web frontend), or `plan-mobile-ui` (mobile) — do not implement a plan without completed reuse proof. |
| **Existing-module impact alignment** *(frontend/mobile plans)* | Brief's `Existing module impact` table vs plan's Screen & Route Impact Map / `## Existing module impact` | Stop. Route back to `plan-ui` (web) or `plan-mobile-ui` (mobile) if a brief touchpoint marked `changes in module` is missing from the plan, marked untouched/display-only, or deferred without recorded developer sign-off. Do not execute around it. |
| **Visual mockup approval (mockup-first plans)** | Plan's `## Design & visual approval` / Phase 0 | Do not start code phases until Phase 0 mockup approval is recorded in `## Progress log`. |
| **Deferred points classified** | Plan's `## Deferred / open points` | Do **not** stop. Execute around them and log anything you touch under `## Deviations`. |
| **Signed-off test scope** | Plan's "Testing strategy & Developer Sign-Off" | Ask once, record the answer in the plan, then continue. |
| **Clean working tree** | `git status --porcelain` is empty | Ask the user to commit the previous phase (or stash unrelated work); do not proceed. Each phase's diff must be reviewable in isolation. |
| **Green baseline** | Existing tests pass on main/base, or the previous phase's recorded green result | Run the existing suite once on a fresh branch. If it is already red, surface that before branching — do not "fix it later". |

A deferred item, an out-of-scope note, or an idea for later never fails this gate. Only a missing reuse proof, a blocking question, a brief existing-module touchpoint missing/misaligned in the plan, or an unapproved mockup-first gate does. Never put a confirmed-flow module the plan dropped into `## Deviations` to proceed — stop and route back.

## Resume Protocol (Run This First)

Read the plan's `## Progress log` before touching anything else.

1. Find the first phase whose status is not `staged` or `committed` — that is this run's phase.
2. If a phase is marked `in progress`, resume **that** phase. Do not start the next one.
3. If the previous phase's changes are still staged, ask the developer to commit them before starting the next phase — never stack a new phase on top of an unreviewed one.
4. If every phase is `staged` or `committed`, say so and stop.

A fresh session must be able to continue from the plan alone. That is why the progress log is written at the end of every run.

## The Process

> The stages below are the steps of a single run. "Phase" always means a phase of the **plan**; "Stage" always means a step of this run.

### Stage 1 — Create the Branch (Hard Gate)

No source edits until the branch exists. Check the current branch and create a new one before the first Write/Edit.

#### Step 1.1 — Name the branch

Derive the branch name from the plan filename slug, prefixed by type:

- `feat/<slug>` — new capability
- `fix/<slug>` — defect repair
- `refactor/<slug>` — behavior-preserving change
- `docs/<slug>` — documentation only
- `chore/<slug>` — tooling, deps, CI

Example: plan `docs/plans/2026-11-24-order-validation.md` → `feat/order-validation`.

#### Step 1.2 — Branch from a known base

```bash
git switch main                       # or the plan's stated base
git pull --ff-only
git switch -c feat/order-validation
```

On a resume run, the branch already exists — switch to it instead of creating it.

#### Step 1.3 — Confirm

```bash
git branch --show-current            # must show the new branch
```

If the working tree was dirty and the user insisted on proceeding, do not silently carry uncommitted changes onto the branch — stop and ask.

### Stage 2 — Establish the Baseline (Read-Only)

Before writing code, capture the starting state so later failures are attributable to the plan, not to pre-existing breakage.

1. **Fresh branch:** run the existing test suite once (e.g. `npm test`) and record the result.
2. **Resume run:** the baseline is the previous phase's recorded green result in the progress log. Do not re-run the full suite just to re-establish it — run only this phase's scope.
3. If the baseline is red, do not proceed. Report the failing tests and ask whether to (a) fix them first on a separate `fix/` branch, or (b) declare them pre-existing and proceed with them recorded.
4. Record: which tests pass, which fail, which are skipped, and why.

This baseline is the contract for "did I break something".

### Stage 3 — Implement This Plan Phase (No Behavioral Testing Yet)

This is the core stage. Implement every task in the current plan phase before any behavioral test run or verification loop.

#### Step 3.1 — Read the whole plan, then the phase

Read the entire plan document end-to-end before writing a single line — later phases depend on the interfaces this one creates:

- File map, all phases, dependencies, interfaces, data-flow, risks, rollback
- Reuse proof (`## Reuse & domain-fit proof` for backend plans, `## UI & state reuse proof` for frontend plans) and settled decisions — these are binding
- AI domain context check (in the reuse proof) and the guardrails of `linengrass-ai-domain-context.md` §3/§4/§5/§7 — binding boundaries
- Out-of-scope — explicitly not yours to add
- Deferred / open points — these are explicitly *not* yours to resolve
- Testing strategy — note it, do not run it yet

Then read every file **this phase** names, at the exact paths and line ranges. If a path has moved, stop and update the plan or surface the drift. Do not start coding with partial context.

#### Step 3.2 — Implement every task in the phase, without stopping

Work through this phase's tasks in order. Do not reorder, skip, or merge tasks unless the plan says so or you discover a dependency — and if you discover one, append a note to the plan's `## Deviations` section; do not silently deviate.

Do **not** start the next phase, even if the current one finishes early. The phase boundary is a hard stop.

For each task, build it fully:

- Implement the complete behavior the task describes, including edge cases, error paths, validation, and integration points named in the plan.
- Follow Linengrass conventions already present in surrounding code.
- Follow the plan's **AI Domain Context Check** and `linengrass-ai-domain-context.md` guardrails: keep entity ownership boundaries (Order owns only its macro lifecycle; CIR only for Linen Leasing; no commercial intent in pure logistics entities), call other modules through their `*Api` (never inject another module's repository/entities or join its tables), never mutate stock or financial state from observations or unapproved claims, don't reuse legacy duplicate fields/statuses (`rentalOrderStatus`, `rentalCharge`), and preserve source references and auditability.
- If the task names a skill (e.g. `linengrass-api-validation`), apply that skill's instructions in full.
- Keep interfaces consistent across tasks and across phases — later phases build on earlier ones, so do not leave a task half-done expecting a later test to catch it.

#### Step 3.3 — Implement the BEST, not the smallest satisfying change

Do not do minimal patches that merely satisfy the task wording.

**Prohibited minimalism:**

- Hard-coding a value just to make one path work while the plan calls for a general solution
- Implementing only the happy path and leaving error / edge handling "for later"
- Copy-pasting a pattern instead of reusing the helper / abstraction the plan names
- Leaving TODOs, placeholders, `// TODO: handle this`, stubbed functions, or commented-out code
- Writing code that passes a single imagined test but would break on the next phase's integration

**Required quality bar:**

- **Complete**: every task in this phase is fully implemented, including its stated edge cases
- **Coherent**: the tasks fit together as one change — shared types, shared validation, shared error shapes, no duplicated logic
- **Clean**: no dead code, no debug logs, no commented-out code, no unused imports
- **Consistent**: naming, structure, and error handling match the surrounding codebase
- **Reviewed by you**: re-read your own diff (`git diff`) before moving to verification — check for missed tasks, inconsistent interfaces, and leftover placeholders

#### Step 3.4 — Do NOT run behavioral test suites, do NOT commit

During Stage 3:

- **Do not run behavioral test suites** — not focused tests, not full suite, not test-driven debugging loops. The first test run happens in Stage 4, after this phase's implementation is done.
- **Do not commit**. The work stays uncommitted so the developer can review the diff.
- **Do not mark tasks complete one-by-one as a substitute for finishing**. Update the plan once, at the end of the run (Step 7.2).
- **Non-destructive syntax & typechecks are permitted**: `tsc --noEmit`, `mypy`, or equivalent, to confirm cross-file types align and the phase compiles. This unblocks writing and verifies interface consistency without running premature behavioral tests.

If you discover the plan is wrong, incomplete, or contradictory mid-phase: record it under `## Deviations`. Stop **only** if the phase is impossible as written — then ask one specific question. Never stop for a deferred item.

### Stage 4 — Phase Verification Gate

Testing is mandatory — but it happens once, after this phase's implementation is done.

#### Step 4.1 — Use the plan's signed-off scope

The plan's `## Testing strategy & Developer Sign-Off` section is the default scope. Run exactly that. Do not ask again.

Ask the developer only if the plan records no scope. In that case, present the options once:

```text
Implementation of this phase is complete. Which tests should I run?

A) Focused: only tests touching the files I changed
   → <list of test files that cover the changed code>

B) Changed-scope: focused tests + tests for direct dependents
   → adds <list>

C) Full suite: project's standard command (`npm test`)
   → ~<N> tests, estimated <time>

D) Specific: you name the files/patterns (e.g. "tests/orders/*.test.ts")
```

#### Step 4.2 — Record the choice

Write the scope actually used into the plan's `## Testing strategy & Developer Sign-Off` section, with the date. Reuse it for every later phase unless the change touches an area outside the recorded scope.

#### Step 4.3 — Run and report honestly

Run the scope once against the complete phase implementation. Report:

- The exact command
- Pass / fail / skip counts
- The names of any failing or skipped tests
- Whether skipped tests are skipped by the project (pre-existing) or by this change (new — must be justified)
- Typecheck / lint result (if the project has them) — run them here, as part of this single verification pass, not during Stage 3

**Frontend plans:** the plan's signed-off scope includes the commands recorded in its Testing strategy (for example `npm run build`, scoped ESLint on changed paths, `npm run test:run` when configured) — run those here. The plan's **UI / browser verification matrix** is for live browser verification with `verify-frontend` after implementation; do not claim live UI scenarios passed from static/unit tests, and note them as pending `verify-frontend` in the report. Still run any unit/model/service tests named by the plan's `Test case matrix`.

**Mobile plans:** the plan's signed-off scope includes the commands recorded in its Testing strategy (for example `npx tsc --noEmit`, `npm run lint`, `npm test` when configured) — run those here. The plan's **Android verification matrix** is for live Android verification with `verify-mobile` after implementation; do not claim live Android/device scenarios (permissions, offline, back button, logcat) passed from static/unit tests, and note them as pending `verify-mobile` in the report. Still run any unit/model/service tests named by the plan's `Test case matrix`.

### Stage 5 — Test Integrity Rules (No Cheating)

A test that passes because it was weakened hides a real defect. Never perform any of these actions:

| Prohibited action | Why it is cheating |
| :--- | :--- |
| `it.skip` / `xit` / `@pytest.mark.skip` / `test.todo` added by this change | Suppresses a signal without fixing the cause |
| Deleting an assertion, or replacing a specific assertion with `expect(x).toBeDefined()` / `assert x is not None` | Weakens the contract the test was meant to enforce |
| Loosening a numeric/string matcher to make an output pass (`toBeCloseTo(…, 0)`, `toContain("")`) | Hides an incorrect value |
| Mocking the unit under test (mocking the function/class/module you are supposed to be testing) | The test no longer tests the code |
| Stubbing a dependency to return the value the assertion expects, when the real dependency would not | Circular test — green by construction |
| Wrapping the failing call in `try/except` / `try/catch` that swallows the error | Converts a failure into a pass |
| Adding `// @ts-ignore` / `# type: ignore` / `as any` to silence the typechecker on the changed code | The type error is real; silencing it is not fixing it |
| Marking a test as `xfail` (pytest) or `expect(...).rejects` without the rejection being the intended behavior | Same as skip |
| Rewriting the test's expected value to match the actual (buggy) output | The test is the spec; the code is what must change |
| Commenting out a failing test and leaving a TODO | It is a skip with extra steps |
| Using `--forceExit`, `--passWithNoTests`, or config that hides failures | Makes the command lie |

If a test fails and you believe the test is wrong, do not edit it. Stop and ask the developer:

> *"Test X asserts Y but the code produces Z. Which is correct — should the code change, or should the test change? I will not edit the test without your confirmation."*

Legitimate test additions are still welcome: new tests for new behavior, new tests covering the fix, and new edge-case coverage are all encouraged — the rules above target weakening, not adding.

If a test must be skipped for a real external reason (e.g. requires a live service unavailable in CI), surface it explicitly, tag it with the reason and a tracking reference, and get the developer's written acknowledgement in the session. Skipping is never silent.

### Stage 6 — Fix Loop (Fix Code, Re-Test, No Shortcuts)

If the Stage 4 run fails:

1. **Diagnose against the full phase implementation**. Do not assume the last task is the culprit — the failure may be an integration issue between tasks that only appears when the whole phase is together.
2. **Fix the code, not the test**. See Stage 5. If the test is the spec, the code must change.
3. **Re-run the same scope from Stage 4**. Do not narrow the scope to hide the failure.
4. **Repeat until green**. Do not stage, do not declare done, and do not ask to weaken a test to get to green.

If a fix requires deviating from the plan, append a `## Deviations` note and tell the developer.

### Stage 7 — Stage Changes for Review, Update the Plan, Report

Only after this phase passes the approved verification scope.

#### Step 7.1 — Stage, do not commit

```bash
git add <specific files>          # not `git add -A`
git status --short
```

Rules:

- **Staged, not committed, is the default end state.** The developer reviews with `git diff --staged`.
- Commit only if the developer explicitly asked for a commit in this session. Then use one commit per phase, with a message that ties to the plan and phase: `git commit -m "<type>(<scope>): <phase summary>"`.
- Never `git add -A`. Stage specific files so unrelated work is not swept in.
- Do not stage generated artifacts, secrets, or `.env` files.
- Do not amend or force-push a shared branch.

#### Step 7.2 — Update the plan document

The plan is the resume point for the next session. Write to it before reporting:

- `## Progress log` — set this phase's status (`staged` / `committed`), the date, and the verification result.
- `## Deviations` — every place the implementation differed from the plan, with the reason.
- `## Testing strategy & Developer Sign-Off` — what ran and the result.
- Task, AC, and TC checkboxes in the plan — reflect reality, not intent.

#### Step 7.3 — Phase verification checklist

Before declaring the phase done:

- [ ] Every task in this phase is fully implemented (not minimally satisfied) and checked off
- [ ] The approved test scope ran at least once after the last change, and the result is green and reported
- [ ] No test was skipped, weakened, or mocked into passing (re-check against Stage 5)
- [ ] Typecheck / lint pass (if the project has them)
- [ ] The plan's progress log, testing strategy, and deviations sections are updated
- [ ] Branch name matches the convention and the phase's changes are staged (or committed, if explicitly requested)
- [ ] No push, PR, or merge was performed — everything exists locally
- [ ] No secrets, debug logs, TODOs, placeholders, or stray files in the diff (`git diff --staged` reviewed)
- [ ] The next phase was **not** started

## Mandatory Response Format

The final message of every run must use exactly this shape. The developer reviews from this report — prose summaries are not a substitute.

```text
## Phase <N> — <phase name> — <staged | committed>

**Plan:** docs/plans/<file>.md
**Branch:** <branch>
**Review the diff:** `git diff --staged`

### Tasks
| Task | Status | Files touched |
|---|---|---|
| Task 1 — <name> | ✅ done | `path`, `path` |
| Task 2 — <name> | ✅ done | `path` |

### Acceptance criteria & test cases
| ID | Status | Evidence |
|---|---|---|
| AC-1 | ✅ met | `command` → result |
| TC-1 | ✅ pass | `tests/path.test.ts` |
| TC-4 | ⏭️ not in this phase | Phase <M> |

### Verification
- Command: `<exact command>`
- Result: <N> passed, <N> failed, <N> skipped (<pre-existing | new — justified>)
- Typecheck / lint: <result>

### Deviations from the plan
- None | <what differed, why>

### Deferred / out of scope (not blocking)
- <item> — <why it does not block this phase>

### Still open
- <anything the developer must decide or verify> | None

### Next
- Review and commit this phase's staged changes before resuming.
- Remaining phases: <Phase N+1 — name>, ...
- Resume with: "implement phase <N+1> of docs/plans/<file>.md"
```

If you cannot fill every section from evidence, the phase is not done. Do not replace this report with a paragraph.

## Model and Budget Guidance

- The plan is the spec, so implementation is largely mechanical. Run this skill on a low-cost model by default and escalate to a stronger model only when a phase fails verification for a reason the plan does not explain, or when the plan is genuinely ambiguous.
- One phase per session. If a phase will not fit in the remaining budget, stop at the phase boundary, mark it `in progress` in the progress log, and say so — do not silently continue into the next phase.

## Handoff

End every run with the mandatory report above, then stop. Do not begin the next phase. The developer reviews the staged diff and decides when to continue — typically in a fresh session.

When a **backend** plan with frontend/UI impact finishes its final phase and has passed `verify-backend`, remind the developer to run the `frontend-handoff` skill in the backend repo to compile `docs/handoffs/<area>-frontend.md` (manual paste into the frontend repo) before running the frontend track: web `understand-frontend` small grill → `plan-ui` mock HTML + UI plan → `implement` → `verify-frontend`, or mobile `understand-mobile` small grill → `plan-mobile-ui` phone-frame mockup + mobile UI plan → `implement` → `verify-mobile`.
