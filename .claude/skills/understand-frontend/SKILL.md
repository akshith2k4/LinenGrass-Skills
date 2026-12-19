---
name: understand-frontend
description: >-
  Use when starting frontend discovery before a UI change — PM-style discovery
  of users, roles, pipelines, flows, and user-visible decisions, with no
  technical design. Also use in handoff (small-grill) mode when a backend
  frontend-handoff document has been pasted into the frontend repo (typically
  docs/handoffs/<area>-frontend.md, located with Grep for "# Frontend Handoff:"):
  ask only frontend/UI questions on top of it, never re-discover backend-settled
  business flow or API contract.
allowed-tools: "Read Grep Glob Bash(git:, ls:, find:, cat:)"
metadata:
  author: LinenGrass
  tags:
    - exploration
    - frontend
    - product-discovery
    - ux
---

# Understand a Linengrass Frontend Area — Product Discovery & Flow Alignment

## Purpose

Build a working product understanding of a frontend area before any UI planning: who uses it, what each role sees and does, how every relevant user-facing pipeline and sub-pipeline works, and what the user-visible rules and decisions are. Act as the Product Manager, ask every business/UX decision upfront in one questionnaire, resolve answers in one follow-up, and confirm shared understanding.

Output: a concise business/UX-only brief at `docs/understanding/<area>-ui.md` containing users, roles & visibility, existing user-facing pipelines and sub-pipelines, current and Final User Flow, physical/commercial handoffs, user-visible expectations, and the decisions table.

**Business/UX-only boundary (strict):** read code to learn *what users see and do* — screens/pages by product name, roles, actions, visible fields, labels, validations, statuses, flows, policies, thresholds, confirmations, and user-visible outcomes. Do **not** inspect for or write about components, file paths, route URLs, hooks, services, libraries/frameworks, state management, component reuse, API design, or technical trade-offs. All technical design, UI/component/state reuse, and visual design belong to `plan-ui`.

## When to Use

- Starting on an unfamiliar frontend area or product module
- Before planning a new screen, flow, form, table, dialog/drawer, or navigation change
- Before a UI redesign, migration, or workflow change that touches user roles or business rules
- When a task needs user/role/flow context or business decision alignment before `plan-ui`

Do not use for trivial lookups ("where is this button used") — use Grep directly. Do not use for technical feasibility, component reuse, or design questions — those belong to `plan-ui`.

## Prerequisites

- Target area, feature, or product problem described in 1–2 sentences
- Read-only access to the repository docs and frontend source
- Business context: `docs/linengrass-business-context-operating-model-v1.1.md` (if missing and the sibling `understand` skill is installed, copy its `references/linengrass-business-context-operating-model-v1.1.md` into `docs/` and read it) plus repository business docs such as `docs/Business.md`, `CONTEXT.md`, and `README.md`
- Optional existing business brief at `docs/understanding/<area>.md` — if present, read it and treat its confirmed Final User Flow and Settled Business Decisions as authoritative; do not re-ask them
- **Backend frontend-handoff document (backend-driven features):** produced in the backend repo by the `frontend-handoff` skill and **manually pasted somewhere into this repo** — usually `docs/handoffs/<area>-frontend.md`, but it may be placed in another folder. Locate it with **Grep across the whole codebase** for its first heading `# Frontend Handoff:` (and/or Glob `**/*handoff*.md`), matching the document for this target area/feature. When found — wherever it lives — run **Mode A — Small grill from handoff** using that actual path.

## Two Entry Modes

Mode is chosen by locating the handoff document for the target area anywhere in the repo: check `docs/handoffs/<area>-frontend.md` first, then **Grep the whole codebase** for `# Frontend Handoff:` and pick the document matching this `<area>`/feature (if several match or it is ambiguous, ask the developer which file). If no matching handoff exists anywhere, run Mode B full discovery. Record the handoff's **actual located path** (not an assumed path) in the brief and pass it to `plan-ui`.

- **Mode A — Backend handoff (small grill):** a frontend-handoff document for this area exists in the frontend repo (at the located path). The backend has already settled the business flow, rules, decisions, existing-module impact and API contract. Read the handoff as authoritative and ask only **frontend-specific decisions** the backend cannot settle: screen-level roles/visibility, screens/entry points/navigation placement, UI states & copy, existing-module UI changes not yet settled, and approved-design / mockup-first review. Do **not** re-run full business discovery or re-ask decisions/API shapes already in the handoff. The brief records the handoff path, date and status.
- **Mode B — Standalone frontend task (full discovery):** no handoff document (optional `docs/understanding/<area>.md` business brief may exist). Run the full frontend discovery phases below.

