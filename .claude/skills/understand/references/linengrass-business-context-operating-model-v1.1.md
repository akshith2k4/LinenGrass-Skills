# Linengrass — Business Context & Operating Model

**Version:** 1.1 | **Status:** Working business reference — selected details require validation  
**Audience:** Leadership, business, operations, product and engineering teams.

> Linengrass is being built as an operating infrastructure layer for the hospitality industry: a platform connecting hotels, linen/laundry operators, inventory, warehouses, logistics, processing, reconciliation, commercial settlement and operational intelligence.

## 1. Company and business overview

### 1.1 Vision

Linengrass aims to become the operating infrastructure through which hospitality linen and related services are ordered, allocated, moved, processed, reconciled, billed and continuously optimized.

The ambition is broader than a laundry application or linen tracking tool. It is to coordinate the physical and digital operations required to keep hospitality properties supplied with clean linen and related services.

An internal analogy has been to build an infrastructure layer for hospitality, similar in spirit to AWS: multiple capabilities connected through a common platform. This is a strategic analogy, not a claim that Linengrass is a cloud infrastructure provider.

### 1.2 Business problem

Hospitality linen operations involve physical goods, repeated movements, multiple parties and time-sensitive service commitments. Common problem areas include:
- Reliable availability of clean linen at hotels.
- Collection and transportation of soiled linen.
- Visibility of stock by condition, location, ownership and customer allocation.
- Laundry processing, quality, packing and dispatch coordination.
- Accurate delivery/pickup records and reconciliation.
- Identification and resolution of missing, damaged or misused linen.
- Coordination across hotels, warehouses, laundry facilities and logistics.
- Billing that can be traced to agreements and actual service delivery.
- Management visibility into utilization, loss, turnaround, cost and revenue.

### 1.3 Intended business outcomes

- Reliable clean-linen availability.
- Better utilization of linen pools and physical assets.
- Lower loss, shrinkage and unexplained inventory variance.
- Accurate delivery/pickup reconciliation.
- Improved laundry and warehouse throughput.
- Better logistics and visit visibility.
- Traceable customer billing and payments.
- Operational metrics across customers and facilities.
- Repeatability across more hotels, customers, service lines and geographies.
- A foundation for automation and AI-assisted decisions.

### 1.4 Scale ambition

A planning ambition discussed was approximately **100,000 hotel rooms over four years**. This is a target, not a statement of current scale. Planning assumptions and actual operating metrics must be maintained separately.

## 2. Business scope and business lines

### 2.1 Primary hospitality business

Business models/capabilities discussed:
1. Linen leasing / linen rental.
2. Laundry processing services.
3. Guest laundry.
4. Short-term linen rental.
5. Amenities and consumables.
6. Inventory and warehouse operations.
7. Logistics and delivery/pickup coordination.
8. RFID-enabled tracking and operational technology.
9. Reconciliation, exception management and commercial settlement.
10. Software platform / SaaS and integrations.
11. Analytics, operational intelligence and AI orchestration.

These are related but not interchangeable commercial models. Each may have different ownership, pricing, risk, service obligations and billable events.

### 2.2 Adjacent financial software work

Prior discussions also mention financial applications for Malaysian SMEs and banks. Treat this as a **separate business/product context unless shared corporate ownership and platform boundaries are explicitly confirmed**. Do not mix its domain model with hospitality linen operations merely because both involve software or financial records.

## 3. Customers and participants

### Hotels / hospitality properties
Demand-side participants that request clean linen, return soiled linen, acknowledge delivery/pickup, raise issues and may consume guest laundry or other services. A hotel may be an individual customer, a property in a chain or one location under a larger organization.

### Linen and laundry operators
May operate linen leasing, laundry processing, warehouse and distribution activities for one or more hotels. They manage customer agreements, stock, orders, processing, logistics, exceptions and commercial performance.

