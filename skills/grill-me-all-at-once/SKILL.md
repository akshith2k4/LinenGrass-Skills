---
name: grill-me-all-at-once
description: Use to stress-test requirements, user flows, or designs in one pass. Thinks like a product manager to draft the complete end-to-end user/operational flow, asks step-level options and critical decisions upfront, and outputs a final user flow and decisions table.
disable-model-invocation: true
metadata:
  author: LinenGrass
  tags:
    - architecture
    - decision-making
    - alignment
---

# Grill Me — All at Once

## What Changed From the Original
The original grilling skill works a design tree in rounds: it asks only the questions whose prerequisites are already settled (the frontier), waits for answers, then recomputes the frontier and asks the next round.

This variant removes the rounds. It maps the full design tree, then presents every question in a single numbered questionnaire upfront — including questions that depend on others. The developer answers what they can in one pass, skips or marks dependencies where needed, and the agent resolves the rest in a single follow-up.

## The Process

### Step 1 — Answer Facts Yourself
Before drafting the flow or writing a single question, inspect `docs/understanding/<area>.md` (if present), `docs/linengrass-business-context-operating-model-v1.1.md` (if present), and the repo (via sub-agents or tools) to resolve every fact you might need — existing flows, codebase patterns, config, dependencies, and prior art. Never ask the developer for something you can look up. The original skill states this directly: "Finding facts is your job, never the user's". Carry that rule forward.

### Step 2 — Design the Draft User / Operational Flow
Before jumping into technical questions, think like a Product Manager and map the complete end-to-end **User / Operational Flow** step by step — **even when the task is backend-only** (for backend tasks, trace the operational/actor journey across triggers, APIs, state transitions, logistics, and downstream effects). A Product Manager's job here is to understand the complete flow and ask questions whenever any part is unclear or ambiguous:

1. **Start / Trigger:** How does the flow begin and who initiates it?
2. **Onboarding / Setup:** What prerequisites, accounts, agreements, or configuration must exist before the flow can run?
3. **Core Step-by-Step Journey:** What does each actor do next at each stage (requests, validations, logistics/ops handoffs, processing, notifications, completion, billing/settlement)?
4. **Exceptions & Exit Paths:** Cancellations, retries, discrepancies, timeouts, or manual overrides.
5. **Physical & Commercial Reality:** For every human/system handoff in the flow:
   - Who receives what, and how do they **physically identify and separate** it? (A database link is not a physical separation method.)
   - Are items **fungible** (interchangeable/pooled) or **non-fungible** (must return to the exact owner)? Classify explicitly; never assume a bulk/fungible flow applies to owner-specific items.
   - What is the **commercial/document boundary**? Should this share an existing invoice/annexure/billing cycle/document with other service lines, or use separate ones? Base this on business/share rules (tax, cost center, ownership), never on a database unique constraint.
   - If any of this is unclear or differs from an existing flow, mark it as a decision/question and ask the developer. Do not copy an existing flow's physical/commercial assumptions.

**Ask business & boundary decisions upfront — defer entity/table reuse decisions to `entity-domain-design`:** Raise every high-impact **business, operational, physical-handoff, commercial/billing-boundary, and scope** decision here so the user flow is completely settled. Do **not** propose or lock in "new table/entity vs. extend existing entity" or "new module vs. existing module" decisions inside `grill-me-all-at-once` — mark them **Pending audit** for `entity-domain-design` after a quantitative 4-layer code audit. Keep questions generic (based on impact), not hardcoded to a specific feature; do not make the developer answer routine technical details.

**Ubiquitous Language Lock:** Use the repository's existing business nouns from `docs/understanding/<area>.md` and the brief's vocabulary table (e.g., *Agreement*, *Order*, *Fulfillment*, *Wash Request*, *Visit*, *Invoice*) in the draft flow and questions. Never invent synonym nouns (e.g., *Rate Card*, *Processing Batch*, *Handover*) unless the business concept is genuinely distinct from every existing entity in the repo.

