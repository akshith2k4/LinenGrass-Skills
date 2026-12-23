---
name: understand
description: Use when starting on an unfamiliar Linengrass module or before planning a change. Reads docs and code for business context and existing business pipelines, then acts as a product manager to draft and settle the end-to-end user/operational flow and business decisions in one pass. Business only — no technical design.
allowed-tools: "Read Grep Glob Bash(git:, ls:, find:*)"
metadata:
  author: LinenGrass
  tags:
    - exploration
    - context
    - business-discovery
---

# Understand a Linengrass Codebase Area — Business Discovery & Flow Alignment

## Overview
Build a working understanding of a codebase area by reading its documentation and source **for business meaning only**, before asking the developer anything. Then think like a Product Manager: draft the complete end-to-end User / Operational Flow, ask every business decision upfront in one questionnaire, resolve answers in one follow-up, and confirm shared understanding.

Output: a concise business-only `docs/understanding/<area>.md` brief containing the existing business pipelines/sub-pipelines, current operational flow, confirmed Final User Flow, business vocabulary, and Business Decisions Table.

This brief is the single business context for both backend `plan` and (for backend-driven features with UI impact) the later `frontend-handoff` document — the frontend must not need to re-discover the flow or re-ask settled decisions.

**Business-only boundary (strict):** You may read code to learn *what the business does* — actors, business rules, flows, policies, thresholds, handoffs, exceptions, and expected behavior encoded in tests. Do **not** inspect for or write about tables/schema/columns, classes/entities/repositories, language/framework/runtime details, file responsibility maps, architecture/dependencies, caller counts, extension seams, reuse analysis, or technical trade-offs. All technical discovery, reuse checks, domain modeling, and implementation design belong to `plan`.

## When to Use
- Starting work on an unfamiliar module or service
- Before a migration, refactor, integration, or new capability
- Onboarding to a Linengrass project you have not touched before
- When a task requires business context, existing business flows, or user/operational flow alignment

Do not use for trivial lookups ("where is function X defined") — use Grep directly. Do not use for technical feasibility or reuse questions — those belong to `plan`.

## The Process

### Phase 1 — Read the Documentation First
Before touching source code, locate and read existing documentation. Docs capture decisions and business rules that code alone cannot express.

#### Step 1.1 — Discover doc files
Use Glob to find:
- `**/README.md`
- `**/docs/**/*.md`
- `**/*.adr.md`
- `**/ARCHITECTURE.md`
- `**/CONTRIBUTING.md`
- `**/.planning/**/*.md`

Also check for a `docs/` folder at the repo root, and any `CONTEXT.md`, `BUSINESS.md`, or `DOMAIN.md` files. If `docs/linengrass-business-context-operating-model-v1.1.md` does not exist at the repo root yet, copy [linengrass-business-context-operating-model-v1.1.md](./references/linengrass-business-context-operating-model-v1.1.md) into `docs/linengrass-business-context-operating-model-v1.1.md` and read it. Also check for `linengrass-ai-domain-context.md` at the repo root or in `docs/`; if absent and the sibling `entity-domain-design` skill is installed, copy its `references/linengrass-ai-domain-context.md` into `docs/linengrass-ai-domain-context.md` for later `plan`/`entity-domain-design` use. Use only its business vocabulary and domain distinctions here — do not copy architecture or implementation details into the business brief.

#### Step 1.2 — Read and extract business context only
For each doc found, extract only what is relevant to the target area as business understanding:
- Business vocabulary and business rules
- Actors, entry points, and end-to-end operational or user flows (how a flow starts, onboarding/setup, handoffs, completion)
- Existing business pipelines and sub-pipelines
- Known business constraints, exceptions, edge cases, and non-goals
- External business touchpoints or dependencies that change the operational flow

Do not extract or document implementation architecture, tables, frameworks, or code structure.

