---
name: understand-mobile
description: >-
  Android React Native (Expo) mobile UX discovery: users, roles,
  device/permission/offline states, flows, and decisions with no technical
  design; small-grill mode on a pasted backend handoff.
allowed-tools: "Read Grep Glob Bash(git:, ls:, find:, cat:)"
metadata:
  author: LinenGrass
  tags:
    - exploration
    - mobile
    - android
    - react-native
    - product-discovery
    - ux
---

# Understand a Linengrass Mobile Area: Android Product Discovery & Flow Alignment

## Purpose

Build a working product understanding of an Android/mobile area before any UI planning: who uses it (customers, staff, admins), what each role sees and does on a phone, how every relevant user-facing pipeline and sub-pipeline works, what OS and device reality the user experiences (permissions, offline networks, back navigation, app restarts), and what the user-visible rules and decisions are. Act as the Product Manager, ask every business/UX decision upfront in one questionnaire, resolve answers in one follow-up, and confirm shared understanding.

Output: a concise business/UX-only brief at `docs/understanding/<area>-mobile.md` containing users, roles and visibility, device and operating context, existing user-facing pipelines and sub-pipelines, current and Final User Flow, physical/commercial handoffs, Android-visible states and expectations, and the decisions table.

**Business/UX-only boundary (strict):** read code to learn *what users see and do* (screens by product name, tabs, bottom sheets, actions, visible fields, labels, validation, statuses, flows, policies, thresholds, confirmations, OS permission prompts, and user-visible outcomes). Do **not** inspect for or write about components, file paths, route URLs, hooks, services, libraries/frameworks, state management, component reuse, API design, or technical trade-offs. All technical design, UI/component/state reuse, and visual design belong to `plan-mobile-ui`.

## When to Use

- Starting on an unfamiliar mobile area or product module in the Linengrass Customer App (`linengrass-app`) or another Linengrass React Native app
- Before planning a new screen, tab, bottom sheet, form, dialog, deep link, permission flow, or navigation change
- Before a mobile UI redesign, migration, or workflow change that touches user roles, device states, or business rules
- When a task needs user/role/flow/device context or business decision alignment before `plan-mobile-ui`

Do not use for trivial lookups ("where is this button used"), technical feasibility, component reuse, or design questions (those belong to `plan-mobile-ui`).

## Prerequisites

- Target area, feature, or product problem described in 1-2 sentences
- Read-only access to the repository docs and mobile app source
- Business context: `docs/linengrass-business-context-operating-model-v1.1.md` (if missing and the sibling `understand` skill is installed, copy its `references/linengrass-business-context-operating-model-v1.1.md` into `docs/` and read it) plus repository business docs such as `README.md`, `CONTEXT.md`, and any `docs/Business.md`
- Optional existing business brief at `docs/understanding/<area>.md`: if present, read it and treat its confirmed Final User Flow and Settled Business Decisions as authoritative; do not re-ask them
- **Backend frontend-handoff document (backend-driven features):** produced in the backend repo by the `frontend-handoff` skill and **manually pasted somewhere into this repo**, usually `docs/handoffs/<area>-frontend.md` but possibly another folder. Locate it with **Grep across the whole codebase** for its first heading `# Frontend Handoff:` (and/or Glob `**/*handoff*.md`), matching the document for this target area/feature. When found, wherever it lives, run **Mode A: Small grill from handoff** using that actual path.

## Two Entry Modes

Mode is chosen by locating the handoff document for the target area anywhere in the repo: check `docs/handoffs/<area>-frontend.md` first, then **Grep the whole codebase** for `# Frontend Handoff:` and pick the document matching this `<area>`/feature (if several match or it is ambiguous, ask the developer which file). If no matching handoff exists anywhere, run Mode B full discovery. Record the handoff's **actual located path** in the brief and pass it to `plan-mobile-ui`.