## Instructions

### Phase 1 — Read the Documentation First

Before touching source code, locate and read existing documentation. Docs capture decisions and business rules that code alone cannot express.

#### Step 1.1 — Discover doc files
Use Glob to find:
- `**/README.md`
- `**/docs/**/*.md` (especially `docs/Business.md`)
- `**/docs/understanding/**/*.md`
- `**/CONTEXT.md`, `**/BUSINESS.md`, `**/DOMAIN.md`
- `**/*.adr.md`, `**/docs/plans/**/*.md`
- Handoff documents anywhere in the repo: start with `docs/handoffs/<area>-frontend.md`, then **Grep across the whole codebase for `# Frontend Handoff:`** (and/or Glob `**/*handoff*.md`) because manual paste may place the file in another folder — use the matching document for this `<area>`

If an existing `docs/understanding/<area>.md` business brief exists, read its business vocabulary, existing pipelines, confirmed Final User Flow, and Business Decisions Table. Reuse settled decisions; list only gaps relevant to the frontend/UX as open questions.

**In Mode A (handoff):** read the located handoff document first as the authoritative source for the business flow, rules, roles/permissions, statuses/enums, decisions, existing-module impact and API contract. Use the operating-model docs only for background and the frontend code only to understand existing screen patterns, roles/visibility and UI states. Skip re-deriving the business flow from backend docs or code.

#### Step 1.2 — Extract business/UX context only
For each doc found, extract:
- Business vocabulary and user-facing terminology
- Users, roles, responsibilities, and visible permissions
- User-facing pipelines and sub-pipelines (how a flow starts, advances, hands off, completes)
- Business rules, policies, thresholds, and constraints that users experience
- Known exceptions, edge cases, non-goals, and deferrable scope
- Operating context (back-office desktop, warehouse station, mobile/tablet) if documented

Do not extract implementation architecture, components, files, frameworks, or code structure.

#### Step 1.3 — Note what is missing
Keep a running list of business/UX questions the docs do not answer (e.g., "Which roles can void a discrepancy?", "What should warehouse staff see when no trip is selected?"). Do not ask yet — the code or existing brief may answer some.

### Phase 2 — Read the Frontend Code for User-Visible Behavior Only

Read routes, navigation, screens, forms, and role checks only to learn how the product actually behaves for users and to extract implicit rules not written down. Use code as evidence for user-visible behavior; do not produce a technical or code-structure analysis.

**In Mode A (handoff):** Phase 2 is limited to the existing frontend screens/modules named in the handoff's **Existing module impact** (plus any adjacent screen needed to check roles/navigation/UI states). Do not re-trace the whole business pipeline — it is in the handoff; only confirm what the *current UI* shows so the small grill can ask meaningful UI questions.

#### Step 2.1 — Identify users, roles, screens, and flows
Use Grep/Glob to find navigation entries, page titles/headings, forms, labels, validation messages, role/permission checks, action visibility/disabled states, status labels, confirmation texts, empty/error copy, and tests that describe expected behavior. Prioritize:
- Who are the actors/roles, and what can each see and do?
- What steps, fields, inputs, decisions, and confirmations exist on each screen?
- What visible statuses, transitions, labels, messages, and timestamps exist?
- What business rules, limits, date windows, thresholds, and eligibility conditions are enforced visibly?
- What do tests say about expected user-visible behavior?

**Do not** record a "key files and responsibilities" map, component names, route URLs, hook/service names, library/framework details, state implementation, API endpoints, reuse/extension seams, or architecture. Those are `plan-ui`'s job.

#### Step 2.2 — Extract implicit business/UX rules
Look for:
- Hard-coded limits, date windows, thresholds, and labels that express policy
- Role checks that show/hide/disable actions ("SUPERVISOR", "ADMIN", "MANAGER")
- Messages and validation rules expressed in user-facing language
- Comments/test names describing expected user behavior or business exceptions

