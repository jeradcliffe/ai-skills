# README Updater — Reference Guide

## Section Templates

### Title + Badges

```markdown
# Project Name

[![CI](https://github.com/owner/repo/actions/workflows/ci.yml/badge.svg)](https://github.com/owner/repo/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
```

Badge sources: CI status (GitHub Actions, GitLab CI), package registry (npm, crates.io, PyPI), license.

### Description

```markdown
A brief, factual summary of what the project does and who it's for.
Derived from the manifest `description` field or `ARCHITECTURE.md` opening paragraph.
```

Keep to 1–3 sentences. Do not use marketing language.

### Features

```markdown
## Features

- **Feature A** — One-line explanation derived from code
- **Feature B** — One-line explanation derived from code
```

Only list features that are evidenced by actual code, tests, or documentation.

### Getting Started

```markdown
## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) >= 18
- npm >= 9

### Installation

\```bash
git clone https://github.com/owner/repo.git
cd repo
npm install
\```

### Usage

\```bash
npm start
\```
```

Adapt commands to the detected ecosystem. Never hardcode versions you cannot verify.

### Configuration

```markdown
## Configuration

| Variable | Description | Default |
|---|---|---|
| `PORT` | Server listen port | `3000` |
| `DATABASE_URL` | PostgreSQL connection string | — |
```

Derive from `.env.example`, config files, or documented CLI flags.

### Architecture Overview

```markdown
## Architecture

Brief summary of the project's structure and design.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full design document.
```

If `ARCHITECTURE.md` exists, summarise in 2–3 sentences and link. Otherwise, describe the top-level directory layout.

### Contributing

```markdown
## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -am 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.
```

If `CONTRIBUTING.md` exists, link to it. Otherwise provide the standard fork-branch-PR flow.

### License

```markdown
## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
```

Read the actual `LICENSE` file to determine the license name. Do not assume MIT.

---

## Project-Type Detection Heuristics

Use these signals to detect the project ecosystem:

| File / Pattern | Ecosystem | Install command | Run command |
|---|---|---|---|
| `package.json` | Node.js | `npm install` | `npm start` or `npm run dev` |
| `pom.xml` | Java (Maven) | `mvn install` | `mvn exec:java` or `mvn spring-boot:run` |
| `build.gradle` / `build.gradle.kts` | Java (Gradle) | `./gradlew build` | `./gradlew run` or `./gradlew bootRun` |
| `Cargo.toml` | Rust | `cargo build` | `cargo run` |
| `pyproject.toml` / `setup.py` | Python | `pip install -e .` | `python -m <module>` |
| `go.mod` | Go | `go build ./...` | `go run .` |
| `*.sln` / `*.csproj` | .NET | `dotnet restore` | `dotnet run` |
| `Gemfile` | Ruby | `bundle install` | `bundle exec <cmd>` |
| `Makefile` (standalone) | Generic | `make` | `make run` |
| `Dockerfile` | Container | `docker build -t name .` | `docker run name` |

When multiple manifests exist (e.g., `package.json` + `Dockerfile`), prefer the language-specific manifest for install/usage and mention Docker as an alternative.

---

## Ownership Classification Examples

### Agent-owned (safe to update)

```markdown
<!-- readme-updater:prerequisites -->
## Prerequisites

- Node.js >= 18
<!-- /readme-updater:prerequisites -->
```

Markers present → agent generated this. Update freely.

### User-owned (ask before modifying)

```markdown
## About This Project

We built this tool because our team needed a faster way to process
satellite imagery. After evaluating several approaches, we chose Rust
for its performance characteristics and memory safety guarantees.

The project grew out of a hackathon in 2024 and has since been adopted
by three research groups at the university.
```

No markers, substantial custom prose → user-owned. Ask before touching.

### Mixed content

```markdown
<!-- readme-updater:getting-started -->
## Getting Started

Our team uses this in a Docker-based workflow. See the internal wiki for
VPN setup instructions.

### Installation

\```bash
npm install
\```
<!-- /readme-updater:getting-started -->
```

Markers present but contains custom prose ("Our team uses..."). Preserve the custom paragraph, update only the derived install commands. Ask if unsure.

---

## Edge Cases

### Monorepos / Workspaces

- Check for `workspaces` in `package.json`, `<modules>` in `pom.xml`, or `[workspace]` in `Cargo.toml`.
- Generate a root README with an overview and links to package-level READMEs.
- List packages/modules in a table with brief descriptions.

### No Build System

- If no manifest or build file exists, fall back to describing the directory structure.
- Omit the Installation section or state "No build step required."

### Multiple Languages

- List all languages in Prerequisites.
- Provide install/run commands for the primary language (most code by file count).
- Mention secondary languages in a "Tech Stack" subsection.

### Pre-existing README with Non-standard Structure

- Do **not** reorder existing sections the user has arranged deliberately.
- Add missing managed sections at the end, grouped together.
- Ask the user if they want the agent to reorganise the full structure.

### Empty or Stub README

- If the README is ≤5 lines (e.g., just a title), treat it as Generate mode.
- Preserve the existing title if present.
