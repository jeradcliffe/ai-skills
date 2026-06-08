---
name: mermaid-sequence-diagram
description: Appends a Mermaid sequence diagram to a target markdown file under a "Sequence Diagram" heading. Use when asked to visualize a flow, interaction, API call chain, or message exchange between components.
license: MIT
---

# Mermaid Sequence Diagram Skill

Read the target file (default: `ARCHITECTURE.md`) in the current working directory. Extract the runtime interactions, API flows, and message exchanges between components, then append a Mermaid `sequenceDiagram` block under the heading `## Sequence Diagram`.

For full Mermaid syntax details, refer to [references/REFERENCE.md](references/REFERENCE.md).

## Steps

1. Read the target file in full.
2. Read `references/REFERENCE.md` for Mermaid syntax guidance.
3. Identify actors/participants and the key flows described (e.g. auth flow, request lifecycle, event chains).
4. If multiple distinct flows exist, create one diagram per flow with a descriptive sub-heading.
5. Append the diagram(s) to the file — do **not** replace any existing content.

## Output Format

Append exactly this structure at the end of the target file:

~~~
## Sequence Diagram

### <Flow Name>

```mermaid
sequenceDiagram
    %% participants and messages here
```
~~~

## Tips

- Declare participants explicitly at the top to control ordering.
- Use `actor` for humans/end-users, `participant` for systems/services.
- Use `+`/`-` activation suffixes (`A->>+B:` / `B-->>-A:`) to show when a service is actively processing.
- Use `alt`/`else` for conditional branches, `loop` for polling or retries, `par` for concurrent calls.
- Use `critical`/`option` for error handling paths.
- Use `rect rgb(...)` to visually group related steps (e.g. highlight the auth phase).
- Avoid the word `end` as a bare participant name — wrap it: `(end)`.