#### Step 1.3 — Note what is missing
Keep a running list of business questions the docs do not answer (e.g., "Why is this limit 500?", "Who owns this workflow?", "What happens if this service is unavailable?"). Do not ask the developer yet — the code may answer some of these.

### Phase 2 — Read the Code for Business Behavior Only
Read source to understand how the business actually works and to extract implicit business rules encoded in code but not written down. Use code as evidence for business behavior; do not produce a technical/code-structure analysis.

#### Step 2.1 — Identify business behavior and flows
Use Grep/Glob as needed to find entry points, handlers, core business logic, configuration constants, and tests that describe business behavior. Prioritize understanding:
- What business actions can actors initiate, and under what conditions?
- What business rules, limits, thresholds, timeouts, eligibilities, and policies are enforced?
- What business states and transitions exist in operational language?
- What do tests say about expected business behavior?

**Do not** record a "Key files and their responsibilities" map, class/entity/repository internals, table/schema names, architecture dependencies, caller counts, or reuse/extension seams. Those are `plan`'s job.

#### Step 2.2 — Extract implicit business rules
Look for:
- Hard-coded limits, thresholds, and timeouts that express business policy
- Conditional branches that encode business policy ("if user.role === 'admin'")
- Comments that explain why, not what
- Test names and assertions that describe business expectations

#### Step 2.3 — Trace the current operational / user flow and pipelines
Trace how the workflow moves end to end across actors and stages (even for backend-only areas), in business language:
- **Existing pipelines & sub-pipelines (as-is):** Identify each business pipeline and its sub-pipeline stages (e.g., request/intent → assignment → execution/fulfillment → completion → billing/settlement). Describe what starts, advances, and ends each stage, who acts, and what business outcome/handoff occurs — without naming tables, classes, or modules.
- **Start & onboarding/setup:** What initiates the flow and what prerequisites or onboarding must exist first?
- **Step-by-step sequence:** What happens at each stage (requests, validations, state changes, logistics/ops handoffs, settlement/billing, completion, exceptions)?
- **Physical & commercial handoffs:** For logistics, warehouse, or field flows, record who hands items to whom, whether items are interchangeable (fungible) or must return to the exact owner (non-fungible), how staff currently identify and separate items at each handoff, and where commercial document boundaries sit (shared vs. separate invoice/annexure/billing). Do not infer physical separability from database IDs.
- **For new features or capabilities:** Trace the adjacent existing flows and touchpoints the new flow plugs into, and note where the proposed flow starts and diverges. Phase 3 designs and settles the new flow.

#### Step 2.4 — Resolve your Phase 1 questions against the code
Go through the list of questions from Phase 1. For each, check whether the code answers it. Cross it off if it does. Keep the rest.

### Phase 3 — Business Flow Design & Upfront Questionnaire (PM Job)
Only now — after docs and code have been exhausted — step into the Product Manager role. Map the complete end-to-end **User / Operational Flow** step by step, even when the task is backend-only (trace the operational/actor journey across triggers, state changes, logistics/ops handoffs, settlement/billing, and downstream effects):

1. **Start / Trigger:** How does the flow begin and who initiates it?
2. **Onboarding / Setup:** What prerequisites, accounts, agreements, or configuration must exist before the flow can run?
3. **Core Step-by-Step Journey:** What does each actor do next at each stage (requests, validations, logistics/ops handoffs, processing, notifications, completion, billing/settlement)?
4. **Exceptions & Exit Paths:** Cancellations, retries, discrepancies, timeouts, or manual overrides.
5. **Physical & Commercial Reality:** For every human/system handoff in the flow:
   - Who receives what, and how do they **physically identify and separate** it? (A database link is not a physical separation method.)
   - Are items **fungible** (interchangeable/pooled) or **non-fungible** (must return to the exact owner)? Classify explicitly; never assume a bulk/fungible flow applies to owner-specific items.
   - What is the **commercial/document boundary**? Should this share an existing invoice/annexure/billing cycle/document with other service lines, or use separate ones? Base this on business/share rules (tax, cost center, ownership), never on a database unique constraint.
   - If any of this is unclear or differs from an existing flow, mark it as a decision/question and ask the developer. Do not copy an existing flow's physical/commercial assumptions.

