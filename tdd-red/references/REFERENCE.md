# TDD Red Phase — Reference

Detailed examples, anti-patterns, and checklists for the red phase.

---

## Good vs Bad Test Examples (Java / JUnit 5)

### Example 1 — Testing `Ball.move(dt)`

**AC:** "`move(dt)` updates `x += vx * dt`, `y += vy * dt`"

#### ✅ Good test

```java
@Test
void move_withPositiveVelocity_updatesPosition() {
    // Arrange
    Ball ball = new Ball(0, 0, 100, 200, 10, 10);  // x, y, vx, vy, w, h

    // Act
    ball.move(0.5);

    // Assert
    assertEquals(50.0, ball.getX(), 1e-9);   // 0 + 100 * 0.5
    assertEquals(100.0, ball.getY(), 1e-9);  // 0 + 200 * 0.5
}
```

Why it's good:
- Name describes the scenario and expected outcome.
- Arrange is explicit — no magic numbers hidden elsewhere.
- Act calls exactly one method.
- Assert uses hand-computed literals (50.0, 100.0), not `0 + 100 * 0.5`.
- Floating-point tolerance is specified.

#### ❌ Bad test — duplicates production logic

```java
@Test
void testMove() {
    Ball ball = new Ball(0, 0, 100, 200, 10, 10);
    ball.move(0.5);
    assertEquals(ball.getVx() * 0.5, ball.getX());  // BAD: recomputes the formula
}
```

Why it's bad:
- Assert replicates the production formula — if the formula is wrong, the test still passes.
- Name is vague ("testMove" says nothing about the scenario).

#### ❌ Bad test — tests implementation, not behaviour

```java
@Test
void move_updatesXField() {
    Ball ball = new Ball(0, 0, 100, 200, 10, 10);
    ball.move(0.5);
    // Uses reflection to read private field
    Field xField = Ball.class.getDeclaredField("x");
    xField.setAccessible(true);
    assertEquals(50.0, xField.getDouble(ball));
}
```

Why it's bad:
- Couples test to internal field names via reflection.
- If the field is renamed, the test breaks even though behaviour is unchanged.
- Use the public `getX()` method instead.

---

### Example 2 — Testing `ScoreManager.isGameOver()`

**AC:** "`isGameOver()` returns true when either score reaches `winScore`"

#### ✅ Good test — tests the boundary

```java
@Test
void isGameOver_whenPlayerReachesWinScore_returnsTrue() {
    ScoreManager sm = new ScoreManager(3);  // winScore = 3
    sm.scored(Side.PLAYER);
    sm.scored(Side.PLAYER);
    sm.scored(Side.PLAYER);

    assertTrue(sm.isGameOver());
}
```

#### ✅ Good companion test — tests just below the boundary

```java
@Test
void isGameOver_whenPlayerOneBelowWinScore_returnsFalse() {
    ScoreManager sm = new ScoreManager(3);
    sm.scored(Side.PLAYER);
    sm.scored(Side.PLAYER);

    assertFalse(sm.isGameOver());
}
```

#### ❌ Bad test — tests too much in one cycle

```java
@Test
void testGameOverAllCases() {
    ScoreManager sm = new ScoreManager(3);
    assertFalse(sm.isGameOver());
    sm.scored(Side.PLAYER);
    assertFalse(sm.isGameOver());
    sm.scored(Side.PLAYER);
    assertFalse(sm.isGameOver());
    sm.scored(Side.PLAYER);
    assertTrue(sm.isGameOver());  // only this matters
}
```

Why it's bad:
- Multiple acts and asserts — this is four tests crammed into one.
- If the first assert fails, you never learn whether the later ones would pass.
- Write separate tests for each scenario.

---

### Example 3 — Testing expected exceptions

**AC:** "`scored(null)` throws `IllegalArgumentException`"

#### ✅ Good test

```java
@Test
void scored_withNullSide_throwsIllegalArgumentException() {
    ScoreManager sm = new ScoreManager(3);

    assertThrows(IllegalArgumentException.class, () -> sm.scored(null));
}
```

#### ❌ Bad test — catches too broadly

```java
@Test
void scored_withNull_throwsException() {
    ScoreManager sm = new ScoreManager(3);
    try {
        sm.scored(null);
        fail("Expected exception");
    } catch (Exception e) {
        // passes for ANY exception — too weak
    }
}
```

---

## Common Red-Phase Mistakes

### 1. Writing production code "just to compile"
**Problem:** You create the class and stub methods so the test compiles.
**Rule:** Don't. A compilation failure IS a valid red state. The test is failing because the class doesn't exist — that's your red.

### 2. Writing multiple tests before going green
**Problem:** You get excited and write 5 tests. Now you have 5 failures and no clear target.
**Rule:** One test. Go green. Then come back for the next.

### 3. Test passes immediately
**Problem:** You wrote a test for behaviour that already exists (or the assertion is trivially true).
**Fix:** Delete the test. Pick a behaviour that doesn't exist yet, or strengthen the assertion.

### 4. Asserting on `toString()` or string representations
**Problem:** Brittle — any formatting change breaks the test.
**Fix:** Assert on structured data (field values, return types, collection contents).

### 5. Over-mocking
**Problem:** You mock the class under test, or mock simple value objects.
**Fix:** Only mock external dependencies. Use real objects for domain types.

### 6. Ignoring floating-point precision
**Problem:** `assertEquals(50.0, ball.getX())` may fail due to floating-point arithmetic.
**Fix:** Use `assertEquals(50.0, ball.getX(), 1e-9)` with a tolerance.

### 7. Shared mutable state between tests
**Problem:** Tests pass individually but fail when run together.
**Fix:** Create fresh objects in each test method (or use `@BeforeEach`). Never use static mutable fields.

---

## Edge Case Guidance

### Boundary values
Always test at boundaries, not just happy paths:
- Zero (e.g., `move(0.0)` → position unchanged)
- Negative (e.g., negative velocity → ball moves left)
- Maximum/minimum (e.g., score at winScore - 1 → not game over; at winScore → game over)

### Null inputs
If the AC doesn't mention null handling, don't test it in this cycle. Only test what the AC specifies.

### Exception paths
Test exception cases in their own dedicated red-green cycle. Don't mix exception tests with happy-path tests.

### Default/initial state
Test what an object looks like right after construction — this often catches constructor bugs.

---

## Self-Review Checklist

Before leaving Red, verify:

- [ ] **One new test** — I wrote exactly one test method, not two or five.
- [ ] **Descriptive name** — The test name reads as a sentence: `method_scenario_expectedOutcome`.
- [ ] **Arrange-Act-Assert** — The structure is clear and each section is distinct.
- [ ] **Literal expected values** — I didn't copy the production formula into my assertion.
- [ ] **No production code** — I didn't create classes, stubs, or constants to make it compile.
- [ ] **Full suite ran** — I ran all tests, not just the new one.
- [ ] **New test fails** — The failure message matches what I expected.
- [ ] **Other tests pass** — I didn't break anything else.
- [ ] **One behaviour** — The test captures one scenario, not a multi-step journey.
- [ ] **No mocks of the class under test** — I'm testing real behaviour.
