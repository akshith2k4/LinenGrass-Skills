---
name: session-done
description: Use when a work session is wrapping up and you need a single closing record of it — what the problem was, what was planned, what the human corrected or decided mid-session, and what was actually implemented. Reads the live session (or its transcript file when context is gone) and cross-checks the plan document and git evidence, then writes a dated session file under docs/sessions/. Do not use for mid-session status reports (that is implement's report), for planning future work (use plan), or for trivial single-exchange sessions with no changes and no corrections.
allowed-tools: "Read Grep Glob Write Bash(git:, ls:, find:, cat:)"
metadata:
  author: LinenGrass
  tags:
    - session-close
    - retrospective
    - documentation
    - handoff
---

# Session Done — Write the Session Record

## Overview

Turn one finished agent session into one auditable document that answers four questions, in order:

1. **Problem** — what was the human trying to solve?
2. **Plan** — what was agreed to do before implementation started?
3. **Human corrections** — where did the human redirect, correct, or re-decide something mid-session?
4. **Implemented** — what actually landed, per the git evidence and the plan's own logs?

The value of the document is that a reader with zero context — including a fresh agent session next week — can reconstruct *why* the work looks the way it does, not just *what* files changed. That requires evidence, not memory: claims about corrections come from the human's own turns, claims about implementation come from git and the plan logs, and anything that cannot be traced to a source is labelled uncertain instead of being invented.

Output: exactly one file, `docs/sessions/YYYY-MM-DD-<slug>.md`.

Read-only on source. Do not create, edit, delete, move, or copy source files. Do not install packages. Do not stage, commit, or push anything — the only permitted write is the session document. (Committing it is a separate, explicit developer request, not part of this skill.)

## When to Use

- The developer says the session is done / wrapping up / to "write up the session"
- An `implement` phase or handoff has just finished and the session is closing
- A multi-step session (with corrections, decisions, or tests) needs a durable record before context is lost

Do not use for:

- A trivial lookup or single question with no changes made and no corrections — say so and stop without writing a document, unless the developer explicitly insists
- Mid-session status (use the `implement` run report instead)
- Planning future work (use `plan`), reviewing code (use `code-review`), or verifying live behaviour (use `verify` / `verify-backend`)

## Prerequisites

- A session to summarise: either the live conversation in this session, or a readable transcript file for it (see Evidence Sources). If neither exists, stop and say so.
- A git repository (for implementation evidence). A non-git workspace can still be documented, but §4 then rests on the session/plan records only and must say so.
- Optional, linked when present: a plan document at `docs/plans/YYYY-MM-DD-<slug>.md` and/or an understanding brief at `docs/understanding/<area>.md`. Absence of either is recorded, not a blocker.
- No API keys, packages, or network access are required.

## Evidence Sources (Gate — Gather Before Writing Anything)

A session record is only as honest as its sources. Collect all that exist, and record which ones you actually used in the document header (§ Sources used). Never fill a gap with an assumption.

| Source | Where it comes from | If missing |
| :--- | :--- | :--- |
| **Live session context** | The current conversation | Fall back to the transcript file below |
| **Transcript file** | Harness-supplied transcript path if known; otherwise the most recently modified session file for this repo/cwd under the harness config dir (e.g. Claude Code `~/.claude/projects/*/*.jsonl`, Codex `~/.codex/sessions/**/*.jsonl`) | Say so in the header and in § Notes on sources & limits; reconstruct from context + repo artifacts only |
| **Plan document** | `docs/plans/YYYY-MM-DD-<slug>.md` matching this session's task/branch, especially its `## Progress log` and `## Deviations` | State "No plan skill used" and summarise the ad-hoc approach actually agreed in the session |
| **Understanding brief** *(optional)* | `docs/understanding/<area>.md` | Link it only if it exists; never invent one |
| **Git evidence** | `git branch --show-current`, `git status --short`, `git diff --stat` / `--name-only`, `git log` for this session's commits, current `HEAD` | If the tree is clean and there are no session commits, record exactly that — "no files changed" is a finding, not a gap |

Rules for using the transcript:

- Read only the transcript for *this* session/repo. Do not read unrelated sessions or other projects.
- If live context and the transcript disagree (e.g. after compaction), the transcript wins for quotes and ordering; note the discrepancy if it matters.
- Record the transcript path you used. If you reconstructed purely from live context, record that instead.

## The Process

### Phase 1 — Gather the Evidence (Read-Only)

#### Step 1.1 — Fix the session boundary and slug

- **Start** = the first user message that states the problem/task of this session.
- **End** = now.
- **Slug** = kebab-case summary of the primary task (e.g. `fix-telemetry-hook-upload`). Date = today, `YYYY-MM-DD`.
- If the session contained several unrelated tasks, cover them all in one document, grouped under per-task subheadings in §1 Problem and §4 Implemented, using the dominant task for the slug. Do not silently drop a task.

#### Step 1.2 — Read the session

From the live context and/or transcript, extract, in order:

- The original problem statement (the human's words, paraphrased tightly)
- Any plan or approach agreed *before* implementation (from `plan`, `understand` business decisions, or ad-hoc agreement)
- Every human turn that **corrected or re-decided** something (see Step 1.4 for the classification rules)
- What was done and verified, as claimed in the session — to be cross-checked in Step 1.3, never copied blindly

#### Step 1.3 — Cross-check against repo evidence

- Read the matching plan document in full if one exists: problem statement, phases and their statuses, `## Progress log`, `## Deviations`, `## Deferred / open points`, `## Blocking questions`.
- Capture git evidence: current branch, `HEAD` SHA, `git status --short` (staged vs unstaged), `git diff --stat` and `--name-only` (working tree and, if the session committed, the session's commits via `git log` / `git show --stat`).
- Note verification evidence exactly as recorded: test commands run and their pass/fail results from the session and the plan's progress log. Baseline (pre-existing) failures are recorded separately, never merged into "tests pass".

#### Step 1.4 — Classify human turns

Only two classes belong in §3 Human corrections and decisions:

- **Correction** — the human reverses or changes something the agent proposed or already did ("no, do X instead", "don't touch that file", "revert that", rejecting a suggestion/approach).
- **Decision** — the human settles an open question in a way that changes the work (answering a business question in `understand` or a technical question in `plan` against the agent's recommendation, approving/rejecting a major technical change, changing scope, picking an option with consequences).

Plain approvals ("go ahead", "ok", "yes") are **not** corrections — summarise them in one line at most, or omit. For each correction/decision record: what the agent had planned or done, what the human said (short paraphrase or brief quote), and the outcome (applied / partially applied / deferred / rejected by human later).

If a human turn *might* be a correction but is ambiguous, list it under "Uncertain — needs human confirmation" in §3. Never present an inferred correction as fact.

### Phase 2 — Write the Document

Save to `docs/sessions/YYYY-MM-DD-<slug>.md` using the template below.

- If that path already exists (a second wrap-up for the same task/day), do **not** overwrite it — append `-2`, `-3`, … to the slug and note the earlier record in the header.
- Keep it tight: aim for 1–2 pages. Link to the plan/understanding docs instead of copying them.
- Every section is mandatory. If a section has nothing to report, write "None recorded" plus how you checked (e.g. "no user turn redirected the agent; transcript scanned end to end") — never omit a section silently.
- §4 file claims must trace to `git diff --name-only` / session commits / the plan's progress log. §3 claims must trace to actual human turns. §2 must link a real plan doc or explicitly state none was used.

Template:

```markdown
# Session: <Task title>

- **Date:** YYYY-MM-DD
- **Slug:** <slug>
- **Branch / HEAD:** <branch> @ <short-sha> (<clean | staged changes | uncommitted changes>)
- **Sources used:** <live context | transcript: <path> | plan: <path or "none"> | git>
- **Status:** <complete | phase <N> of <M> done, handed off | stopped early — reason>

## 1. Problem

<The original problem in the human's terms: 1–3 sentences. Manual why it matters and any explicit out-of-scope, if stated. One short subheading per task if the session contained several unrelated tasks.>

## 2. Plan

<What was agreed before implementation. If a plan skill was used: link `docs/plans/YYYY-MM-DD-<slug>.md` and summarise its phases + status in a small table. If not: the ad-hoc approach actually agreed in the session, as bullets. Note settled decisions from understand/plan only by linking them.>

## 3. Human corrections and decisions

| # | When | Agent had planned / done | Human corrected / decided | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | <early/mid/late> | <short> | <short paraphrase> | <applied / deferred / superseded> |

<Or: "None recorded — <how checked>". Add an "Uncertain — needs human confirmation" sub-list only if needed.>

## 4. What was implemented

<2–4 sentences: the outcome, in plain terms.>

- **Files changed:** <table or list: path — one-line change summary, from git evidence>
- **Commits / staging:** <commit hashes + subjects, or "staged, not committed" per the implement policy, or "none">
- **Verification:** <exact commands run and observed results; baseline failures listed separately; or "Not run / not recorded">
- **Deviations from plan:** <summarise `## Deviations`, or "None recorded">

## 5. Open items / next steps

<Deferred/blocking items from the plan, remaining phases, follow-ups the human asked for. Or "None recorded".>

## Notes on sources and limits

<What could not be verified: missing transcript, compacted context, untraced claims, anything marked uncertain above.>
```

### Phase 3 — Verify the Document Against the Evidence

Before reporting, check every box:

- [ ] Every file listed in §4 appears in the git evidence (diff name-only, session commits, or the plan's progress log) — nothing from memory alone
- [ ] Every row in §3 traces to a real human turn; approvals are not inflated into corrections; uncertain items are labelled as such
- [ ] §2 links a plan doc that exists, or explicitly states no plan skill was used
- [ ] Verification claims match recorded command output exactly — no "tests pass" without a recorded run
- [ ] Open items match the plan's `## Deferred / open points` / `## Blocking questions` plus anything the human requested
- [ ] The only file written is `docs/sessions/YYYY-MM-DD-<slug>.md` (`git status --short` shows no other new changes from this skill)
- [ ] Filename date/slug are correct, and no existing session record was overwritten

### Phase 4 — Report to the Developer

Report in this fixed format, then stop. Do not commit or push the document unless the developer explicitly asked for that in the same request.

```text
Session record written: docs/sessions/YYYY-MM-DD-<slug>.md
Sources used: <live context / transcript path / plan path / git>
Human corrections recorded: <N> (<M> uncertain)
Implemented: <N> files, <commits or "staged, uncommitted" or "none">; verification: <pass/fail/not recorded>
Left open: <summary or "nothing recorded">
Not committed — say the word if you want it committed.
```

## Limitations

- **Invoked in-session only.** A skill cannot run by itself after the session closes. Fully automatic generation at session end would require a harness Stop hook/plugin — a separate addition, out of scope here.
- **Compaction loses detail.** If the conversation was compacted and no transcript is available, §3 corrections may be incomplete — the document must say so rather than guess.
- **It synthesises, it does not replace.** This record does not supersede the `implement` run report, the plan's progress/deviation logs, or the git history — it links to them and summarises across them.
- **Uncommitted work is recorded as-is.** Staged-but-uncommitted or dirty-tree state is reported faithfully, never cleaned up by this skill.

## Troubleshooting

- **Error:** No transcript found and live context was compacted.
  **Cause:** Harness storage is elsewhere, rotated, or was never written.
  **Solution:** Search the harness config dir for the repo-matching session file (`find` by name/mtime); if still absent, write the record from artifacts + remaining context and list the limits explicitly in the header and final section.
- **Error:** A session doc for this date/slug already exists.
  **Cause:** The session was already wrapped up once, or two tasks share a slug.
  **Solution:** Do not overwrite. Write `...-<slug>-2.md` (increment) and cross-link the earlier record.
- **Session was trivial (one question, no changes).**
  **Solution:** Tell the developer there is nothing material to record and stop without writing, unless they explicitly want a minimal record anyway.
