# Java Coding Guardrails

These rules apply to all production code written during TDD cycles in this project.

## 1 — No Nested Classes

Every type (class, interface, record, enum) must be declared in its own top-level file. Inner or nested classes are not permitted.

**Why:** Nested classes inflate file size, complicate navigation, and make it harder to test types in isolation. Each type having its own file enforces the Single Responsibility Principle structurally.

## 2 — No Unhandled Exceptions

All checked exceptions must be caught and handled by the caller; they must not be swallowed silently. Unchecked exceptions may propagate but must be documented at the method level if they are part of the contract.

Validation belongs in setters and factory methods, not constructors.

**Why:** Swallowed exceptions make debugging production failures extremely difficult. Explicit handling communicates intent.

## 3 — Fields at the Top

All instance and static fields must be declared at the top of the class, before any constructors, methods, or inner types.

**Why:** Consistent field ordering makes the class's state immediately visible when reading the file. Scattered fields require scanning the entire class to understand what state it holds.

## 4 — Explicit Types Only

Never use `var` for local variable declarations. Always write the explicit type.

**Why:** Explicit types make code easier to read without IDE tooling, improve grep-ability, and reduce the risk of accidentally widening or narrowing types during refactors.

## 5 — Test Coverage

Unit test coverage must be at least **85%** at the line level. The minimum acceptable threshold is **80%** — builds must not pass below this.

**Why:** High coverage is a forcing function for testable design. Code that cannot be covered at 80% is often an indicator of poor separation of concerns or untestable dependencies.
