# Linengrass / `flash-admin` — AI Agent Domain & Codebase Context

**Purpose:** A detailed orientation guide for AI agents and engineers working in `flash-admin`. It explains the business meaning of entities, why they exist, their relationships, workflow roles, ownership boundaries, and unresolved modelling questions.

**Status:** Working domain reference. Based on the uploaded *System Module Map & Entity Ownership Catalogue* and established Linengrass domain discussions. It is not a substitute for inspecting the current repository.

## 1. How to interpret this document

The source catalogue combines current implementation descriptions, target architecture, and proposed boundaries. Treat the statements below according to these evidence labels:

- **DOCUMENTED:** Explicitly described in the uploaded catalogue.
- **ESTABLISHED DOMAIN DECISION:** Explicitly discussed and settled in prior Linengrass conversations.
- **CURRENT IMPLEMENTATION CLAIM:** The catalogue says this exists in the codebase; verify it in source before relying on it.
- **INFERENCE:** A reasonable explanation derived from the name and surrounding model. Validate before making it a business rule.
- **OPEN DECISION:** Not settled. Do not silently choose an answer.
- **LEGACY / CAUTION:** Existing implementation detail that should not automatically be copied into new code.

An AI agent must not turn an inference into an approved business rule. If an open decision materially affects the design, show the alternatives and consequences in the plan.

### Repository verification is mandatory

This document is a domain and architecture guide, not proof of every implementation detail. Before changing code, inspect the entity class and annotations, repositories, all live read/write paths, services, module APIs, migrations and constraints, controllers/DTOs/mappers, integrations, scheduled jobs, event handlers, and tests. Do not infer cardinality from a short description alone.

## 2. What Linengrass does

Linengrass is an operating platform for hospitality services, including Linen Leasing, Short-Term Rental, customer/guest laundry, and related hospitality operations. It coordinates customer demand, commercial agreements, stock allocation, warehouse work, transport, laundry processing, reconciliation, exceptions, and billing.

A typical flow may involve:
1. A hotel/property exists as a Customer under an Organisation.
2. An Agreement and its subtype/pricing records describe commercial terms.
3. An Order records what the customer requested.
4. Fulfillment records describe planned execution.
5. Packing prepares outbound goods where required.
6. A Trip groups transport work; Visits represent stops.
7. DeliveryRequest/PickupRequest records describe physical handover work at a Visit.
8. A challan may record handover evidence.
9. Returned linen may be received and reconciled at a Distribution Center.
10. Soiled linen may enter a wash workflow and post-wash quality checks.
11. Inventory and customer allocation records are updated through their owning workflows.
12. Damage, rejection, or issue claims may require review and approval.
13. Billable items and invoices represent commercial settlement.

Not every service line follows every step. **CIR is a Linen Leasing customer-stock reservation concept and must not be imposed on Short-Term Rental workflows.**

## 3. Core domain distinctions

### 3.1 Company, Organisation, Customer
- **Company** belongs to Linengrass's tenant/company and branch context.
- **Organisation** represents a customer-side business grouping.
- **Customer** represents a hotel/property or customer operating location served by Linengrass.
Do not treat these as synonyms. A hotel property can be a Customer belonging to an Organisation; Company is the Linengrass-side context.

### 3.2 Product, Agreement, Order
- **Product:** what the item is.
- **Agreement:** the commercial arrangement and terms.
- **Order:** a specific customer request or expectation.
Product is not a price list. Agreement is not physical execution. Order is not a stock ledger or transport record.

### 3.3 Order, Fulfillment, Trip, Visit
- **Order** records customer demand.
- **OrderFulfillment** represents order-level delivery execution planning/lifecycle.
- **PickupFulfillment** represents a pickup/return tranche.
- **Trip** is a transport run.
- **Visit** is a stop during a Trip.
- **DeliveryRequest/PickupRequest** represent physical work at a Visit.
These are different levels of the operating process. Do not collapse them because they refer to the same customer or products.

### 3.4 DistributionCenter, InventoryPool, CIR
- **DistributionCenter:** physical facility.
- **InventoryPool:** business allocation/grouping of stock hosted at a facility; not a warehouse.
- **CIR / InventoryReservation:** stock reserved or committed for a Linen Leasing customer.
A facility answers “where is stock physically handled?” A pool answers “which business allocation does stock belong to?” CIR answers “what customer reservation/commitment applies?”

The exact physical-stock ledger and the relationship between pool quantities and reservation quantities must be verified. Do not treat these as interchangeable balances.

### 3.5 Physical observation, business claim, financial charge
A scan/count/finding is an observation or discrepancy. A damage request is a business claim requiring review. An approved adjustment may cause an inventory or customer-reservation change. A BillableItem or Invoice is a financial artifact. A finding or unapproved claim must not directly mutate stock or financial balances.

### 3.6 Route, Trip, Visit
**ESTABLISHED DOMAIN DECISION:** A Route is intended to be Linengrass's smallest operational/business unit, with its own manpower and resources. Route formation is hybrid: geography, workload/operational pattern, facility relationship, and resource capacity all matter.
- **Route:** stable operating unit or service territory/capacity arrangement.
- **Trip:** actual execution run.
- **Visit:** stop within a Trip.
- **TripRoute:** a named implementation concept, but its exact relationship to the business-level Route is not established. Do not assume they are identical without code inspection and confirmation.
The catalogue lists TripRoute, Trip, TripAssignment, Visit, and Vehicle, but no separate canonical Route entity. Treat this as a modelling gap to investigate, not permission to invent a table automatically.

## 4. Architecture and module boundaries

`flash-admin` is described as a **modular monolith** migrating from layer-oriented packages (`entity/`, `repository/`, `service/`, `controller/`) toward vertical module packages.

### 4.1 Layer responsibilities
- **Controller:** API/frontend entry point; handles transport concerns and delegates.
- **Service:** use-case workflow and orchestration.
- **Domain:** reusable core business logic used by multiple services/workflows.
- **Repository:** database access owned by the relevant module.
- **Mapper:** converts between entities/domain objects and API representations.
- **Module API (`*Api`):** supported boundary through which another module accesses a module's capabilities.

Do not pass controller request/response objects deeply into domain and persistence layers. Convert to a suitable command/query/domain representation at the boundary.

### 4.2 Module-to-module communication
The target architecture says modules communicate through module-level `*Api` interfaces. An agent must not inject another module's JPA Repository, query another module's entities directly, join another module's tables/entities in JPQL/SQL as a shortcut, or reuse another module's internal service as a public contract.

If the required module API does not exist, identify the missing API boundary in the plan and propose the smallest suitable interface. Do not bypass the boundary because legacy code happens to do so.

### 4.3 Module map

| Module | Responsibility | Main concepts |
|---|---|---|
| Identity, Company & Auth | Linengrass tenant/company context, branches, internal users, roles, authentication | Company, Branch, User, roles, JWT/auth, device tokens |
| Customer & Organisation | Customer-side hierarchy and hotel/property records | Organisation, Customer, contacts, customer users, CustomerDistributionCenterMapping |
| Product Catalog | Shared product identity and intrinsic physical characteristics | Product, ProductCategory |
| Agreements & Commercial Pricing | Customer/vendor contracts and rates | Agreement, RentalAgreement, LaundryAgreement, LaundryVendorAgreement, price records |
| Orders & Fulfillments | Customer demand, order lifecycle, order-level execution plans | Order/subtypes, OrderFulfillment, PickupFulfillment |
| Inventory & Reservations | Facilities, business stock pools, serialized items, customer reservations | DistributionCenter, InventoryPool, InventoryItem, CIR records |
| Packing | Outbound warehouse packing | PackingJob, PackingSession, PackingAssignment |
| Trips & Visits (Logistics) | Transport runs, stops, physical delivery/pickup requests | Trip, TripRoute, Visit, Vehicle, DeliveryRequest, PickupRequest |
| Delivery Challan & OCR | Formal physical handover documents and OCR ingestion | DeliveryChallan, DeliveryChallanItem |
| Warehouse Jobs | DC reconciliation and quality inspection | WarehouseJob, DCReconciliationJob, ReconciliationFinding, QualityCheckJob |
| Wash & Laundry | Soiled linen and laundry processing | SoiledItem, WashRequest, WashFulfillmentRequest, Vendor |
| Exceptions | Damage, rejection, operational issue workflows | ItemDamageRequest, RejectionRequest, Issue |
| Billing, Invoicing & Payments | Billable charges, cycles, invoices, payments, allocations | BillableItem, Invoice, Payment |
| RFID & Hardware | Readers, observations, tag-to-item mapping | Reader, RFID scan records, InventoryItemTrackingMapping |
| Communication & Notifications | Outbound communications and delivery records | Templates, notification logs, device tokens |

