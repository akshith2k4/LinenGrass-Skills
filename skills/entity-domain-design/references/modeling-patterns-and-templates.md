# Entity & Domain Design: Patterns, Naming & Templates

Reference guide for [SKILL.md](../SKILL.md). Use these as reasoning patterns, naming conventions, and output templates during domain modeling.

Before modeling, read the mandatory [linengrass-ai-domain-context.md](./linengrass-ai-domain-context.md): §3 core domain distinctions, §4 module map/boundaries, §5 entity reference (with each entry's `Boundary` and `Verify` notes), §6 workflow interpretation, §7 guardrails, and §8 open decisions. Use it for canonical names, boundaries, and guardrails, and verify its claims against the repository — it is orientation, not proof of code.

## Important Modeling Patterns

### 1. Request versus fulfillment
A request captures business intent; a fulfillment captures execution of that intent. They may have different lifecycles, owners, quantities, assignments, retries, and completion conditions. A request may be partially fulfilled through multiple fulfillment records. Do not combine them when the business needs to track intent separately from execution.

### 2. Reservation versus physical inventory
A reservation or commitment represents an allocation/claim against available capacity or inventory, not necessarily a physical movement. Keep reservation lifecycle and inventory movement/transaction history distinct when their meanings differ.

### 3. Business issue versus inventory/financial mutation
An issue, complaint, or misuse report records a business concern and should not automatically change inventory or create a financial charge. Model the review/decision and resulting inventory or financial transaction separately when the business process requires approval or evidence.

### 4. Operational execution versus reconciliation
Execution records what the operation attempted or completed. Reconciliation compares expected and actual outcomes and records discrepancies/findings. Keep evidence, reconciliation job, findings, and resulting adjustments distinct when they have separate lifecycles or audit requirements.

### 5. Current state versus transaction history
A current-state entity answers "what is true now?" A transaction/ledger answers "how did it become true?" Use both when the business requires fast current-state access and reliable historical traceability, and define how current state is derived or kept consistent with history.

### 6. Master data versus operational records
Stable reference concepts (customer, location, product, service definitions) should not be confused with time-bound operational records (orders, visits, assignments, fulfillments). Operational records may snapshot selected master-data attributes when historical accuracy requires it.

## Naming Standards

- Use clear, singular business nouns that communicate responsibility rather than implementation.
- Avoid vague names (`Process`, `Data`, `Record`, `Item`, `Transaction`) without a meaningful qualifier.
- Use `Request`, `Fulfillment`, `Assignment`, `Finding`, `Reservation`, `Entry`, or `Event` only when accurate.
- Avoid suffixes such as `Info`, `Details`, `Manager`, or `Helper` for domain entities.
- Keep domain terminology consistent across documents, code, and APIs; preserve established business terms unless there is a strong reason to recommend a clearer alternative.
- For each proposed entity, provide a short definition and explain potentially confusing naming alternatives.

## Entity Specification Template

For each approved entity, produce:

```markdown
### Entity: `<EntityName>`
- **Business definition:**
- **Owning domain/module:**
- **AI domain context reference:** `linengrass-ai-domain-context.md` §5 `<entry>` + evidence label (`DOCUMENTED` / `ESTABLISHED DOMAIN DECISION` / `CURRENT IMPLEMENTATION CLAIM` / `INFERENCE` / `OPEN DECISION` / `LEGACY / CAUTION`).
- **Context boundaries & guardrails preserved:** (§3/§5/§7) — what this entity explicitly does not become.
- **Source verification:** entity/schema/repo/service/DTO/tests inspected (`file:line`).
- **Purpose:**
- **Responsibilities:**
- **Explicitly out of scope:**
- **Identity:** Stable identifier and identity rules.
- **Creation trigger:**
- **Lifecycle:** States and transitions.
- **Relationships:** Entity, meaning, cardinality, and ownership.
- **Invariants:** Rules that must always hold.
- **Key attributes:** Business meaning and whether required/optional.
- **Audit/history requirements:**
- **Concurrency/idempotency considerations:**
- **Events produced/consumed:**
- **External integrations:**
- **Expected extension points:**
- **Open questions/assumptions:**
```

Do not prescribe database-specific column types at this stage unless explicitly requested.

## Anti-Patterns to Avoid

- Converting every requirement noun into a table or designing only from screens/API payloads.
- Mixing request, approval, execution, and reconciliation into one overloaded entity.
- Putting business rules in whichever module happens to call the API, or letting multiple modules own/mutate the same lifecycle.
- Using a generic `status` field for unrelated state machines or JSON blobs to avoid modeling important relationships.
- Creating a generic `type`/`subtype` framework without real variation, or adding speculative configuration.
- Treating current balances as sufficient audit history, mutating balances from an unapproved request, or defaulting to hard deletion for traceable business records.
- Generating database schemas before agreeing on the business model, renaming established concepts casually, or duplicating an existing entity across modules.
- **Synonym-driven duplication:** Inventing a textbook synonym (e.g., *Rate Card*, *Processing Batch*, *Handover*) for a concept that already exists in the repo under another name (`Agreement`, `WashRequest`, `PickupFulfillment`), then building parallel tables to match the new noun.
- **Legacy-service-fear duplication:** Creating parallel entities/tables to avoid touching a large legacy service class instead of reusing the canonical entities with a small guarded change and placing new orchestration in a clean focused service.
- **Ignoring the AI domain context:** Violating its guardrails — applying CIR to Short-Term Rental; putting commercial/processing intent on pure logistics entities; copying downstream fulfillment states onto `Order`; letting observations (RFID scans, OCR, counts, `ReconciliationFinding`) or unapproved claims (`ItemDamageRequest`, `RejectionRequest`) mutate stock or financial balances; conflating physical movement with customer reservation accounting; bypassing module boundaries via another module's repository/entities; or building new state machines on legacy duplicate fields (`rentalOrderStatus`, `rentalCharge`).
- **Treating the AI domain context as code proof:** Promoting its `CURRENT IMPLEMENTATION CLAIM`, `INFERENCE`, `OPEN DECISION`, or `LEGACY / CAUTION` entries to confirmed rules without repository verification, or silently choosing an `OPEN DECISION`.

## Domain Design Review Checklist

- [ ] Every entity represents a distinct business concept with one clear owning domain/module.
- [ ] Every entity is cross-checked against `linengrass-ai-domain-context.md` §5 (entry + evidence label) and respects §3/§7 distinctions and guardrails, or records an explicit developer-resolved conflict.
- [ ] Every context claim relied on was verified in source; no `INFERENCE`/`OPEN DECISION`/`CURRENT IMPLEMENTATION CLAIM` was treated as settled, and every context `OPEN DECISION` affecting the model is resolved or raised.
- [ ] Responsibilities and non-responsibilities are explicit.
- [ ] Entity identity, lifecycle, state transitions, and invariants are explicit.
- [ ] Relationships and cardinalities are justified by business rules.
- [ ] Requests, decisions, reservations, and executions are separated where needed.
- [ ] Inventory/financial mutations have clear authorization and historical traceability.
- [ ] Duplicate concepts and circular dependencies have been checked.
- [ ] Credible future changes are supported without speculative overengineering.
- [ ] Assumptions and open questions are visible, and the model is presented for approval before implementation.