Apply the **Suggest vs. Ask rule** at every step:
- **Step is clear** from business context or existing code → **suggest the default behavior** directly in the draft flow (mark `[Proposed default]`) so the developer can confirm or override without answering a separate question.
- **Step has multiple viable options or ambiguity** → mark `[Decision needed → Q<N>]` on that step and turn it into a question in Step 3.
- **Separable / optional steps** → note where a step could be skipped for now and deferred (`Deferred`), so the developer can trim initial scope cleanly.

*(Skip the draft flow only for pure internal refactors or bug fixes with zero actor/operational behavior change; state "No user/operational flow change" in one line and proceed to Step 3.)*

### Step 3 — Map the Design Tree & Write the Full Questionnaire
Identify every decision that hangs off the flow and plan, not just the first layer. A decision is a question whose answer changes how the User Flow works, what business/scope outcome is built, or what is explicitly out of scope — not entity/table/module reuse or how it is technically built (defer those as **Pending audit** for `entity-domain-design`).

Group the questions into sections so the questionnaire is navigable, starting from the User Flow before moving to technical details:

- **User Flow & Step Options** — ambiguous flow steps, onboarding prerequisites, actor handoffs, logistics/ops variations, and steps that could be skipped/deferred for later
- **Physical & Commercial Reality** — handoff/separation method, fungible vs. non-fungible items, commercial/billing document boundaries, and other flow or ownership decisions with large blast radius
- **Goal & Scope** — what problem, what success looks like, what is excluded
- **Constraints** — deadlines, budgets, compliance, team capacity
- **Technical & Integration Constraints (flow-relevant only)** — external system constraints, sync vs. async expectations, or hard SLAs that affect user behavior. **Do not** include "new table/entity vs. extend existing" or "new module vs. existing module" questions here; mark those as *Pending audit — `entity-domain-design` (Reality & Reuse Gate)* so they are never prematurely locked in Stage 1.
- **Risks & Trade-offs** — what could go wrong, what is acceptable
- **Edge Cases** — what happens at boundaries, under load, on error

Prioritize explaining the important decisions upfront: high-impact flow/ownership/commercial/boundary choices should appear as clear questions now (entity/table reuse and new-module choices stay **Pending audit** for `entity-domain-design`), while routine technical details should use recommendations instead of asking the developer to decide them.

For every question in the tree, produce one numbered entry with four fields (tag flow-step questions with the step they belong to):

| Field | Content |
| :--- | :--- |
| **Question** | One clear decision to be made (include `[Flow Step N]` if tied to a flow step) |
| **Recommended answer** | Your default, grounded in what you found in Step 1 |
| **Why this matters** | One line on what changes in the flow or build based on the answer |
| **Depends on** | The question number(s) whose answers could change this one — or none |

Format each entry like this:

❓ **Q1** — [Flow Step 2: Onboarding] Should this service be enabled per customer agreement or globally for all active properties?
   - ➡ Recommended: Enabled per customer agreement (matches existing service-line onboarding).
   - 🔗 Why: Determines whether onboarding setup and eligibility checks are needed before orders start.
   - 🧩 Depends on: none

❓ **Q4** — [Technical constraint] Does the flow require synchronous confirmation, or can completion be asynchronous?
   - ➡ Recommended: Asynchronous completion with status visible on refresh (matches current async handling).
   - 🔗 Why: Changes user-visible waiting, retry, and notification behavior.
   - 🧩 Depends on: Q1, Q2

### Step 4 — Present Draft Flow and Questionnaire in One Message
Output **both** the **Draft End-to-End User Flow** — including a short **Physical & Commercial Handoff** summary (who hands what to whom, how items are identified/separated, fungible vs. non-fungible, commercial/document boundary) — and the **complete questionnaire** in a single response, organized by section. Do not wait for answers between steps, sections, or questions.

At the top, include a short instruction block:

```text
Review the Draft User Flow below (proposed defaults are marked; reply to
override any step or say "skip Step X for now" to defer it). Then answer
as many questions as you can in one reply. For any question marked
"Depends on", you can either answer it conditionally ("if Q2 is X, then Y")
or leave it blank and I will follow up only on what is still unresolved.
Reply "use recommended" for any question where my default is fine.
```

