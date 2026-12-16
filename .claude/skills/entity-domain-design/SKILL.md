---
name: entity-domain-design
description: Domain-modeling sub-skill invoked by plan when designing modular business entities, lifecycles, relationships, or domain boundaries for backend changes. Produces the approved domain model and mandatory Reality & Reuse Gate before plan locks tasks.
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

## Prerequisites

Available inputs — upstream **business rules, confirmed user flow, physical reality, and commercial boundaries** from `understand` are authoritative; upstream **technical/entity naming or "build new" suggestions** are not:
1. Business context document from `understand` (`docs/understanding/<area>.md`), including business vocabulary and the confirmed Final User Flow/Reality map, plus `docs/linengrass-business-context-operating-model-v1.1.md` (synced by `understand`). Treat those business inputs as authoritative, but treat any upstream technical/entity naming or "build new" suggestion as `Proposed`/`Open` and re-audit it against the actual codebase via the Reality & Reuse Gate.
2. Relevant domain/module descriptions, workflows, state transitions, and policies.
3. Existing entity catalogue, relationship diagrams, and existing code/schemas. Inspect the **entire relevant lifecycle** before proposing new entities; prefer extending an existing concept or making a small reusable change over duplicating it. Build new only with written proof that reuse is not safe/possible.
4. The specific feature or business change being designed.

## Core Design Philosophy

- **Business concepts before database structures:** Start with business language, purpose, ownership, and rules before choosing tables or classes. Distinguish entities, value objects, domain events, policies, read models, and external references.
- **Separate responsibility, not just data:** Split entities when concepts have materially different responsibilities, owners, lifecycles, transaction boundaries, or audit requirements.
- **Model decisions separately from execution:** Distinguish requests/intents, approvals/decisions, reservations/commitments, assignments, fulfillments/executions, findings, and financial settlements when the business tracks them separately.
- **Explicit ownership and bounded contexts:** Every entity has one clear owning module; other modules reference it via stable identifiers or explicit contracts.
- **Reuse before new:** Read existing entities and their extension capability first. Prefer extending an existing concept; if it has no extension yet, prefer a small safe change that makes it reusable; create a new parallel concept only with proof that neither works. See [reality-and-reuse-gate.md](./references/reality-and-reuse-gate.md).
- **Future-proof without speculative complexity:** Support credible extension points without generic frameworks or unrequested abstractions.
- **Traceability and auditability:** For business-critical changes, capture what happened, who/what initiated it, when, previous/resulting state, reason, and causing request/event.

See [modeling-patterns-and-templates.md](./references/modeling-patterns-and-templates.md) for detailed modeling patterns, naming standards, entity templates, anti-patterns, and the review checklist. See [reality-and-reuse-gate.md](./references/reality-and-reuse-gate.md) for the mandatory Reality & Reuse Gate that must be completed before Stage I approval.

## Instructions

Follow Stages A–I in order. Do not jump straight to schema generation.

### Stage A — Establish the Design Scope
Summarize the business problem, actors/systems, business process, in-scope/out-of-scope behavior, existing domains/modules involved, and assumptions/open questions. Reuse upstream context instead of asking for information already supplied.

### Stage B — Identify Business Concepts
Classify each candidate concept as **Entity**, **Value Object**, **Domain Event**, **Policy / Rule**, **Read Model / Projection**, **External Reference**, or **Process / Service**, explaining why. Do not force every noun into an entity.

- **Ubiquitous Language Lock:** Before naming any concept, map it against the existing domain vocabulary table from `docs/understanding/<area>.md`. Preserve existing repository entity names unless the business responsibility is provably distinct; never create a new entity merely because a different synonym was used in discovery.
- **Capability vs. vertical check:** Ask whether a credible related case (another customer-owned/service variant, owner type, processing policy, or fulfillment path) would require copy-pasted tables/entities and `if (type == X)` branches across modules. If yes, model the reusable **domain capability** parameterized by traits, policy flags, or configuration instead of hardcoding the first commercial vertical's name into shared engines. Keep the future check basic and credible — do not invent speculative frameworks.

### Stage C — Define Responsibilities and Boundaries
For each proposed entity, specify: business purpose, what it owns and explicitly does not own, owning module, who can create or mutate its state, creation trigger, completion/cancellation/rejection conditions, dependencies, and invariants.

- **UI capture location is not ownership:** Do not copy commercial/processing intent (e.g., service type, pricing, priority — the "why") into pure logistics/transport entities (pickup/delivery/visit/request) just because an actor enters it on a screen. Logistics entities own **what moved, how many, physical condition, and a generic reference link** (`referenceId`/`referenceType` or `referenceItemId`) back to the entity that owns the intent.
- **Single owner per fact/state:** Each business fact and lifecycle state has one owning entity/module. Other entities reference it; they do not duplicate it.