#### Step 2.3 — Trace all user-facing pipelines and sub-pipelines (as-is)
For every pipeline relevant to the target area — not just the first screen — map the complete chain as users experience it. A pipeline may contain sub-pipelines, and each sub-pipeline may have its own stages. Do not stop at the first matching screen.

For each pipeline and sub-pipeline, capture in business language:
- **Pipeline / sub-pipeline name and trigger:** What starts it, who initiates it, which screen/entry point (by product name, not URL) does the user start from?
- **Stages in order:** For each stage — which actor/role acts, what they need to see and know, what action/input/decision they perform, what outcome/handoff happens, and what ends the stage.
- **Role handoffs:** Who hands work to whom (e.g., delivery person → warehouse staff → supervisor → billing) and where the handoff happens.
- **Completion, cancellation, exceptions:** How it ends normally, how it can be cancelled/partially completed/reopened, and what users see then.
- **Physical & commercial handoffs within the UI flow:** For every human/system handoff in the flow:
  - Who receives what and how do they **physically identify and separate** it in the UI flow (bag tags, barcodes/RFID, photos, counts, weights, delivery challans)? A database link or screen ID is not physical separation.
  - Are items **fungible** (interchangeable/pooled) or **non-fungible** (must return to the exact owner)? Classify explicitly; never assume a bulk/fungible flow applies to owner-specific items.
  - What evidence/confirmation must the user capture or see (photos, counts, scan, signature/acknowledgement)?
  - What is the **commercial/document boundary** — does this flow produce or share an invoice, annexure, billing cycle, or ledger with other service lines? Base this on business/share rules (tax, cost center, ownership), never on a screen or database constraint.
