---
name: entity-domain-design
description: Domain-modeling sub-skill invoked by plan when designing modular business entities, lifecycles, relationships, or domain boundaries for backend changes. Consumes the Linengrass AI domain context, produces the approved domain model and mandatory Reality & Reuse Gate before plan locks tasks.
metadata:
  author: LinenGrass
  tags:
    - domain-design
    - architecture
    - entities
---

# Entity & Domain Design

## Purpose

Turn established business understanding into a coherent, modular, auditable, and evolvable domain model before generating database schemas or implementation plans.

This skill is a **sub-skill invoked by `plan`** (the builder/engineer stage) when a backend change adds or modifies entities, relationships, lifecycles, balances, or domain boundaries. Consume `docs/understanding/<area>.md` (business vocabulary, confirmed Final User Flow, Business Decisions Table) as the authoritative business context; if the context is incomplete or contradictory, surface the gap and ask focused questions rather than inventing business rules. Technical naming, reuse/extension analysis, and "build new" suggestions are not inherited from upstream — audit them against the codebase via the Reality & Reuse Gate.

Always cross-check the design against the **Linengrass AI Domain & Codebase Context** (`linengrass-ai-domain-context.md`) — its core domain distinctions, entity reference and boundaries, module map, guardrails, and open decisions. Use it as mandatory orientation, never as proof of how the code currently behaves: verify every relied-upon claim in the repository.

## Prerequisites

Available inputs — upstream **business rules, confirmed user flow, physical reality, and commercial boundaries** from `understand` are authoritative; upstream **technical/entity naming or "build new" suggestions** are not:
1. Business context document from `understand` (`docs/understanding/<area>.md`), including business vocabulary and the confirmed Final User Flow/Reality map, plus `docs/linengrass-business-context-operating-model-v1.1.md` (synced by `understand`). Treat those business inputs as authoritative, but treat any upstream technical/entity naming or "build new" suggestion as `Proposed`/`Open` and re-audit it against the actual codebase via the Reality & Reuse Gate.
2. **AI domain & codebase context** at `docs/linengrass-ai-domain-context.md` (or repo-root `linengrass-ai-domain-context.md`). If neither exists, copy [linengrass-ai-domain-context.md](./references/linengrass-ai-domain-context.md) into `docs/linengrass-ai-domain-context.md` and read it. Mandatory orientation reference for core domain distinctions (§3), module map and boundaries (§4), detailed entity reference and boundaries (§5), end-to-end workflow interpretation (§6), entity-design/implementation guardrails (§7), open domain questions (§8), implementation cautions (§9), and how an AI agent must use it (§10).
   - **Honor its evidence labels:** `DOCUMENTED`, `ESTABLISHED DOMAIN DECISION`, `CURRENT IMPLEMENTATION CLAIM`, `INFERENCE`, `OPEN DECISION`, `LEGACY / CAUTION`. Only `ESTABLISHED DOMAIN DECISION` and confirmed business inputs may inform settled rules; `CURRENT IMPLEMENTATION CLAIM`, `INFERENCE`, `OPEN DECISION`, and `LEGACY / CAUTION` stay `Proposed`/`Open` until verified against source code.
   - **Repository verification is mandatory** (as the document itself requires): inspect entity class/annotations, schema/migrations/constraints, repositories, live read/write call paths, services, module `*Api` contracts, DTOs/mappers, integrations, handlers, and tests before relying on any claim. Never promote an inference or open decision into an approved business rule.
3. Relevant domain/module descriptions, workflows, state transitions, and policies.
4. Existing entity catalogue, relationship diagrams, and existing code/schemas. Inspect the **entire relevant lifecycle** before proposing new entities; prefer extending an existing concept or making a small reusable change over duplicating it. Build new only with written proof that reuse is not safe/possible.
5. The specific feature or business change being designed.

## Core Design Philosophy