### 4.4 API gaps identified by the source catalogue
- Agreements & Pricing: no module-level `AgreementApi` identified.
- Orders: a module-level `OrderApi` is needed; `RequestReferenceOrderTypeApi` is not necessarily a substitute.
- Inventory: CIR API exists, but pool and CIR capabilities may need a consolidated `InventoryApi`.
- Wash: no module-level `WashApi` identified.
- Exceptions: module-level `DamageApi` / `ExceptionApi` not identified.
- Customer and Product APIs are identified.
- Packing, Trip, Challan, Warehouse Job, and Billing APIs are identified.
Verify the current code before implementing any API.

# 5. Detailed entity reference

## 5.1 Identity, company and authentication

### `Company`
**Meaning:** Tenant/company context under which Linengrass application data and operations are managed.  
**Why it exists:** In a multi-company/tenant setup, requests need a company scope for authorization and data isolation.  
**Relationships:** The catalogue places Branch under the company/identity area; CompanyContext is an internal context object.  
**Boundary:** Not a hotel/customer, customer Organisation, or DistributionCenter.  
**Verify:** Tenant isolation, company-to-branch cardinality, and whether business entities are scoped directly or indirectly.

### `Branch`
**Meaning:** An operating branch within a Linengrass Company context.  
**Why it exists:** May represent an internal subdivision used for access or operational scoping.  
**Relationships:** Belongs to the Company/identity area.  
**Boundary:** Not a customer hotel, DistributionCenter, or Route.  
**Verify:** Whether Branch is a legal/organisational unit, operating unit, or primarily an access-control scope.

### Internal `User`, roles and authentication records
**Meaning:** Internal platform users and their authorization context.  
**Why it exists:** Employees/operators need authenticated access with permissions appropriate to role and company/branch context.  
**Relationships:** The catalogue groups users, roles, JWT/authentication, and device tokens under Identity.  
**Boundary:** An internal employee is not automatically the same identity as a customer-side user/contact.  
**Verify:** Whether customer users share the same user table, role inheritance, company/branch scoping, and device-token ownership.

### `UserContext` and `CompanyContext`
**Meaning:** Internal context abstractions for authenticated identity and active company context during request processing.  
**Why they exist:** Services need identity/tenant context without passing raw transport details through every layer.  
**Boundary:** Context objects are not business records such as Customer, Order, or Agreement.

## 5.2 Customer and organisation

### `Organisation`
**Meaning:** Customer-side business organisation that can group one or more hotel/property records.  
**Why it exists:** A hotel group may operate several properties; Linengrass must represent the parent business separately from each property it serves.  
**Relationships:** The catalogue documents `Organisation 1 : N Customer`.  
**Boundary:** Not the Linengrass tenant Company. It does not own individual Orders, stock balances, agreements, or invoices merely because those records relate to one of its properties.  
**Example:** A hotel group is the Organisation; each hotel property is a Customer.

### `Customer`
**Meaning:** The hotel/property or customer operating location that Linengrass serves.  
**Why it exists:** Orders, contacts, service delivery, customer-specific agreements, and operational activity need a concrete property/account record.  
**Relationships:** Belongs to an Organisation where applicable. Can have contacts, customer users, and `CustomerDistributionCenterMapping` records. Agreements, Orders, and customer inventory reservations may refer to it.  
**Boundary:** Not the commercial contract, stock balance, or billing cycle. A Customer may exist without an Agreement, BillingPreference, or CIR.  
**Important:** Customer is the property/account identity; commercial arrangements and operational activity are separate records.

### Customer contacts
**Meaning:** People who are contact points for a Customer property.  
**Why they exist:** Linengrass needs business and operational contacts at hotels.  
**Relationships:** Associated with Customer.  
**Boundary:** A contact is not automatically an authenticated application user.  
**Verify:** Whether contact and login identities are linked.

### Customer users
**Meaning:** People with customer-side application access for a Customer.  
**Why they exist:** Hotel staff may raise requests, view activity, confirm handovers, or use customer-facing applications.  
**Relationships:** Associated with Customer; exact relationship to internal User/authentication is not established by the catalogue.  
**Boundary:** Do not assume customer users have the same roles/access model as Linengrass employees.

### `CustomerDistributionCenterMapping`
**Meaning:** Mapping between a Customer and the Distribution Center that normally services it.  
**Why it exists:** Establishes a default/configured facility association for hotel servicing.  
**Relationships:** Catalogue documents `Customer 1 : N CustomerDistributionCenterMapping`.  
**Boundary:** This is a customer-to-facility relationship, not Route assignment. It does not define Route manpower, workload, geography, or capacity.  
**Verify:** Whether mappings are time-bound, prioritized, service-type-specific, or allow multiple active DCs.

## 5.3 Product catalog

### `Product`
**Meaning:** Master identity of a physical product handled by Linengrass, such as a linen item type.  
**Why it exists:** The same product definition may be used across Leasing, Short-Term Rental, Customer Laundry, and Laundry Vendor workflows. A shared master avoids inconsistent definitions across business lines.  
**Responsibilities:** Name, code, description, category, and intrinsic physical characteristics. The catalogue gives washability as a possible intrinsic trait but leaves the `washable` decision open.  
**Relationships:** Belongs to ProductCategory; referenced by agreement price records, order item records, inventory pool product items, reservations, packing, washing, and related workflows.  
**Boundary:** Not a price list, customer assignment, stock count, rental duration, order status, or business-line workflow flag. Do not add leasing rates, daily rental rates, wash rates, currency, discounts, or mutable stock quantities.  
**Core question answered:** “What is this item?” Other records answer “what is its rate?”, “who is it allocated to?”, “how many exist?”, and “what is happening to it?”

### `ProductCategory`
**Meaning:** Classification/grouping for Products.  
**Why it exists:** Supports catalog organisation, filtering, reporting, and potentially shared handling rules.  
**Relationships:** Product references a category according to the catalogue.  
**Boundary:** Not a Product and not a hidden store of customer-specific prices or stock quantities.  
**Verify:** Whether category hierarchy exists and whether category controls physical handling or reporting behaviour.

## 5.4 Agreements and commercial pricing

### `Agreement`
**Meaning:** Commercial agreement between Linengrass and a Customer describing the basis on which services are provided.  
**Why it exists:** Commercial commitments must be separate from Product master data and from day-to-day Orders that consume those commitments.  
**Responsibilities:** Contract identity, customer relationship, validity, service terms, and association to price/commitment records as implemented.  
**Relationships:** Catalogue documents `Customer 1 : N Agreement` and `Agreement 1 : N AgreementPrice`; RentalAgreement and LaundryAgreement are service-specific structures.  
**Boundary:** Not an Order, stock ledger, warehouse execution record, or invoice. It describes the commercial basis.

### `RentalAgreement`
**Meaning in the current catalogue:** Represents **Linen Leasing contracts**, despite the potentially confusing name.  
**Why it exists:** Linen Leasing has customer-specific commercial and operational commitments requiring more detail than a generic agreement alone.  
**Catalogue-described fields:** `totalRooms`, `occupancyRate`, `billingStartDay`, `billingEndDay`, `billingCycle`, `creditDays`, and `depositAmount` are identified as mandatory leasing-specific fields.  
**Relationships:** Agreement/pricing area; associated with rental/leasing price records as implemented.  
**Boundary:** Do not force standalone or non-leasing customers to create a RentalAgreement. Do not assume this means Short-Term Rental merely because of its name.  
**Verify:** Exact inheritance mapping and how Linen Leasing is distinguished from Short-Term Rental.

### `LaundryAgreement`
**Meaning:** Customer commercial agreement for laundry-related services.  
**Why it exists:** Laundry services may have pricing and terms separate from linen leasing commitments.  
**Relationships:** Agreement/pricing capability and LaundryAgreementPrice.  
**Boundary:** Not a wash batch or laundry execution record; those belong to Wash & Laundry.  
**Verify:** Supported service types and customer-side pricing dimensions.

### `LaundryVendorAgreement`
**Meaning:** Commercial agreement between Linengrass and an external laundry vendor/partner.  
**Why it exists:** Linengrass may outsource or coordinate washing; vendor commercial terms differ from what Linengrass charges its hotel customer.  
**Relationships:** Vendor and vendor-pricing capability.  
**Boundary:** Do not confuse vendor cost with customer-facing LaundryAgreement pricing or an actual WashFulfillmentRequest.  
**Verify:** Product/service dimensions, volume tiers, validity dates.

