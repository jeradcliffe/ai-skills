# TDD Refactor Phase — Reference

Detailed examples, code smell catalogue, and checklists for the refactor phase.

---

## Refactoring Examples (Java / JUnit 5 Context)

### Example 1 — Extract constant from magic number

**Before (after Green):**
```java
public class ScoreManager {
    public boolean isGameOver() {
        return playerScore >= 11 || aiScore >= 11;
    }
}
```

**After refactoring:**
```java
public class ScoreManager {
    private final int winScore;

    public ScoreManager(int winScore) {
        this.winScore = winScore;
    }

    public boolean isGameOver() {
        return playerScore >= winScore || aiScore >= winScore;
    }
}
```

Why: The magic number `11` was duplicated and unclear. Extracting it to a constructor parameter makes intent obvious and the class configurable.

**Caution:** This changes the constructor signature. Ensure all tests still compile and pass. If a test was using the old no-arg constructor, update the test to pass `11` — that's a test-support change, not a new test.

---

### Example 2 — Rename for clarity

**Before:**
```java
public void r() {
    x = sw / 2;
    y = sh / 2;
    vx = ivx;
    vy = ivy;
}
```

**After:**
```java
public void reset() {
    x = screenWidth / 2;
    y = screenHeight / 2;
    vx = initialVx;
    vy = initialVy;
}
```

Why: Single-letter names require readers to remember what they mean. Full names are self-documenting.

---

### Example 3 — Extract method

**Before:**
```java
public static void resolve(Ball ball, Paddle player, Paddle ai, ScoreManager score, double screenHeight) {
    // wall bounce
    if (ball.getY() <= 0 || ball.getY() + ball.getHeight() >= screenHeight) {
        ball.setVelocity(ball.getVx(), -ball.getVy());
    }
    // paddle bounce
    if (ball.getRect().intersects(player.getRect())) {
        double offset = (ball.getY() - player.getY()) / player.getHeight() - 0.5;
        ball.setVelocity(-ball.getVx(), ball.getVy() + offset * 200);
    }
    if (ball.getRect().intersects(ai.getRect())) {
        double offset = (ball.getY() - ai.getY()) / ai.getHeight() - 0.5;
        ball.setVelocity(-ball.getVx(), ball.getVy() + offset * 200);
    }
}
```

**After:**
```java
public static void resolve(Ball ball, Paddle player, Paddle ai, ScoreManager score, double screenHeight) {
    bounceOffWalls(ball, screenHeight);
    bounceOffPaddle(ball, player);
    bounceOffPaddle(ball, ai);
}

private static void bounceOffWalls(Ball ball, double screenHeight) {
    if (ball.getY() <= 0 || ball.getY() + ball.getHeight() >= screenHeight) {
        ball.setVelocity(ball.getVx(), -ball.getVy());
    }
}

private static void bounceOffPaddle(Ball ball, Paddle paddle) {
    if (ball.getRect().intersects(paddle.getRect())) {
        double offset = (ball.getY() - paddle.getY()) / paddle.getHeight() - 0.5;
        ball.setVelocity(-ball.getVx(), ball.getVy() + offset * 200);
    }
}
```

Why: The original method had three responsibilities. Extracting methods eliminates the duplication between player and AI paddle bounce logic and makes `resolve()` read like a table of contents.

---

### Example 4 — When NOT to refactor

**After Green, the code looks like this:**
```java
public double getX() { return x; }
```

There is nothing to refactor here. One-liner getters are already clean. **Skip the refactor phase and move to the next Red.**

---

## Code Smells That Signal "Refactor Now"

| Smell | Description | Suggested pattern |
|---|---|---|
| **Duplicated code** | Two or more blocks doing the same thing | Extract method, extract superclass |
| **Long method** | Method does more than one thing (> ~15 lines) | Extract method |
| **Magic numbers** | Literal values with no explanation | Extract constant or constructor parameter |
| **Poor naming** | Variables like `x2`, `tmp`, `flag` | Rename to intent-revealing names |
| **Feature envy** | Method uses another class's data more than its own | Move method to the other class |
| **God class** | One class doing everything | Extract class |
| **Dead code** | Unused variables, methods, or imports | Delete them |
| **Long parameter list** | Method takes 5+ parameters | Introduce parameter object |
| **Primitive obsession** | Using `int`, `String`, `double[]` where a domain type would be clearer | Introduce value object or record |

---

## Refactoring Safety Rules

1. **Run tests after every single change.** Not after a batch of changes.
2. **Revert immediately on red.** Don't try to "fix forward" — undo and try a smaller step.
3. **Don't refactor tests during a production-code refactor.** If tests need updating (e.g., constructor signature changed), do that in the same pass but be explicit about it.
4. **Don't introduce new abstractions prematurely.** Wait until you have at least two concrete implementations before extracting an interface.
5. **Keep the commit scope small.** Each refactor commit should be easy to revert independently.

---

## Self-Review Checklist

Before leaving Refactor, verify:

- [ ] **All tests pass** — Full suite, no regressions.
- [ ] **No new behaviour** — I didn't add features, error handling, or edge cases.
- [ ] **No new tests** — I didn't write any tests during this phase.
- [ ] **Each step verified** — I ran the full suite after each individual refactoring.
- [ ] **Cleaner code** — The code is more readable, less duplicated, or better named than before.
- [ ] **No premature abstraction** — I didn't extract interfaces or abstract classes without two+ implementations.
- [ ] **Commit-ready** — The change is small, coherent, and easy to review.
- [ ] **Skip was considered** — If the code was already clean, I skipped rather than force-refactoring.
