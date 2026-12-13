# Coding Standards

This document defines the architectural boundaries, layered responsibilities, and naming conventions for this repository.

---

## 1. Modular Architecture & Boundaries

- **Module Isolation:** The codebase is organized into distinct modules that communicate exclusively through explicit API interfaces.
- **Scoped Changes:** Keep changes confined to the single target module or component required by the task.
- **Cross-Module Rule:** Do **not** modify other modules unless the task explicitly requires an interface or cross-module change.

---

## 2. Layered Structure & Single Responsibility

Each module follows a layered architecture where every file has a single, well-defined responsibility:

| Layer | Responsibility |
| :--- | :--- |
| **Controller** | Handles incoming requests, input validation, and response formatting. Delegates business execution to the Service layer. |
| **Service** | Orchestrates business workflows, transactions, and cross-component coordination. |
| **Domain** | Encapsulates core business entities, domain logic, invariants, and value objects. |
| **Repository** | Manages data persistence, queries, and external storage access. |

- Keep files focused on a single responsibility.
- Avoid leaking layer concerns (e.g., database queries in controllers, HTTP concerns in domain/repository layers).

---

## 3. Naming & Existing Code Conventions

- **Respect Existing Code:** Do not rename existing methods, functions, or variables in the current module unless they clearly violate these coding standards.
- **Internal Consistency:** Any modified or added code in the target module must adhere to these conventions.