### Stage D — Model Relationships
Specify source/target entities, business meaning, cardinality (derived from business rules, not sample data), ownership/lifecycle dependency, association entities for N:M relationships with attributes/lifecycle, and cascade effects. Avoid unnecessary bidirectional dependencies.

### Stage E — Define Lifecycle and State Transitions
For each stateful entity, list states, valid transitions, authorized actors/processes, preconditions, side effects, terminal states, cancellation/retry/reopening behavior, and emitted events. Split independent lifecycles rather than overloading one generic `status` field.

- **Never duplicate downstream fulfillment/job lifecycles onto an upstream `Order`:** An upstream order owns only its macro lifecycle (e.g., `PENDING → IN_PROGRESS → COMPLETED / CANCELLED`). Downstream entities (pickup/delivery fulfillments, processing/wash requests, quality checks, packing jobs, etc.) own their own states. Compute UI progress/badges at read time from the owning lifecycles — do not create sync callbacks or duplicate state machines on the order.
- The model must still work when there are multiple fulfillments, batches, or partial executions — a single status field on the parent cannot represent that safely.

### Stage F — Define Transactions, Balances, and History
Classify financial/quantity concepts (current object, command/request, reservation, immutable ledger entry, snapshot, execution record). Identify the authoritative source of truth, balance operations, idempotency, and audit history. Never let an unapproved request mutate a balance directly.

### Stage G — Check Modularity and Future Evolution
Test the model against credible changes (multi-customer/location/legal-entity, multiple fulfillment paths, partial/split operations, retries/cancellations, external integrations, async scale). State what is supported naturally vs. requires future extension or redesign.

- **Basic future-use-case analysis:** Identify credible related use cases or service variations likely to arrive and the axes along which they differ. If supporting a related case would require copy-pasted tables or feature-specific type branches, model a generic capability with traits/policy configuration. Do not design speculative frameworks.

### Stage H — Review Against the Existing Domain
Check for duplicate/overlapping entities, conflicting ownership, circular dependencies, ambiguous names, missing states, inconsistent cardinalities, hidden N:M relationships, misplaced business rules, missing audit trails, and unclear sources of truth.

- **Full sub-pipeline reuse audit:** Do not stop after checking the first existing entity. Inspect every stage entity in the relevant existing lifecycle — request/intent, mapping/assignment, execution/fulfillment, job/task, completion/packing, billing/settlement — and check whether the existing model with extension fields, type/discriminators, or minimal safe changes already covers the workflow. For every need, record the three-way decision: extend existing / small reusable change / build new with proof.
- **Mandatory Reality & Reuse Gate:** Complete [reality-and-reuse-gate.md](./references/reality-and-reuse-gate.md) before Stage I approval. Missing or empty evidence blocks the model. Confirm commercial boundaries with the developer; never infer them from a database unique constraint.

### Stage I — Present the Model for Approval
Present the business model and reasoning first. Wait for explicit user or authorized workflow approval before generating production migrations or modifying application code.

- **Mandatory "New Table / New Entity" Approval Table:** Never bury proposed new entities inside a general summary or "confirm all" block. Present a standalone table listing **every** proposed new table/entity alongside:
  1. Closest existing entity/table in the repo,
  2. Quantitative reuse diff size (exact `grep` blocking call-site count / lines, from the gate row),
  3. Why all 3 small-change patterns (discriminator scoping, additive/child extension, legacy side-effect gating) failed, and
  4. Explicit developer sign-off per new entity.

### Decision Discipline & Deliverables
Classify every design statement as **Confirmed**, **Inferred**, **Proposed**, or **Open**—never present an inference as an established rule. Upstream technical/entity-reuse hints remain `Proposed` or `Open`, never `Confirmed`, until the Reality & Reuse Gate verifies them against the codebase. Ask focused questions only when answers materially change boundaries, ownership, lifecycle, cardinality, commercial/billing structure, or transaction semantics. Critical decisions with large blast radius should be raised as questions/blocking items, not left to be inferred later.

Produce: (1) Context summary, (2) Concept classification, (3) Proposed entity catalogue, (4) Relationship model, (5) Lifecycle model, (6) Business invariants, (7) Transaction & audit model, (8) Module ownership map, (9) Alternatives & trade-offs, (10) Risks/assumptions/open questions, (11) Impact analysis, (12) Approval checklist, (13) Completed **Reality & Reuse Gate** (including existing-entity audit and three-way reuse decisions), plus Mermaid ER/state diagrams where helpful.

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