### Distribution Centre (DC) / warehouse
A physical facility where goods may be received, identified, sorted, stored, packed and dispatched. A DC is a physical location; it is not automatically the owner of inventory or the business allocation authority.

### Laundry facility
Processes soiled linen and returns it to usable/clean condition. It may be operated internally or by an external partner.

### Logistics personnel
Drivers, dispatchers and coordinators plan trips, perform hotel visits, collect and deliver goods, record handovers and close visits/trips.

### Warehouse and laundry personnel
Perform receiving, scanning, sorting, packing, washing, quality checks, storage and dispatch.

### Customer operations / reconciliation
Compare expected and actual activity, investigate discrepancies, resolve operational exceptions and prepare evidence for billing/customer communication.

### Management and finance
Need visibility into service, stock, exceptions, costs, revenue and payments. Finance needs commercial records traceable to agreements and operational evidence.

### External systems / partners
Potential boundaries include hotel PMS, customer systems, accounting/invoicing, RFID devices, logistics/fleet systems, payment systems, identity/access systems and analytics platforms. The system of record must be defined for every integrated data element.

## 4. Value proposition

| Participant | Intended value |
|---|---|
| Hotel | Reliable service, visibility of orders and linen movements, fewer disputes, transparent reconciliation |
| Linen operator | Coordinated customer operations, inventory, laundry, logistics and commercial performance |
| Laundry operator | Work visibility, throughput and traceability |
| Warehouse team | Accurate receiving, stock visibility, packing and dispatch |
| Logistics team | Clear trips, visits, instructions and proof of execution |
| Finance | Traceable service records, approved adjustments, billing and payment visibility |
| Management | Operational metrics, exception visibility and decision support |

# Part II — Business Models

## 5. Linen leasing / linen rental

**Concept:** An operator supplies linen to hotels under a leasing/rental arrangement. Hotels use the linen, return soiled/used linen and receive clean linen through a recurring operating cycle. The operator may own and manage the linen inventory and allocate it across customers.

**Typical flow:**
1. Onboard customer/hotel and establish agreement, linen categories, quality and service expectations.
2. Make stock available through inventory pools and allocation rules.
3. Hotel places delivery/pickup order.
4. Clean linen is reserved/allocated for delivery.
5. Soiled linen is collected.
6. Goods move through logistics, DC and laundry workflows.
7. Linen is processed and returned to usable inventory after applicable checks.
8. Delivery and pickup are reconciled.
9. Loss/damage/approved adjustments are recorded.
10. Commercial charges are calculated according to agreement and service evidence.

**Important concepts:** Customer/hotel, linen product/type, physical linen item (if individually tracked), inventory pool, Customer Inventory Reservation (CIR), order, delivery/pickup fulfillment, trip, visit, wash request/fulfillment, inventory transaction, reconciliation finding, damage/misuse request, invoice and payment.

**Critical distinction:** Inventory Pool is a business allocation concept, not necessarily a physical warehouse. Pools may be grouped by quality or eligibility and may contain stock in statuses such as washed, soiled, closed or assigned. Some stock may be RFID-tagged and some bulk-managed.

## 6. Laundry processing service

**Concept:** A customer pays for processing without necessarily leasing linen from the operator. The customer may own the linen while the provider collects, processes and returns it.

**Typical flow:** Service request/schedule → pickup → receiving/counting/weighing/scanning → customer/source association → sorting → washing/processing → quality check → packing → return delivery → reconciliation → billing.

**Questions that depend on contract:** pricing by piece/kg/category/batch; ownership during processing; item-level versus bulk tracking; treatment of shortages/damage; rewash/reject workflow; mixed-customer batch controls.

This model is distinct from linen leasing because ownership and inventory risk may differ.

## 7. Guest laundry

**Concept:** A service for an individual hotel guest's garments, rather than only bulk hotel linen.

**Typical flow:** Guest/hotel staff raises request → garment details and instructions recorded → collection and handover → processing → quality/status updates → return to guest/hotel → reconciliation and charge.

