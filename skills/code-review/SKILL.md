---
name: code-review
description: >-
  Use when reviewing branch changes before raising a PR. Runs a two-agent
  Reviewer and Disprove-It-Fast Resolver pipeline with static re-verification.
metadata:
  author: LinenGrass
  tags:
    - code-review
    - quality
    - pull-request
---

# Phase 1 Code Review Pipeline

## Purpose

Orchestrate a clean, two-stage review using **two separate fresh subagents** (using whatever isolated subagent mechanism your runtime provides) so neither the coder nor the reviewer grades its own work:

1. **Agent 1 (Reviewer, fresh context):** Reviews `git diff <base>...HEAD` against [Review_Rules.md](./references/Review_Rules.md) and writes `.tmp/review_feedback.md`.
2. **Agent 2 (Disprove-It-Fast Resolver, fresh context, 1 round):** Tries to disprove every finding in `.tmp/review_feedback.md`, fixes only evidence-backed issues, runs static checks, and writes `.tmp/review_resolution.md`.
3. **Orchestrator (this session):** Re-runs static checks/tests if any fix was accepted, commits verified changes, confirms `.tmp/` is excluded from git, reminds the user to run `verify-backend` (or `verify`), and pauses for user approval before `git push` and PR creation.

## Prerequisites

- A rules file at `.agents/skills/code-review/references/Review_Rules.md` (or [Review_Rules.md](./references/Review_Rules.md)).
- A feature branch with commits ahead of a user-specified `<base>` branch.
- `.tmp/` excluded via `.gitignore`.

## Instructions

---

## Phase 0 — Rules Gate & Preflight

1. **Check for `Review_Rules.md` in `references/` first (Hard Gate):**
   - Look for `.agents/skills/code-review/references/Review_Rules.md` ([Review_Rules.md](./references/Review_Rules.md); also checking lowercase `review_rules.md` inside `.agents/skills/code-review/references/` if absent) and record `<rules_file>`.
   - **If no rules file exists in `references/`: STOP immediately.** Do not inspect diffs, create `.tmp/` files, or spawn any subagents. Tell the user `.agents/skills/code-review/references/Review_Rules.md` is missing and ask them to add it before running `code-review`.
2. **Resolve the base branch `<base>`:**
   - Use the base branch specified by the user.
   - If no base branch was given, ask the user which base branch to diff against (do not assume `dev` or `main`).
3. **Verify branch & diff:**
   - Run `git branch --show-current` and `git status --short`.
   - Confirm you are not on `<base>` and that `git diff --stat <base>...HEAD` is non-empty.
   - If no changes are found in the current branch, pause and ask the user to switch branch.
   - If tracked source files have uncommitted edits, pause and ask the user whether to commit them first before reviewing `<base>...HEAD`.
4. **Prepare `.tmp/` safely:**
   - Ensure `.tmp/` exists (`mkdir -p .tmp`) and verify it is ignored (`git check-ignore -q .tmp/review_feedback.md`). If not ignored, stop and add `.tmp/` to `.gitignore` first.
   - Never stage or commit anything inside `.tmp/`.
5. **Collect minimal context:**
   - Extract a **short ticket description** (1–3 sentences from the user prompt, branch name, or commit summary).
   - Note the path to any existing plan/understanding doc (`docs/plans/*.md`, `docs/understanding/*.md`) for **Agent 2 only** (do not pass coding-session rationale or plans to Agent 1).
6. **Snapshot pre-review state:**
   - Record current `HEAD` SHA and `git status --short` so you can confirm Agent 1 touched zero repository files.

---

## Phase 1 — Fresh Reviewer Subagent

Spawn a **new, isolated subagent** with zero prior coding-session history.

1. **Reviewer instructions & inputs (strictly limited to these four items):**
   - Base branch `<base>` and diff command `git diff <base>...HEAD`
   - Resolved `<rules_file>` path (`.agents/skills/code-review/references/Review_Rules.md`)
   - Short ticket description (1–3 sentences)
   - Output path `.tmp/review_feedback.md`
2. **Reviewer contract:**
   - Read `<rules_file>` in full before inspecting code.
   - Run `git diff <base>...HEAD` to inspect branch changes. You may read other repository files (read-only) to confirm duplication, existing helpers, or codebase patterns, citing exact `file:line` evidence—but every finding must target lines added or modified in the diff.
   - Never modify, create, or delete any file other than writing `.tmp/review_feedback.md`. Never run `git add`, `git commit`, `git checkout`, or `git push`.
   - Do not invent nitpicks or style preferences. If no rule in `<rules_file>` is clearly violated, write exactly `No issues found.` to `.tmp/review_feedback.md`.
   - Otherwise, write `.tmp/review_feedback.md` with sequential IDs (`RF-1`, `RF-2`, ...) in this exact format:

     ```markdown
     # Review Feedback

     ### RF-1
     - **ID:** RF-1
     - **File:Line:** `<path>:<line>`
     - **Rule Violated:** `<Rule ID — Rule Name>`
     - **Issue:** <1–2 sentences describing the concrete violation in the diff.>
     - **Suggested Fix:** <Actionable fix, plus existing codebase path:line if applicable.>
     ```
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

## Phase 2 — Fresh Disprove-It-Fast Subagent

