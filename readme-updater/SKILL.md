---
name: readme-updater
description: >
  Generates a project README.md from scratch when none exists, or updates
  specific sections of an existing README based on codebase analysis. Use when
  asked to create, update, improve, or regenerate a project README. Preserves
  user-authored content by prompting before overwriting customized sections.
allowed-tools: grep glob view edit create ask_user bash
---

# README Updater

## Entry Criteria

Before starting, verify:

1. You have access to the project root directory.
2. You know whether a `README.md` already exists (check the root).
3. If updating, you have read the existing `README.md` in full.

## Step 1 — Project Analysis

Scan the project to gather inputs for README content. Collect all available signals:

| Signal | Where to look |
|---|---|
| Project name | `package.json`, `pom.xml`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `*.sln`, `*.csproj`, repo directory name |
| Description | Manifest `description` field, `ARCHITECTURE.md` opening paragraph, existing README |
| Language / framework | Manifest files, file extensions, `Dockerfile`, CI config |
| Prerequisites | `Dockerfile` base image, CI matrix, tool-versions |
| Install steps | `Makefile`, `package.json` scripts, build tool config, `Dockerfile` |
| Run / usage commands | `scripts` in manifest, `Makefile` targets, `main` entry points, CLI `--help` |
| Configuration | `.env.example`, `config/`, CLI flags, environment variable references |
| Architecture | directory structure, layer/module organisation |
| Contributing guide | `CONTRIBUTING.md`, PR templates, CI config |
| License | `LICENSE` or `LICENSE.md` file |

Do **not** guess when a signal is absent — leave a `<!-- TODO -->` placeholder.

## Step 2 — Mode Selection

- **Generate mode** — No `README.md` exists. Start from the template in [assets/README-TEMPLATE.md](assets/README-TEMPLATE.md) and populate every section from the signals collected in Step 1.
- **Update mode** — A `README.md` already exists. Proceed to Step 3 to classify sections before making changes.

## Step 3 — Section Planning (Update Mode Only)

For each managed section, classify its **ownership**:

| Classification | Meaning | Agent action |
|---|---|---|
| **Agent-owned** | Section matches template boilerplate or was previously generated (contains `<!-- readme-updater:* -->` markers) | Update freely |
| **User-owned** | Section contains customised prose, unique formatting, or no markers | **Ask the user** before modifying |
| **Missing** | Section does not exist in the current README | Propose adding it; ask user for placement preference |

### Ownership detection heuristics

1. Presence of `<!-- readme-updater:<section> -->` HTML comment → agent-owned.
2. Section body is ≤2 lines or matches common boilerplate patterns → likely agent-owned.
3. Section contains substantial custom prose (>3 sentences of unique content) → user-owned.

When in doubt, treat it as **user-owned** and ask.

## Step 4 — Content Generation / Update

Process sections in this order:

1. **Title** — Project name as H1. Add badges row if CI, npm, crate, or license info is available.
2. **Description** — 1–3 sentence summary. Derive from manifest or architecture doc.
3. **Features** — Bullet list of key capabilities. Derive from exports, modules, or architecture doc.
4. **Getting Started**
   - *Prerequisites* — Language runtime, tools, minimum versions.
   - *Installation* — Clone + install/build commands.
   - *Usage* — Primary run command or API example.
5. **Configuration** — Table of env vars / config keys with descriptions and defaults.
6. **Architecture Overview** — Brief paragraph + link to `ARCHITECTURE.md` if present. Optionally include a small Mermaid diagram.
7. **Contributing** — Link to `CONTRIBUTING.md` or provide standard instructions (fork, branch, PR).
8. **License** — State the license name and link to `LICENSE` file.

### Rules

- Wrap each section with HTML comment markers: `<!-- readme-updater:<section-id> -->` at the start and `<!-- /readme-updater:<section-id> -->` at the end.
- Use fenced code blocks with language hints for all command examples.
- Keep the total README **under 500 lines** for readability.
- Do **not** invent features or capabilities not evident in the codebase.
- For user-owned sections: present the proposed change to the user via `ask_user` and apply only if approved.

## Step 5 — Assembly & Formatting

1. Always insert a **Table of Contents** after the description using markdown links.
2. Ensure consistent heading levels: H1 for title only, H2 for sections, H3 for subsections.
3. Add one blank line between sections.
4. Verify all relative links (to files, docs, directories) resolve correctly.
5. End the file with a single trailing newline.

## Exit Criteria

- [ ] `README.md` exists at the project root.
- [ ] All derivable sections are present and populated from real project signals.
- [ ] No fabricated information — every claim traces to a source file.
- [ ] User was asked before any user-owned content was modified.
- [ ] HTML comment markers wrap each managed section.
- [ ] Markdown renders correctly (no broken links, no orphaned markers).

---

See [references/REFERENCE.md](references/REFERENCE.md) for section templates, project-type heuristics, and edge case guidance.