May require guest/room association, individual garment details, care instructions, service options, turnaround promises, custody traceability and a separate pricing model. Do not assume it is just an ordinary hotel linen order.

## 8. Short-term linen rental

**Concept:** Linen is rented for a defined temporary need or period. Duration, reservation, return date and time-based availability are important.

**Typical flow:** Request quantity/mix and period → check availability → agree terms → reserve stock → deliver → use → collect → inspect → handle missing/damaged/late returns → process returned stock → make available again → reconcile charges.

Potential concepts include rental agreement, reservation, rental period, delivery, return, inspection and damage assessment. Introduce them only where the real workflow needs them.

## 9. Amenities and consumables

**Concept:** Supply amenities or consumable products to hotels.

**Typical flow:** Request/assignment → stock check → allocation/picking → delivery → acknowledgement/reconciliation → consumption/replenishment visibility → billing/procurement.

**Important distinction:** Reusable linen cycles through clean, soiled, washing, inspection and reusable states. Consumables are depleted and replenished. Do not force consumables into the linen lifecycle.

## 10. Software platform / SaaS

**Concept:** A software platform for hospitality operators and hotel groups to manage operational workflows, with multi-customer/multi-hotel support, mobile applications, modules, integrations, analytics and future AI orchestration.

Potential commercial structures discussed include subscription, per-hotel/property, per-room or usage pricing, module pricing, RFID versus non-RFID pricing, hardware, deployment, training, maintenance and enterprise integration charges.

A prior discussion considered a proposed monthly fee for a small Australian customer with fewer than ten hotels. This was an example under discussion, not a universal or confirmed tariff.

SaaS capabilities to account for:
- Organization/customer separation.
- Multiple hotels/properties per organization.
- User/role management and tenant-aware authorization.
- Country/localization support.
- Subscription and entitlement management.
- Customer-specific configuration.
- Integrations and audit.
- Customer-facing analytics and data isolation.

**Important distinction:** SaaS is the technology/commercial delivery model, not the same as physical linen leasing or laundry. A customer may use the software to operate its own business, buy operational services, or combine both.

## 11. RFID and operational technology

**Concept:** RFID enables identification and tracking of linen/assets and improves capture accuracy and operational traceability.

Hardware/workflow elements discussed:
- UHF RFID tags.
- Fixed readers with multiple antenna ports.
- Circularly polarized antennas.
- Handheld readers.
- RFID-enabled bins/cabinets or scanning stations.
- Android tablet interface.
- Laundry bags and operational containers.
- RFID LOTR (Laundry Operations Tracking/Recording) workflows.

Business value includes faster identification, better inventory accuracy, chain-of-custody evidence, reduced manual counting, better reconciliation and operational throughput.

**Important distinction:** An RFID tag is an identifier mechanism, not the physical linen item's business identity or lifecycle. Where required, distinguish the physical item, tag assignment/history and observed reads.

# Part III — Daily Operating Model

## 12. End-to-end operating loop

```text
Hotel demand / order
       |
       v
Order validation and planning
       |
       v
Inventory reservation / allocation
       |
       v
Delivery and pickup planning
       |
       v
Trip and hotel visit execution
       |
       v
Return of soiled linen to DC
       |
       v
Receiving / identification / sorting
       |
       v
Laundry processing
       |
       v
Quality check / clean inventory
       |
       v
Packing and dispatch preparation
       |
       v
Next hotel delivery
       |
       v
Reconciliation / exception handling
       |
       v
Billing / payment / analytics
       |
       +---- feeds the next operating cycle
```

This is a representative recurring loop. Actual deployments may vary by facility, partner, service model, cutoff, processing path and sequence.

## 13. Ordering

**Purpose:** Capture hotel demand and the service expected.