### `AgreementPrice`
**Meaning:** Commercial price/commitment record associated with an Agreement.  
**Why it exists:** An Agreement can cover multiple products/services with different rates or quantities/commitments.  
**Relationships:** Catalogue documents `Agreement 1 : N AgreementPrice`.  
**Boundary:** Not stock quantity, order line, invoice line, or actual execution.  
**Verify:** Effective dates, units, currency, tax inclusion, service type semantics, and versioning.

### `RentalAgreementPrice`
**Meaning:** Service-specific commercial price/commitment row for a RentalAgreement/Linen Leasing arrangement.  
**Why it exists:** Different products or service terms may have distinct agreed rates or par-level quantities.  
**Boundary:** Not a Product master price or actual fulfillment quantity.  
**Verify:** Exact relationship to Agreement vs RentalAgreement and meaning of quantity.

### `LaundryAgreementPrice`
**Meaning:** Commercial price row for a customer laundry agreement.  
**Why it exists:** Laundry services may be priced by product, service type, or another agreed unit.  
**Boundary:** Not a laundry processing record and not vendor cost unless explicitly modelled that way.  
**Verify:** Unit of measure and rate basis.

## 5.5 Orders and fulfillment

### `Order`
**Meaning:** A customer request/expectation for Linengrass to provide a service. It captures what was requested, for whom, expected timing, and commercial context.  
**Why it exists:** Demand needs a stable business record before it is translated into warehouse, logistics, laundry, or billing work.  
**Responsibilities described in the catalogue:** Customer, order type/number/date, planned delivery and pickup/return dates, requested items and agreed unit prices, notes, and macro order lifecycle.  
**Relationships:** `Customer 1 : N Order`; joined-table inheritance is described for Order and its subtypes.  
**Boundary:** Not physical delivery, pickup, packing, Trip, Visit, inventory balance, or invoice. Must not own DC routing, InventoryPool selection, packing execution flags, or downstream statuses such as PACKED, OUT_FOR_DELIVERY, IN_WASH, or QC_PENDING.  
**Macro lifecycle:** Catalogue describes `PENDING → IN_PROGRESS → COMPLETED / CANCELLED / DECLINED`. This is the Order lifecycle, not a replacement for fulfillment, packing, trip, visit, wash, or reconciliation lifecycles.  
**Core principle:** Order records customer intent; downstream entities record how the organisation fulfils it.

### `LeasingOrder`
**Meaning:** Order subtype for Linen Leasing service requests.  
**Why it exists:** Leasing orders have service-specific item structures and may interact with leasing agreements, delivery/pickup execution, and CIR.  
**Relationships:** Catalogue names `LeasingOrderDeliveryItem` and `LeasingOrderPickupItem`; leasing workflows may be associated with CIR.  
**Boundary:** Does not own physical stock balance or pool ownership. Those belong to Inventory/CIR.  
**Verify:** Whether delivery and pickup items are separate child collections and how partial quantities are represented.

### `RentalOrder`
**Meaning:** Order subtype used by the Short-Term Rental service line in the current catalogue.  
**Why it exists:** Short-Term Rental has its own requested products, expected return timing, and pickup/return execution.  
**Relationships:** Has RentalOrderItem; uses PickupFulfillment for return tranches.  
**Boundary:** Do not assume Short-Term Rental uses CIR. Established domain distinction: CIR is for Linen Leasing customer-reserved stock, not Short-Term Rental shared/unreserved stock.  
**Legacy caution:** `rentalOrderStatus` is described as a legacy duplicate of `Order.status`; do not build new state machines on it. `RentalOrderItem.rentalCharge` is a legacy Double alongside BigDecimal `unitPrice`; prefer BigDecimal for money.

### `WashingOrder`
**Meaning:** Order subtype for a customer request to have items washed.  
**Why it exists:** Customer laundry demand is still a customer request, while actual washing work belongs to Wash & Laundry.  
**Relationships:** Has WashingOrderItem; actual wash intent/execution is represented separately by WashRequest and WashFulfillmentRequest.  
**Boundary:** Not a wash batch, machine run, or vendor execution.  
**Verify:** Whether all WashingOrders generate WashRequests and how partial quantities are handled.

### `LeasingOrderDeliveryItem`
**Meaning:** Product/quantity line describing what the customer expects to receive as part of a LeasingOrder delivery.  
**Why it exists:** The Order header describes the overall request; this child detail identifies products and requested delivery quantities.  
**Relationships:** Belongs to LeasingOrder; downstream fulfillment/logistics may reference it.  
**Boundary:** Not proof that goods were packed or delivered.  
**Verify:** Where requested, allocated, packed, delivered, and accepted quantities are separately recorded.

### `LeasingOrderPickupItem`
**Meaning:** Product/quantity line describing what the customer expects to return or have collected under a LeasingOrder.  
**Why it exists:** Pickup intent can differ from delivery intent and needs independent detail.  
**Relationships:** Belongs to LeasingOrder; can translate into PickupFulfillment tranches and Visit-level PickupRequests.  
**Boundary:** Not proof of physical return. Actual collection and DC receipt/reconciliation belong to execution records.

### `RentalOrderItem`
**Meaning:** Product/quantity line for a Short-Term Rental request.  
**Why it exists:** Captures products and commercial unit price associated with a rental request.  
**Relationships:** Belongs to RentalOrder and is upstream demand context for delivery and later return.  
**Boundary:** Not the current physical custody ledger or stock balance.  
**Legacy caution:** Prefer BigDecimal `unitPrice` over legacy Double `rentalCharge`.

### `WashingOrderItem`
**Meaning:** Product/quantity line describing items submitted or requested for customer laundry service.  
**Why it exists:** Gives product-level detail to the customer request.  
**Relationships:** Belongs to WashingOrder; may feed wash intent and processing records.  
**Boundary:** Not a physical wash batch or proof that washing occurred.  
**Verify:** Whether it tracks customer-owned items, weight/piece counts, service type, or intake identifiers.

### `OrderFulfillment`
**Meaning:** Order-level record for delivery fulfillment execution.  
**Why it exists:** Order demand and execution progress are different concerns. This record provides delivery fulfillment status and scheduling without turning Order into a transport or warehouse record.  
**Catalogue-described data:** Order reference, fulfillment type/status, scheduled and completed date/time, notes.  
**Relationships:** References Order; PackingJob references OrderFulfillment in the catalogue.  
**Boundary:** Does not own pricing, driver/vehicle assignment, Trip/Visit routing, or physical stock accounting.  
**OPEN DECISION:** The catalogue asserts one delivery OrderFulfillment per Order. Prior domain discussions establish separate delivery and pickup concepts, but do not prove one delivery fulfillment is sufficient for all partial-delivery scenarios. Confirm before relying on this cardinality.  
**Verify:** Multiple delivery tranches, item-level fulfillment quantities, cancellations/rescheduling.

### `PickupFulfillment`
**Meaning:** A pickup/return execution tranche associated with an Order.  
**Why it exists:** A customer may return items in multiple collections rather than one complete pickup.  
**Relationships:** Catalogue documents `Order 1 : N PickupFulfillment`; one PickupFulfillment has multiple PickupFulfillmentItems.  
**Boundary:** Does not own driver/vehicle routing, DC reconciliation findings, or billing calculations. Logistics owns Visit/transport; reconciliation owns verified discrepancies.  
**Lifecycle:** Has its own status and completion time, separate from Order status.

### `PickupFulfillmentItem`
**Meaning:** Product-level detail for one pickup tranche: what is planned to be picked and what was picked in that tranche.  
**Why it exists:** A pickup header alone cannot express which products/quantities were collected.  
**Relationships:** Belongs to PickupFulfillment; may refer to Product and quantity depending on current schema.  
**Boundary:** Not a DC reconciliation result and not a complete inventory transaction.  
**Legacy caution:** Catalogue describes `inventory_item_id` as a legacy NOT NULL relationship with no live writers and one live reader. Do not relax it based only on that claim. Inspect production data, migrations, constraints, API serialization, and indirect readers. The suggested Product + quantity extension must be validated.

## 5.6 Inventory, facilities and customer reservations

### `DistributionCenter`
**Meaning:** Physical warehouse/DC where inventory is received, stored, processed, packed, and dispatched.  
**Why it exists:** Warehouse workflows need a real-world facility location.  
**Relationships:** Catalogue documents `DistributionCenter 1 : N InventoryPool`; also associated with customer servicing mappings and TripRoute.  
**Boundary:** Not an InventoryPool, Route, or commercial stock allocation.  
**Verify:** Capacity semantics, facility status, vendor mappings, and whether a DC serves multiple Routes/Customers.

