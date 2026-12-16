---
name: linengrass-engineering-guidelines
description: Apply Linengrass architecture, coding principles, and incremental migration guidelines while designing implementation plans. Must be consulted by the plan skill before proposing technical solutions, file-level changes, or implementation phases.
metadata:
  author: LinenGrass
  tags:
    - architecture
    - engineering-standards
    - implementation-design
---

# Linengrass Engineering Guidelines

## 1. Purpose

These guidelines define how AI should understand, design, and propose changes to the Linengrass codebase.

The objective is to ensure that new development gradually moves the system towards our intended architecture while maintaining consistency, minimizing unnecessary changes, and making implementations easier to test, review, and maintain.

These guidelines must be consulted whenever the `plan` skill prepares an implementation plan.

**Important:** Our current codebase has not completely transitioned to the target architecture. The AI must distinguish between our intended architecture and the architecture currently implemented in the code.

Do not assume that every existing implementation already follows these guidelines.

---

## 2. Our Architectural Direction

Our current system is a Modular Monolith.

Our long-term direction is to gradually extend this architecture towards multiple microservices.

The modules should communicate through well-defined interface APIs. This will allow us to evolve and eventually separate modules into independently deployable services without unnecessarily coupling them.

The AI must consider this architectural direction whenever designing new functionality or modifying existing functionality.

### 2.1 Architectural Layers

Our backend follows a layered architecture with the following responsibilities.

#### Controller Layer

- Entry point for all frontend-facing endpoints.
- Receives requests from frontend applications.
- Handles request-level responsibilities and invokes the appropriate service.
- Returns the response to the frontend.
- All our applications currently use a single backend system.

Controllers should primarily coordinate incoming requests and responses. They should not contain core business workflows or domain logic.

#### Service Layer

- Acts as the workflow and orchestration layer.
- Services are triggered by the Controller layer.
- Coordinate business workflows and interactions between components.
- Invoke the required Domain and Repository functionality.
- Handle the workflow required to fulfil a business operation.

The Service layer is responsible for coordinating a use case, rather than accumulating all business logic itself.

#### Repository Layer

- Responsible for database interactions.
- Services use repositories whenever they require data from the database.
- Encapsulates data access and persistence responsibilities.

Business workflows should not directly manage database access.

#### Domain Layer

- Contains core business logic.
- Encapsulates reusable business rules and domain operations.
- Can be used by multiple services and workflows.
- Should represent business concepts and behaviour rather than frontend-specific concerns.

Reusable business logic should be placed in the appropriate Domain components instead of being duplicated across different services.

### 2.2 Layer Responsibilities and Boundaries

Each layer should have a clearly defined responsibility.

The AI must consider:

- Whether functionality belongs in the Controller, Service, Repository, or Domain layer.
- Whether existing functionality can be reused, extended, or made reusable with a small safe change before proposing anything new.
- Whether a proposed dependency violates the intended layer boundaries.
- Whether the change introduces unnecessary coupling between modules.
- Whether the design supports eventual communication through interface APIs.

Do not introduce additional layers, abstractions, or architectural patterns without a concrete requirement.

### 2.3 Reuse-First, Provider Language, and Ownership

**Reuse-first three-way decision:** Before proposing any new entity/table, endpoint, lifecycle state, or shared module API, read the existing code and inspect the complete relevant lifecycle (not just the first matching entity). For each need, make and record an explicit decision:

1. **Extend existing** — the existing entity/API/contract already has an extension capability (type, discriminator, parameter, policy). Prefer this.
2. **Small change to make reusable** — no extension exists yet, but a small, safe change makes the existing capability reusable for this case and credible related cases. Prefer this over a parallel copy.
3. **Build new** — allowed only when neither works; require written proof of why extension and small reusable change fail, plus future usability considered.

Extending an existing entity/endpoint/API seam is the smallest change surface. Adding a parallel feature-specific entity, route, controller, or API is a larger long-term surface and requires gate proof. Do not read "minimize change surface" as "do not touch existing code — add a copy beside it."

**Provider-language rule:** Every method name, command DTO, and internal rule on a shared module `*Api` must speak the **provider module's** domain language, never the caller's feature name. Do not leak caller-specific calculations into a provider module or shared generator. The caller computes its own values and passes generic source/classification data.