- **Mode A: Backend handoff (small grill):** a frontend-handoff document for this area exists in the mobile repo at the located path. The backend has already settled the business flow, rules, decisions, existing-module impact and API contract. Read the handoff as authoritative and ask only **mobile-specific decisions** the backend cannot settle: screen-level roles/visibility, mobile entry points and navigation placement (screen, tab, bottom sheet, deep link), Android UI states and copy (permission prompts/denial, offline, errors), existing-module mobile UI changes not settled, and approved-design / mockup-first review. Do **not** re-run full business discovery or re-ask decisions/API shapes already in the handoff. The brief records the handoff path, date and status.
- **Mode B: Standalone mobile task (full discovery):** no handoff document (an optional `docs/understanding/<area>.md` business brief may exist). Run the full mobile discovery phases below.

## Instructions

### Phase 1: Read the Documentation First

Before touching source code, locate and read existing documentation. Docs capture decisions and business rules that code alone cannot express.

#### Step 1.1: Discover doc files
Use Glob to find:
- `**/README.md`, `**/CONTEXT.md`, `**/BUSINESS.md`, `**/DOMAIN.md`
- `**/docs/**/*.md` (especially `docs/Business.md` and `docs/understanding/**`)
- `**/*.adr.md`, `**/docs/plans/**/*.md`
- Handoff documents anywhere in the repo: start with `docs/handoffs/<area>-frontend.md`, then **Grep across the whole codebase for `# Frontend Handoff:`** (and/or Glob `**/*handoff*.md`) because manual paste may place the file in another folder. Use the matching document for this `<area>`.

If an existing `docs/understanding/<area>.md` business brief exists, read its business vocabulary, existing pipelines, confirmed Final User Flow, and Business Decisions Table. Reuse settled decisions; list only gaps relevant to mobile/UX as open questions.

**In Mode A (handoff):** read the located handoff document first as the authoritative source for the business flow, rules, roles/permissions, statuses/enums, decisions, existing-module impact and API contract. Use the operating-model docs only for background and the mobile code only to understand existing screen patterns, roles/visibility and UI states. Skip re-deriving the business flow from backend docs or code.

