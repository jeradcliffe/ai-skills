---
name: mermaid-class-diagram
description: Parses ARCHITECTURE.md and appends a Mermaid class diagram under a "Class Diagram" heading at the end of the file. Use after architecture design is complete.
---

# Mermaid Class Diagram Skill

Read `ARCHITECTURE.md` in the current working directory, extract its components, entities, and relationships, then append a Mermaid `classDiagram` block to the end of the file under the heading `## Class Diagram`.

For full Mermaid syntax details, refer to [references/REFERENCE.md](references/REFERENCE.md).

## Steps

1. Read `ARCHITECTURE.md` in full.
2. Read `references/REFERENCE.md` for Mermaid syntax guidance.
3. Identify all major components, services, data models, and interfaces described.
4. Map each to a Mermaid class with relevant attributes and methods derived from the architecture description.
5. Add relationships between classes based on described interactions (inheritance, composition, aggregation, association, dependency).
6. Append the diagram to the file — do **not** replace any existing content.

## Output Format

Append exactly this structure at the end of `ARCHITECTURE.md`:

~~~
## Class Diagram

```mermaid
classDiagram
    %% classes here
```
~~~

## Tips

- Use `<<Interface>>`, `<<Service>>`, `<<Abstract>>`, `<<Enumeration>>` annotations where appropriate.
- Set `direction LR` for wide architectures with many components.
- Use cardinality labels (e.g. `"1" --> "0..*"`) on associations to capture multiplicity from the data model section.
- Prefer composition (`*--`) for owned lifecycles, aggregation (`o--`) for shared references.