**Ownership rules:**
- Pure logistics/transport entities own physical facts only: what moved, quantity, condition, and generic `referenceId`/`referenceItemId` links. Commercial/processing intent (service type, pricing, priority) belongs to the entity that owns that intent — UI capture location is not ownership.
- Each lifecycle state has one owning entity. An upstream `Order` keeps only its macro lifecycle (e.g., `PENDING → IN_PROGRESS → COMPLETED / CANCELLED`); downstream fulfillments/requests/jobs own their own states. Compute UI progress/badges at read time — never duplicate child state machines onto the parent.
- When a credible sibling case would require copy-pasted tables or `if (type == X)` branches across modules, model a reusable capability parameterized by traits/policy flags/config instead of hardcoding the first commercial vertical's name into shared engines. Keep future-use-case analysis basic and credible, not speculative.

---

## 3. Request, Response and Object Mapping

We use Mapper classes to construct response objects.

Controller request and response objects should not unnecessarily propagate into deeper architectural layers.

Our preferred approach:

1. Controller receives the frontend request.
2. Controller passes the required input to the Service layer.
3. Service handles the workflow.
4. When information needs to move into another layer, convert it into an appropriate business object or layer-specific object.
5. Mapper classes construct the response objects required by the Controller.

Controller-specific request and response objects should generally remain within the Controller and Service boundary.

Do not introduce frontend-specific dependencies into Domain or Repository layers.

The AI should preserve the existing mapping conventions wherever possible and avoid introducing unnecessary conversions.

---

## 4. Responsibility-Driven Code Design

We consider every file a collection of responsibilities, and every method should have a clearly defined responsibility.

### 4.1 File Responsibilities

- Every file should have a clear purpose.
- A file should contain related responsibilities rather than unrelated functionality.
- Avoid accumulating unrelated methods in an existing class simply because it is convenient.
- When adding functionality, evaluate whether it belongs in an existing file or deserves a separate component.

Do not create additional files or abstractions without a meaningful responsibility.

### 4.2 Method Responsibilities

Every method should have:

- A clearly defined responsibility.
- Well-defined input arguments.
- A predictable response or return contract.
- A meaningful name that explains what it does.

Methods should not become unnecessarily large or bulky.

A method should ideally perform one responsibility. If it is handling several distinct responsibilities, consider breaking it into smaller methods.

### 4.3 Primary Methods as Pseudocode

A primary workflow method should be easy to understand by reading it from top to bottom.

It should act almost like pseudocode, explaining the sequence of operations through meaningful method calls.

For example:

    processInventoryReservation()
        validateReservationRequest()
        fetchAvailableInventory()
        reserveInventory()
        createReservationTransaction()
        returnReservationResult()

The individual methods should contain the implementation details of their respective responsibilities.

The goal is to make the overall workflow understandable without requiring the reader to inspect every implementation detail.

---

## 5. Naming Conventions and Readability

Code should be self-explanatory wherever possible.

### Variable Naming

- Variable names must be contextual.
- Names should communicate what the variable represents in the business or technical context.
- Avoid generic names such as `data`, `obj`, `temp`, or `value` when a more meaningful name is possible.
- Prefer explicit names over unnecessarily short names.

For example:

Prefer:

    customerInventoryReservation
    availableLinenQuantity
    deliveryFulfillmentRequest

Avoid:

    data
    obj
    temp
    val

### Method Naming

- Method names should clearly explain their responsibility.
- Use meaningful action-oriented names.
- Avoid vague names that require inspecting the implementation to understand their purpose.
- The method name and its implementation should have a consistent contract.

Code should be understandable through its naming and structure, not dependent on excessive comments explaining obvious operations.

---

## 6. Incremental Architectural Evolution

This is one of the most important principles.

Our current implementation does not completely follow our intended architecture. We are gradually moving towards that architecture.

The AI must help us make progress in that direction without introducing unnecessary refactoring.

### 6.1 Do Not Force Complete Refactoring

When working on existing code:

- Do not attempt to correct every architectural violation encountered.
- Do not rewrite entire files or modules simply to make them conform to the target architecture.
- Do not introduce broad refactoring as part of an unrelated feature.
- Do not change multiple responsibilities or layers without a clear need.

### 6.2 Improve the Code Within the Scope of the Change

When modifying an existing component:

- Follow the intended architecture for the new functionality wherever practical.
- Make small improvements to the surrounding code when they are directly necessary for the change.
- Gradually move responsibilities towards their appropriate architectural layers.
- Preserve existing behaviour unless the requirement explicitly calls for a change.
- Avoid unnecessary changes to unrelated functionality.

For example:

If an existing Service contains business logic that should eventually belong in the Domain layer, do not automatically refactor the entire Service.

