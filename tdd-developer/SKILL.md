---
name: tdd-developer
description: Drives TDD implementation from PLAN.md using strict red-green-refactor cycles. Use this skill when the user is ready to start writing code from a plan, says "begin development", "start implementing", "let's code", "start TDD", or "implement the plan". Also invoke for /tdd-developer. Works autonomously within a story and pauses between stories for review. Scoped to Java 21 / JUnit 5 with Maven or Gradle.
---

# TDD Developer Workflow

## Triggers

- "begin development"
- "start implementing"
- "let's code"
- "start TDD"
- "implement the plan"
- `/tdd-developer`

---

## Prerequisites

Check in order. If any fail, stop and run the indicated skill first.

**P-1 — Plan check**
Does `PLAN.md` exist in the project root?
- ✅ Yes → continue.
- ❌ No → *"No PLAN.md found. Running the planning workflow first."* Invoke `/tdd-plan` and stop.

**P-2 — Architecture check**
Does `ARCHITECTURE.md` exist?
- ✅ Yes → continue.
- ❌ No → *"No ARCHITECTURE.md found. Running the architecture workflow first."* Invoke `/architecture` and stop.

**P-3 — Build tool detection**
- `pom.xml` present → build command: `mvn test -q`
- `build.gradle` or `build.gradle.kts` present → build command: `./gradlew test -q`
- Neither → ask the user before continuing.

**P-4 — Green baseline**
Run the full test suite. All tests must pass before starting.
- ✅ All green → continue to Startup.
- ❌ Failures exist → stop. Report which tests fail and ask how to proceed. Never start a TDD cycle on a red baseline.

---

## Startup

**S-1** — Read `PLAN.md` and `ARCHITECTURE.md` in full.

**S-2** — Find the **next unimplemented story**: first story with at least one unchecked (`- [ ]`) AC.

**S-3** — Announce:
```
Starting: <Story name>
Acceptance criteria:
  AC1: <text>
  AC2: <text>
  ...
```

Then begin the execution loop at AC1.

---

## Execution Loop — One AC at a Time

Complete every step for AC N before touching AC N+1. Never write tests or production code for a future AC.

Repeat steps 1–4 for each unchecked AC in the current story.

---

### Step 1 — RED

Read [tdd-red](../tdd-red/SKILL.md) before this step for detailed guidance on writing a failing test.

1.1 Write **exactly one** new failing test for the current AC.
1.2 Do **not** write or modify any production code.
1.3 Run the full test suite.
1.4 Produce the **🔴 RED GATE** — required before advancing:

```
🔴 RED GATE
Story / AC  : <story name> / AC<N>
Test name   : <exact test method name>
Failure     : <exact failure message from test output>
Suite       : <X> passing, 1 failing
```

- Test passes immediately → delete it, rewrite with a stronger assertion.
- Pre-existing test also fails → fix test setup only (no production code) and re-run.

---

### Step 2 — GREEN

Read [tdd-green](../tdd-green/SKILL.md) before this step for guidance on minimum implementation.

2.1 Write the **minimum** production code to make the failing test pass.
2.2 Do **not** write new tests.
2.3 Do **not** add code for any future AC.
2.4 Run the full test suite.
2.5 Produce the **🟢 GREEN GATE** — required before advancing:

```
🟢 GREEN GATE
Suite: <X> passing, 0 failing
```

---

### Step 3 — REFACTOR

Read [tdd-refactor](../tdd-refactor/SKILL.md) before this step for safe refactoring patterns.

3.1 Ask: is there duplication, an unclear name, or a method doing too much? If no → skip to 3.3.
3.2 Apply **one** refactoring, run the full suite, verify green. Repeat per improvement.
3.3 Produce the **🔵 REFACTOR GATE** — required before advancing:

```
🔵 REFACTOR GATE
Changes : <description of each refactoring, or "none — skipped">
Suite   : <X> passing, 0 failing
```

---

### Step 4 — COMMIT

4.1 Stage only files changed in this cycle.
4.2 Commit:
```
git commit -m "test(<scope>): <what the AC verifies>"
```
4.3 Mark the AC complete in `PLAN.md`: `- [ ]` → `- [x]`.

> One commit per AC. Never bundle multiple ACs into a single commit.

---

## Between Stories — Pause for Review

After all ACs in a story are done, print the story summary and **stop**:

```
✅ Story complete: <story name>
ACs implemented : AC1, AC2, ...
Files modified  : <list>
Tests added     : <N new> / <X total> passing
```

Do not begin the next story until the user explicitly continues.

---

## Configurable Pause Mode

If the user says **"pause between cycles"** or **"step mode"**, also stop after each 🔵 REFACTOR GATE and wait for explicit "continue" before the next AC.

---

## Java Conventions

- Domain-layer tests must be headless (no I/O, no frameworks).
- Use JUnit 5 (`org.junit.jupiter.api`).
- Use `record` types where `ARCHITECTURE.md` specifies them.
- Use `sealed` interfaces where `ARCHITECTURE.md` specifies them.
- Follow project coding rules in [rules/coding-guardrails.md](rules/coding-guardrails.md).

---

## Non-Negotiable Rules

1. Never skip red — every production code change needs a failing test first.
2. One failing test at a time — AC N+1's test cannot exist while AC N is in progress.
3. Never advance past a gate without producing its required output block.
4. If a test passes immediately, it is wrong — delete and rewrite.
5. Do not modify `PLAN.md` except to check off completed ACs.
6. Do not modify `ARCHITECTURE.md`.
7. Do not add dependencies without explicit user approval.
8. Full suite at every gate — never run only the single new test.