- **Business concepts before database structures:** Start with business language, purpose, ownership, and rules before choosing tables or classes. Distinguish entities, value objects, domain events, policies, read models, and external references.
- **Separate responsibility, not just data:** Split entities when concepts have materially different responsibilities, owners, lifecycles, transaction boundaries, or audit requirements.
- **Model decisions separately from execution:** Distinguish requests/intents, approvals/decisions, reservations/commitments, assignments, fulfillments/executions, findings, and financial settlements when the business tracks them separately.
- **Explicit ownership and bounded contexts:** Every entity has one clear owning module; other modules reference it via stable identifiers or explicit contracts.
- **Reuse before new:** Read existing entities and their extension capability first. Prefer extending an existing concept; if it has no extension yet, prefer a small safe change that makes it reusable; create a new parallel concept only with proof that neither works. See [reality-and-reuse-gate.md](./references/reality-and-reuse-gate.md).
- **Future-proof without speculative complexity:** Support credible extension points without generic frameworks or unrequested abstractions.
- **Traceability and auditability:** For business-critical changes, capture what happened, who/what initiated it, when, previous/resulting state, reason, and causing request/event.
- **AI domain context is mandatory orientation; source code is proof:** Use `linengrass-ai-domain-context.md` for canonical names, domain distinctions, ownership boundaries, guardrails, and open questions. Verify every current-implementation claim against the repository before relying on it.

See [modeling-patterns-and-templates.md](./references/modeling-patterns-and-templates.md) for detailed modeling patterns, naming standards, entity templates, anti-patterns, and the review checklist. See [reality-and-reuse-gate.md](./references/reality-and-reuse-gate.md) for the mandatory Reality & Reuse Gate that must be completed before Stage I approval.

## Instructions

Follow Stages A–I in order. Do not jump straight to schema generation.