Typical activity:
- Hotel/authorized user creates an order.
- Order identifies delivery, pickup or both.
- Requested categories and quantities are specified.
- Required date/window, hotel/location and instructions are captured.
- Order is validated against customer configuration, contract and operational rules.
- Order becomes available for fulfillment planning.

Business semantics:
- Order is customer intent, not proof of execution.
- One order may require multiple operational actions.
- Delivery and pickup may be separate executions.
- Partial fulfillment, rescheduling, amendments and cancellation need traceability.

## 14. Inventory allocation and reservation

**Inventory Pool:** A business-level allocation concept, potentially organized by quality/eligibility. Discussed pool statistics include washed, soiled, closed and assigned. Tagged and bulk stock may coexist.

**Customer Inventory Reservation (CIR):** Represents inventory reserved for a hotel/customer. CIR transactions have been discussed for balance changes arising from delivery, pickup and damaged inventory. An audit trail is required to explain balance changes.

Keep these concepts distinct:
- Pool = business grouping/allocation.
- Physical location = where stock is.
- Reservation = commitment to customer demand.
- Movement/transaction = recorded change in inventory position/quantity.
- Fulfillment = execution of delivery or pickup.

## 15. Logistics and transportation

Known design concepts:
- **Order:** customer request.
- **Delivery Fulfillment:** execution of delivery.
- **Pickup Fulfillment:** execution of collection.
- **Trip:** transport run that starts and ends at the same position/location in the discussed operating model.
- **Visit:** stop/operation at a location within a trip.
- A trip may contain multiple visits.

Typical activity: select work → plan/group into trips → assign driver/vehicle/team → sequence visits → reach hotel → execute pickup/delivery → capture actual quantities, acknowledgement and exceptions → complete visit → close trip after planned work or record exceptions.

Important distinctions:
- Trip is not visit.
- Visit is not necessarily order.
- One visit may serve multiple instructions.
- Fulfillment may be split across visits/trips.
- Planned and actual quantities differ.
- Visit-level evidence supports reconciliation.
- Route changes should not rewrite the underlying customer request.

## 16. DC receiving and warehouse

Typical activities:
- Receive collected/returned goods.
- Verify customer, source visit or fulfillment.
- Count, scan or weigh according to operating model.
- Identify tagged and bulk-managed stock.
- Record discrepancies/damage.
- Sort by relevant categories/statuses.
- Move goods to next operational area.
- Maintain stock visibility by status and location.

Vector has been discussed as the warehouse/DC operations application.

Important design considerations:
- Inventory ownership differs from physical custody.
- A scan is evidence of an observation, not automatically a business transaction.
- Physical movement, status change and reservation change have distinct meanings.
- Bulk quantity and individually identified items may coexist.
- Preserve source links to orders, visits, fulfillments or processing batches where needed.

## 17. Laundry processing

Typical activities:
1. Receive items from DC/collection.
2. Identify source/customer and processing requirements.
3. Associate work with wash request/batch/lot as appropriate.
4. Sort by fabric, product, customer or process.
5. Process through washing and related stages.
6. Record outcomes.
7. Perform quality checks.
8. Record rejected, damaged, missing or rewash items.
9. Transfer accepted clean goods into the clean-stock workflow.

The Wash module supports laundry workflows; Laundry ERP phases have been part of the roadmap.

Distinctions:
- Wash request = intent/need to process.
- Wash fulfillment/processing record = execution.
- Batch/lot = operational grouping where traceability requires it.
- Processing status and inventory status may be different lifecycles.
- Rewash/reject outcomes should retain source traceability.

## 18. Quality, packing and dispatch

Typical activities:
- Verify quality.
- Sort accepted goods by customer/order/product.
- Allocate clean stock to demand.
- Pack and stage goods.
- Record packed quantities and completion.
- Associate packed goods with delivery fulfillment.
- Hand over to logistics.

Packed quantity and delivered quantity are different facts. Packing does not itself prove delivery. Partial packing and delivery may need to be supported.