- **Cross-pipeline touchpoints:** When a feature spans multiple pipelines (for example order → packing → trip → visit → reconciliation → wash request/WFR → laundry reconciliation → QC → billing, or hotel onboarding's hotel profile → agreement → products → reservation → billing preference → communication → allocation order), trace each pipeline and sub-pipeline end to end and show where they connect.

For new features or capabilities: trace the adjacent existing flows and touchpoints the new flow plugs into, and note where the proposed flow starts, diverges, or hands off. Phase 3 designs and settles the new flow.

**Existing-module impact (mandatory):** Every existing product module/screen the flow plugs into (e.g., Logistics/Trips, Wash Requests, Warehouse Jobs, Billing, Orders — whatever the flow actually touches) must be listed explicitly and turned into a per-module decision for the developer: **does that module itself change** (what users see/do/actions there), is it reused unchanged, is it display-only reference, or is it explicitly deferred? Never leave a touchpoint only as prose in the brief, and never assume a new section/page means the existing modules stay untouched. If a flow stage happens in an existing module (driver acts in Trips, warehouse acts in Warehouse Jobs, partner return recorded in Wash Requests), ask which module owns the action and whether it changes before proposing a standalone screen. Record the answers in the brief under "Existing module impact".

**Design & review expectation:** Ask whether approved designs exist for this area (Figma link / design docs / screenshots) and — when none exist — whether a visual mockup/wireframe must be produced and approved **before** frontend code changes, or whether code-only is approved. Record the answer in the brief; `plan-ui` decides how to produce the mockup.

#### Step 2.4 — Resolve Phase 1 questions against the code
Go through the list from Phase 1. Cross off any question the code or existing brief answers. Keep the rest.

### Phase 3 — Product/UX Flow Design & Upfront Questionnaire (PM Job)

Only now — after docs and code have been exhausted — step into the Product Manager role. Map the complete end-to-end **User Flow** step by step, across every relevant pipeline and sub-pipeline, even if the requested change touches only one screen.

1. **Users, Roles & Visibility:** Who are the actors? What can each role see and do at each pipeline stage? What is hidden, read-only, disabled, or confirmation-gated? What is the operating context/device (back-office desktop, warehouse station, mobile)?
2. **Start / Trigger:** How does the flow begin, from which product screen/entry point, and who initiates it?
3. **Onboarding / Setup:** What prerequisites, accounts, agreements, or configuration must exist before the flow can run?
4. **Core Step-by-Step Journey:** For every pipeline and sub-pipeline stage — what the actor sees, needs to know, does/enters/decides, what confirmation/evidence is captured, what outcome/handoff occurs, and where the next stage begins.
5. **Information & Copy:** What information must be shown at each step? What labels, terminology, messages, and confirmation wording do users need? Lock to the repository's business vocabulary.
6. **User-Visible States & Exceptions:** In business language — what users should see for loading/processing, no data, no permission, validation failure, error, success, partial/missing data; cancellations, retries, discrepancies, timeouts, manual overrides, destructive confirmations.
7. **Physical & Commercial Reality:** Handoff/identification/separation method, fungible vs. non-fungible items, evidence captured, and commercial/document boundary as described in Step 2.3.

**Ask business/UX decisions upfront:** Raise every high-impact **user/role/visibility, flow/step option, information/copy, state/exception, physical-handoff, commercial/boundary, and scope** decision as an explicit question (or mark `Blocking`) before handing off. Do **not** ask or decide technical, component, design-system, state-management, API, file, or implementation questions — even if the developer raises one, record it as a handoff note for `plan-ui` and leave the decision to `plan-ui` after its browser and code audit. Keep questions generic (based on impact), not hardcoded to one feature; do not make the developer answer routine details.

**Ubiquitous Language Lock (business):** Use the repository's established business nouns from docs and the understanding brief (e.g., *Agreement*, *Order*, *Packing Job*, *Trip*, *Visit*, *Discrepancy*, *Wash Request*, *Invoice*) in the draft flow and questions. Never invent synonym nouns unless the business concept is genuinely distinct from every existing concept in the repo. Record terms and business meanings only — do not map them to components, files, or screens here.

Apply the **Suggest vs. Ask rule** at every step:
- **Step is clear** from business context or existing code → **suggest the default behavior** directly in the draft flow (mark `[Proposed default]`) so the developer can confirm or override without a separate question.
- **Step has multiple viable options or ambiguity** → mark `[Decision needed → Q<N>]` on that step and turn it into a question below.
- **Separable / optional steps** → note where a step could be skipped for now and deferred (`Deferred`), so the developer can trim initial scope cleanly.

*(Skip the draft flow only for pure internal refactors or fixes with zero user-visible/behavior change; state "No user/UX flow change" in one line and proceed to the questionnaire.)*

#### Step 3.1 — Map the business/UX design tree
Identify every business/UX decision that hangs off the flow, not just the first layer. A decision here changes how the User Flow works, what roles see/do, what the user experiences, or what is explicitly out of scope — **not** how it is technically built. Defer all component/design/architecture/reuse choices to `plan-ui`.

Group questions into sections so the questionnaire is navigable:
- **Users, Roles & Visibility** — actors, role permissions, hidden/disabled actions, device/context
- **User Flow & Step Options** — ambiguous flow steps across pipelines/sub-pipelines, prerequisites, actor handoffs, optional/deferrable steps
- **Existing Module Impact** — for every existing module/screen the flow touches: does that module itself change (what appears/actions exist there, who acts there), is it reused unchanged, display-only reference, or explicitly deferred? Ask per module whenever the flow names it as a touchpoint
- **Design & Review** — is an approved design (Figma link/spec/screenshots) available; if none exists, must a visual mockup be produced and approved before frontend code changes, or is code-only approved?
- **Information, Copy & States** — required info, terminology, messages, expected loading/empty/error/no-permission/success/confirmation behavior
- **Physical & Commercial Reality** — identification/separation evidence, fungible vs. non-fungible, commercial/billing document boundary
- **Goal & Scope** — what problem, what success looks like, what is excluded
- **Business Constraints** — deadlines, compliance, capacity, operating constraints
- **Business Risks & Trade-offs** — what outcomes could go wrong, what is acceptable
- **Edge Cases & Exceptions** — partial flows, cancellations, errors, overrides, late/out-of-range actions

Do not add a technical or design-system questionnaire section — `plan-ui` runs that separately after its audit.

**In Mode A (handoff):** ask only the small-grill questions the handoff leaves open for the frontend — screen-level roles/visibility, screens/entry points/navigation placement, UI states & copy, existing-module UI changes not settled, approved-design / mockup-first review. Business flow, rules, statuses/enums, backend-authoritative permissions, API shapes and decisions from `docs/handoffs/<area>-frontend.md` are settled — never re-ask them as questions; cite them as context instead.

#### Step 3.2 — Format every question
For every question in the tree, produce one numbered entry with four fields (tag flow-step questions with the pipeline/stage they belong to):

| Field | Content |
| :--- | :--- |
| **Question** | One clear business/UX decision to be made (include `[Pipeline / Stage]` if tied to a flow step) |
| **Recommended answer** | Your default, grounded in what you found in Phases 1–2 |
| **Why this matters** | One line on what changes in the flow, roles, or user outcome based on the answer |
| **Depends on** | The question number(s) whose answers could change this one — or none |

Format each entry like this:

❓ **Q1** — [Users & Roles | Discrepancies] Can any authenticated user log a discrepancy, or only warehouse staff?
   - ➡ Recommended: Any authenticated user can log; creator edits while Open; Supervisor/Admin/Manager can review, resolve, void, reopen (matches existing role model).
   - 🔗 Why: Determines which roles need Create/Edit/Review actions and what visibility each role expects.
   - 🧩 Depends on: none

❓ **Q2** — [Physical & Commercial Reality | Hotel DC Reconciliation] If items must return to the exact owner, how do staff identify and separate them at handoff and what evidence must the UI capture?
   - ➡ Recommended: Scan/enter bag tag, capture count by product and 1–3 photos per discrepant line, matching the existing DC reconciliation flow.
   - 🔗 Why: Determines the capture steps, required evidence, and what staff must confirm before saving.
   - 🧩 Depends on: Q1

### Phase 4 — Present Draft Flow and Questionnaire in One Message

Output **both** the **Draft End-to-End User Flow** — covering every relevant pipeline and sub-pipeline stage, users/roles/visibility, a short **Physical & Commercial Handoff** summary, and the **existing modules the flow touches** — and the **complete business/UX questionnaire** in a single response, organized by section (including the **Existing Module Impact** and **Design & Review** sections). Do not wait for answers between steps, sections, or questions.

**In Mode A (handoff):** instead of a full draft flow + discovery questionnaire, present a short recap of the handoff flow + existing-module impact, then the **small grill** questionnaire (frontend-only decisions). State explicitly that settled business/API decisions from the handoff are not being re-asked.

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

1. **Check for dependency conflicts.** If an answer to Q1 contradicts an answer to Q2 marked "Depends on: Q1", flag it explicitly and ask only that one clarification.
2. **Fill gaps with recommendations.** If the developer said "use recommended" or left a non-dependent question blank, lock in the recommended answer (and any unchallenged proposed flow defaults) and state that you did so.
3. **Capture skipped flow steps.** If the developer chose to skip any flow steps for now, mark them `Deferred` in both the Final User Flow and the decisions table.
4. **Ask only the genuinely blocked questions.** These are questions whose prerequisite is itself unanswered. Keep the list short — if it is long, the questionnaire was poorly scoped.
5. **Keep technical/design topics out.** If the developer raises a technical, component, design-system, state, API, or reuse question or proposes a technical default, do not decide it here — record it as a handoff note for `plan-ui` and leave the decision to `plan-ui` after its browser and code audit.

### Phase 6 — Confirm Shared Understanding

Restate **both** artifacts and ask the developer to confirm:

1. **Final User Flow** — the complete numbered end-to-end flow reflecting all settled decisions (users/roles → trigger/onboarding → step-by-step journey across every pipeline and sub-pipeline → completion/billing → key exceptions), including confirmed physical handoffs, identification/separation method, fungible vs. non-fungible classification, commercial/document boundary, and user-visible state/copy expectations. Each step is explicitly labeled **In Scope** or **Deferred**.
2. **Roles & Visibility Matrix** — pipeline stage × role × what they see / what they can do.
3. **Business/UX Decisions Table** — compact table (`Question → Decision → Source: user / recommended / derived → Status`).
4. **Existing Module Impact & Design Review** — per-module table (module/screen → what changes there → actor → In Scope / Deferred / Untouched) plus the approved-design / mockup-first decision. Every module named as a flow touchpoint must appear; nothing only in prose.

Do not act until the developer confirms shared understanding. Once confirmed, stop — these artifacts feed `plan-ui`; they are not permission to implement.

Every row must carry a **status** so `plan-ui` never has to guess what blocks implementation:

| Status | Meaning |
| :--- | :--- |
| **Settled** | Answered — implement exactly this |
| **Blocking** | Unanswered and implementation cannot proceed without it — `plan-ui` must stop until it is resolved |
| **Deferred** | Known, deliberately out of scope for now — `plan-ui` records it as a non-blocking open point and `implement` must not stop for it |

Deferred is not a dumping ground. If an unanswered question changes what gets built, what roles see/do, or the flow, it is Blocking. Only classify as Deferred when the developer explicitly says it can wait.

### Phase 7 — Write the Understanding Brief

Write a concise **business/UX-only** brief to `docs/understanding/<area>-ui.md`:

```markdown
# Understanding: <area> (Frontend/UX)

**Source handoff (Mode A only):** `<actual located handoff path>` (usually `docs/handoffs/<area>-frontend.md`) — status Final/Draft, generated YYYY-MM-DD, backend commit `<hash>`
*(In Mode A this brief records only frontend-only small-grill decisions; business flow, statuses and API contract remain in the handoff.)*

## What this area does (one paragraph)

## Users, roles & visibility
| Role | Context / device | What they can see | What they can do | Source |
|------|------------------|-------------------|------------------|--------|

## Business vocabulary
| Business term | User-facing meaning |
|---------------|---------------------|
| ... | ... |

## Existing user-facing pipelines & sub-pipelines (as-is)
- **<Pipeline name>:** <trigger / entry step> → <sub-pipeline stage> → ... → <completion>
  - [Stage: actor/role sees <info>, does <action>, handoff <to whom / next stage> — source]
  - [business rule / policy / exception / evidence required — source doc or business evidence]
- **<Sub-pipeline name>:** ...

## Current screen / user flow (as-is)
1. [Role / trigger / entry screen] → [what they see and do / visible state] → [handoff] (source: doc `path` or code evidence if useful)
2. ...
- **Physical & commercial handoffs (UI reality):** [who hands what to whom, identification/separation method, fungible vs. non-fungible, evidence captured, commercial/document boundary — or "unknown"]
- **For new capabilities:** [adjacent flows/touchpoints this connects to, and where the proposed flow begins/diverges]

## Draft and confirmed proposed flow
### Final User Flow (confirmed YYYY-MM-DD)
1. [Pipeline / sub-pipeline stage] [Screen/step] — role — sees/does/confirms — handoff — **In Scope** | **Deferred**
2. ...
- **Roles & visibility summary:** ...
- **Physical & commercial handoffs summary:** [who hands what to whom, identification/separation, fungible vs. non-fungible, evidence]
- **Commercial/document boundary:** [shared vs. separate invoice/annexure/billing cycle]
- **User-visible state & copy expectations:** [loading, empty, error, no-permission, validation, confirmation, success — in business language]

## Existing module impact (confirmed YYYY-MM-DD)
| Existing module / screen | What changes there (users see / do) | Actor / role | In Scope / Deferred / Untouched | Source |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

## Design & review expectation (confirmed YYYY-MM-DD)
- **Approved design assets:** [Figma link / design docs / none]
- **Visual mockup before code:** [Required — produce & get approval in `plan-ui` before implementation / Not required — code-only approved]

## Business/UX rules discovered
- [rule] — source: doc `path` / code `path:line` (evidence only; no implementation analysis)

## Open business/UX questions
1. ...

## Decisions confirmed by developer
| # | Question | Decision | Source | Status |
|---|---|---|---|---|
| 1 | ... | ... | user / recommended / derived | Settled / Blocking / Deferred |
```

Keep the brief tight — a working product mental model, not an essay. Every claim cites a specific doc section or user-visible source evidence where useful. Do **not** include technical sections (components, files, route URLs, hooks/services, libraries, API shapes, reuse seams, architecture) in this brief.

## Examples

Question entry:

❓ **Q3** — [Information, Copy & States | Discrepancies] When no discrepancy exists for the selected filters, what should warehouse staff see?
   - ➡ Recommended: An empty state with the active date range and a "Log Discrepancy" action when the role allows it.
   - 🔗 Why: Sets the user expectation and avoids mistaking "no data" for "page failed to load".
   - 🧩 Depends on: Q1

Output path: `docs/understanding/discrepancies-ui.md`.

## Limitations

- Business/UX discovery only — does not design screens, components, states implementation, tokens, or technical solutions (those belong to `plan-ui`).
- Relies on business docs and code for evidence; missing or contradictory business rules are surfaced as `Blocking` questions, not guessed.
- Does not replace the backend `understand` skill for deep operational/back-office modeling outside user-visible behavior; when an existing business brief exists it is reused instead of re-asked.

## Troubleshooting

- **Error:** No business docs or understanding brief exist.
  **Cause:** Repo lacks `docs/Business.md` / `docs/understanding/` or this is a fresh area.
  **Solution:** Read repository README/CONTEXT and user-visible code for behavior, then ask business/UX questions upfront; do not invent business policy.
- **Error:** Existing business brief contradicts what the frontend currently shows.
  **Cause:** Frontend is stale or the brief was updated without UI follow-up.
  **Solution:** Record the contradiction as a business question and ask the developer which behavior is expected before finalizing the flow.
- **Error:** Developer answers with a technical or design choice.
  **Cause:** Mixing `plan-ui` decisions into discovery.
  **Solution:** Record it as a handoff note for `plan-ui`; do not lock it in the business/UX decisions table.
- **Error:** Roles or visibility are unclear.
  **Cause:** Role rules are implicit in code or enforced only by backend.
  **Solution:** Ask explicitly (users/roles/visibility questions) and mark `display-only` vs `authoritative` expectations; never assume.

## Anti-Patterns

- **Do not stop at the first screen or happy path.** Trace every pipeline and sub-pipeline stage relevant to the area.
- **Do not skip sub-pipelines.** Onboarding, order → packing → trip → visit → DC reconciliation → wash request/WFR → QC → billing each have stages users experience.
- **Do not write technical details into discovery or the brief.** No components, file paths, route URLs, hooks/services, libraries/frameworks, state management, API design, or architecture.
- **Do not ask or decide technical/design/reuse questions here.** Component/state/design-system reuse and visual design are `plan-ui`'s job after its browser and code audit.
- **Do not duplicate settled business decisions.** Read an existing `docs/understanding/<area>.md` brief first.
- **Do not confuse database/screen links with physical traceability.** A foreign key or screen ID does not tell warehouse staff how to identify and separate owners' items.
- **Do not invent new nouns for existing business concepts.** Use repository business vocabulary.
- **Do not guess roles, permissions, or policies.** If docs/code do not answer it, ask.
- **Do not skip confirmation.** Proposed defaults and recommendations must be confirmed before handing off to `plan-ui`.
- **Do not leave cross-module touchpoints as prose only.** Every existing module the flow touches gets a per-module change / unchanged / display-only / deferred decision asked of the developer and recorded in the `Existing module impact` table.
- **Do not let a new section silently replace required changes in existing modules.** A new route/screen is not a reason to leave Logistics/Trips, Wash Requests, Warehouse Jobs, or any other touched module untouched.
- **Do not skip asking whether a visual mockup/design must be approved before code** when no approved design assets exist for the area.
- **Do not re-run full business discovery or re-ask backend-settled decisions when a backend frontend-handoff document exists.** Mode A is a small grill only: frontend/UI questions on top of the handoff.
- **Do not copy backend implementation or API shapes into this UI brief beyond what is needed to describe visible behavior** — the handoff document remains the API contract reference for `plan-ui`.
- **Do not assume the manually pasted handoff is only at `docs/handoffs/`.** Locate it with Grep across the whole codebase (`# Frontend Handoff:` / `*handoff*.md`) and record its actual path.

## Handoff

After saving the brief and the developer confirms the Final User Flow, Roles & Visibility Matrix, Decisions Table, Existing Module Impact, and Design & Review decisions:

1. Report the brief path, the confirmed Final User Flow, the Roles & Visibility Matrix, the Decisions Table, the Existing Module Impact table, the Design & Review decision, and any open business/UX questions still awaiting the developer.
2. Stop. This skill ends at the business/UX understanding brief and confirmed decisions — do not create a branch, edit source, design screens, or start implementing.
3. State that the next step is `plan-ui`, which opens the running UI in a browser, audits component/state reuse, proposes the UI and design, asks technical/design questions, and produces the phased plan. In Mode A, `plan-ui` reads both the **located handoff path** (API/business contract; recorded in `docs/understanding/<area>-ui.md`) and this `-ui` small-grill brief. Do not invoke `plan-ui` automatically unless the developer asks.
