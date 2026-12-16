# Reality & Reuse Gate

> **Mandatory gate:** Complete this before approving a domain model or proposing any new table/entity, endpoint, lifecycle state, or shared module API. It applies to every feature in the same generic way — do not tailor the gate to one feature name.

## How to use

1. Complete **Section 1 — Reality map** with the developer while designing the business user/operational flow in `understand`. If anything is unclear, ask; do not assume.
2. Complete **Sections 2–4** during `entity-domain-design` (invoked as a `plan` sub-skill) and carry the evidence into the plan's technical decisions, approval gate, and `Reuse & domain-fit proof` section.
3. Every proposed new table, endpoint, state, or API must reference a completed row below. Missing or empty proof blocks approval.
4. Keep the language generic. Describe capabilities and policies, not a single feature name.

---

## Section 1 — Reality map

Describe what physically and commercially happens end to end, including every human/system handoff.

| Step | Actor / system | Receives | Hands off | How are items identified or separated? | Notes |
|---|---|---|---|---|---|
| | | | | | |

Answer explicitly:

- **Fungibility:** Are the items interchangeable (fungible) or must each return to its exact owner (non-fungible)? See the business context document's "Fungible vs. non-fungible materials" section for definitions.
- **Physical traceability:** If items are non-fungible or owner-specific, how does each receiving person/place identify and separate them without relying on a database column?
- **Ownership transitions:** Who owns or is responsible for items at each stage? What condition/quantity is verified?
- **Commercial boundary:** Does this produce or share a business document (invoice, annexure, billing cycle, ledger)? If it shares an existing document with other service lines, should it be combined or separate? Base this on business/GST/cost-center requirements — never infer it from a database unique constraint.
- **Exceptions:** Cancellations, partial handoffs, missing/damaged items, retries, manual overrides.

**Open questions:** List any unanswered reality/commercial question as a blocking question for the developer; do not fill it with an assumption.

---

## Section 2 — Existing domain inventory & three-way reuse decision

Inspect the existing code/schema for **every stage of the lifecycle**, not only the first matching table. Typical stages include request/intent, mapping/assignment, execution/fulfillment, job/task, completion/packing, and billing/settlement — adapt as needed.

| Lifecycle stage | Existing entity / repo / service inspected | Covers need? | Polymorphic seam found (type/ref/list query)? | Blocking call-site count (`grep` `file:line`) | 3-pattern small-change check (Pass/Fail) | Decision (Extend / Small change / New) | Evidence / why |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Apply this **three-way decision** to every need:

1. **Extend existing** — the existing entity/API already supports this case through a type, discriminator, parameter, or policy. Prefer this.
2. **Small change to make reusable** — no extension exists yet, but a small, safe change makes the existing capability reusable for this case and credible future ones. Prefer this over creating a parallel copy.
3. **Build new** — allowed only when neither 1 nor 2 works **and** the Section 2 row proves it using the 4-Layer Inspection Rule and 3-Pattern Small-Change Exhaustion Test below (qualitative claims without an exact `grep` caller count fail the gate). Record:
   - why extending is not safe/possible (with exact blocking call-site count and `file:line` references),
   - why a small reusable change is not appropriate (results of all 3 small-change patterns),
   - future usability/credible related cases considered.

Also record if the existing thing has extension capability but extending would be wrong for business reasons — explain the alternative rather than silently building beside it.

**4-Layer Inspection Rule (mandatory before deciding):** For every lifecycle stage, you MUST inspect all four layers before choosing `Build new`:
1. **Entity** — columns, constraints, discriminators,
2. **Repository** — existing polymorphic queries like `(referenceType, referenceId)` or `List<...>` lookups,
3. **Service** — actual write/validation/matching methods (not just one event listener), and
4. **Callers** — an actual `grep` across `src/` counting every call site that enforces a suspected blocker.

**3-Pattern Small-Change Exhaustion Test:** `Build new` is **prohibited** unless you prove that **none** of these three standard small reusable changes solves the need cleanly:
1. **Discriminator scoping:** Scoping a uniqueness check, query, or handler by a discriminator (e.g., `(customer, type)`, `(referenceType, referenceId)`, `billingStream`).
2. **Additive extension / optional child table:** Making legacy-only columns nullable, adding optional extension columns, or adding an optional child line-item table onto an existing header entity (leaving existing rows untouched).
3. **Legacy side-effect gating:** Guarding legacy-specific validations, inventory mutations, or discrepancy checks on the legacy type (e.g., `if (referenceType == LEGACY_TYPE)` or `if (orderType == LEGACY_TYPE)`).