#### Step 1.2: Extract business/UX context only
For each doc found, extract:
- Business vocabulary and user-facing terminology
- Users, roles, responsibilities, and visible permissions
- User-facing pipelines and sub-pipelines (how a flow starts, advances, hands off, completes)
- Business rules, policies, thresholds, and constraints that users experience
- Known exceptions, edge cases, non-goals, and deferrable scope
- Operating context on Android: who owns the phone (customer's own device, shared staff device), expected network conditions, online/offline expectations, camera/media use, notification expectations if documented

Do not extract implementation architecture, components, files, frameworks, or code structure.

#### Step 1.3: Note what is missing
Keep a running list of business/UX questions the docs do not answer (e.g., "What should the customer see when camera access is denied?", "Can the issue be submitted offline or only retried later?"). Do not ask yet; the code or existing brief may answer some.

### Phase 2: Read the Mobile Code for User-Visible Behavior Only

Read navigation, screens, tabs, bottom sheets, forms, and role checks only to learn how the product actually behaves for users and to extract implicit rules not written down. Use code as evidence for user-visible behavior; do not produce a technical or code-structure analysis.

**In Mode A (handoff):** Phase 2 is limited to the existing mobile screens/modules named in the handoff's **Existing module impact** (plus any adjacent screen needed to check roles/navigation/UI states). Do not re-trace the whole business pipeline; it is in the handoff. Only confirm what the *current UI* shows so the small grill can ask meaningful mobile UI questions.

#### Step 2.1: Identify users, roles, screens, and flows
Use Grep/Glob to find navigation entries (tabs, stack screens, deep links), screen titles/headings, bottom sheet titles, forms, labels, validation messages, role/permission checks, action visibility/disabled states, status labels, OS permission prompts and denial copy, empty/error/offline copy, and tests that describe expected behavior. Prioritize:
- Who are the actors/roles, and what can each see and do on their phone?
- What steps, fields, inputs, decisions, permission prompts, and confirmations exist on each screen or sheet?
- What visible statuses, transitions, labels, messages, and timestamps exist?
- What business rules, limits, date windows, thresholds, and eligibility conditions are enforced visibly?
- What happens on Android for permissions, back navigation, network loss, app background/resume, and app restart?
- What do tests say about expected user-visible behavior?

**Do not** record a "key files and responsibilities" map, component names, route URLs, hook/service names, library/framework details, state implementation, API endpoints, reuse/extension seams, or architecture. Those are `plan-mobile-ui`'s job.

#### Step 2.2: Extract implicit business/UX rules
Look for:
- Hard-coded limits, date windows, thresholds, and labels that express policy
- Role checks that show/hide/disable actions ("ADMIN", "SUPERVISOR", "CUSTOMER")
- Permission rationale copy and denial messages
- Messages and validation rules expressed in user-facing language
- Comments/test names describing expected user behavior or business exceptions

#### Step 2.3: Trace all user-facing pipelines and sub-pipelines (as-is)
For every pipeline relevant to the target area, not just the first screen, map the complete chain as users experience it. A pipeline may contain sub-pipelines, and each sub-pipeline may have its own stages. Do not stop at the first matching screen.

For each pipeline and sub-pipeline, capture in business language:
- **Pipeline / sub-pipeline name and trigger:** What starts it, who initiates it, which screen or entry point (by product name, not URL) does the user start from?
- **Stages in order:** For each stage, which actor/role acts, what they need to see and know, what action/input/decision they perform, what outcome/handoff happens, and what ends the stage.
- **Role handoffs:** Who hands work to whom (e.g., customer reports issue, support reviews, customer cancels), and where the handoff happens.
- **Completion, cancellation, exceptions:** How it ends normally, how it can be cancelled/partially completed/reopened, and what users see then.
- **Physical and commercial handoffs within the UI flow:** For every human/system handoff in the flow:
  - Who receives what and how do they physically identify and separate it in the UI flow (bag tags, barcodes/RFID, photos, counts, weights, delivery challans)? A database link or screen ID is not physical separation.
  - Are items **fungible** (interchangeable/pooled) or **non-fungible** (must return to the exact owner)? Classify explicitly; never assume a bulk/fungible flow applies to owner-specific items.
  - What evidence/confirmation must the user capture or see (photos, counts, scan, signature/acknowledgement)?
  - What is the **commercial/document boundary**: does this flow produce or share an invoice, annexure, billing cycle, or ledger with other service lines? Base this on business/share rules (tax, cost center, ownership), never on a screen or database constraint.
- **Cross-pipeline touchpoints:** Trace each pipeline and sub-pipeline end to end and show where they connect.

For new features or capabilities: trace the adjacent existing flows and touchpoints the new flow plugs into, and note where the proposed flow starts, diverges, or hands off. Phase 3 designs and settles the new flow.

**Existing-module impact (mandatory):** Every existing product module/screen the flow plugs into (e.g., Orders list, Order Details, Help & Support, Create Order, Profile, Inventory Stats) must be listed explicitly and turned into a per-module decision for the developer: **does that module itself change** (what users see/do/actions there), is it reused unchanged, is it display-only reference, or is it explicitly deferred? Never leave a touchpoint only as prose in the brief, and never assume a new section/sheet means the existing screens stay untouched. If a flow stage happens in an existing screen (customer raises an issue from Order Details, support reads it in Help & Support), ask which screen owns the action and whether it changes before proposing a standalone screen. Record the answers in the brief under "Existing module impact".

**Design & review expectation:** Ask whether approved designs exist for this area (Figma link / design docs / screenshots) and, when none exist, whether a visual mockup/wireframe must be produced and approved **before** mobile code changes, or whether code-only is approved. Record the answer in the brief; `plan-mobile-ui` decides how to produce the mockup (a phone-frame HTML mockup by default).

#### Step 2.4: Resolve Phase 1 questions against the code
Go through the list from Phase 1. Cross off any question the code or existing brief answers. Keep the rest.

### Phase 3: Product/UX Flow Design & Upfront Questionnaire (PM Job)

Only now, after docs and code have been exhausted, step into the Product Manager role. Map the complete end-to-end **User Flow** step by step, across every relevant pipeline and sub-pipeline, even if the requested change touches only one screen.

1. **Users, Roles, Device Context & Visibility:** Who are the actors? What can each role see and do at each pipeline stage on their Android phone? What is hidden, read-only, disabled, or confirmation-gated? What device context applies (customer's own phone, shared staff device, small screen, one-handed use, expected network quality, online/offline)?
2. **Start / Trigger:** How does the flow begin, from which product screen, tab, sheet, notification, or deep link, and who initiates it?
3. **Onboarding / Setup:** What prerequisites, accounts, agreements, login/OTP, or permissions must exist before the flow can run?
4. **Core Step-by-Step Journey:** For every pipeline and sub-pipeline stage, what the actor sees, needs to know, does/enters/decides, what confirmation/evidence is captured, what outcome/handoff occurs, and where the next stage begins.
5. **Information & Copy:** What information must be shown at each step? What labels, terminology, messages, permission rationale/denial copy, and confirmation wording do users need? Lock to the repository's business vocabulary.
6. **User-Visible States & Android Exceptions:** In business language, what users should see for loading/processing, no data, no permission, OS permission denied/blocked, validation failure, error, success, partial/missing data, offline/no network, slow network, app background/resume, app killed and reopened, hardware back navigation, and cancellations/retries/discrepancies/timeouts/manual overrides/destructive confirmations.
7. **Physical & Commercial Reality:** Handoff/identification/separation method, fungible vs. non-fungible items, evidence captured, and commercial/document boundary as described in Step 2.3.

**Ask business/UX decisions upfront:** Raise every high-impact **user/role/visibility, flow/step option, information/copy, state/exception, device/permission/offline, physical-handoff, commercial/boundary, and scope** decision as an explicit question (or mark `Blocking`) before handing off. Do **not** ask or decide technical, component, design-system, state-management, API, file, or implementation questions. Even if the developer raises one, record it as a handoff note for `plan-mobile-ui` and leave the decision to `plan-mobile-ui` after its device and code audit. Keep questions generic (based on impact), not hardcoded to one feature; do not make the developer answer routine details.

**Ubiquitous Language Lock (business):** Use the repository's established business nouns from docs and the understanding brief (e.g., *Order*, *Issue*, *Product*, *Inventory*, *Session*) in the draft flow and questions. Never invent synonym nouns unless the business concept is genuinely distinct from every existing concept in the repo. Record terms and business meanings only; do not map them to components, files, or screens here.

Apply the **Suggest vs. Ask rule** at every step:
- **Step is clear** from business context or existing code: **suggest the default behavior** directly in the draft flow (mark `[Proposed default]`) so the developer can confirm or override without a separate question.
- **Step has multiple viable options or ambiguity:** mark `[Decision needed -> Q<N>]` on that step and turn it into a question below.
- **Separable / optional steps:** note where a step could be skipped for now and deferred (`Deferred`), so the developer can trim initial scope cleanly.

*(Skip the draft flow only for pure internal refactors or fixes with zero user-visible/behavior change; state "No user/UX flow change" in one line and proceed to the questionnaire.)*

#### Step 3.1: Map the business/UX design tree
Identify every business/UX decision that hangs off the flow, not just the first layer. A decision here changes how the User Flow works, what roles see/do, what the user experiences on Android, or what is explicitly out of scope, **not** how it is technically built. Defer all component/design/architecture/reuse choices to `plan-mobile-ui`.

Group questions into sections so the questionnaire is navigable:
- **Users, Roles & Device Context:** actors, role permissions, hidden/disabled actions, device ownership and operating context (network, screen size, one-handed use, customer vs staff)
- **User Flow & Step Options:** ambiguous flow steps across pipelines/sub-pipelines, prerequisites, actor handoffs, optional/deferrable steps
- **Existing Module Impact:** for every existing screen/tab/sheet/deep link the flow touches: does that module itself change (what appears/actions exist there, who acts there), is it reused unchanged, display-only reference, or explicitly deferred? Ask per module whenever the flow names it as a touchpoint
- **Design & Review:** is an approved design (Figma link/spec/screenshots) available; if none exists, must a visual mockup be produced and approved before mobile code changes, or is code-only approved?
- **Information, Copy & States:** required info, terminology, messages, expected loading/empty/error/no-network/no-permission/OS-permission-denied/validation/submitting/success/confirmation behavior, Android back behavior, restart behavior
- **Device & Platform Reality (user-visible):** camera/media permissions and denial recovery, notifications, deep links, app background/resume, offline and retry expectations, haptics, accessibility expectations (TalkBack, large text/font scaling)
- **Physical & Commercial Reality:** identification/separation evidence, fungible vs. non-fungible, commercial/billing document boundary
- **Goal & Scope:** what problem, what success looks like, what is excluded
- **Business Constraints:** deadlines, compliance, capacity, operating constraints
- **Business Risks & Trade-offs:** what outcomes could go wrong, what is acceptable
- **Edge Cases & Exceptions:** partial flows, cancellations, errors, overrides, late/out-of-range actions

Do not add a technical or design-system questionnaire section; `plan-mobile-ui` runs that separately after its audit.

**In Mode A (handoff):** ask only the small-grill questions the handoff leaves open for the mobile frontend: screen-level roles/visibility, screens/entry points/navigation placement (screen, tab, bottom sheet, deep link), Android UI states and copy, existing-module mobile UI changes not settled, approved-design / mockup-first review. Business flow, rules, statuses/enums, backend-authoritative permissions, API shapes and decisions from `docs/handoffs/<area>-frontend.md` are settled; never re-ask them as questions; cite them as context instead.

#### Step 3.2: Format every question
For every question in the tree, produce one numbered entry with four fields (tag flow-step questions with the pipeline/stage they belong to):

| Field | Content |
| :--- | :--- |
| **Question** | One clear business/UX decision to be made (include `[Pipeline / Stage]` if tied to a flow step) |
| **Recommended answer** | Your default, grounded in what you found in Phases 1-2 |
| **Why this matters** | One line on what changes in the flow, roles, or user outcome based on the answer |
| **Depends on** | The question number(s) whose answers could change this one, or none |

Format each entry like this:

❓ **Q1** - [Device & States | Photo capture] If camera permission is denied, what should the customer see?
   - ➡ Recommended: an inline message with an Open settings action, while the gallery picker stays available.
   - 🔗 Why: decides the capture step and the recovery path when Android blocks the camera.
   - 🧩 Depends on: none

❓ **Q2** - [States & Copy | Submit] What should happen when the network drops during submit?
   - ➡ Recommended: keep the draft on screen, show inline retry, and block duplicate submissions.
   - 🔗 Why: sets the offline and failure states customers expect on a phone.
   - 🧩 Depends on: none

### Phase 4: Present Draft Flow and Questionnaire in One Message

Output **both** the **Draft End-to-End User Flow** (covering every relevant pipeline and sub-pipeline stage, users/roles/visibility, device and operating context, a short **Physical & Commercial Handoff** summary, and the **existing modules the flow touches**) and the **complete business/UX questionnaire** in a single response, organized by section (including the **Existing Module Impact** and **Design & Review** sections). Do not wait for answers between steps, sections, or questions.

**In Mode A (handoff):** instead of a full draft flow + discovery questionnaire, present a short recap of the handoff flow + existing-module impact, then the **small grill** questionnaire (mobile-only decisions). State explicitly that settled business/API decisions from the handoff are not being re-asked.

At the top, include a short instruction block:

```text
Review the Draft User Flow below (proposed defaults are marked; reply to
override any step or say "skip Step X for now" to defer it). Then answer
as many questions as you can in one reply. For any question marked
"Depends on", you can either answer it conditionally ("if Q2 is X, then Y")
or leave it blank and I will follow up only on what is still unresolved.
Reply "use recommended" for any question where my default is fine.
```

### Phase 5: Resolve in One Follow-Up

After the developer replies:

1. **Check for dependency conflicts.** If an answer to Q1 contradicts an answer to Q2 marked "Depends on: Q1", flag it explicitly and ask only that one clarification.
2. **Fill gaps with recommendations.** If the developer said "use recommended" or left a non-dependent question blank, lock in the recommended answer (and any unchallenged proposed flow defaults) and state that you did so.
3. **Capture skipped flow steps.** If the developer chose to skip any flow steps for now, mark them `Deferred` in both the Final User Flow and the decisions table.
4. **Ask only the genuinely blocked questions.** These are questions whose prerequisite is itself unanswered. Keep the list short; if it is long, the questionnaire was poorly scoped.
5. **Keep technical/design topics out.** If the developer raises a technical, component, design-system, state, API, or reuse question or proposes a technical default, do not decide it here. Record it as a handoff note for `plan-mobile-ui` and leave the decision to `plan-mobile-ui` after its device and code audit.

### Phase 6: Confirm Shared Understanding

Restate **both** artifacts and ask the developer to confirm:

1. **Final User Flow:** the complete numbered end-to-end flow reflecting all settled decisions (users/roles/device context -> trigger/onboarding -> step-by-step journey across every pipeline and sub-pipeline -> completion/billing -> key exceptions), including confirmed physical handoffs, identification/separation method, fungible vs. non-fungible classification, commercial/document boundary, and user-visible state/copy expectations including Android states (permission denied, offline, back, restart). Each step is explicitly labeled **In Scope** or **Deferred**.
2. **Roles & Visibility Matrix:** pipeline stage x role x what they see / what they can do.
3. **Business/UX Decisions Table:** compact table (`Question -> Decision -> Source: user / recommended / derived -> Status`).
4. **Existing Module Impact & Design Review:** per-module table (module/screen -> what changes there -> actor -> In Scope / Deferred / Untouched) plus the approved-design / mockup-first decision. Every module named as a flow touchpoint must appear; nothing only in prose.

Do not act until the developer confirms shared understanding. Once confirmed, stop. These artifacts feed `plan-mobile-ui`; they are not permission to implement.

Every row must carry a **status** so `plan-mobile-ui` never has to guess what blocks implementation:

| Status | Meaning |
| :--- | :--- |
| **Settled** | Answered; implement exactly this |
| **Blocking** | Unanswered and implementation cannot proceed without it; `plan-mobile-ui` must stop until it is resolved |
| **Deferred** | Known, deliberately out of scope for now; `plan-mobile-ui` records it as a non-blocking open point and `implement` must not stop for it |

Deferred is not a dumping ground. If an unanswered question changes what gets built, what roles see/do, or the flow, it is Blocking. Only classify as Deferred when the developer explicitly says it can wait.

### Phase 7: Write the Understanding Brief

Write a concise **business/UX-only** brief to `docs/understanding/<area>-mobile.md`:

```markdown
# Understanding: <area> (Mobile/UX)

**Source handoff (Mode A only):** `<actual located handoff path>` (usually `docs/handoffs/<area>-frontend.md`): status Final/Draft, generated YYYY-MM-DD, backend commit `<hash>`
*(In Mode A this brief records only mobile-only small-grill decisions; business flow, statuses and API contract remain in the handoff.)*

## What this area does (one paragraph)

## Device & operating context
| Aspect | Expected reality |
|--------|------------------|
| Device ownership | customer's own Android phone / shared staff device / other |
| Network | ... |
| Orientation / screen | ... |
| Permissions used | camera / media / notifications / none |

## Users, roles & visibility
| Role | Context / device | What they can see | What they can do | Source |
|------|------------------|-------------------|------------------|--------|

## Business vocabulary
| Business term | User-facing meaning |
|---------------|---------------------|
| ... | ... |

## Existing user-facing pipelines & sub-pipelines (as-is)
- **<Pipeline name>:** <trigger / entry step> -> <sub-pipeline stage> -> ... -> <completion>
  - [Stage: actor/role sees <info>, does <action>, handoff <to whom / next stage>, source]
  - [business rule / policy / exception / evidence required, source doc or business evidence]
- **<Sub-pipeline name>:** ...

## Current screen / user flow (as-is)
1. [Role / trigger / entry screen or sheet] -> [what they see and do / visible state / permission or offline behavior] -> [handoff] (source: doc `path` or code evidence if useful)
2. ...
- **Physical & commercial handoffs (UI reality):** [who hands what to whom, identification/separation method, fungible vs. non-fungible, evidence captured, commercial/document boundary, or "unknown"]
- **For new capabilities:** [adjacent flows/touchpoints this connects to, and where the proposed flow begins/diverges]

## Draft and confirmed proposed flow
### Final User Flow (confirmed YYYY-MM-DD)
1. [Pipeline / sub-pipeline stage] [Screen/sheet/step] - role - sees/does/confirms - handoff - **In Scope** | **Deferred**
2. ...
- **Roles & visibility summary:** ...
- **Physical & commercial handoffs summary:** ...
- **Commercial/document boundary:** ...
- **User-visible state & copy expectations:** [loading, empty, error, no-network, no-permission, OS permission denied, validation, confirmation, success, back navigation, restart, in business language]

## Existing module impact (confirmed YYYY-MM-DD)
| Existing module / screen | What changes there (users see / do) | Actor / role | In Scope / Deferred / Untouched | Source |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

## Design & review expectation (confirmed YYYY-MM-DD)
- **Approved design assets:** [Figma link / design docs / none]
- **Visual mockup before code:** [Required: produce and approve a phone-frame HTML mockup in `plan-mobile-ui` before implementation / Not required: code-only approved]

## Business/UX rules discovered
- [rule], source: doc `path` / code `path:line` (evidence only; no implementation analysis)

## Open business/UX questions
1. ...

## Decisions confirmed by developer
| # | Question | Decision | Source | Status |
|---|---|---|---|---|
| 1 | ... | ... | user / recommended / derived | Settled / Blocking / Deferred |
```

Keep the brief tight: a working product mental model, not an essay. Every claim cites a specific doc section or user-visible source evidence where useful. Do **not** include technical sections (components, files, route URLs, hooks/services, libraries, API shapes, reuse seams, architecture) in this brief.

## Examples

Question entry:

❓ **Q3** - [Information, Copy & States | Issue report] When no photos are attached and the customer taps Submit, what should happen?
   - ➡ Recommended: an inline message that at least one photo is required, with Submit disabled until one is added.
   - 🔗 Why: sets the validation behavior and keeps evidence consistent for support.
   - 🧩 Depends on: Q1

Output path: `docs/understanding/issue-report-mobile.md`.

## Limitations

- Business/UX discovery only; does not design screens, components, states implementation, tokens, or technical solutions (those belong to `plan-mobile-ui`).
- Relies on business docs and code for evidence; missing or contradictory business rules are surfaced as `Blocking` questions, not guessed.
- Does not replace the backend `understand` skill for deep operational/back-office modeling outside user-visible behavior; when an existing business brief exists it is reused instead of re-asked.
- Does not test or inspect device execution; live Android behavior is observed and verified later in `plan-mobile-ui` and `verify-mobile`.

## Troubleshooting

- **Error:** No business docs or understanding brief exist.
  **Cause:** Repo lacks `docs/Business.md` / `docs/understanding/` or this is a fresh area.
  **Solution:** Read the repository README/CONTEXT and user-visible code for behavior, then ask business/UX questions upfront; do not invent business policy.
- **Error:** Existing business brief contradicts what the mobile app currently shows.
  **Cause:** App is stale or the brief was updated without UI follow-up.
  **Solution:** Record the contradiction as a business question and ask the developer which behavior is expected before finalizing the flow.
- **Error:** Developer answers with a technical or design choice.
  **Cause:** Mixing `plan-mobile-ui` decisions into discovery.
  **Solution:** Record it as a handoff note for `plan-mobile-ui`; do not lock it in the business/UX decisions table.
- **Error:** Roles or visibility are unclear.
  **Cause:** Role rules are implicit in code or enforced only by the backend.
  **Solution:** Ask explicitly (users/roles/visibility questions) and mark `display-only` vs. `authoritative` expectations; never assume.
- **Error:** Permission or offline behavior is undefined.
  **Cause:** The happy path is documented but device exceptions are not.
  **Solution:** Ask the Device & Platform Reality questions (permission denied, offline submit, back navigation, restart) and record the answers as Settled or Blocking.

## Anti-Patterns

- **Do not stop at the first screen or happy path.** Trace every pipeline and sub-pipeline stage relevant to the area on Android, including sheet and permission steps.
- **Do not skip sub-pipelines.** Login/OTP, order list, order details, issue flow, and profile each have stages users experience.
- **Do not write technical details into discovery or the brief.** No components, file routes, hooks/services, libraries/frameworks, state management, API design, or architecture.
- **Do not ask or decide technical/design/reuse questions here.** Component/state/design-system reuse and visual design are `plan-mobile-ui`'s job after its device and code audit.
- **Do not duplicate settled business decisions.** Read an existing `docs/understanding/<area>.md` brief first.
- **Do not confuse database/screen links with physical traceability.** A foreign key or screen ID does not tell staff how to identify and separate owners' items.
- **Do not invent new nouns for existing business concepts.** Use repository business vocabulary.
- **Do not guess roles, permissions, or policies.** If docs/code do not answer it, ask.
- **Do not skip device reality.** Permission denial, offline, back navigation, and restart belong in the flow and states, not as an afterthought.
- **Do not skip confirmation.** Proposed defaults and recommendations must be confirmed before handing off to `plan-mobile-ui`.
- **Do not leave cross-module touchpoints as prose only.** Every existing screen the flow touches gets a per-module change / unchanged / display-only / deferred decision asked of the developer and recorded in the `Existing module impact` table.
- **Do not let a new sheet silently replace required changes in existing screens.** A new bottom sheet is not a reason to leave Order Details, Help & Support, Orders, or any other touched screen untouched.
- **Do not skip asking whether a visual mockup/design must be approved before code** when no approved design assets exist for the area.
- **Do not re-run full business discovery or re-ask backend-settled decisions when a backend frontend-handoff document exists.** Mode A is a small grill only: mobile/UI questions on top of the handoff.
- **Do not copy backend implementation or API shapes into this mobile brief beyond what is needed to describe visible behavior.** The handoff document remains the API contract reference for `plan-mobile-ui`.
- **Do not assume the manually pasted handoff is only at `docs/handoffs/`.** Locate it with Grep across the whole codebase (`# Frontend Handoff:` / `*handoff*.md`) and record its actual path.

## Handoff

After saving the brief and the developer confirms the Final User Flow, Roles & Visibility Matrix, Decisions Table, Existing Module Impact, and Design & Review decisions:

1. Report the brief path, the confirmed Final User Flow, the Roles & Visibility Matrix, the Decisions Table, the Existing Module Impact table, the Design & Review decision, and any open business/UX questions still awaiting the developer.
2. Stop. This skill ends at the business/UX understanding brief and confirmed decisions. Do not create a branch, edit source, design screens, or start implementing.
3. State that the next step is `plan-mobile-ui`, which opens the running app on Android (emulator/device via ADB), audits mobile component/state reuse, proposes the mobile UI and design, asks technical/design questions, and produces the phased plan. In Mode A, `plan-mobile-ui` reads both the **located handoff path** (API/business contract; recorded in `docs/understanding/<area>-mobile.md`) and this `-mobile` small-grill brief. Do not invoke `plan-mobile-ui` automatically unless the developer asks.
