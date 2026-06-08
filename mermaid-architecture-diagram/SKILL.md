---
name: mermaid-architecture-diagram
description: Appends a Mermaid architecture diagram to a target markdown file under an "Architecture Diagram" heading. Use when asked to visualize infrastructure, cloud deployments, CI/CD pipelines, or service/resource topology.
license: MIT
---

# Mermaid Architecture Diagram Skill

Read the target file (default: `ARCHITECTURE.md`) in the current working directory. Extract the services, infrastructure components, and their relationships, then append a Mermaid `architecture-beta` block under the heading `## Architecture Diagram`.

For full Mermaid syntax details, refer to [references/REFERENCE.md](references/REFERENCE.md).

## Steps

1. Read the target file in full.
2. Read `references/REFERENCE.md` for Mermaid syntax guidance.
3. Identify all services, resources, and logical groupings (e.g. VPCs, regions, tiers).
4. Map each to a Mermaid service or group with an appropriate icon and label.
5. Connect services with directed edges that reflect the data/traffic flow described.
6. Append the diagram to the file — do **not** replace any existing content.

## Output Format

Append exactly this structure at the end of the target file:

~~~
## Architecture Diagram

```mermaid
architecture-beta
    %% groups, services, edges here
```
~~~

## Tips

- Use `group` to represent logical boundaries: cloud regions, VPCs, tiers (frontend/backend/data).
- Nest groups with `in` to show sub-environments (e.g. a subnet inside a VPC).
- Pick icons from the built-in set: `cloud`, `database`, `disk`, `internet`, `server`. For others, note that iconify.design icons require a registered icon pack.
- Control edge exit/entry sides with `L|R|T|B` (e.g. `db:R --> L:server`) to avoid crossing lines.
- Use `{group}` modifier on a service when drawing an edge that should visually exit its parent group.
- Use `junction` when a single node fans out to multiple services.