**Ask business & boundary decisions upfront:** Raise every high-impact **business, operational, physical-handoff, commercial/billing-boundary, and scope** decision here as an explicit question (or mark `Blocking`) before handing off. Do **not** ask or decide technical, architecture, data-model, entity/table reuse, module, or implementation questions — even if the developer brings one up, record it as a topic for `plan` and leave the technical decision to `plan`. Keep questions generic (based on impact), not hardcoded to a specific feature; do not make the developer answer routine details.

**Ubiquitous Language Lock (business):** Use the repository's established business nouns from docs and the understanding brief (e.g., *Agreement*, *Order*, *Fulfillment*, *Wash Request*, *Visit*, *Invoice*) in the draft flow and questions. Never invent synonym nouns (e.g., *Rate Card*, *Processing Batch*, *Handover*) unless the business concept is genuinely distinct from every existing entity in the repo. Record terms and business meanings only — do not map them to tables, classes, or repositories here.

Apply the **Suggest vs. Ask rule** at every step:
- **Step is clear** from business context or existing code → **suggest the default behavior** directly in the draft flow (mark `[Proposed default]`) so the developer can confirm or override without answering a separate question.
- **Step has multiple viable options or ambiguity** → mark `[Decision needed → Q<N>]` on that step and turn it into a question below.
- **Separable / optional steps** → note where a step could be skipped for now and deferred (`Deferred`), so the developer can trim initial scope cleanly.

*(Skip the draft flow only for pure internal refactors or bug fixes with zero actor/operational behavior change; state "No user/operational flow change" in one line and proceed to the questionnaire.)*

#### Step 3.1 — Map the business design tree
Identify every business decision that hangs off the flow, not just the first layer. A decision here is a question whose answer changes how the User Flow works, what business/scope outcome is built, or what is explicitly out of scope — **not** how it is technically built or which existing table/module is reused (defer those to `plan`).

Group the questions into sections so the questionnaire is navigable:
- **User Flow & Step Options** — ambiguous flow steps, onboarding prerequisites, actor handoffs, logistics/ops variations, and steps that could be skipped/deferred for later
- **Physical & Commercial Reality** — handoff/separation method, fungible vs. non-fungible items, commercial/billing document boundaries, and other flow or ownership decisions with large blast radius
- **Goal & Scope** — what problem, what success looks like, what is excluded
- **Business Constraints** — deadlines, budgets, compliance, business capacity
- **Business Risks & Trade-offs** — what business outcomes could go wrong, what is acceptable
- **Business Edge Cases & Exceptions** — what happens at business boundaries, partial flows, cancellations, or errors

Prioritize explaining important decisions upfront: high-impact flow/ownership/commercial/boundary choices should appear as clear questions now, while routine details should use recommendations instead of asking the developer to decide them. Do not add a technical or architecture questionnaire section — `plan` runs that separately after its code audit.

#### Step 3.2 — Format every question
For every question in the tree, produce one numbered entry with four fields (tag flow-step questions with the step they belong to):

| Field | Content |
| :--- | :--- |
| **Question** | One clear business decision to be made (include `[Flow Step N]` if tied to a flow step) |
| **Recommended answer** | Your default, grounded in what you found in Phases 1–2 |
| **Why this matters** | One line on what changes in the flow or business outcome based on the answer |
| **Depends on** | The question number(s) whose answers could change this one — or none |

Format each entry like this:

❓ **Q1** — [Flow Step 2: Onboarding] Should this service be enabled per customer agreement or globally for all active properties?
   - ➡ Recommended: Enabled per customer agreement (matches existing service-line onboarding).
   - 🔗 Why: Determines whether onboarding setup and eligibility checks are needed before orders start.
   - 🧩 Depends on: none