### `InventoryPool`
**Meaning:** Business allocation/grouping of physical stock hosted at a DistributionCenter.  
**Why it exists:** Separates the physical warehouse where items are handled from the business pool to which stock is allocated. Pools may be quality-based or customer/business allocations.  
**Established domain context:** Inventory Pool is a business decision/allocation construct, not a warehouse. Pools may be based on quality and assigned to customers; used in Linen Leasing and can also represent shared/unreserved stock.  
**Catalogue-described responsibility:** Product-level pool quantities and event/movement history through InventoryPoolProductItem and InventoryPoolEvent.  
**Boundary:** Not Customer, Order, Agreement, or physical facility.  
**Quantity caution:** Catalogue lists fresh available, soiled, heavily soiled, damaged, with laundry, and with customers. These may represent different dimensions: condition, custody/location, and availability/allocation. Do not assume all are mutually exclusive buckets or sum them without establishing the quantity model and authoritative ledger.

### `InventoryPoolProductItem`
**Meaning:** Product-specific record within an InventoryPool.  
**Why it exists:** A pool contains multiple product types; this child record associates a Product with pool-level quantities/attributes.  
**Relationships:** Belongs to InventoryPool and references Product.  
**Boundary:** Not an Order item, customer reservation, or serialized physical item.  
**Verify:** Which balances are stored, whether they are materialized summaries, and which ledger is authoritative.

### `InventoryPoolEvent` (`inventory_pool_transactions`)
**Meaning in catalogue:** Immutable event/transaction record explaining changes to InventoryPool stock.  
**Why it exists:** A current balance alone cannot explain why it changed; movement history supports traceability and audit.  
**Relationships:** Associated with pool/product stock changes according to implementation.  
**Boundary:** Not a shortcut for an unapproved damage claim. Catalogue says every pool balance mutation should emit an event.  
**Important caution:** The catalogue calls this the physical movement ledger. Earlier domain discussions distinguish business allocation, physical movement, and customer reservation accounting, but the final split between physical inventory ledger and pool event ledger is not conclusively settled. Verify; do not assume every operational observation is a stock movement.

### `InventoryReservation` / CIR
**Meaning:** Customer Inventory Reservation — customer-specific stock commitment/reservation for Linen Leasing.  
**Why it exists:** Linen Leasing may require Linengrass to maintain committed quantities for a customer. CIR captures customer-to-pool/product reservation and supports tracking allocated/customer-held quantities.  
**Established domain decision:** CIR is for Linen Leasing. Short-Term Rental does not use CIR; it uses shared/unreserved stock allocation.  
**Relationships:** Tied to a Leasing Customer and InventoryPool according to catalogue; has InventoryReservationItem and InventoryReservationTransaction records.  
**Boundary:** Not a physical warehouse, general Order, price record, or Short-Term Rental reservation mechanism.  
**Important distinction:** Customer commitment/accounting is not the same as the physical location of every item. These views must reconcile through explicit transactions/workflows.

### `InventoryReservationItem`
**Meaning:** Product-level component of a CIR reservation.  
**Why it exists:** A customer reservation may cover multiple products, each with its own committed/tracked quantity.  
**Relationships:** Belongs to InventoryReservation and references Product; reservation is associated with an InventoryPool.  
**Boundary:** Not an Order item or individual serialized InventoryItem.  
**Verify:** Whether it stores contractual par/guaranteed quantity, current customer-held quantity, or both.

### `InventoryReservationTransaction`
**Meaning:** Auditable transaction affecting CIR reservation/accounting for a customer.  
**Why it exists:** A balance alone cannot explain deliveries, pickups, damage/replacement, or adjustments.  
**Established discussion:** CIR transactions were discussed for delivery, pickup, damage/replacement adjustments, with an audit table desired.  
**Relationships:** Belongs to InventoryReservation; catalogue notes `reservation_id NOT NULL`.  
**Boundary:** Not automatically the same as the physical stock movement ledger. One operation may affect customer-held quantity and physical custody, but these are different accounting views.  
**Verify:** Transaction types, sign convention, idempotency, source references, and approval requirements.

### `InventoryItem`
**Meaning:** Individually identifiable physical inventory unit/item record.  
**Why it exists:** Bulk product quantities are not always sufficient. Some operations need to identify, receive, scan, or reconcile individual items, especially with RFID.  
**Relationships:** Associated with Product/inventory records and RFID tag mapping.  
**Boundary:** Not Product master. Product defines the type; InventoryItem represents a particular physical instance/unit where individual tracking is required.  
**Verify:** Whether it represents a single piece, tagged unit, or other granularity; lifecycle/custody; coexistence with bulk quantities.

## 5.7 Packing

### `PackingJob`
**Meaning:** Warehouse work record for preparing items for outbound delivery.  
**Why it exists:** An OrderFulfillment may require picking, grouping, bagging, or packing before transport. PackingJob gives this work its own lifecycle.  
**Relationships:** Catalogue says it references OrderFulfillment and may be optional for non-packable/bulky items.  
**Boundary:** Not Order commercial terms, Trip routing, or InventoryPool balances.  
**Verify:** Whether one fulfillment can have multiple jobs and how shortages/substitutions are represented.

### `PackingJobProductItem`
**Meaning:** Product-level work/quantity detail within a PackingJob.  
**Why it exists:** Packing work needs to record which products and quantities are expected and, depending on implementation, actually packed.  
**Relationships:** Belongs to PackingJob and references Product or upstream fulfillment detail.  
**Boundary:** Not authoritative customer demand or physical delivery proof.  
**Verify:** Requested vs packed vs rejected/short quantities and authoritative fields.

### `PackingSession`
**Meaning:** Staff execution session within the packing workflow.  
**Why it exists:** Captures work performed by warehouse staff over a period or execution session.  
**Relationships:** Associated with PackingJob.  
**Boundary:** Not a Trip or employee identity record.  
**Verify:** Whether it represents a time interval, device workflow, staff assignment, or scan session.

### `PackingAssignment`
**Meaning:** Assignment of packing work to a person/team/resource.  
**Why it exists:** Work needs explicit operational ownership.  
**Relationships:** Listed in Packing; exact relationship/cardinality is not described in source.  
**Boundary:** Not equivalent to TripAssignment or a general employee roster.  
**Verify:** Assignment target, assignee type, status, and whether assignment attaches to job, session, or work batch.

## 5.8 Route, trips, visits and logistics

### `Route` — domain concept; separate entity not listed in catalogue
**Meaning:** Stable operating unit for organising field operations. It is the smallest business/operating unit in the Linengrass operating model and has its own manpower/resources.  
**Established domain decision:** Route formation is hybrid: geography, workload, operational patterns, facility relationship, and resource capacity all matter.  
**Why it exists:** A Route is not merely a path on a map. It is a manageable operating unit with responsibility and capacity.  
**Relationships:** May relate to DistributionCenter, customers/visits, staff, vehicles, and Trips; exact associations are not established.  
**Boundary:** Not a Trip. Not equivalent to CustomerDistributionCenterMapping.  
**Open modelling question:** Determine whether TripRoute is the route master, a trip-specific snapshot, or another construct before changing the model.

### `TripRoute`
**Meaning in catalogue:** Route-related logistics record associated with a servicing DistributionCenter.  
**Why it exists:** Appears to represent route configuration or route association used by Trips.  
**Relationships:** Listed with Trip, TripAssignment, Vehicle, and Visit.  
**Boundary:** Do not assume it is the canonical business Route.  
**Verify:** Reusable route master vs per-trip snapshot; relationship to manpower, capacity, geography, and Route business unit.

### `Trip`
**Meaning:** Transport execution run performed by a driver/vehicle or operating team.  
**Why it exists:** Orders/fulfillments express what needs to happen; a Trip groups transport work into a run that can visit multiple locations.  
**Relationships:** Catalogue documents `Trip 1 : N Visit`; associated with TripRoute, TripAssignment, Vehicle.  
**Boundary:** Not customer pricing, Order macro status, stock balance, or invoice calculation.  
**Verify:** Creation rules, start/end semantics, cross-route/DC rules, rescheduling, and partial completion. Do not assume same-origin/destination constraints unless established in code or approved requirements.

