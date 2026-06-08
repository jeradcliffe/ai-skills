---
name: tdd-refactor
description: Guides an agent through the Refactor phase of TDD — improving code structure without changing behaviour while all tests remain green. Use after the Green phase confirms all tests pass. Covers when to refactor, safe patterns, and verification.
---

# TDD Refactor Phase — Clean Up Without Changing Behaviour

You are in the **Refactor** phase. Your sole goal is to improve the structure, clarity, and design of the code **without changing any observable behaviour**. All tests must remain green throughout.

## Entry Criteria

Before starting Refactor, confirm:
1. **All tests pass** (you just completed Green).
2. You have not added any new functionality.
3. You can articulate what's messy — if nothing is, skip this phase.

It is **valid to skip Refactor** if the code is already clean after Green. Don't refactor for the sake of refactoring.

## Step 1 — Decide Whether to Refactor

Ask yourself:
- Is there **duplication** I can eliminate?
- Are there **unclear names** (variables, methods, classes)?
- Is any method **doing too much** (more than one responsibility)?
- Is the code **hard to read** for the next developer?
- Are there **magic numbers** that should be named constants?

If the answer is "no" to all of these, **skip to Exit Criteria** and move on to the next Red phase.

## Step 2 — Pick One Refactoring

Do **one refactoring at a time**. Do not combine multiple changes into a single step.

Safe refactoring patterns (pick one per pass):

| Pattern | When to use |
|---|---|
| **Rename** | Variable, method, or class name doesn't convey intent |
| **Extract method** | A block of code inside a method has a distinct purpose |
| **Inline method** | A method adds indirection without adding clarity |
| **Extract constant** | A magic number or string literal appears in code |
| **Move method** | A method is in the wrong class (uses another class's data more than its own) |
| **Introduce parameter** | A method uses a hardcoded value that should be configurable |
| **Remove duplication** | Two code blocks are identical or nearly identical |
| **Simplify conditional** | A complex `if/else` chain can be replaced with a cleaner construct |

## Step 3 — Apply the Refactoring

Make the change. Then **immediately** run the full test suite.

- If all tests pass → the refactoring is safe. Continue to Step 4.
- If any test fails → **revert the change**. The refactoring was not behaviour-preserving. Either:
  - Try a smaller step, or
  - Skip this refactoring — the design may not be ready for it yet.

## Step 4 — Repeat or Exit

After one successful refactoring:
- If more improvements are obvious, go back to Step 2.
- If the code is clean enough, proceed to Exit Criteria.

Keep refactoring passes **short**. Two or three small changes is typical. Don't spend more time refactoring than you spent on Red + Green combined.

## Exit Criteria

You are done with Refactor when:
- ✅ All tests still pass.
- ✅ No behaviour was changed (same inputs → same outputs).
- ✅ The code is cleaner than before (or was already clean — skip is valid).
- ✅ Each refactoring step was individually verified with a full test run.

**Commit**, then proceed to the next **Red** phase.

## Rules

1. **No new behaviour.** If you're adding a feature, you're in the wrong phase.
2. **No new tests.** If you need a new test, that's a Red phase concern.
3. **Tests must stay green continuously.** If a refactoring breaks a test, revert immediately.
4. **One change at a time.** Apply one pattern, run tests, then consider the next.
5. **Don't refactor what you don't own.** Only touch code related to the current story.
6. **Skipping is okay.** Not every Green needs a Refactor. Don't force it.

For detailed examples, code smell catalogue, and a self-review checklist, see [references/REFERENCE.md](references/REFERENCE.md).