❓ **Q2** — [Physical & Commercial Reality] If items must return to the exact owner, how will staff identify and separate them at handoff?
   - ➡ Recommended: Tag each owner's items at pickup and match at return (matches existing owner-specific flow).
   - 🔗 Why: Determines whether the flow is fungible/pooled or owner-specific and what handoff steps exist.
   - 🧩 Depends on: Q1

### Phase 4 — Present Draft Flow and Questionnaire in One Message
Output **both** the **Draft End-to-End User Flow** — including a short **Physical & Commercial Handoff** summary (who hands what to whom, how items are identified/separated, fungible vs. non-fungible, commercial/document boundary) — and the **complete business questionnaire** in a single response, organized by section. Do not wait for answers between steps, sections, or questions.

At the top, include a short instruction block:

```text
Review the Draft User Flow below (proposed defaults are marked; reply to
override any step or say "skip Step X for now" to defer it). Then answer
as many questions as you can in one reply. For any question marked
"Depends on", you can either answer it conditionally ("if Q2 is X, then Y")
or leave it blank and I will follow up only on what is still unresolved.
Reply "use recommended" for any question where my default is fine.
```

### Phase 5 — Resolve in One Follow-Up
After the developer replies:

1. **Check for dependency conflicts.** If an answer to Q1 contradicts an answer to Q2 that was marked "Depends on: Q1", flag it explicitly and ask only that one clarification.
2. **Fill gaps with recommendations.** If the developer said "use recommended" or left a non-dependent question blank, lock in the recommended answer (and any unchallenged proposed flow defaults) and state that you did so.
3. **Capture skipped flow steps.** If the developer chose to skip any flow steps for now, mark them `Deferred` in both the Final User Flow and the decisions table.
4. **Ask only the genuinely blocked questions.** These are the questions the developer could not answer because their prerequisite was itself unanswered. This should be a short list — if it is long, the questionnaire was poorly scoped, not the developer's fault.
5. **Keep technical topics out.** If the developer raises a technical/architecture/reuse question or proposes a technical default, do not decide it here — record it as a handoff note for `plan` and leave the decision to `plan` after its code audit.

### Phase 6 — Confirm Shared Understanding
Restate **both** artifacts and ask the developer to confirm:

1. **Final User Flow** — the complete, numbered end-to-end flow reflecting all settled business decisions (trigger/start → onboarding → step-by-step actor & logistics journey → completion/billing → key exceptions), including the confirmed physical handoffs, identification/separation method, fungible vs. non-fungible classification, and commercial/document boundary (shared vs. separate). Each step is explicitly labeled **In Scope** or **Deferred (skipped for now)**.
2. **Business Decisions Table** — compact table (`Question → Decision → Source: user / recommended / derived → Status`).

Do not act until the developer confirms shared understanding. Once confirmed, stop — the Final User Flow and Business Decisions Table feed `plan`; they are not permission to implement.

Every row must carry a **status** so `plan` never has to guess what blocks implementation:

| Status | Meaning |
| :--- | :--- |
| **Settled** | Answered — implement exactly this |
| **Blocking** | Unanswered and implementation cannot proceed without it — `plan` must stop until it is resolved |
| **Deferred** | Known, deliberately out of scope for now — `plan` records it as a non-blocking open point and `implement` must not stop for it |

Deferred is not a dumping ground. If an unanswered question changes what gets built or the flow, it is Blocking. Only classify an item as Deferred when the developer explicitly says it can wait.

### Phase 7 — Write the Understanding Brief
Write a concise **business-only** brief to `docs/understanding/<area>.md`:

