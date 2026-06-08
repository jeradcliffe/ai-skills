---
name: architecture
description: Creates or updates ARCHITECTURE.md by analysing the codebase and defining the domain model, component structure, API contracts, and key design decisions. Invoke this skill whenever the user wants to document, capture, map out, describe, record, visualize, or understand how a system is structured — whether they say "design the architecture", "capture the architecture of these APIs", "document how these services connect", "map out the components", "describe the system structure", "what does this codebase look like?", or "I need an ARCHITECTURE.md". Trigger even when the word "architecture" is absent — any request to produce a structured technical overview of an existing or planned system qualifies. Also triggers automatically when another skill detects ARCHITECTURE.md is missing.
---

# Architecture Workflow

## Triggers

Trigger on **intent to document or understand system structure** — not specific phrases. The verb matters more than the exact wording.

Action verbs that qualify: design, create, capture, document, map out, describe, record, define, visualize, understand, explore, diagram.

Combined with nouns like: architecture, structure, components, domain model, system design, APIs, services, data model.

Trigger even when "architecture" isn't used — any request to understand and document how a system is structured qualifies. Examples:

- "help me capture the architecture of these APIs"
- "document the system structure"
- "map out the components"
- "what does this service look like?"
- "describe how the data flows"
- "I need an ARCHITECTURE.md"
- `/architecture`

---

## Prerequisites

Do requirements, user stories, or a problem description exist (in the conversation or in a file)?
- ✅ Yes → continue to Step 1.
- ❌ No → ask: *"Please describe what you want to build — what it does, who uses it, and any key constraints."*

---

## Steps

**Step 1 — Understand the system**

Read all available requirements. Extract:
- Core purpose and primary inputs/outputs.
- Key constraints (stateless, no I/O, real-time, distributed, etc.).
- System type — this determines which sections and diagrams are relevant:
  - **Domain library** — pure logic, no I/O, no runtime.
  - **Backend service** — HTTP API, background worker, or similar.
  - **Frontend application** — UI rendered in browser or native shell.
  - **Data pipeline** — batch or streaming ETL.
  - **Distributed system** — multiple services communicating over a network.

---

**Step 2 — Identify components and types**

List every major component, module, or type implied by the requirements. For each, decide its nature:
- **Value object / record** — immutable, defined by its data.
- **Entity / class** — stateful or behaviour-rich.
- **Interface / protocol** — defines a contract, extended by multiple implementations.
- **Service / module** — groups related operations.

Note relationships: owns, uses, extends, depends on.

---

**Step 3 — Define the public API or contracts**

For each service or non-trivial component, specify:
- What operations it exposes (method or endpoint names, parameters, return types).
- What it is responsible for and what it delegates.
- Any invariants or business rules it enforces.

Use plain descriptions or pseudocode — avoid language-specific syntax.

---

**Step 4 — Define processing or calculation rules**

If the system involves computation or a multi-step algorithm, write the authoritative rule set in pseudocode or a table. This becomes the reference for both implementation and tests.

---

**Step 5 — Define the source layout**

Describe the directory structure. Keep it technology-neutral unless the language or framework imposes a specific layout.

---

**Step 6 — Draft ARCHITECTURE.md**

Write `ARCHITECTURE.md` to the project root. Include only sections relevant to the system type:

| Section | Required for |
|---|---|
| **Overview** | All types |
| **Components / Domain Types** | All types |
| **Public API / Contracts** | Backend service, domain library |
| **Processing / Calculation Rules** | Domain library, data pipeline |
| **Service Topology** | Distributed system, backend service |
| **Key Flows** | Backend service, distributed system, frontend |
| **Source Layout** | All types |

---

**Step 7 — Add diagrams**

After writing prose, add Mermaid diagrams using the appropriate sibling skills:

| Diagram | Skill | When to use |
|---|---|---|
| Class / domain model | [mermaid-class-diagram](../mermaid-class-diagram/SKILL.md) | System has types, entities, or domain objects with relationships |
| Service / infrastructure topology | [mermaid-architecture-diagram](../mermaid-architecture-diagram/SKILL.md) | System has multiple services or infrastructure components |
| Runtime flow or interaction | [mermaid-sequence-diagram](../mermaid-sequence-diagram/SKILL.md) | There is a meaningful call chain or request lifecycle |

- Domain library → class diagram almost always appropriate.
- Distributed system → architecture + sequence diagrams.
- Backend service → sequence for key flows; class if rich domain model.

Only invoke diagrams that add genuine value.

---

**Step 8 — Review with the user**

Present the completed `ARCHITECTURE.md` and ask:
> "Does this architecture match your intent? Any components, contracts, rules, or diagrams to adjust?"

---

**Step 9 — Finalise**

Incorporate feedback and save the final `ARCHITECTURE.md`. Tell the user what they can do next without prescribing a specific next step.
