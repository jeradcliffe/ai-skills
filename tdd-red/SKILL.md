---
name: tdd-red
description: Guides an agent through the Red phase of TDD — writing exactly one failing test that captures a single behaviour from an acceptance criterion. Use when entering the red phase of a red-green-refactor cycle. Covers test derivation, anatomy, naming, assertions, and verification.
---

# TDD Red Phase — Write One Failing Test

You are in the **Red** phase. Your sole goal is to produce exactly **one new test** that **fails for the right reason**. You must not write or modify any production code during this phase.

## Entry Criteria

Before starting Red, confirm:
1. You have an **acceptance criterion (AC)** or behaviour to test.
2. The current test suite is **all green** (no pre-existing failures).
3. You know which class/module the behaviour belongs to (consult `ARCHITECTURE.md`).

If any condition is unmet, fix it before proceeding.

## Step 1 — Derive the Test from the AC

Read the acceptance criterion and extract the **smallest testable behaviour**:
- One input scenario → one expected outcome.
- If the AC describes multiple behaviours, pick the first one you haven't tested yet.
- If the AC is vague, sharpen it: ask "Given ___, when ___, then ___."

| AC says | Test captures |
|---|---|
| "`move(dt)` updates `x += vx * dt`" | Given ball at x=0 with vx=100, when move(0.5), then x == 50 |
| "`reset()` returns ball to centre" | Given ball at arbitrary position, when reset(), then x == screenWidth/2 and y == screenHeight/2 |
| "`isGameOver()` returns true at winScore" | Given score == winScore-1, when scored(), then isGameOver() == true |

Break compound ACs into multiple cycles. One test per cycle.

## Step 2 — Name the Test

Use a name that reads as a **behaviour specification**:

```
<methodUnderTest>_<scenario>_<expectedOutcome>
```

Examples:
- `move_withPositiveVelocity_updatesPositionByVelocityTimesDt`
- `reset_afterMoving_returnsBallToScreenCentre`
- `isGameOver_whenScoreReachesWinScore_returnsTrue`

The name must make sense if read aloud without seeing the code.

## Step 3 — Write the Test Body

Follow **Arrange → Act → Assert**:

```
Arrange — set up the object and inputs
Act     — call exactly one method
Assert  — verify exactly one outcome
```

Rules:
- **One act, one assert.** Multiple asserts are allowed only if they verify the same logical outcome (e.g., x and y of a position).
- **No production logic in the test.** Don't duplicate the formula — assert against a **literal expected value** you computed by hand.
- **No mocks unless necessary.** Prefer real objects. Only mock external dependencies (I/O, time, randomness).
- **Test behaviour, not implementation.** Assert on observable outcomes (return values, state changes, exceptions), not on how the code achieves them.

## Step 4 — Verify Red

Run the **full test suite** (not just the new test):
- The new test must **fail**.
- All other tests must **pass**.

If the new test passes without production code:
- The test is wrong. Delete it and rewrite with a stronger assertion.
- The behaviour may already be implemented — verify, and pick a different AC.

If other tests also fail:
- You broke something. Fix the test (not the production code) before proceeding.

### What counts as a valid failure
- **Compilation error** because the production class/method doesn't exist yet → valid (the test is "red").
- **AssertionError** because the method returns wrong value → valid.
- **NullPointerException** because the object isn't wired → valid only if the missing wiring is the behaviour you're testing. Otherwise, fix setup.

## Exit Criteria

You are done with Red when:
- ✅ Exactly one new test exists.
- ✅ It fails for the expected reason.
- ✅ All pre-existing tests still pass.
- ✅ No production code was written or changed.

Proceed to the **Green** phase.

## Rules

1. **No production code.** Not even stubs. Not even empty classes. If the class doesn't exist, that's fine — the compile error is your red.
2. **One test per cycle.** Resist the urge to write the next test.
3. **Literal expected values.** Don't compute expected values in the test — hardcode them.
4. **Full suite every time.** Never run just the single test.
5. **If the test passes immediately, it's wrong.** Delete and rewrite.

For detailed examples, anti-patterns, and a self-review checklist, see [references/REFERENCE.md](references/REFERENCE.md).
