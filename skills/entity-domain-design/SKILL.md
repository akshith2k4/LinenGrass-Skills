---
name: entity-domain-design
description: Use when designing modular business entities, lifecycles, relationships, or domain boundaries after business discovery and before technical design.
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

This skill sits between **Business Understanding / Domain Discovery** (Stage 1) and **Technical Design** (Stage 3). Consume Stage 1 output as the source of business context; if the context is incomplete or contradictory, surface the gap and ask focused questions rather than inventing business rules.

## Prerequisites

Available inputs (treat upstream business context as authoritative unless superseded by newer explicit decisions):
1. Business context document from Stage 1 (`docs/understanding/<area>.md`) and `docs/linengrass-business-context-operating-model-v1.1.md` (synced by `understand`).
2. Relevant domain/module descriptions, workflows, state transitions, and policies.
3. Existing entity catalogue, relationship diagrams, or existing code/schemas (inspect before proposing new entities; prefer extending or correcting an existing concept over duplicating it).
4. The specific feature or business change being designed.

## Core Design Philosophy

- **Business concepts before database structures:** Start with business language, purpose, ownership, and rules before choosing tables or classes. Distinguish entities, value objects, domain events, policies, read models, and external references.
- **Separate responsibility, not just data:** Split entities when concepts have materially different responsibilities, owners, lifecycles, transaction boundaries, or audit requirements.
- **Model decisions separately from execution:** Distinguish requests/intents, approvals/decisions, reservations/commitments, assignments, fulfillments/executions, findings, and financial settlements when the business tracks them separately.
- **Explicit ownership and bounded contexts:** Every entity has one clear owning module; other modules reference it via stable identifiers or explicit contracts.
- **Future-proof without speculative complexity:** Support credible extension points without generic frameworks or unrequested abstractions.
- **Traceability and auditability:** For business-critical changes, capture what happened, who/what initiated it, when, previous/resulting state, reason, and causing request/event.

See [modeling-patterns-and-templates.md](./references/modeling-patterns-and-templates.md) for detailed modeling patterns, naming standards, entity templates, anti-patterns, and the review checklist.

## Instructions

Follow Stages A–I in order. Do not jump straight to schema generation.

### Stage A — Establish the Design Scope
Summarize the business problem, actors/systems, business process, in-scope/out-of-scope behavior, existing domains/modules involved, and assumptions/open questions. Reuse upstream context instead of asking for information already supplied.

### Stage B — Identify Business Concepts
Classify each candidate concept as **Entity**, **Value Object**, **Domain Event**, **Policy / Rule**, **Read Model / Projection**, **External Reference**, or **Process / Service**, explaining why. Do not force every noun into an entity.

### Stage C — Define Responsibilities and Boundaries
For each proposed entity, specify: business purpose, what it owns and explicitly does not own, owning module, who can create or mutate its state, creation trigger, completion/cancellation/rejection conditions, dependencies, and invariants.

### Stage D — Model Relationships
Specify source/target entities, business meaning, cardinality (derived from business rules, not sample data), ownership/lifecycle dependency, association entities for N:M relationships with attributes/lifecycle, and cascade effects. Avoid unnecessary bidirectional dependencies.

### Stage E — Define Lifecycle and State Transitions
For each stateful entity, list states, valid transitions, authorized actors/processes, preconditions, side effects, terminal states, cancellation/retry/reopening behavior, and emitted events. Split independent lifecycles rather than overloading one generic `status` field.

### Stage F — Define Transactions, Balances, and History
Classify financial/quantity concepts (current object, command/request, reservation, immutable ledger entry, snapshot, execution record). Identify the authoritative source of truth, balance operations, idempotency, and audit history. Never let an unapproved request mutate a balance directly.

### Stage G — Check Modularity and Future Evolution
Test the model against credible changes (multi-customer/location/legal-entity, multiple fulfillment paths, partial/split operations, retries/cancellations, external integrations, async scale). State what is supported naturally vs. requires future extension or redesign.

### Stage H — Review Against the Existing Domain
Check for duplicate/overlapping entities, conflicting ownership, circular dependencies, ambiguous names, missing states, inconsistent cardinalities, hidden N:M relationships, misplaced business rules, missing audit trails, and unclear sources of truth.

### Stage I — Present the Model for Approval
Present the business model and reasoning first. Wait for explicit user or authorized workflow approval before generating production migrations or modifying application code.

### Decision Discipline & Deliverables
Classify every design statement as **Confirmed**, **Inferred**, **Proposed**, or **Open**—never present an inference as an established rule. Ask focused questions only when answers materially change boundaries, ownership, lifecycle, cardinality, or transaction semantics.

Produce: (1) Context summary, (2) Concept classification, (3) Proposed entity catalogue, (4) Relationship model, (5) Lifecycle model, (6) Business invariants, (7) Transaction & audit model, (8) Module ownership map, (9) Alternatives & trade-offs, (10) Risks/assumptions/open questions, (11) Impact analysis, (12) Approval checklist, plus Mermaid ER/state diagrams where helpful.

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