## 19. Reconciliation and exception management

Reconciliation has been discussed as visit-linked where appropriate. Concepts include:
- Reconciliation job.
- Reconciliation assignment.
- Reconciliation finding.

Typical flow:
1. Identify source order and expected service.
2. Retrieve planned delivery/pickup quantities.
3. Retrieve actual quantities and visit evidence.
4. Compare expected and actual.
5. Record discrepancies/findings.
6. Assign investigation.
7. Determine operational, inventory or commercial impact.
8. Approve any required adjustment.
9. Preserve evidence and resolution.

A finding is not automatically an inventory adjustment or customer charge. Reconciliation is distinct from execution.

## 20. Damage and misuse handling

A damage/misuse request is a business object, not an automatic inventory mutation.

A concept such as `InventoryMisuseRequest` or `LinenMisuseRequest` has been considered.

Representative flow:
- Staff identifies suspected damage/loss/misuse.
- Request is raised with customer, item/quantity, evidence and source context.
- Request is reviewed and approved/rejected/returned for information.
- If approved, inventory adjustment or financial charge is processed in the appropriate domain.
- Decision, evidence and resulting transactions remain traceable.

## 21. Billing, payments and settlement

Potential billing inputs:
- Customer agreement/pricing.
- Orders and fulfilled services.
- Delivery/pickup evidence.
- Laundry quantities/weights.
- Rental period.
- Amenities/consumables supplied.
- Approved loss/damage adjustments.
- Taxes, discounts and contract-specific rules.
- Credit notes, disputes and payments.

Rules:
- Define billable events per commercial agreement.
- An order is not automatically billable merely because it exists.
- Fulfillment/accepted service may be a billing input depending on contract.
- Reconciliation findings may require approval before affecting an invoice.
- Invoice, payment, refund, credit note and adjustment are distinct financial concepts.
- Preserve traceability to operational evidence.

Detailed tax, invoicing, payment and accounting workflows remain to be documented by business model and jurisdiction.

## 22. Management and operational intelligence

Metrics discussed:
- Linen Loss %.
- Inventory Utilization.
- Cost per Linen.
- Inventory Accuracy.
- RFID Capture Rate.
- Turnaround Time.
- Hotel Consumption.
- Laundry Throughput.
- Reconciliation Variance.
- On-time Fulfillment.

A prior architecture direction separated the operational application database (source of truth for business records) from an analytics store/model. Superset was considered as an initial BI layer and replaceable visualization tool. Customer-facing analytics require tenant-aware access control. Verify current implementation before treating this as the live architecture.

# Part IV — Product and Module Landscape

## 23. Product ecosystem

| Product/module | Working business role | Context |
|---|---|---|
| Flash | Core operational application | Product name established; exact current module map needs maintenance |
| Pushpak | Logistics/transport operations | Product name established |
| Vector | Warehouse/DC operations | Product name established |
| Customer App | Hotel/customer-facing interaction | Product name established |
| Pulse | Analytics, reporting and operational intelligence | Product name and analytics direction discussed |
| RFID / LOTR | RFID-enabled laundry and linen tracking | Capability/hardware development discussed |
| Laundry ERP | Laundry facility/process operations | Phased roadmap discussed |
| AI Agent Centre / Orchestration | Coordinate operational agents and intelligent decisions | Strategic/future direction |

Product names are not necessarily bounded contexts. A domain may span multiple apps; an app may support multiple domains.

## 24. Capability map

