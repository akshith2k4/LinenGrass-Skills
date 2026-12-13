# Coding Standards

This document defines the architectural boundaries, internal conventions, and refactoring guidelines for working in this repository.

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
- **Planning Check:** Before implementing changes, verify during planning that the target module and any files you touch align with these internal conventions.

---

## 4. Blast Radius & Incremental Refactoring

When you encounter existing code in the target module that does not follow these standards, evaluate the **blast radius** (the scope and risk of the cleanup) before making changes:

- **Small Blast Radius:** Low-risk, localized cleanups within the immediate code you are modifying can be applied directly as part of the task.
- **Large Blast Radius:** Do not silently perform a sweeping refactor. Instead, surface the issue during planning and present the user with **2–3 scoped options** so they can choose based on available bandwidth:

  1. **Minor (Minimal Scope):** Change only what is strictly required for the current task; leave surrounding legacy code untouched.
  2. **Medium (Incremental Alignment):** Apply targeted standards fixes to the touched area without a full module rewrite. *(Often the practical default when bandwidth is limited.)*
  3. **Full (Complete Cleanup):** Refactor the entire module to bring it into full compliance with these standards.

### Progressive Improvement Principle

Because teams rarely have bandwidth for full rewrites on every task, favor **small or medium incremental improvements**. Over successive changes, existing modules will steadily converge toward full standards compliance without introducing unnecessary risk or delivery delays.