**Large Legacy Service ≠ New Entity Rule:** The fact that an existing service class is large or messy (e.g., 1,000+ LOC) is **never** valid proof to duplicate its entities or tables. Reuse the canonical entities/tables and place new orchestration in a clean, focused service class behind the module's `*Api` facade.

---

## Section 3 — Existing seam inventory

### Endpoints and DTOs

Read the actual existing Request/Response DTOs and extension/discriminator fields before proposing a route.

| Existing endpoint | Request DTO | Response DTO | Type / discriminator / extension point | Can carry new case? | Decision / why |
|---|---|---|---|---|---|
| | | | | | |

Never propose a new feature-prefixed route until this table proves the existing endpoint and its polymorphic contract cannot be extended.

### Shared module APIs

| Provider module | Proposed/observed method & command DTO | Uses provider's own domain language? | Caller feature name or caller formula leaked? | Generic provider-language alternative |
|---|---|---|---|---|
| | | | | |

**Provider-language rule:** a shared module `*Api` method, command DTO, and rule must be named and shaped in the **provider module's** domain language. Do not put the caller's feature name or caller-specific calculation into another module's API or shared generator. The caller computes its own values and passes generic source/classification data.

---

## Section 4 — Ownership & future variation

### Fact and responsibility ownership

| Fact / field / concept | Kind (physical fact / business intent / policy) | Single owning entity/module | Evidence it does not belong elsewhere |
|---|---|---|---|
| | | | |

Rules:
- **Pure logistics/transport entities** own physical facts only: what moved, quantity, condition, and generic `referenceId`/`referenceItemId` back to the owning intent entity. Commercial or processing intent (service type, pricing, priority) belongs to the entity that owns that intent, even if a logistics screen captures it.
- UI capture location is not ownership.

### Lifecycle state ownership

| State / transition | Single owning entity | Parent/aggregate role (macro status only?) | How progress is derived at read time |
|---|---|---|---|
| | | | |

Rules:
- Each state has one owning entity. Do not copy downstream fulfillment/job states (`packed`, `out_for_delivery`, `in_wash`, `qc_pending`, etc.) onto an upstream `Order`.
- The upstream `Order` keeps only its macro lifecycle (e.g., `PENDING → IN_PROGRESS → COMPLETED / CANCELLED`). Compute UI progress/badges at read time from the owning lifecycles.
- This must still work when there are multiple fulfillments/batches/partial executions.

### Capability vs. vertical & future variation

List credible, basic related use cases or service variations that may arrive later (do not invent speculative frameworks).

| Credible related case / variation | Would supporting it require copy-pasted tables or `if (type == X)` branches? | Reusable capability / trait / policy to model instead |
|---|---|---|
| | | |

Rule: if a sibling case would require copying tables and adding feature-specific branches across modules, model the reusable **domain capability** parameterized by traits/policy flags/config (e.g., pooled vs. non-pooled inventory, fixed-minimum eligibility, tax classification code) rather than hardcoding the first commercial vertical's name into shared engines.

---

## Pass/fail checklist

- [ ] Reality map complete, including custody/fungibility, physical separation, exceptions, and commercial boundary.
- [ ] Commercial/billing boundary confirmed by the developer (not inferred from a DB constraint).
- [ ] Every existing lifecycle stage was inspected — not just the first matching entity.
- [ ] Every need has a three-way reuse decision: extend existing / small change to make reusable / new with proof.
- [ ] Every proposed new table/entity has evidence why reuse failed.
- [ ] Every lifecycle stage was audited across all 4 layers (Entity + Repository + Service + `grep` caller count) — not just entity fields or a single listener.
- [ ] Every proposed `Build new` table/entity includes an exact `grep` blocking-caller count and proves all 3 small-change patterns (discriminator scoping, additive/child extension, legacy side-effect gating) failed.
- [ ] No new business noun was invented where an existing repo entity name already represents the concept (Ubiquitous Language Lock).
- [ ] Every proposed new route has a table row showing existing Request/Response DTO/discriminator cannot extend cleanly.
- [ ] Shared module APIs speak provider language; no caller feature names/formulas leaked.
- [ ] Physical facts vs. business intent ownership is explicit.
- [ ] Each lifecycle state has one owner; parent order has only macro status; progress is derived.
- [ ] Credible future variations were checked for capability/trait parameterization.
- [ ] No gate instruction is hardcoded to one feature name.

If any item fails or is empty, stop and ask the developer / revise the model before approval.