### `TripAssignment`
**Meaning:** Assignment of a Trip to the people/resources responsible for execution.  
**Why it exists:** A Trip needs operational ownership, such as a driver/team.  
**Relationships:** Listed alongside Trip and Vehicle.  
**Boundary:** Not a stable Route staffing model and not PackingAssignment.  
**Verify:** Multiple staff, roles, reassignment history, assignment status.

### `Vehicle`
**Meaning:** Physical transport asset used to execute Trips.  
**Why it exists:** Transport planning/execution may depend on vehicle identity, availability, and capacity.  
**Relationships:** Associated with Trip.  
**Boundary:** Not a Trip or Route; it is a resource used by execution.  
**Verify:** Capacity, ownership, maintenance/availability, and Route assignment.

### `Visit`
**Meaning:** Particular stop during a Trip, typically at a Customer property or Vendor location.  
**Why it exists:** One Trip may include multiple stops; each stop needs its own execution state and handover activity.  
**Relationships:** Catalogue documents `Trip 1 : N Visit` and `Visit 1 : N DeliveryRequest / PickupRequest`. Reconciliation should link to Visit level as an established requirement.  
**Boundary:** Not Order or Trip. Does not own pricing, billing formulas, or InventoryPool stock math.  
**Important role:** Natural operational anchor for what happened at a stop — delivery, pickup, handover evidence, and later reconciliation of physical quantities.  
**Verify:** Whether a Visit is always tied to one Customer/Vendor, whether multiple requests can be serviced, and how partial success is represented.

### `DeliveryRequest`
**Meaning:** Physical delivery task/request to be executed at a Visit.  
**Why it exists:** Order-level delivery intent must be translated into transport work at a particular stop.  
**Relationships:** Visit has one or more DeliveryRequests; may refer to upstream intent through generic `(referenceType, referenceId)`.  
**Boundary:** Not the commercial Order, price record, or proof of customer acceptance unless explicitly recorded.  
**Verify:** Whether it represents one Order, fulfillment, package group, or dispatch unit; item children and partial quantities.

### `DeliveryProductItem`
**Meaning:** Product/quantity detail associated with a DeliveryRequest.  
**Why it exists:** Specifies products and quantities physically intended for handover.  
**Relationships:** Child detail of DeliveryRequest.  
**Boundary:** Not the Order's commercial line item or InventoryPool balance.  
**Verify:** Whether planned, dispatched, delivered, and accepted quantities are separate.

### `PickupRequest`
**Meaning:** Physical pickup/collection task to be executed at a Visit.  
**Why it exists:** Collection is a distinct physical operation and may happen in partial tranches or separately from delivery.  
**Relationships:** Visit has one or more PickupRequests; may refer to upstream pickup intent through generic reference fields.  
**Boundary:** Not PickupFulfillment itself and not proof the DC received/reconciled the items.  
**Verify:** Sources that create it (PickupFulfillment, order pickup items, wash collection, ad-hoc collection) and whether all are supported.

### `ExpectedPickupItem`
**Meaning:** Product/quantity detail describing what is expected to be collected in a PickupRequest.  
**Why it exists:** Establishes an expected baseline to compare with actual collection and later DC receipt/reconciliation.  
**Relationships:** Child of PickupRequest.  
**Boundary:** Expected does not mean actually collected or verified at DC.  
**Verify:** Whether actual pickup quantity is stored here or in another scan/child record.

### `VisitPackage`
**Meaning:** Package-level grouping associated with a Visit.  
**Why it exists:** Physical handovers may be organised into bags, packages, or containers rather than loose product lines only.  
**Relationships:** Listed with Visit and PackageBundle.  
**Boundary:** Not Product, InventoryPool, or invoice line.  
**Verify:** Physical container vs logical grouping vs scanned package vs delivery/pickup grouping.

### `PackageBundle`
**Meaning:** Bundle/grouping of packages or packaged items used in logistics.  
**Why it exists:** Operations may need to group packages for a handover, trip, or visit.  
**Relationships:** Listed alongside VisitPackage.  
**Boundary:** Not necessarily a linen product bundle or warehouse InventoryPool.  
**Verify:** Exact relationship with VisitPackage and whether bundles are reusable templates or execution records.

## 5.9 Delivery challan and OCR

### `DeliveryChallan`
**Meaning:** Formal physical handover document for goods delivered or collected.  
**Why it exists:** Operations and customers need a record of what was handed over, in what quantity, and under which reference. It may provide documentary evidence and a PDF.  
**Responsibilities in catalogue:** Challan number, PDF, signatures, status, grouping by RequestGroupReferenceType.  
**Relationships:** Generated per Visit request group according to catalogue; has DeliveryChallanItem children.  
**Boundary:** Not Order, invoice, or inventory ledger. It records handover evidence; inventory and billing changes happen through owning workflows.  
**Verify:** One/multiple challans per Visit, delivery vs pickup use, signature semantics, amendments/cancellations.

### `DeliveryChallanItem`
**Meaning:** Product/quantity detail recorded on a DeliveryChallan.  
**Why it exists:** Documents item quantities associated with a physical handover.  
**Relationships:** Belongs to DeliveryChallan and relates to the relevant request group.  
**Boundary:** Not automatically authoritative inventory movement or invoice line.  
**Verify:** Whether quantities are planned, dispatched, acknowledged, or physically counted.

### `RequestGroupReferenceType`
**Meaning:** Typed reference/category used to group operational requests for challan generation.  
**Why it exists:** Different upstream request types (catalogue examples include leasing regular orders and rental orders) may need to be grouped through a common challan workflow.  
**Boundary:** A reference classification, not an entity that owns an Order or Visit.  
**Verify:** Supported values, grouping key, and integration stability.

### OCR ingestion
**Meaning:** Process that reads a challan or related document and extracts structured information.  
**Why it exists:** Reduces manual entry and can help compare document contents with system records.  
**Boundary:** OCR output is extracted/observed data, not automatically verified inventory movement or approved financial transaction.  
**Verify:** Whether results are entities, transient models, or processing records, and required human validation.

## 5.10 Warehouse jobs, reconciliation and quality control

### `WarehouseJob`
**Meaning:** Structured unit of work performed at a Distribution Center.  
**Why it exists:** Reconciliation and quality checks need assignment, status, and task tracking rather than being hidden in generic service methods.  
**Relationships:** Coordinates WarehouseTask records and specialised jobs such as DCReconciliationJob and QualityCheckJob.  
**Boundary:** Does not directly own Order lifecycle, InventoryPool balance mutation, or billing charges.  
**Verify:** Abstract/base entity vs parent orchestration record in actual inheritance model.

### `WarehouseTask`
**Meaning:** Task within a WarehouseJob representing a piece of work to complete.  
**Why it exists:** A job may contain multiple tasks/work units/assigned activities.  
**Relationships:** Associated with WarehouseJob; specialised reconciliation and QC task records are named in catalogue.  
**Boundary:** A task is not necessarily an assignment. Work definition and who performs it are separate concepts unless implementation combines them.  
**Verify:** Lifecycle, assignment model, task-item relationships, independent execution.

### `DCReconciliationJob`
**Meaning:** Distribution Center reconciliation job used to verify physical quantities associated with an upstream Visit or other operational source.  
**Why it exists:** Driver/challan counts may differ from physical DC receipt or RFID/counting observations. Reconciliation compares expected and observed quantities.  
**Established domain decision:** Reconciliation should link to Visit level. User also identified the need to track the job, assignment, and ReconciliationFinding.  
**Relationships:** Catalogue references Visit or WashFulfillmentRequest; includes DCReconciliationTask and DCReconciliationTaskItem.  
**Boundary:** Does not itself mutate inventory, change Order status, or generate invoices. Verified results are inputs to Inventory, Orders, or Exceptions.  
**Verify:** Multiple jobs per Visit, reopen rules, RFID association, and expected/scanned/accepted/disputed quantities.

### `DCReconciliationTask`
**Meaning:** Unit of work within a DCReconciliationJob.  
**Why it exists:** Reconciliation may be divided by product, bag, package, request, or another operational unit.  
**Relationships:** Belongs to DCReconciliationJob and may have DCReconciliationTaskItem children.  
**Boundary:** Not the discrepancy itself; discrepancy is recorded as ReconciliationFinding.  
**Verify:** Task granularity, assignment, and completion criteria.

### `DCReconciliationTaskItem`
**Meaning:** Item-level detail for a reconciliation task.  
**Why it exists:** Enables product/item-level comparison of expected and observed quantities.  
**Relationships:** Belongs to DCReconciliationTask.  
**Boundary:** Not automatically an inventory transaction.  
**Verify:** Whether it represents Product aggregate, serialized InventoryItem, RFID tag, or package line; which quantities it stores.

