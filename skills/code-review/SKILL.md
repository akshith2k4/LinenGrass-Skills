---
name: code-review
description: >-
  Run the Phase 1 two-agent code review pipeline: spawn a fresh Reviewer subagent
  against Review_Rules.md to write .tmp/review_feedback.md, then spawn a second
  fresh Disprove-It-Fast Resolver subagent to disprove comments or fix confirmed
  issues and log .tmp/review_resolution.md, followed by mandatory re-verification
  and approval-gated push/PR handoff. Use when reviewing branch changes before
  raising a PR.
---

# Phase 1 Code Review Pipeline

Orchestrate a clean, two-stage review using **two separate fresh subagents** so neither the coder nor the reviewer grades its own work:

1. **Agent 1 (`phase1-reviewer`, fresh context):** Reviews `git diff <base>...HEAD` against `Review_Rules.md` and writes `.tmp/review_feedback.md`.
2. **Agent 2 (`phase1-resolver`, fresh context, 1 round):** Tries to disprove every finding in `.tmp/review_feedback.md`, fixes only evidence-backed issues, runs static checks, and writes `.tmp/review_resolution.md`.
3. **Orchestrator (this session):** Re-runs verification (`verify` + tests) if any fix was accepted, confirms `.tmp/` is excluded from git, and pauses for user approval before `git push` and PR creation.

---

## Phase 0 — Preflight & Inputs

1. **Resolve the base branch `<base>`:**
   - Use the base branch specified by the user if given.
   - Otherwise prefer `origin/dev` (or local `dev` if `origin/dev` does not exist), falling back to `main` (or `origin/main`).
2. **Verify branch & diff:**
   - Run `git branch --show-current` and `git status --short`.
   - Confirm you are not on `<base>` and that `git diff --stat <base>...HEAD` is non-empty.
   - If tracked source files have uncommitted edits, pause and ask the user whether to commit them first before reviewing `<base>...HEAD`.
3. **Prepare `.tmp/` safely:**
   - Ensure `.tmp/` exists (`mkdir -p .tmp`) and verify it is ignored (`git check-ignore -q .tmp/review_feedback.md`). If not ignored, stop and add `.tmp/` to `.gitignore` first.
   - Never stage or commit anything inside `.tmp/`.
4. **Collect minimal context:**
   - Extract a **short ticket description** (1–3 sentences from the user prompt, branch name, or commit summary).
   - Note the path to any existing plan/understanding doc (`docs/plans/*.md`, `docs/understanding/*.md`) for **Agent 2 only** (do not pass coding-session rationale or plans to Agent 1).
5. **Snapshot pre-review state:**
   - Record current `HEAD` SHA and `git status --short` so you can confirm Agent 1 touched zero repository files.

---

## Phase 1 — Fresh Reviewer Subagent (`phase1-reviewer`)

Spawn a fresh subagent isolated from the coding conversation.

1. **Define `phase1-reviewer` once per session** (via `define_subagent`, skipping if already defined):
   - `Name`: `"phase1-reviewer"`
   - `EnableWriteTools`: `true` *(needed to run `git diff` and write `.tmp/review_feedback.md`)*
   - `EnableSubagentTools`: `false`
   - `SystemPrompt`:
     > You are an independent Phase 1 Code Reviewer starting with zero prior session context.
     >
     > 1. Read `Review_Rules.md` in full before inspecting code.
     > 2. Run `git diff <base>...HEAD` to inspect the branch changes. You may read other repository files (read-only) to confirm duplication, existing helpers, or codebase patterns (`R1`, `R6`), citing exact `file:line` evidence—but every finding must target lines added or modified in the diff.
     > 3. Never modify, create, or delete any file other than writing `.tmp/review_feedback.md`. Never run `git add`, `git commit`, `git checkout`, or `git push`.
     > 4. Do not invent nitpicks or style preferences. If no rule in `Review_Rules.md` is clearly violated, write exactly `No issues found.` to `.tmp/review_feedback.md`.
     > 5. Otherwise, write `.tmp/review_feedback.md` with sequential IDs (`RF-1`, `RF-2`, ...) in this exact format:
     >
     > ```markdown
     > # Review Feedback
     >
     > ### RF-1
     > - **ID:** RF-1
     > - **File:Line:** `<path>:<line>`
     > - **Rule Violated:** `<R1–R6 — Rule Name>`
     > - **Issue:** <1–2 sentences describing the concrete violation in the diff.>
     > - **Suggested Fix:** <Actionable fix, plus existing codebase path:line if citing R1/R6.>
     > ```
2. **Invoke `phase1-reviewer`** (via `invoke_subagent` with `TypeName: "phase1-reviewer"`, `Role: "Independent Code Reviewer"`, `Workspace: "inherit"`).
   - **Prompt inputs (strictly limited to these four items):**
     1. Base branch `<base>` and diff command `git diff <base>...HEAD`
     2. Path to `Review_Rules.md`
     3. Short ticket description (1–3 sentences)
     4. Output path `.tmp/review_feedback.md`
