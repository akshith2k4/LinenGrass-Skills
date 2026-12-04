# Code Review Rules (Phase 1)

> **For maintainers:** Add, edit, or delete rules below in plain English. The Reviewer Agent reads this file on every run and must cite a Rule ID (`R1`–`R6`) for every comment it makes.

---

## Core Rules

### R1 — Modularity & Reuse
* **Flag:**
  * Functions or components that mix unrelated responsibilities (e.g., API fetching, business logic, and UI rendering in one block).
  * Overly long functions (roughly >40–50 lines) that bundle multiple distinct responsibilities and can be cleanly split into named helpers.
  * Duplicated logic copy-pasted across files instead of extracted into a shared helper. *(Read the repo to confirm duplication—do not guess from the diff alone.)*
  * New logic that reimplements an existing shared helper instead of reusing it. *(Cite the existing helper's file path.)*
  * Functions taking 5+ positional parameters where an options object reads more clearly.
* **Ignore:**
  * Small, linear functions already easy to read—do not split code just to lower line counts.
  * Long functions or JSX components with a single clear responsibility.
  * Premature abstractions for logic used only once.

### R2 — Change Validity & Simplicity
* **Flag:**
  * Changes that do not serve the task/ticket requirement.
  * Over-engineered solutions where a simpler, direct implementation achieves the same result.
  * Unintended side effects introduced by a refactor (e.g., altered return shapes or silently dropped edge cases).
  * Swallowed errors (`catch {}` with no log, handling, or rethrow) introduced in the diff, or error messages that hide what failed.
* **Ignore:**
  * Alternative approaches that are equally valid and not meaningfully simpler.

### R3 — Scope & Code Hygiene
* **Flag:**
  * Edits to files unrelated to the task.
  * Leftover debug logs (`console.log`, `debugger`), commented-out code blocks, or temporary test artifacts (such as `.only` / `.skip`, `{ only: true }`, or scratch fixtures without a linked issue).
  * Unused imports, variables, parameters, or dead code introduced in the diff.
* **Ignore:**
  * Pre-existing dead code or hygiene issues in lines the diff did not touch.

### R4 — Readability & Naming
* **Flag:**
  * Vague or misleading variable, function, or file names (`data`, `temp`, `handleStuff`, `x`).
  * Deeply nested conditionals (`if` inside `if` inside `if`) that can be flattened with early returns.
  * Non-obvious magic numbers, hardcoded strings, or environment-specific values (URLs, ports, timeouts) where the codebase uses named constants or config.
  * Stale or misleading comments that contradict the code after the change, or comments that merely restate obvious code.
  * Functions that mutate inputs or shared/module state without the name or a comment signaling it.
* **Ignore:**
  * Minor naming preferences when the name is already clear in context.
  * Missing docs on small internal helpers where surrounding code omits them.
  * Values that are genuinely fixed domain facts.

### R5 — Spelling & Typos
* **Flag:**
  * Spelling errors in variable/function names, API fields, database columns, comments, log messages, and user-facing strings.
* **Ignore:**
  * Domain-specific acronyms, abbreviations already standard in this codebase, or external third-party names.

### R6 — Consistency with Codebase Patterns
* **Flag:**
  * New code diverging from an established codebase pattern—such as API requests placed inside UI components instead of `services/`, error/state handling patterns, or file/identifier naming conventions (`camelCase`, `is`/`has` prefixes, component/hook/service filenames)—**confirmed by reading neighboring files**.
  * Inventing a second way to do something the codebase already standardizes. *(Cite the existing file path as evidence.)*
* **Ignore:**
  * Deliberate, documented migrations.
  * Inconsistencies present only in untouched legacy code.
  * External/third-party naming the diff merely consumes.

---

## Scope & Review Guardrails

* **Diff-anchored findings only:** You may read other repository files for context (required for `R1` and `R6`), **but every finding must point to a line added or modified in the current diff**. Never flag or suggest cleanups for untouched legacy lines.
* **No nitpicks:** Skip formatting, whitespace, or bracket placement already handled by ESLint (`npm run lint`).
* **No invented feedback:** If no rule above is clearly violated, return `No issues found.`
* **Every finding is challengeable:** Do not treat any rule here as forbidding pushback—every item will go through Disprove-It-Fast and may be rejected with code or requirement proof.
* **Out of scope for Phase 1:** Do not perform deep security audits, load/performance profiling, or risk-tier scoring.