### `ReconciliationAssignment` — required concept; exact entity unconfirmed
**Meaning:** Assignment of a reconciliation job/task to a staff member or operational resource.  
**Why it matters:** User has identified reconciliation assignment as something to track.  
**Source status:** Catalogue names jobs, tasks, findings, but does not explicitly define a `ReconciliationAssignment` entity. An equivalent generic assignment mechanism may exist.  
**Agent instruction:** Search the codebase for assignment fields/entities before proposing a new table. If no equivalent exists, surface the missing capability in the design.

### `ReconciliationFinding`
**Meaning:** Discrepancy or observation produced during reconciliation.  
**Why it exists:** Preserves what did not match (for example expected vs physically verified quantity) so it can be reviewed and routed to the correct workflow.  
**Relationships:** Associated with reconciliation job/task and relevant source Visit or wash execution context as implemented.  
**Boundary:** Not itself an inventory adjustment, damage approval, invoice, or Order status change.  
**Important:** Do not mutate stock merely because a finding exists. The owning Inventory or Exceptions workflow must decide what adjustment, if any, is valid.  
**Verify:** Finding categories, resolution lifecycle, source references, evidence, and multiple findings per product/request.

### `QualityCheckJob`
**Meaning:** Warehouse quality-control job for checking items after washing.  
**Why it exists:** Washed linen must be checked against quality expectations before it is treated as ready for the next operational stage.  
**Relationships:** Part of Warehouse Jobs; associated with post-wash QC and likely WashFulfillmentRequest.  
**Boundary:** Not washing execution and should not directly create invoices or silently alter Order.  
**Verify:** Whether failed QC returns items to washing, downgrades condition, raises an exception, or follows another process.

### `QualityCheckTask`
**Meaning:** Unit of work within a QualityCheckJob.  
**Why it exists:** QC can be divided into batches, products, or inspection units.  
**Relationships:** Belongs to QualityCheckJob.  
**Boundary:** Not a final inventory adjustment.  
**Verify:** QC result schema, defect categories, rewash rules, and assignment model.

## 5.11 Wash and laundry processing

### `Vendor`
**Meaning:** External service provider or partner, such as a laundry vendor.  
**Why it exists:** Linengrass may coordinate processing through external vendors and needs to represent those counterparties operationally.  
**Relationships:** May link to LaundryVendorAgreement and may be the target of Visits or wash execution.  
**Boundary:** Not a Customer hotel property or DistributionCenter, unless a separate facility relationship is explicitly modelled.  
**Verify:** Vendor categories, locations, contracts, and whether a vendor can also be a customer in another relationship.

### `SoiledItem`
**Meaning:** Record representing soiled linen/items in the laundry/soiled-inventory workflow.  
**Why it exists:** Items collected for washing are not clean available stock; the system needs to represent their soiled state and processing path.  
**Relationships:** Part of Wash & Laundry; associated with ProductSoiledItem and downstream wash requests/fulfillment.  
**Boundary:** Not necessarily the canonical physical stock ledger. Verify relation to InventoryPool quantities and serialized InventoryItem records.

### `ProductSoiledItem`
**Meaning:** Product-level quantity/detail within the soiled-item workflow.  
**Why it exists:** Soiled inventory can contain multiple product types and quantities.  
**Relationships:** Associated with SoiledItem and Product.  
**Boundary:** Not original customer Order line and not proof washing is complete.  
**Verify:** Whether quantity is counted at collection, vendor receipt, wash intake, or another stage.

### `WashRequest`
**Meaning:** Intent/request to have soiled linen washed.  
**Why it exists:** The decision/request to wash is distinct from actual processing. A request can be fulfilled through one or more execution records.  
**Relationships:** May connect customer laundry/order context, SoiledItem records, and WashFulfillmentRequest.  
**Boundary:** Not a hotel Visit, delivery/pickup request, or physical washing execution.  
**Lifecycle:** Has WashRequestStatus, separate from WashFulfillmentStatus.  
**Verify:** One-to-many relationship to WashFulfillmentRequest, vendor routing, partial fulfillment.

### `WashFulfillmentRequest`
**Meaning:** Actual laundry processing execution record that fulfils a WashRequest or another washing source.  
**Why it exists:** Request is intent; the laundry operation needs its own record of what was sent/processed/returned and execution status.  
**Relationships:** Has WashFulfillmentProductItem children; may be referenced by reconciliation or QC jobs.  
**Boundary:** Not original customer Order or customer invoice. Does not own hotel delivery/pickup execution.  
**Lifecycle:** Has WashFulfillmentStatus.  
**Verify:** Vendor batch vs internal laundry batch vs processing cycle; splitting across vendors/batches.

### `WashFulfillmentProductItem`
**Meaning:** Product-level quantity detail for a WashFulfillmentRequest.  
**Why it exists:** A wash execution can contain multiple products and quantities.  
**Relationships:** Belongs to WashFulfillmentRequest and references Product.  
**Boundary:** Not Product master, Order item, or inventory ledger entry.  
**Verify:** Whether it stores sent, received, washed, rejected, or stage-specific quantities.

### Knock-off mappings
**Meaning:** Catalogue mentions knock-off mappings as part of wash execution but does not define the exact entity name or semantics.  
**Possible role (INFERENCE):** May map quantities/product categories between items sent for washing and items returned after processing.  
**Agent instruction:** Do not implement from this inferred meaning. Locate the actual class/table and document its precise semantics first.

## 5.12 Exceptions: damage, rejection and issues

### `ItemDamageRequest`
**Meaning:** Business claim/request that an item has been damaged, lost, or otherwise requires recovery/exception handling.  
**Why it exists:** Operational observations must be reviewed and approved before they become inventory write-offs or customer financial charges.  
**Established domain decision:** Damage Request is a business workflow/claim, not direct inventory mutation. It can track misuse and, after approval, lead to a damage invoice to the hotel.  
**Catalogue-described responsibilities:** Source references (`sourceType`, `sourceId`, `sourceTriggerEntityType`, `sourceTriggerEntityId`), evidence images, unit recovery price, approval lifecycle `PENDING → APPROVED / REJECTED`.  
**Relationships:** May be triggered from reconciliation or another operational source. After approval, Inventory and Billing may perform their own actions.  
**Boundary:** An unapproved request must not mutate inventory or financial balances. It is not itself an invoice or stock ledger.  
**Open decision:** Is `unitRecoveryPrice` an agreement-derived snapshot, proposed value, or approved override? It must not become a second independent master price source.  
**Naming:** Earlier names considered included LinenMisuseRequest and InventoryMisuseRequest; catalogue uses ItemDamageRequest. Canonical name should reflect whether scope is damage only or also loss/misuse.

### `RejectionRequest`
**Meaning:** Customer-side claim/request for rejecting delivered items.  
**Why it exists:** A hotel may reject all or part of a delivery due to quantity, quality, wrong item, or another reason. This differs from a damage claim and needs its own reason/evidence/review semantics.  
**Relationships:** Part of Exceptions; likely linked to Visit/DeliveryRequest/Challan or another source. Exact linkage is not established.  
**Boundary:** Not automatically a stock adjustment or credit note. Review and route to the appropriate operational, inventory, or billing workflow.  
**Verify:** Categories, quantity granularity, approval requirements, and whether rejected goods are returned immediately or later.

### `Issue`
**Meaning:** Operational Issue concept listed under Exceptions, but not defined in the catalogue.  
**Why it exists:** Unknown from source.  
**Possible role (INFERENCE):** Could record an operational problem that does not fit damage or delivery rejection.  
**Agent instruction:** Do not assume it is a generic replacement for all exceptions. Inspect class and workflow before reuse.

## 5.13 Billing, invoicing and payments

### `BillableItem`
**Meaning:** Billable charge line representing an amount that should be considered for invoicing.  
**Why it exists:** Operational modules know what happened and calculate their own billable quantities/amounts; Billing receives charge items through a consistent interface.  
**Catalogue-described modes:** `PERIODIC` and `IMMEDIATE`.  
**Relationships:** Consumed by Billing to create invoice artifacts; source references should support traceability/idempotency.  
**Boundary:** Not the source of operational usage quantities. Originating domain calculates billable facts and passes a billing command through BillingApi.

### `BillingCycle`
**Meaning:** Periodic billing window for grouping billable activity into an invoice cycle.  
**Why it exists:** Some customers are billed over recurring periods rather than immediately after each event.  
**Relationships:** Periodic invoices belong to a BillingCycle and BillingPreference according to catalogue.  
**Boundary:** Not Order lifecycle or service execution period unless business rules explicitly align them.  
**Verify:** Cycle generation, date boundaries, late items, closing/reopening.