```markdown
# Understanding: <area>

## What this area does (one paragraph)

## Business vocabulary
| Business term | Business meaning |
|---------------|------------------|
| ... | ... |

## Existing business pipelines & sub-pipelines (as-is)
- **<Pipeline name>:** <trigger> → <stage> → ... → <completion>
  - [business rule / policy / handoff / exception — source doc or business evidence if useful]

## Current operational / user flow
1. [Actor / trigger] → [action / business state] (source: doc `path` or code evidence if useful)
2. ...
- **Physical & commercial handoffs:** [actors, fungible vs. non-fungible, how items are identified/separated, commercial document boundaries — or "unknown"]
- **For new capabilities:** [adjacent existing flows/touchpoints this connects to, and where the proposed flow begins]
- **Existing product modules/screens this flow touches (business view):** [list product modules/screens expected to change vs reused untouched — e.g., Trips, Wash Requests, Warehouse Jobs, Billing; frontend UI impact is settled later by frontend discovery]

## Draft and confirmed proposed flow
### Final User Flow (confirmed YYYY-MM-DD)
1. [Step] — **In Scope** | **Deferred**
2. ...
- **Physical & commercial handoffs summary:** [who hands what to whom, identification/separation, fungible vs. non-fungible]
- **Commercial/document boundary:** [shared vs. separate invoice/annexure/billing cycle]

## Business rules discovered
- [rule] — source: doc `path` / code `path:line` (evidence only; no implementation analysis)

## Open business questions
1. ...

## Business decisions confirmed by developer
| # | Question | Decision | Source | Status |
|---|---|---|---|---|
| 1 | ... | ... | user / recommended / derived | Settled / Blocking / Deferred |
```

Keep the brief tight — a working business mental model, not an essay. Every claim cites a specific doc section or source evidence where useful. Do **not** include technical sections (key files, architecture, tables/entities, reuse seams, caller counts, technical trade-offs) in this brief.

## Handoff
After saving the brief and the developer confirms the Final User Flow and Business Decisions Table:
1. Report the brief path, the confirmed Final User Flow, the Business Decisions Table, and any open business questions still awaiting the developer.
2. Stop. This skill ends at the business understanding brief and confirmed business decisions — do not create a branch, edit source, or start implementing.
3. State that the next step is `plan`, which performs technical discovery and reuse/domain audit (invoking `entity-domain-design` as its domain-modeling sub-skill when backend domain modeling is required), asks all technical questions, and produces the phased plan. Do not invoke `plan` automatically unless the developer asks.
4. **Frontend impact:** if the feature also changes frontend screens, the full backend flow is `understand` → `plan` → `implement` → `verify-backend` → **`frontend-handoff`** (compiles `docs/handoffs/<area>-frontend.md` for manual paste into the frontend repo) → web frontend `understand-frontend` (small-grill mode) → `plan-ui` (mock HTML + UI plan) → `implement` → `verify-frontend`, or Android React Native `understand-mobile` (small-grill mode) → `plan-mobile-ui` (phone-frame mockup + mobile UI plan) → `implement` → `verify-mobile`. Do not hand off ad-hoc context; the handoff document is the context.

## Anti-Patterns
- **Do not guess at business context.** If neither docs nor code answers a question, ask. Do not invent a rationale.
- **Do not write technical details into discovery or the brief.** No tables/schema/columns, classes/entities/repositories, language/framework, architecture/dependencies, key-files map, caller counts, extension seams, reuse analysis, or implementation trade-offs — all belong to `plan`.
- **Do not ask or decide technical/reuse questions here.** "New table/entity vs. extend existing" and "new module vs. existing module" decisions are `plan`'s job after its code audit.
- **Do not confuse database links with physical traceability.** A foreign-key column does not tell warehouse staff how to separate two owners' items on the floor.
- **Do not write a generic architecture document.** Every claim must cite a specific doc section, or a specific business source as evidence.
- **Do not invent new nouns for existing business concepts.** Use the repository's established business vocabulary in the brief and flow so downstream design stays anchored.
- **Do not skip confirmation.** Proposed defaults and recommendations must be confirmed by the developer before handing off to `plan`.