- **Customer/hotel management:** customer/organization, hotel/property, relationships, users, employees, roles, permissions, configuration and agreements.
- **Ordering:** order capture, delivery/pickup requirements, quantities, scheduling, communication and amendments.
- **Inventory:** inventory pool, status/availability, CIR, inventory transactions, tagged/bulk stock and allocation.
- **Fulfillment:** delivery fulfillment, pickup fulfillment, wash request, wash fulfillment, assignment, execution, partial completion and exceptions.
- **Logistics:** trips, visits, dispatch, assignment, pickup/delivery execution and visit evidence.
- **Warehouse/DC:** receiving, sorting, storage, packing, dispatch staging and stock verification.
- **Laundry:** Laundry ERP, wash planning/execution, batches/lots, quality and rewash.
- **Reconciliation:** jobs, assignments, findings, expected-vs-actual, investigation and approved resolution.
- **Commercial:** pricing, agreements, billing, damage/loss charges, payments, adjustments and disputes.
- **Analytics/intelligence:** operational models, metrics, dashboards, customer analytics and AI recommendations.

## 25. Roadmap context (not current status)

Foundational capabilities previously described as approximately 80% complete at the time included Ordering, Communication, Annexure, Logistics, Inventory Pool, Packing, Wash and RFID. Do not assume the percentage/status remains current.

Roadmap themes discussed:
- Vector app, Digital Challan, multi-country support, iOS.
- Laundry ERP phases and Inventory module.
- RFID LOTR-level tracking/scaling.
- Guest laundry and short-term rental.
- Data analytics.
- AI smart camera and quality assessment.
- Automatic sorting machine.
- Language/localization.
- AI agent framework.
- Predictive procurement.
- Scalable backend and SaaS readiness.
- AI learning module.

Consult the current roadmap before using delivery status in feature decisions.

# Part V — Domain Semantics and Business Rules

## 26. Important domain distinctions

| Concept A | Concept B | Business distinction |
|---|---|---|
| Order | Fulfillment | Customer intent vs operational execution |
| Delivery fulfillment | Pickup fulfillment | Outbound delivery vs collection |
| Wash request | Wash fulfillment | Request to process vs processing execution |
| Inventory pool | Warehouse | Business allocation grouping vs physical location |
| Reservation | Inventory movement | Commitment vs physical/recorded stock change |
| Trip | Visit | Transport run vs stop/operation |
| Reconciliation job | Reconciliation finding | Comparison process vs identified discrepancy |
| Damage request | Inventory/financial transaction | Issue/claim vs approved business consequence |
| RFID tag | Linen item | Identifier vs physical business asset |
| Current balance | Transaction history | Current position vs evidence of how it changed |
| Linen condition/status | Physical location | Condition vs where the item is |
| SaaS subscription | Service agreement | Software entitlement vs physical service contract |

### 26.1 Fungible vs. non-fungible materials

- **Fungible materials:** interchangeable units of the same type/specification where any unit can satisfy the same need. They may be pooled or combined across owners/orders without losing required traceability (for example, pooled bulk linen processed in mixed batches under an agreement).
- **Non-fungible materials:** owner-specific or personal items that must remain associated with and return to the exact owner/customer. They must stay physically separated and identifiable through every handoff (for example, personal garments, uniforms, or customer-specific items that cannot be mixed without piece-level identification).

For every new or changed service flow, classify the material explicitly and confirm how receiving personnel physically identify and separate it at each handoff. Do not assume a database link provides physical traceability.

## 27. Candidate invariants to validate

These are important design principles inferred from prior discussions. Validate them as formal company rules before enforcing them in production.

1. An order represents intent, not proof of execution.
2. Delivery and pickup are distinct operational actions even if requested together.
3. Reservation/allocation is not physical stock movement.
4. Inventory Pool is a business construct, not a warehouse.
5. A trip contains visits; they remain distinguishable.
6. Reconciliation should be traceable to the visit/handover it evaluates.
7. A finding does not automatically change inventory or finance.
8. A damage/misuse request does not automatically mutate inventory or create a charge.
9. Authorized inventory/financial changes should be represented by explicit transactions/adjustments.
10. RFID observations should not automatically become confirmed business transactions without validation.
11. Current balances should be traceable to underlying transactions where auditability is required.
12. Customer/organization boundaries must be respected in access control and analytics.
13. Historical records should preserve the context needed for investigation.