### `BillingPreference`
**Meaning:** Customer-specific billing configuration/preference.  
**Why it exists:** Customers may have different billing cadence or calculation preferences.  
**Catalogue caution:** Fixed/minimum leasing fees (`FIXED` / `WHICHEVER_IS_HIGHER`) apply only to PERIODIC cycles (`billingCycle != null`), not IMMEDIATE invoices.  
**Boundary:** Not the Agreement itself and not the source of product prices.  
**Verify:** Which preferences are contractual vs operational configuration and how conflicts with Agreement terms are resolved.

### `Invoice`
**Meaning:** Formal financial document issued to a customer for charges.  
**Why it exists:** Consolidates billable charges, applies tax/accounting rules, and becomes the financial record of what the customer owes.  
**Relationships:** Has InvoiceItem rows and InvoiceReference links; may be associated with BillingCycle for periodic billing.  
**Boundary:** Does not own upstream usage formulas, physical stock, Trip/Visit execution, or Order fulfilment. It consumes billable facts.  
**Catalogue lifecycle:** `NOT_INVOICED → DRAFT → INVOICED`, with `CANCELLED` and `PAID` also identified. Verify exact transitions.

### `InvoiceItem`
**Meaning:** Line item within an Invoice describing a billed charge.  
**Why it exists:** An invoice may contain multiple services/products/charges, each with amount and tax treatment.  
**Relationships:** Belongs to Invoice; may be derived from BillableItem or other billing inputs.  
**Boundary:** Not original Order line or operational event. Preserve source references for traceability.  
**Verify:** Whether values are immutable snapshots and how adjustments are represented.

### `InvoiceReference`
**Meaning:** Link between a billing artifact and the source record(s) from which it was generated.  
**Why it exists:** Prevents duplicate invoicing and identifies which operational charge has already been invoiced.  
**Catalogue-described role:** Source-to-invoice idempotency links.  
**Boundary:** Not the source event itself and does not replace the originating domain record.  
**Verify:** Uniqueness constraints, reference typing, and whether one source can generate multiple invoice lines/invoices.

### `AdjustmentNote`
**Meaning:** Financial adjustment document/record associated with invoicing.  
**Why it exists:** Corrects or adjusts issued financial documents while preserving accounting traceability instead of silently rewriting history.  
**Relationships:** Listed in Billing with invoices and tax artifacts.  
**Boundary:** Not an operational damage request or reconciliation finding. Those may be upstream reasons; Billing owns the financial document.  
**Verify:** Whether it maps to credit notes, debit notes, adjustment notes, or a combination.

### `Payment`
**Meaning:** Record of money received from a customer.  
**Why it exists:** Invoice records what is owed; Payment records what has actually been received.  
**Relationships:** Has PaymentAllocation records linking amounts to invoices/receivables.  
**Boundary:** Not an invoice and should not directly mutate operational inventory or Order state.  
**Verify:** Payment modes, gateway/bank references, reconciliation, refunds, unapplied balances.

### `PaymentAllocation`
**Meaning:** Allocation of a Payment amount to one or more invoices/receivables.  
**Why it exists:** One payment may settle multiple invoices, or one invoice may be settled by multiple payments.  
**Relationships:** Links Payment to its billing target, typically Invoice.  
**Boundary:** Not the payment receipt itself and not a new charge.  
**Verify:** Partial allocation, overpayment, reversals, and audit rules.

## 5.14 RFID and hardware

### `Reader`
**Meaning:** Physical RFID reader device used to observe RFID tags.  
**Why it exists:** Warehouse/operational workflows may need automated or handheld identification of tagged linen.  
**Relationships:** Part of RFID & Hardware; observations may be associated with InventoryItemTrackingMapping and reconciliation.  
**Boundary:** Hardware asset, not inventory transaction or business approval record.  
**Verify:** Reader-to-antenna configuration, DC ownership, status, device registration.

### RFID scan/read records
**Meaning:** Observations made when a reader detects RFID tags.  
**Why they exist:** Scans provide evidence of which tags were detected at a location/time/device.  
**Boundary:** A scan is an observation, not automatically a confirmed inventory movement. The business workflow decides whether it represents receipt, dispatch, reconciliation, or another event.  
**Verify:** Actual entity/model names, deduplication, reader/antenna metadata, timestamps, confidence, and job/Visit association.

### `InventoryItemTrackingMapping`
**Meaning:** Mapping between an RFID tag/identifier and the InventoryItem it represents.  
**Why it exists:** Reader observations contain tag identifiers; the application resolves them to tracked physical inventory items.  
**Relationships:** Links RFID observations with InventoryItem identity.  
**Boundary:** Does not prove movement or custody change; it establishes identity resolution.  
**Verify:** Tag replacement/reassignment history, uniqueness, damaged/retired tag handling.

## 5.15 Communication and notifications

### Communication templates
**Meaning:** Reusable message templates for WhatsApp, email, push, or other outbound channels.  
**Why they exist:** Standard messages need consistent content and controlled variable substitution.  
**Boundary:** Template is not the business event that caused the message. Order, Visit, Invoice, or another owning module remains source of business state.  
**Verify:** Versioning, language support, channel payloads, variable ownership.

### Notification/communication delivery logs
**Meaning:** Records of outbound communication attempts and delivery outcomes.  
**Why they exist:** The system needs to know whether a message was queued, sent, delivered, failed, or retried.  
**Boundary:** A delivery log is not proof the underlying business action occurred. A message saying “delivered” does not complete an Order or Visit.  
**Verify:** Retry policy, provider IDs, idempotency, retention.

### Device tokens
**Meaning:** Device registration tokens used to deliver push notifications.  
**Why they exist:** Notification service needs a destination token for a user's registered device.  
**Boundary:** Not an identity or authorization record; must be associated with the relevant user/device identity and managed securely.  
**Verify:** Whether tokens belong to internal users, customer users, or both; refresh/invalidation rules.

# 6. End-to-end workflow interpretation

These flows are conceptual guides, not proof of exact service calls or state transitions.

## 6.1 Linen Leasing delivery
1. Customer/Organisation identify the hotel/property.
2. Agreement/RentalAgreement and price/commitment records describe commercial terms.
3. LeasingOrder records customer demand and delivery items.
4. OrderFulfillment represents delivery fulfillment planning/lifecycle.
5. Inventory/CIR determines relevant leasing reservation and allocation through its own module.
6. PackingJob may prepare goods.
7. Logistics uses Trip and Visit with DeliveryRequest/product details.
8. DeliveryChallan records formal handover evidence where required.
9. Inventory and CIR are updated through their owning workflows based on confirmed execution.

Do not put all these states on LeasingOrder.

## 6.2 Linen Leasing pickup and return
1. LeasingOrder or another approved source expresses pickup intent.
2. One or more PickupFulfillment records represent pickup tranches.
3. PickupFulfillmentItem describes product/quantity detail per tranche.
4. Logistics creates a Visit and PickupRequest with ExpectedPickupItem detail.
5. Items are collected and transported to DC.
6. DCReconciliationJob linked to Visit verifies returned quantity.
7. ReconciliationFinding records discrepancies.
8. InventoryPool and CIR are updated only through approved transaction workflows using verified facts.
9. If an item is missing/damaged and a claim is needed, ItemDamageRequest follows approval.
10. Billing may create a charge only after the relevant approval and billing rules.

Pickup intent, physical collection, DC receipt, reconciliation, CIR update, and damage claim are distinct events.

## 6.3 Short-Term Rental
1. RentalOrder records the request and items.
2. OrderFulfillment represents delivery execution planning.
3. Packing and Logistics prepare/deliver goods where applicable.
4. Visit and DeliveryRequest represent physical handover.
5. Later return may be represented by PickupFulfillment tranches and Visit-level PickupRequests.
6. Returned stock is reconciled and processed through Inventory.

Do not force this flow through CIR.

## 6.4 Customer laundry
1. WashingOrder or another approved intake workflow records the request.
2. Soiled items are collected through Logistics/Visit where applicable.
3. SoiledItem/ProductSoiledItem represent soiled product quantities.
4. WashRequest represents intent to process soiled items.
5. WashFulfillmentRequest represents actual laundry execution.
6. QualityCheckJob/QualityCheckTask may verify post-wash quality.
7. Reconciliation may verify quantities associated with Visit or wash fulfillment.
8. Inventory and Billing consume verified results through their own APIs.

The exact mapping between WashingOrder, WashRequest, and WashFulfillmentRequest must be verified.