Cap this step at **1 round**—never re-invoke the reviewer to debate rejected items.

Spawn a **second fresh, isolated subagent** (do not reuse Agent 1's conversation).

1. **Resolver inputs:**
   - Path to `.tmp/review_feedback.md`
   - Resolved `<rules_file>` path (`.agents/skills/code-review/references/Review_Rules.md`)
   - Short ticket description and path to any matching `docs/plans/*.md` / `docs/understanding/*.md`
   - Base branch `<base>`
   - Output path `.tmp/review_resolution.md`
2. **Resolver contract:**
   - Read `<rules_file>`, `.tmp/review_feedback.md`, and the ticket/plan context provided.
   - **Adversarial first pass:** Treat every `RF-*` comment as potentially wrong, out-of-scope, or missing context. For each item, read the target file, callers, tests, and requirements and **try to disprove the comment first** before accepting it.
   - Assign one verdict per item:
     - `REJECT`: Prove why the finding is invalid using concrete code context (`file:line`), ticket/plan requirement constraints, an `Ignore` clause in `<rules_file>`, or regression risk. Make zero edits for rejected items.
     - `ACCEPT`: Confirm the flaw genuinely violates the cited rule in `<rules_file>` with concrete evidence, and fix the root cause cleanly within task scope (no band-aid patches, and no unrelated edits outside scope).
   - If at least one item is `ACCEPT`ed:
     - Fix only the `ACCEPT`ed items.
     - Run static checks after your final edit: targeted ESLint (`npm exec -- eslint <changed-files>`), `npm run lint` (to check for no new repo-wide errors), `npm run build`, and tests (`npm test` if defined in `package.json`, plus any relevant test files). Fix any regressions introduced.
   - Write `.tmp/review_resolution.md` using this format:

     ```markdown
     # Review Resolution

     ### RF-1
     - **ID:** RF-1
     - **Verdict:** ACCEPT | REJECT
     - **Evidence & Reasoning:** <Concrete file:line, requirement constraint, or rule check.>
     - **Action Taken:** <Summary of fix applied, or "None (rejected)".>

     ## Verification After Fixes
     - <Exact commands run and observed pass/fail output, or "No code changes applied.">
     ```
   - Never edit `.tmp/review_feedback.md` or `<rules_file>`, and never run `git commit` or `git push`.
3. Read `.tmp/review_resolution.md` and inspect `git diff` for any changes made by Agent 2.

---

## Phase 3 — Static Re-Verification & Cleanliness Gate

1. **If at least one item was marked `ACCEPT`:**
   - Confirm static checks pass after the final code edit (`npm exec -- eslint <changed-files>`, `npm run build`, and `npm test` or relevant test files; note any pre-existing baseline failures in `npm run lint` separately if unrelated).
   - Stage only the verified changed files (`git add <specific files>`, never `git add -A`) and commit on the feature branch.
2. **If zero items were marked `ACCEPT`:**
   - Confirm static checks and tests have already passed on the current `HEAD` commit (if not, run them now).
3. **Clean-diff verification:**
   - Run `git status --short` and `git diff --name-only <base>...HEAD`.
   - Confirm `.tmp/review_feedback.md` and `.tmp/review_resolution.md` are ignored by git and absent from `git diff --name-only <base>...HEAD`.

---

## Phase 4 — Verification Prompt, Approval Gate & PR Handoff

**Pause before pushing.** Present the user with:
1. Summary of `.tmp/review_feedback.md` vs `.tmp/review_resolution.md` (`ACCEPT` / `REJECT` counts and brief verdicts).
2. Exact static/test verification commands and outcomes observed after the final edit.
3. Current branch, base branch (`<base>`), and files in `git diff --name-only <base>...HEAD`.
4. Links to `<rules_file>`, `.tmp/review_feedback.md`, and `.tmp/review_resolution.md`.
5. **Required next-step reminder:** Explicitly tell the user they need to run `verify-backend` for backend changes, `verify-frontend` for web frontend changes, `verify-mobile` for Android React Native changes, or the relevant combination for full-stack/mobile changes to verify live behavior before pushing.

Ask for explicit approval before running `git push -u origin <branch>`. Once approved, push the branch and share the Bitbucket pull request creation URL/link (noting that Phase 1 ends when the PR reaches Shabari).

## Examples

```bash
# Phase 0 preflight checks
git branch --show-current
git diff --stat main...HEAD
git check-ignore -q .tmp/review_feedback.md
```

## Limitations

- Requires two isolated subagent contexts; cannot guarantee independent review if run in a single shared session.
- Does not verify live runtime behavior or database state (use `verify-backend` for backend changes, `verify-frontend` for web frontend changes, or `verify-mobile` for Android React Native changes before pushing).

## Troubleshooting

- **Error:** `.agents/skills/code-review/references/Review_Rules.md` is missing.  
  **Cause:** Repository has not configured review rules yet.  
  **Solution:** Stop immediately and ask the user to add `Review_Rules.md` in `references/`.
- **Error:** `.tmp/review_feedback.md` is tracked or not ignored by git.  
  **Cause:** `.tmp/` is missing from `.gitignore`.  
  **Solution:** Add `.tmp/` to `.gitignore` before creating review artifacts.