## 28. Multi-tenancy and organization model

A working model discussed includes:
- Customer/organization.
- Hotel/property.
- User.
- Employee.
- Organization-hotel relationship.
- Business roles and permissions.
- Subscription and entitlements.

The application database was discussed as the source of truth for core customer, hotel, employee, user, organization relationships, roles, subscriptions and permissions.

Customer-facing analytics must enforce tenant isolation. A BI tool's internal user/role model must not be confused with Linengrass application authorization.

Exact tenant hierarchy, franchise/group relationships, cross-customer operator access and delegated access rules need a dedicated access-control specification.

## 29. Integrations and external boundaries

Potential/discussed integration areas include hotel PMS, RFID readers/devices, mobile apps, customer systems, analytics/BI, accounting/payment systems and external laundry/warehouse/logistics partners.

For every integration establish:
- System of record.
- Read/write/synchronization responsibilities.
- Authoritative identifiers.
- Conflict handling.
- Synchronous/asynchronous behavior.
- Retry and duplicate-message protection.
- Failure and reconciliation process.
- Customer/tenant boundary.

Do not assume an integration is live just because it appears in a proposed architecture or roadmap.

# Part VI — Data, Metrics and Technology Context

## 30. Operational data vs analytics

**Operational layer:** authoritative business records and operational state changes.

**Analytics layer:** separate analytical store/models for management dashboards, customer reports, trends, performance, forecasting and AI decision support.

**BI layer:** Superset was considered as an initial visualization/BI layer, not the canonical business data store.

Customer-facing reporting requires secure tenant-aware filtering. Short-lived guest JWTs and row-level restrictions were discussed as a possible approach; verify actual implementation.

## 31. Metric dictionary requirements

For every metric, document:
- Business definition.
- Numerator/denominator where applicable.
- Unit and time window.
- Inclusion/exclusion rules.
- Source entities/events.
- Business owner.
- Tenant/customer scope.
- Whether operational, financial or analytical.

Candidate metrics: Linen Loss %, Inventory Utilization, Cost per Linen, Inventory Accuracy, RFID Capture Rate, Turnaround Time, Hotel Consumption, Laundry Throughput, Reconciliation Variance and On-time Fulfillment.

## 32. Technology context (historical discussion, not verified inventory)

Technology areas previously discussed include AWS, Amplify, Elastic Beanstalk, relational databases/RDS, read replicas for analytics, React applications, mobile apps, RFID readers/antennas/handheld devices and Superset.

A separate architecture document must record the actual production stack, topology, environments, security controls, integration contracts and service ownership.

# Part VII — AI and Automation Direction

## 33. AI orchestration vision

Longer-term direction includes an AI orchestration/agent layer coordinating operational domains. Agent concepts discussed:
- Inventory Agent.
- Fulfillment Agent.
- Washing Agent.
- Reconciliation Agent.
- Predictive procurement.
- Quality assessment / camera-based intelligence.

These are strategic capability descriptions, not approved autonomous permissions.

Potential roles:
- Inventory intelligence: identify shortages, imbalances and allocation opportunities.
- Fulfillment orchestration: coordinate demand, stock availability and execution readiness.
- Washing intelligence: help prioritize processing and identify throughput constraints.
- Reconciliation intelligence: detect discrepancies and prepare investigations.
- Procurement intelligence: forecast demand and recommend replenishment.
- Quality intelligence: assist with identifying quality issues from evidence.


# Part VIII — Business Knowledge Maintenance

## 36. Business knowledge maintenance

This is a living knowledge document. Update relevant sections when a new business model is approved, a standard workflow changes, a durable business rule is decided, a product/module is introduced, domain ownership changes or strategic direction materially changes.

Do not update canonical context for one-off customer exceptions, temporary workarounds, unapproved suggestions or speculative ideas. Keep those in feature records or customer-specific configuration.

Suggested repository structure:

```text
/business-knowledge
  business-context.md
  /business-models
  /operations
  /domain-catalogue
  /product-modules
  /architecture
  /metrics
  /feature-briefs
  /decisions
  /roadmap
```

Suggested supporting documents:
1. Business context — this document.
2. One detailed description per business model.
3. Operational SOPs by team/facility.
4. Approved domain catalogue and entity definitions.
5. Product/module responsibilities and boundaries.
6. Actual architecture and integration documentation.
7. Metric dictionary and calculation logic.
8. Feature-specific discovery records.
9. Business and architecture decision records.
10. Current roadmap and status.

## 37. Open business questions

The following are not sufficiently established in prior discussions. Agents must not invent answers.

### Corporate/commercial structure
- Which legal entity/entities own the hospitality operating business and software platform?
- Are Malaysian SME/bank financial applications part of the same company or a separate business line?
- Which models are live, piloted, committed or planned?
- Who contracts in each model: hotel, chain, laundry operator, linen owner or intermediary?

### Linen ownership and risk
- Who owns linen in each model?
- Who bears loss, damage and obsolescence risk?
- Can customer-owned and operator-owned stock coexist in one facility?
- How is ownership represented and audited?

### Commercial rules
- Pricing unit per service?
- Billing trigger per model?
- Minimums, SLAs, penalties, taxes and discounts?
- Approval process for disputes, credit notes and write-offs?

### Operational execution
- Standard cutoffs and service windows?
- Standard receiving, sorting, washing, quality and packing procedures?
- Rules for mixed-customer batches, rewash and rejects?
- Which activities require scans or records?

### Inventory/reconciliation
- Formal inventory statuses and allowed transitions?
- Exact semantics of each CIR transaction?
- How are physical, reserved, assigned and available balances calculated?
- Formal reconciliation close/approval process?
- Which findings can create inventory/financial adjustments?

### Organization/access
- Canonical organization hierarchy?
- Can one operator manage hotels across multiple customer organizations?
- Cross-hotel/cross-customer access rules?
- Who can approve operational and financial adjustments?

### Product/technology
- Current authoritative product-to-module map?
- Which integrations are live vs planned?
- Actual production architecture and data ownership?
- Current roadmap statuses?
- Which agent actions are read-only, recommend-only or executable?

## Appendix A — Glossary

| Term | Working meaning |
|---|---|
| Hotel / Property | Hospitality location receiving services |
| Customer / Organization | Contracting or operating organization; hierarchy depends on arrangement |
| DC | Distribution Centre / warehouse facility |
| Linen | Reusable textile goods used in hospitality |
| Linen item | Physical individually identifiable linen asset where item-level tracking applies |
| Linen type/product | Category or specification of linen |
| Inventory Pool | Business grouping/allocation of stock, potentially by quality/eligibility |
| CIR | Customer Inventory Reservation; inventory reserved for a customer/hotel |
| Order | Customer request for service or goods movement |
| Delivery Fulfillment | Execution of a delivery |
| Pickup Fulfillment | Execution of collection |
| Wash Request | Request/intent to process goods |
| Wash Fulfillment | Execution/record of laundry processing |
| Trip | Transport run that may contain multiple visits |
| Visit | Stop/operational interaction at a location within a trip |
| Reconciliation Job | Process comparing expected and actual outcomes |
| Reconciliation Assignment | Allocation of investigation work |
| Reconciliation Finding | Discrepancy/outcome identified by reconciliation |
| Damage/Misuse Request | Business report/claim requiring review and decision |
| RFID | Radio-frequency identification for tagged-item observation |
| LOTR | Laundry Operations Tracking/Recording; term used in RFID discussions |
| Fulfillment | Execution of a requested operational outcome |
| Flash | Operational product name discussed |
| Pushpak | Logistics product name discussed |
| Vector | Warehouse/DC product name discussed |
| Pulse | Analytics/data-intelligence product name discussed |


---