Instead, when implementing a related feature, consider moving the relevant business logic into an appropriate Domain component if this can be done safely within the scope of the change.

### 6.3 Minimize Change Surface

Prefer implementations that:

- Change fewer files when possible.
- Affect fewer existing workflows.
- Preserve established contracts.
- Are easier to test independently.
- Are easier for developers to review.
- Minimize regression risk.

The objective is not to achieve architectural perfection in one implementation.

The objective is to consistently move towards the intended architecture through small, controlled improvements.

---

## 7. Engineering Decision-Making During Planning

When preparing an implementation plan, the AI must use the following decision process.

1. Understand the intended architecture described in these guidelines.
2. Inspect how the relevant functionality is currently implemented — including every lifecycle-stage entity and the actual Request/Response DTOs/discriminators of existing endpoints.
3. Identify differences between the current implementation and intended architecture.
4. Apply the reuse-first three-way decision and complete the Reality & Reuse Gate before proposing any new entity, endpoint, state, or shared API.
5. Determine the appropriate layer and component for the new functionality.
6. Prefer existing approved patterns where they are appropriate.
7. Consider whether a small architectural improvement can be included within the current scope.
8. Avoid broad refactoring unless explicitly required.
9. Identify decisions that introduce significant architectural consequences.

### Decision Ownership

The AI should make routine implementation decisions independently when the guidelines and existing code provide sufficient direction.

It should seek developer approval when a decision:

- Introduces a new architectural boundary or microservice.
- Changes module ownership or responsibility.
- Changes an important shared interface or contract.
- Introduces a new entity/table, endpoint, lifecycle state, or shared module API without an existing seam extension (show the reuse proof/alternatives).
- Changes commercial/billing document boundaries, ownership, or physical custody/separation assumptions.
- Requires a significant cross-module refactoring.
- Conflicts with an established architectural decision.
- Has substantial implications for maintainability or future system evolution.

For consequential decisions, explain the alternatives, trade-offs and recommendation before seeking approval. Present these decisions upfront at the planning gate — do not leave large-blast-radius decisions for mid-implementation discovery.

Do not ask the developer to decide routine implementation details that can be resolved using these guidelines and the existing codebase.

---

## 8. Mandatory Instructions for the Plan Skill

Before producing an implementation design, the Plan skill must:

1. Read this engineering guidelines document.
2. Inspect the relevant existing code and understand its actual structure.
3. Identify the applicable architectural layers and module boundaries.
4. Determine how the proposed changes align with our intended architecture.
5. Identify any existing architectural violations relevant to the task.
6. Complete/verify the Reality & Reuse Gate: inspect every lifecycle-stage entity and existing endpoint Request/Response DTOs, record the three-way reuse decision for each need, and confirm ownership/commercial boundaries and provider-language API names.
7. Design the solution using the incremental evolution principle while extending existing seams rather than adding parallel copies.
8. Explicitly record significant architectural decisions, reuse proof, and any deviations.
9. Ensure the implementation plan minimizes unnecessary changes and regression risk.

### Engineering Design in the Plan

The generated plan must include:

- Affected modules and architectural layers.
- Responsibilities of the components being introduced or modified.
- Proposed data and object flow between layers.
- Reuse of existing Domain and Repository functionality.
- **Reuse & domain-fit proof:** reality map summary (handoffs, identification/separation, fungible vs. non-fungible, commercial/billing boundary), existing lifecycle entities and endpoint DTO seams checked, three-way reuse decisions, provider-language check, lifecycle state ownership, and capability/future-variation check.
- Request, response and Mapper considerations, where applicable.
- Relevant interfaces and module communication.
- Architectural improvements included in the change.
- Existing violations intentionally left unchanged.
- Significant decisions requiring developer approval, summarized concisely at the planning gate.

The plan must distinguish between:

- Changes necessary for the feature.
- Small architectural improvements included in the feature.
- Broader architectural improvements deliberately deferred.

**The implementation must follow the approved plan. Architectural improvements outside its scope must not be introduced opportunistically during implementation.**

---

## 9. Guiding Principle

Build towards the architecture we want, while respecting the system we have today.

Prefer clear responsibilities, well-defined contracts, reusable domain logic, meaningful names and small, reviewable changes that extend existing seams rather than adding parallel feature-specific copies.

Every implementation should leave the codebase a little closer to our intended architecture without turning every feature into a refactoring exercise.

Before adding anything new, prove why the existing entities, endpoints, and shared capabilities cannot be extended or made reusable with a small change. If a new construct is truly required, record the evidence and get approval for consequential decisions upfront.

