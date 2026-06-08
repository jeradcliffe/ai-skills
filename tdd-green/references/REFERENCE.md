# TDD Green Phase — Reference

Detailed examples, anti-patterns, and checklists for the green phase.

---

## Good vs Bad Green Examples (Java / JUnit 5)

### Example 1 — First test for `Ball.move(dt)`

**Failing test:**
```java
@Test
void move_withPositiveVelocity_updatesPosition() {
    Ball ball = new Ball(0, 0, 100, 200, 10, 10);
    ball.move(0.5);
    assertEquals(50.0, ball.getX(), 1e-9);
    assertEquals(100.0, ball.getY(), 1e-9);
}
```

**Failure:** `Ball` class doesn't exist → compilation error.

#### ✅ Good green — create only what's needed

```java
public class Ball {
    private double x, y, vx, vy, width, height;

    public Ball(double x, double y, double vx, double vy, double width, double height) {
        this.x = x;  this.y = y;  this.vx = vx;  this.vy = vy;
        this.width = width;  this.height = height;
    }

    public void move(double dt) {
        x += vx * dt;
        y += vy * dt;
    }

    public double getX() { return x; }
    public double getY() { return y; }
}
```

Why it's good:
- Only the constructor, `move`, `getX`, and `getY` — exactly what the test calls.
- No `reset()`, no `getRect()`, no `setVelocity()` — those have no failing test yet.
- The formula is obvious so we implement it directly rather than faking.

#### ❌ Bad green — too much code

```java
public class Ball {
    private double x, y, vx, vy, width, height;
    private final double initialX, initialY, initialVx, initialVy;

    // ... constructor saving initial state ...

    public void move(double dt) { x += vx * dt; y += vy * dt; }
    public void reset() { x = initialX; y = initialY; vx = initialVx; vy = initialVy; }
    public Rectangle2D getRect() { return new Rectangle2D(x, y, width, height); }
    public void setVelocity(double vx, double vy) { this.vx = vx; this.vy = vy; }
    public double getX() { return x; }
    public double getY() { return y; }
    public double getVx() { return vx; }
    public double getVy() { return vy; }
}
```

Why it's bad:
- `reset()`, `getRect()`, `setVelocity()`, `getVx()`, `getVy()` — none of these are demanded by any failing test.
- The `initialX/Y/Vx/Vy` fields are speculative design.
- These should each be driven by their own red test.

---

### Example 2 — Faking it legitimately

**Failing test:**
```java
@Test
void isGameOver_whenPlayerReachesWinScore_returnsTrue() {
    ScoreManager sm = new ScoreManager(3);
    sm.scored(Side.PLAYER);
    sm.scored(Side.PLAYER);
    sm.scored(Side.PLAYER);
    assertTrue(sm.isGameOver());
}
```

**This is the first test for ScoreManager.** No other tests exist yet.

#### ✅ Good green — fake it

```java
public class ScoreManager {
    private int playerScore;
    private final int winScore;

    public ScoreManager(int winScore) { this.winScore = winScore; }

    public void scored(Side side) { playerScore++; }

    public boolean isGameOver() { return playerScore >= winScore; }
}
```

Note: `scored()` always increments `playerScore` regardless of `Side`. That's fine — no test for `Side.AI` exists yet. A future red test will force the distinction.

#### ❌ Bad green — implementing untested behaviour

```java
public void scored(Side side) {
    if (side == Side.PLAYER) playerScore++;
    else if (side == Side.AI) aiScore++;
    else throw new IllegalArgumentException("Unknown side: " + side);
}
```

Why it's bad:
- The `Side.AI` branch and the exception are untested. No red test demanded them.
- Write the `Side.AI` branch when a test for it fails.

---

### Example 3 — Hardcoding is a valid green

**Failing test:**
```java
@Test
void getScores_initially_returnsBothZero() {
    ScoreManager sm = new ScoreManager(11);
    assertArrayEquals(new int[]{0, 0}, sm.getScores());
}
```

#### ✅ Valid green — hardcode

```java
public int[] getScores() {
    return new int[]{0, 0};
}
```

This is a valid green. It literally returns `{0, 0}`. A future test that calls `scored()` then `getScores()` will force the real implementation.

---

## Common Green-Phase Mistakes

### 1. Gold-plating
**Problem:** Adding error handling, validation, or optional features that no test requires.
**Rule:** If no test fails without it, don't write it.

### 2. Premature abstraction
**Problem:** Creating interfaces, abstract classes, or strategy patterns before the second implementation exists.
**Rule:** Abstractions are introduced during Refactor when duplication is visible, not during Green.

### 3. Speculative generality
**Problem:** Adding parameters, configuration, or extensibility points "in case we need them."
**Rule:** YAGNI — You Aren't Gonna Need It. The next red test will tell you what's needed.

### 4. Refactoring during green
**Problem:** Renaming variables, extracting methods, or reorganising while making the test pass.
**Rule:** Get to green first, then refactor in the next phase. Mixing makes it hard to know what broke if tests fail.

### 5. Changing multiple files unnecessarily
**Problem:** The test requires one new class but you create three (class + interface + factory).
**Rule:** Create only what the test exercises. If the test doesn't call the interface, don't create it.

### 6. Ignoring a simpler solution
**Problem:** Writing a complex algorithm when `return 42;` would make the test pass.
**Rule:** Start simple. Complexity is added when tests demand it, not when you predict it.

---

## The Fake-It Ladder

Use this decision tree to choose your green strategy:

```
Is the real implementation trivially obvious (1-2 lines)?
  YES → Write the obvious implementation
  NO  → Can a hardcoded value make the test pass?
    YES → Hardcode it (fake it)
    NO  → Write the simplest possible logic that passes
```

You'll climb the ladder naturally:
1. **One test** → hardcode `return 50.0;`
2. **Two tests with different expected values** → replace constant with formula
3. **Three+ tests covering edge cases** → generalize into the real algorithm

---

## Self-Review Checklist

Before leaving Green, verify:

- [ ] **Test passes** — The previously failing test is now green.
- [ ] **All tests pass** — Full suite, no regressions.
- [ ] **Minimum code** — I can't delete any line and still have all tests pass.
- [ ] **No new tests** — I didn't write any tests during this phase.
- [ ] **No refactoring** — Code may be ugly, that's okay for now.
- [ ] **No untested branches** — Every `if/else`, every branch in my code is exercised by a test.
- [ ] **No speculative code** — I didn't add anything "for later."
- [ ] **Fake-it considered** — If I wrote more than a trivial amount of code, I asked myself "could I have faked it?"
