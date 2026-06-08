---
name: tdd-green
description: Guides an agent through the Green phase of TDD — writing the minimum production code to make a single failing test pass. Use after the Red phase confirms exactly one failing test. Covers minimal implementation strategy, what "minimum" means, and verification.
---

# TDD Green Phase — Make the Failing Test Pass

You are in the **Green** phase. Your sole goal is to write the **minimum production code** that makes the currently failing test pass. Nothing more.

## Entry Criteria

Before starting Green, confirm:
1. Exactly **one test is failing** (your red test from the previous phase).
2. All other tests are **passing**.
3. You understand **why** the test fails (missing class, wrong return value, unimplemented method, etc.).

If multiple tests are failing, go back to Red and fix the situation first.

## Step 1 — Identify What's Missing

Read the failure output and categorise it:

| Failure type | What to write |
|---|---|
| Compilation error — class doesn't exist | Create the class with only the constructor and method the test calls |
| Compilation error — method doesn't exist | Add the method signature with the simplest possible body |
| AssertionError — wrong return value | Change the method body to return the expected value |
| NullPointerException — object not wired | Add the minimal wiring (field, constructor param) |

Do **not** look ahead at future tests or acceptance criteria. Solve only the current failure.

## Step 2 — Write the Minimum Code

"Minimum" means:
- If a hardcoded return value makes the test pass, **hardcode it**. A future test will force generalisation.
- If the test requires a simple formula, implement that formula — but nothing beyond it.
- If the test requires a new class, create it with **only the fields and methods the test exercises**.
- Do not add methods, parameters, or branches that no test currently requires.

### The "fake it" progression

In strict TDD, the green implementations evolve:
1. **Fake it** — return a constant: `return 50.0;`
2. **Obvious implementation** — if the real code is trivially simple, write it: `return x + vx * dt;`
3. **Triangulate** — when you have two tests requiring different values, replace the constant with real logic.

Use the simplest level that makes the test pass. If you can fake it, fake it. The next red test will push you toward the real implementation.

## Step 3 — Verify Green

Run the **full test suite** (not just the previously failing test):
- The previously failing test must now **pass**.
- All other tests must still **pass**.

If the new code breaks other tests:
- You over-changed something. Revert and try a smaller change.
- Check that you didn't alter shared state or change method signatures that other tests depend on.

If the failing test still fails:
- Read the error carefully. You may have addressed the wrong failure.
- Adjust your production code — stay minimal.

## Exit Criteria

You are done with Green when:
- ✅ The previously failing test now passes.
- ✅ All other tests still pass.
- ✅ You wrote the minimum code required — nothing extra.
- ✅ No new test was written during this phase.

Proceed to the **Refactor** phase.

## Rules

1. **Minimum means minimum.** If you're writing code "because we'll need it later," stop. That's the next red test's job.
2. **No new tests.** Green is for production code only. Testing resumes in the next Red phase.
3. **No refactoring yet.** Ugly code is fine. Duplication is fine. Clean-up happens in the Refactor phase.
4. **No new features.** Don't add error handling, logging, or validation that no test demands.
5. **Full suite every time.** Run all tests, not just the one you're fixing.
6. **If you can fake it, fake it.** Hardcoded values are a legitimate green strategy.

For detailed examples, anti-patterns, and a self-review checklist, see [references/REFERENCE.md](references/REFERENCE.md).