## 6.5 Damage and rejection
1. An operational discrepancy/customer report is observed.
2. ReconciliationFinding, RejectionRequest, or another source record preserves the observation/claim.
3. ItemDamageRequest may be raised where damage/loss recovery is appropriate.
4. The claim follows approval.
5. Only after approval should Inventory and Billing apply their own changes.
6. The source record remains available for audit.

Never use an unapproved claim as a direct stock or invoice mutation.

# 7. Entity-design and implementation guardrails

1. Keep master data clean: Product and Customer must not become containers for rates, stock balances, or unrelated workflow state.
2. Keep customer intent separate from execution: Order is not PackingJob, Trip, Visit, DeliveryRequest, PickupRequest, WashFulfillmentRequest, or Invoice.
3. Keep physical facility separate from business allocation: DistributionCenter is a place; InventoryPool is an allocation construct.
4. Keep CIR specific: do not apply CIR to Short-Term Rental or unrelated workflows.
5. Keep physical movement separate from customer reservation accounting. One operation may affect both, but they answer different questions.
6. Keep observation separate from mutation. RFID reads, OCR output, counts, and ReconciliationFindings are evidence, not automatically confirmed transactions.
7. Keep claims separate from settlement. ItemDamageRequest and RejectionRequest are workflows; inventory adjustments and invoices belong to their own modules.
8. Keep commercial agreement separate from actual charge. AgreementPrice describes agreed terms; BillableItem and Invoice describe charges generated from activity.
9. Use generic source references carefully. `(referenceType, referenceId)` reduces direct coupling but requires validation, type safety, and clear ownership.
10. Do not create duplicate entities to avoid legacy code. Understand existing entity, live writers/readers, and whether a focused extension is sufficient.
11. Do not infer cardinality. Validate one-to-one/one-to-many rules with business requirements and schema.
12. Do not add a column without ownership analysis. Every field must belong to the entity's business responsibility.
13. Respect module boundaries. Use owning module API; if missing, propose it.
14. Avoid broad refactors by default. Make focused changes in legacy areas that are easy to test/review.
15. Keep primary workflow methods readable; delegate detailed steps to focused methods.
16. Use meaningful domain names with clear input/output contracts.
17. Do not treat this document as proof of code behaviour. Verify classes, schema, call paths, and tests.

# 8. Open domain and architecture questions

These are not settled by the available source/context. Do not silently decide them.

## 8.1 Route
- Is TripRoute the stable Route business entity, or a trip-specific route representation?
- Where are Route manpower and resource assignments represented?
- How does Route relate to DistributionCenter, Customer, Vehicle, Trip, and Visit?
- Is a Route master entity missing?

## 8.2 Inventory quantity ownership
- Which table/entity is the authoritative physical stock ledger?
- Is InventoryPoolEvent the physical movement ledger, a business allocation event, or both?
- Which quantities are condition buckets, custody/location buckets, or availability/allocation buckets?
- How are pool balances reconciled with InventoryItem records?
- How do bulk/unserialized quantities coexist with RFID-tagged items?

## 8.3 CIR accounting
- Does InventoryReservationItem store contractual commitment, current customer-held quantity, or both?
- Exact relationship between CIR transactions and physical inventory transactions?
- Transaction types, sign convention, idempotency, source references?
- Which changes require reconciliation or approval?

## 8.4 Fulfillment cardinality
- Is one OrderFulfillment per Order a confirmed rule?
- Can one order be delivered in multiple tranches?
- If so, where are delivery fulfillment quantities tracked?
- How do OrderFulfillment and DeliveryRequest relate?

## 8.5 Reconciliation
- Is there an explicit ReconciliationAssignment entity or generic assignment mechanism?
- Is reconciliation always Visit-level, with wash fulfillment as another source?
- Can one Visit have multiple reconciliation jobs?
- What is a finding's resolution lifecycle?
- Which module applies a verified adjustment?

## 8.6 Damage pricing
- Is unitRecoveryPrice a proposed amount, agreement-derived snapshot, or approved override?
- Which agreement/price record is authoritative?
- Does ItemDamageRequest cover only damage or also loss/misuse?

## 8.7 Issue
- What does Issue represent that DamageRequest and RejectionRequest do not?
- Is it an incident, operational task, or customer complaint?
- Which workflows create it?

## 8.8 Product washability
- Is washable an intrinsic Product characteristic across service lines?
- Or does washability depend on service, process, vendor, or customer-specific handling?

## 8.9 Agreement and pricing
- Is there a standard/catalog RateCard for customers without an agreement?
- How are amendments and historical price snapshots handled?
- Are RentalAgreement and LaundryAgreement joined-table subtypes of Agreement?

## 8.10 Module dependency direction
The source diagram contains a Logistics ↔ Warehouse Jobs dependency. Confirm whether this is a genuine bidirectional workflow requirement or an accidental module cycle. Prefer clear API contracts or event/orchestration boundaries over uncontrolled circular dependencies.

# 9. Implementation cautions from the source catalogue

These are claims in the source catalogue; check the repository before changing code.

- `OrderService.java` is described as a large legacy service (~1,600 LOC). Do not duplicate Order entities to avoid touching it; isolate new orchestration behind focused services/API boundaries.
- `RentalOrder.rentalOrderStatus` is described as a legacy duplicate of `Order.status`. Do not build new state machines on the duplicate without verifying current usage.
- `RentalOrderItem.rentalCharge` is described as legacy `Double` alongside `BigDecimal unitPrice`. Prefer BigDecimal for new monetary logic.
- `PickupFulfillmentItem.inventory_item_id` is described as a legacy NOT NULL column with no live writers and one live reader. Do not relax it without production-data and migration verification.
- `InventoryReservationTransaction.reservation_id` is described as NOT NULL and central to CIR accounting. Do not repurpose CIR tables for non-CIR workflows.
- `InventoryPoolTransactionType.PICKUP` is described as physical items returning to the DC. Do not use it for missing/lost items that never physically returned.
- Fixed/minimum leasing billing preferences are described as applying only to periodic invoices, not immediate invoices.
- Legacy Logistics handlers are described as directly injecting OrderRepository. New handlers should use OrderApi rather than copying that pattern.

# 10. How an AI agent should use this context

## Before proposing a model change
1. Identify the business concept being changed.
2. Identify the owning module.
3. Read the entity definition and boundaries here.
4. Inspect actual entity/schema/migrations/repositories/live call paths.
5. Decide whether an existing entity can represent the requirement without violating its responsibility.
6. Classify the proposed data as master attribute, commercial term, customer intent, execution fact, physical observation, reservation balance, or financial artifact.
7. Identify affected module APIs and workflows.
8. Record unresolved decisions instead of guessing.

## During planning
A plan should include:
- Business requirement and affected workflow.
- Current behaviour discovered from source.
- Proposed domain/entity changes.
- Ownership justification for every new/changed field.
- Module API changes and dependency direction.
- Cardinality and lifecycle assumptions.
- Migration/backward-compatibility analysis.
- Tests for normal, partial, duplicate, failure, and reversal cases where relevant.
- Explicit developer decisions required.

## During implementation
- Implement only the approved plan.
- Keep changes within the owning module where possible.
- Call other modules through their APIs.
- Preserve auditability for quantity, reservation, and financial changes.
- Do not mutate state from observations or unapproved claims.
- Add/update lifecycle and boundary tests.
- Avoid unrelated refactors.

## During code review
Check for wrong entity ownership, duplicate sources of truth for quantities/prices, confusion between request and execution, confusion between facility and allocation, cross-module repository/entity access, direct mutation from RFID/OCR/reconciliation observations, missing audit/source references, incorrect cardinality assumptions, floating-point money, and legacy statuses/fields used as canonical models.

# 11. Important limitation and recommended next pass

This document is a detailed domain interpretation of the uploaded module/entity catalogue and Linengrass domain decisions available to the author. It does **not** prove every described entity, relationship, field, lifecycle, or API currently exists exactly as stated in the repository.

The source catalogue does not fully define every field or lifecycle for every listed entity. Where details are absent, this reference deliberately says “verify” or “open decision” rather than fabricating a schema.

For a code-accurate companion reference, a repository-aware pass should append for every entity:
- Exact class/package/table names.
- Actual fields and Java types.
- JPA relationships and cardinalities.
- Enum values and state transitions.
- Repository/service/API ownership.
- Creation and mutation call paths.
- Migration constraints and indexes.
- Tests covering each lifecycle.

That source-verification pass should enrich this domain guide, not silently overwrite the domain distinctions above.