### Step 5 — Resolve in One Follow-Up
After the developer replies:

1. **Check for dependency conflicts**. If an answer to Q1 contradicts an answer to Q4 that was marked "Depends on: Q1", flag it explicitly and ask only that one clarification.
2. **Fill gaps with recommendations**. If the developer said "use recommended" or left a non-dependent question blank, lock in the recommended answer (and any unchallenged proposed flow defaults) and state that you did so — **except** any technical or entity-reuse hint. Those are never locked; record them as **Pending audit** for `entity-domain-design`.
3. **Capture skipped flow steps**. If the developer chose to skip any flow steps for now, mark them `Deferred` in both the Final User Flow and the decisions table.
4. **Ask only the genuinely blocked questions**. These are the questions the developer could not answer because their prerequisite was itself unanswered. This should be a short list — if it is long, the questionnaire was poorly scoped, not the developer's fault.
5. **Never lock accidental technical guesses as Settled.** If the developer replies "confirm all" or "ok go on", lock only **business, flow, physical, commercial, and scope** decisions as `Settled`. Any architectural or entity-reuse hint must remain **Pending audit** until verified quantitatively against the codebase by `entity-domain-design`.

### Step 6 — Confirm Shared Understanding
Restate **both** artifacts and ask the developer to confirm:

1. **Final User Flow** — the complete, numbered end-to-end flow reflecting all settled decisions (trigger/start → onboarding → step-by-step actor & logistics journey → completion/billing → key exceptions), including the confirmed physical handoffs, identification/separation method, fungible vs. non-fungible classification, and commercial/document boundary (shared vs. separate). Each step is explicitly labeled **In Scope** or **Deferred (skipped for now)**.
2. **Settled Decisions Table** — compact table (`Question → Decision → Source: user / recommended / derived → Status`).

The original skill's completion rule still applies: do not act until the user confirms shared understanding. Once confirmed, stop — the Final User Flow and decisions table feed `plan`, they are not permission to implement.

Every row must carry a **status** so `plan` never has to guess what blocks implementation:

| Status | Meaning |
| :--- | :--- |
| **Settled** | Answered — implement exactly this |
| **Pending audit** | Architectural/entity-reuse item deliberately left unsettled here; `entity-domain-design` must audit it before `plan` treats implementation as unblocked. Requires no further developer decision inside grill unless the audit raises one. |
| **Blocking** | Unanswered and implementation cannot proceed without it — `plan` must stop until it is resolved |
| **Deferred** | Known, deliberately out of scope for now — `plan` records it as a non-blocking open point and `implement` must not stop for it |

Deferred is not a dumping ground. If an unanswered question changes what gets built, it is Blocking. Only classify an item as Deferred when the developer explicitly says it can wait.

## Handoff
After the developer confirms the Final User Flow and decisions table:
1. Record the **Final User Flow** (with In Scope vs. Deferred steps, plus the confirmed physical handoff/separation and commercial boundary summary) and the **Decisions Table** (`Question → Decision → Source → Status`) in the response.
2. Stop. Do not create a branch, edit source, run implementation commands, or invoke the implement skill.
3. State that the next step is the `plan` skill (preceded by `entity-domain-design` when backend domain modeling is required), which turns the confirmed User Flow and decisions into a phased plan document. Implementation begins only after that plan exists and the developer explicitly asks to execute it — and `implement` executes it one phase at a time, without discussion. This is why every flow question must be settled, explicitly deferred, or marked **Pending audit** for `entity-domain-design` before handoff.

## When This Variant Is the Wrong Choice
The original round-based skill exists for a reason: questions whose prerequisites are unsettled are hard to answer well in a vacuum. Use this variant when:

- The developer explicitly wants batch/async review
- The decision tree is shallow or the dependencies are weak
- You are preparing a questionnaire for someone else to fill in later

For deeply nested decisions where each answer reshapes the next question, the original grilling skill will produce higher-quality answers.