**AI Domain Context Check (mandatory across all stages):** Read `docs/linengrass-ai-domain-context.md` before Stage A. In every stage, cross-check the design against §3 (core domain distinctions), §4 (module map, boundaries, API gaps), §5 (entity reference and each entry's `Boundary` / `Verify` notes), §6 (workflow interpretation), §7 (guardrails), §8 (open decisions), and §10 (agent instructions). Record the context entry, evidence label, guardrail applied, and source verification in the **AI Domain Context Check** deliverable. Any context `OPEN DECISION` that materially affects the model must be surfaced as `Open`/blocking with alternatives or explicitly resolved by the developer — never silently chosen. If the context, the business brief, and the repository disagree, verify in code, record the contradiction, and ask the developer.

### Stage A — Establish the Design Scope
Summarize the business problem, actors/systems, business process, in-scope/out-of-scope behavior, existing domains/modules involved, and assumptions/open questions. Reuse upstream context instead of asking for information already supplied. Identify the candidate owning module(s) and affected modules from the AI domain context §4.3 Module map / §4.4 API gaps, and carry any relevant §8 open decisions forward.

### Stage B — Identify Business Concepts
Classify each candidate concept as **Entity**, **Value Object**, **Domain Event**, **Policy / Rule**, **Read Model / Projection**, **External Reference**, or **Process / Service**, explaining why. Do not force every noun into an entity.

- **Ubiquitous Language Lock:** Before naming any concept, map it against the existing domain vocabulary table from `docs/understanding/<area>.md` and the AI domain context §5 entity reference. Preserve existing repository and context entity names unless the business responsibility is provably distinct; never create a new entity merely because a different synonym was used in discovery.
- **AI domain context concept classification:** Match each candidate concept to its canonical entry in `linengrass-ai-domain-context.md` §3/§5 (e.g. `Order`, `OrderFulfillment`, `PickupFulfillment`, `Trip`, `Visit`, `DeliveryRequest`/`PickupRequest`, `InventoryPool`, `InventoryReservation`/CIR, `ItemDamageRequest`, `RejectionRequest`, `BillableItem`, `Invoice`). Record its evidence label and treat `INFERENCE` / `OPEN DECISION` / `CURRENT IMPLEMENTATION CLAIM` as `Proposed`/`Open` until verified in code.
- **Data category classification (§10):** Classify each proposed datum as master attribute, commercial term, customer intent, execution fact, physical observation, reservation balance, or financial artifact, and confirm the owning entity is the correct place for it.
- **Capability vs. vertical check:** Ask whether a credible related case (another customer-owned/service variant, owner type, processing policy, or fulfillment path) would require copy-pasted tables/entities and `if (type == X)` branches across modules. If yes, model the reusable **domain capability** parameterized by traits, policy flags, or configuration instead of hardcoding the first commercial vertical's name into shared engines. Keep the future check basic and credible — do not invent speculative frameworks.

### Stage C — Define Responsibilities and Boundaries
For each proposed entity, specify: business purpose, what it owns and explicitly does not own, owning module, who can create or mutate its state, creation trigger, completion/cancellation/rejection conditions, dependencies, and invariants.

- **UI capture location is not ownership:** Do not copy commercial/processing intent (e.g., service type, pricing, priority — the "why") into pure logistics/transport entities (pickup/delivery/visit/request) just because an actor enters it on a screen. Logistics entities own **what moved, how many, physical condition, and a generic reference link** (`referenceId`/`referenceType` or `referenceItemId`) back to the entity that owns the intent.
- **Single owner per fact/state:** Each business fact and lifecycle state has one owning entity/module. Other entities reference it; they do not duplicate it.
- **Context boundary & guardrail check:** Apply the matching §5 `Boundary` line and §7 guardrails, including: `Product` is not a price list/customer assignment/stock count; `Order` is not `PackingJob`, `Trip`, `Visit`, `DeliveryRequest`, `PickupRequest`, `WashFulfillmentRequest`, or `Invoice`; `DistributionCenter` is a physical place while `InventoryPool` is a business allocation construct; **CIR is Linen Leasing only — never impose it on Short-Term Rental**; physical movement is separate from customer reservation accounting; models must not violate module boundaries (§4.2 — use the owning module `*Api`; if missing per §4.4, propose the smallest provider-language API instead of bypassing it).

### Stage D — Model Relationships
Specify source/target entities, business meaning, cardinality (derived from business rules, not sample data), ownership/lifecycle dependency, association entities for N:M relationships with attributes/lifecycle, and cascade effects. Avoid unnecessary bidirectional dependencies. Use relationships described in the AI domain context §5/§6 (e.g. `Organisation 1 : N Customer`, `Agreement 1 : N AgreementPrice`, `Trip 1 : N Visit`, `Visit 1 : N DeliveryRequest`/`PickupRequest`) as hypotheses to verify against the repository — never infer cardinality from the context text alone (§7 guardrail 11); resolve every `Verify:` note against code or record it as open.

### Stage E — Define Lifecycle and State Transitions
For each stateful entity, list states, valid transitions, authorized actors/processes, preconditions, side effects, terminal states, cancellation/retry/reopening behavior, and emitted events. Split independent lifecycles rather than overloading one generic `status` field. Use the context §6 workflow interpretation to separate intent, fulfillment, logistics, warehouse/reconciliation/QC, wash, and billing lifecycles.

- **Never duplicate downstream fulfillment/job lifecycles onto an upstream `Order`:** An upstream order owns only its macro lifecycle (e.g., `PENDING → IN_PROGRESS → COMPLETED / CANCELLED / DECLINED`). Downstream entities (pickup/delivery fulfillments, processing/wash requests, quality checks, packing jobs, etc.) own their own states. Compute UI progress/badges at read time from the owning lifecycles — do not create sync callbacks or duplicate state machines on the order.
- The model must still work when there are multiple fulfillments, batches, or partial executions — a single status field on the parent cannot represent that safely.
- Respect context legacy cautions (§9), e.g. `rentalOrderStatus` is a legacy duplicate of `Order.status` — do not build new state machines on it.

### Stage F — Define Transactions, Balances, and History
Classify financial/quantity concepts (current object, command/request, reservation, immutable ledger entry, snapshot, execution record). Identify the authoritative source of truth, balance operations, idempotency, and audit history. Never let an unapproved request mutate a balance directly.

- **Apply the context's observation/claim/settlement separation (§3.5, §5, §7):** Keep physical observations (RFID scans, OCR output, counts, `ReconciliationFinding`), business claims (`ItemDamageRequest`, `RejectionRequest`), inventory mutations, customer reservation accounting (`InventoryReservationTransaction` — CIR/Linen Leasing only), and financial artifacts (`BillableItem` → `Invoice`, `PaymentAllocation`) separate and routed through their owning workflows. An observation or unapproved claim must not directly mutate stock or financial balances.
- Identify which ledger is authoritative (physical stock ledger vs pool event ledger vs CIR reservation accounting) from source code; if unresolved, use the §8.2/§8.3 open questions rather than assuming. Respect §9 cautions (e.g. do not repurpose CIR tables for non-CIR workflows; do not use `InventoryPoolTransactionType.PICKUP` for missing/lost items; do not relax legacy NOT NULL columns such as `PickupFulfillmentItem.inventory_item_id` without production-data/migration verification; fixed/minimum leasing billing preferences apply only to periodic billing).

### Stage G — Check Modularity and Future Evolution
Test the model against credible changes (multi-customer/location/legal-entity, multiple fulfillment paths, partial/split operations, retries/cancellations, external integrations, async scale). State what is supported naturally vs. requires future extension or redesign.

- **Basic future-use-case analysis:** Identify credible related use cases or service variations likely to arrive and the axes along which they differ. Use `linengrass-ai-domain-context.md` §8 open questions and §7 guardrails as credible future-variation inputs (e.g. Route as the smallest operating unit, multiple fulfillment tranches, partial collections, pool vs reservation quantity views, shared vs reserved stock, vendor laundry). If supporting a related case would require copy-pasted tables or feature-specific type branches, model a generic capability with traits/policy configuration. Do not design speculative frameworks.

### Stage H — Review Against the Existing Domain
Check for duplicate/overlapping entities, conflicting ownership, circular dependencies, ambiguous names, missing states, inconsistent cardinalities, hidden N:M relationships, misplaced business rules, missing audit trails, and unclear sources of truth.

- **Full sub-pipeline reuse audit:** Do not stop after checking the first existing entity. Inspect every stage entity in the relevant existing lifecycle — request/intent, mapping/assignment, execution/fulfillment, job/task, completion/packing, billing/settlement — and check whether the existing model with extension fields, type/discriminators, or minimal safe changes already covers the workflow. For every need, record the three-way decision: extend existing / small reusable change / build new with proof. Use the context §5 entity catalogue and §6 workflows as the map of stages to inspect, but verify actual classes/tables/call paths in source.
- **Mandatory AI Domain Context Check:** Map every affected/proposed concept and entity to its `linengrass-ai-domain-context.md` entry and evidence label; confirm the matching §3/§7 boundary or guardrail is respected; record the source verification (`file:line`); list every context `OPEN DECISION` that touches the model and whether it is Open/blocking or explicitly developer-resolved. Note any conflict between the context, business brief, and code.
- **Mandatory Reality & Reuse Gate:** Complete [reality-and-reuse-gate.md](./references/reality-and-reuse-gate.md) before Stage I approval. Missing or empty evidence blocks the model. Confirm commercial boundaries with the developer; never infer them from a database unique constraint.

### Stage I — Present the Model for Approval
Present the business model and reasoning first. Wait for explicit user or authorized workflow approval before generating production migrations or modifying application code.

- **Mandatory "New Table / New Entity" Approval Table:** Never bury proposed new entities inside a general summary or "confirm all" block. Present a standalone table listing **every** proposed new table/entity alongside:
  1. Closest existing entity/table in the repo (and its matching AI domain context §5 entry + evidence label),
  2. Quantitative reuse diff size (exact `grep` blocking call-site count / lines, from the gate row),
  3. Why all 3 small-change patterns (discriminator scoping, additive/child extension, legacy side-effect gating) failed, and
  4. Explicit developer sign-off per new entity.
- Present the completed **AI Domain Context Check** alongside the model (and link it in the plan's `## Reuse & domain-fit proof`).

### Decision Discipline & Deliverables
Classify every design statement as **Confirmed**, **Inferred**, **Proposed**, or **Open**—never present an inference as an established rule. Upstream technical/entity-reuse hints remain `Proposed` or `Open`, never `Confirmed`, until the Reality & Reuse Gate verifies them against the codebase. Map AI domain context labels into these statuses: `ESTABLISHED DOMAIN DECISION` (and confirmed business rules from `understand`) may be `Confirmed` context; `DOCUMENTED` is context that still requires source verification before implementation reliance; `CURRENT IMPLEMENTATION CLAIM`, `INFERENCE`, `OPEN DECISION`, and `LEGACY / CAUTION` are never `Confirmed` without code inspection or explicit developer settlement. If the AI domain context, the business brief, and the repository disagree, record the contradiction and raise it as an `Open`/blocking question — do not pick silently. Ask focused questions only when answers materially change boundaries, ownership, lifecycle, cardinality, commercial/billing structure, or transaction semantics. Critical decisions with large blast radius should be raised as questions/blocking items, not left to be inferred later.

Produce: (1) Context summary, (2) Concept classification, (3) Proposed entity catalogue, (4) Relationship model, (5) Lifecycle model, (6) Business invariants, (7) Transaction & audit model, (8) Module ownership map, (9) Alternatives & trade-offs, (10) Risks/assumptions/open questions, (11) Impact analysis, (12) Approval checklist, (13) Completed **Reality & Reuse Gate** (including existing-entity audit and three-way reuse decisions), (14) Completed **AI Domain Context Check** — a table mapping every affected/proposed concept and entity to its `linengrass-ai-domain-context.md` entry (§3/§5/§6/§7), its evidence label, the context boundary/guardrail applied, source-code verification (`file:line`), and open-decision status/resolution — plus Mermaid ER/state diagrams where helpful.

## Examples

```markdown
### Concept Classification (Example)
- **PickupRequest** (Entity, `orders` module): Captures customer intent to schedule a pickup.
- **PickupAssignment** (Entity, `dispatch` module): Tracks driver assignment and execution attempts for a PickupRequest.
- **PickupScheduled** (Domain Event): Emitted when a PickupRequest transitions from `draft` to `scheduled`.
```

```markdown
### Lifecycle Summary (Example)
`PickupRequest`: `draft` -> `scheduled` -> `completed` | `cancelled`
- `draft -> scheduled`: Triggered by Customer/Ops when address and time window are valid.
```

## Limitations

- Does not generate physical SQL DDL, ORM migrations, or API endpoint payloads unless explicitly requested after model approval.
- Does not treat `linengrass-ai-domain-context.md` as proof of implementation: its claims, lifecycles, cardinalities, and legacy cautions must be verified in the repository before being relied on.
- Should not be invoked for UI/styling changes, read-only queries over an approved model, or purely technical refactors with no domain impact.

## Troubleshooting

- **Error:** Upstream business rules are contradictory or missing.  
  **Cause:** Stage 1 (Business Understanding) was skipped or left ambiguous.  
  **Solution:** List the specific contradictions as `Open` items and ask focused questions before finalizing entity boundaries.
- **Error:** Multiple modules appear to mutate the same entity state.  
  **Cause:** Intent/request and operational execution were collapsed into one entity.  
  **Solution:** Split into separate concepts (e.g., `Request` vs. `Fulfillment`) with distinct owning modules.
- **Error:** A new table/entity duplicates an existing pipeline concept, or a parent order copies child states.
  - **Cause:** The Reality & Reuse Gate / full sub-pipeline audit was skipped or stopped at the first entity.
  - **Solution:** Complete the gate, inspect every lifecycle stage entity, and apply the three-way reuse decision (extend / small reusable change / new with proof). Move each state to one owning entity and derive progress.
- **Error:** The model violates an AI domain context guardrail (e.g., CIR applied to Short-Term Rental, commercial/processing intent placed on a pure logistics entity, downstream states copied onto `Order`, an unapproved claim or observation mutating stock/billing, or cross-module repository/entity access).
  - **Cause:** `linengrass-ai-domain-context.md` was not consulted, its evidence labels were ignored, or its claims were treated as code proof.
  - **Solution:** Re-read context §3/§4/§5/§7/§8, correct the model, verify the boundary in source (`file:line`), and record the **AI Domain Context Check** row. If the context conflicts with the business brief or code, surface the contradiction as an `Open`/blocking question.
- **Error:** A design relies on a context `INFERENCE` or `OPEN DECISION` as if settled.
  - **Cause:** Context labels were collapsed into “confirmed.”
  - **Solution:** Keep it `Proposed`/`Open`, inspect the repository where possible, and ask the developer to decide if it materially affects ownership, lifecycle, cardinality, commercial boundary, or transaction semantics.