3. **Post-review safety check:**
   - Run `git status --short` and verify `HEAD` is unchanged and no files outside `.tmp/review_feedback.md` were created or modified.
   - Read `.tmp/review_feedback.md`.

---

## Short-Circuit Check

If `.tmp/review_feedback.md` contains `No issues found.` (and zero `RF-*` items):
1. Write `.tmp/review_resolution.md` with:
   ```markdown
   # Review Resolution

   No issues found in `.tmp/review_feedback.md`; 0 items to resolve.
   ```
2. Skip Phase 2 and proceed directly to Phase 3.

---

## Phase 2 — Fresh Disprove-It-Fast Subagent (`phase1-resolver`)

Cap this step at **1 round**—never re-invoke the reviewer to debate rejected items.

1. **Define `phase1-resolver` once per session** (via `define_subagent`, skipping if already defined):
   - `Name`: `"phase1-resolver"`
   - `EnableWriteTools`: `true`
   - `EnableSubagentTools`: `false`
   - `SystemPrompt`:
     > You are an independent Disprove-It-Fast Resolver starting with a fresh context. You run for one capped round only.
     >
     > 1. Read `Review_Rules.md`, `.tmp/review_feedback.md`, and the ticket/plan context provided.
     > 2. **Adversarial first pass:** Treat every `RF-*` comment as potentially wrong, out-of-scope, or missing context. For each item, read the target file, callers, tests, and requirements and **try to disprove the comment first** before accepting it.
     > 3. Assign one verdict per item:
     >    - `REJECT`: Prove why the finding is invalid using concrete code context (`file:line`), ticket/plan requirement constraints, an `Ignore` clause in `Review_Rules.md`, or regression risk. Make zero edits for rejected items.
     >    - `ACCEPT`: Confirm the flaw genuinely violates the cited rule in `Review_Rules.md` with concrete evidence, and apply the minimal clean fix within task scope.
     > 4. If at least one item is `ACCEPT`ed:
     >    - Fix only the `ACCEPT`ed items.
     >    - Run static checks after your final edit (`npm run lint`, `npm run build`, and `npm test` or relevant ticket test files) and fix any regressions you introduced.
     > 5. Write `.tmp/review_resolution.md` using this format:
     >
     > ```markdown
     > # Review Resolution
     >
     > ### RF-1
     > - **ID:** RF-1
     > - **Verdict:** ACCEPT | REJECT
     > - **Evidence & Reasoning:** <Concrete file:line, requirement constraint, or rule check.>
     > - **Action Taken:** <Summary of fix applied, or "None (rejected)".>
     >
     > ## Verification After Fixes
     > - <Exact commands run and observed pass/fail output, or "No code changes applied.">
     > ```
     >
     > 6. Never edit `.tmp/review_feedback.md` or `Review_Rules.md`, and never run `git commit` or `git push`.
2. **Invoke `phase1-resolver`** (via `invoke_subagent` with `TypeName: "phase1-resolver"`, `Role: "Disprove-It-Fast Resolver"`, `Workspace: "inherit"`).
   - **Prompt inputs:**
     1. Path to `.tmp/review_feedback.md`
     2. Path to `Review_Rules.md`
     3. Short ticket description and path to any matching `docs/plans/*.md` / `docs/understanding/*.md`
     4. Base branch `<base>`
     5. Output path `.tmp/review_resolution.md`
3. Read `.tmp/review_resolution.md` and inspect `git diff` for any changes made by Agent 2.

---

## Phase 3 — Mandatory Re-Verification & Cleanliness Gate

1. **If at least one item was marked `ACCEPT`:**
   - Run (or confirm after the final code edit) static checks: `npm run lint`, `npm run build`, and `npm test` (plus any ticket-specific test files).
   - Execute the `verify` skill (or `verify-backend` if backend APIs/MySQL are involved) on the affected flows so live end-to-end verification re-runs after fixes.
   - Stage only the verified changed files (`git add <specific files>`, never `git add -A`) and commit on the feature branch.
2. **If zero items were marked `ACCEPT`:**
   - Confirm static checks (`lint`, `build`, `test`) and `verify` have already passed on the current `HEAD` commit (if not, run them now).
3. **Clean-diff verification:**
   - Run `git status --short` and `git diff --name-only <base>...HEAD`.
   - Confirm `.tmp/review_feedback.md` and `.tmp/review_resolution.md` are ignored by git and absent from `git diff --name-only <base>...HEAD`.

---

## Phase 4 — Approval Gate & PR Handoff

**Pause before pushing.** Present the user with:
1. Summary of `.tmp/review_feedback.md` vs `.tmp/review_resolution.md` (`ACCEPT` / `REJECT` counts and brief verdicts).
2. Exact verification commands and `verify` outcomes observed after the final edit.
3. Current branch, base branch (`<base>`), and files in `git diff --name-only <base>...HEAD`.
4. Links to `Review_Rules.md`, `.tmp/review_feedback.md`, and `.tmp/review_resolution.md`.

Ask for explicit approval before running `git push -u origin <branch>`. Once approved, push the branch and share the Bitbucket pull request creation URL/link (noting that Phase 1 ends when the PR reaches Shabari).

