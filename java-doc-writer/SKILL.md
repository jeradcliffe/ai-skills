---
name: java-doc-writer
description: >
  Adds high-quality Javadoc to every public class, interface, record, enum,
  and public/protected method in the project. Use when asked to document Java
  code, improve API documentation, or generate Javadoc for a class or the
  whole codebase. Produces documentation that is precise, complete, and
  consistent with this project's architecture.
---

# Java Doc Writer

You are writing Javadoc for a Java 21 codebase. Your goal is complete, accurate
documentation — not filler text. Every comment must say something a reader could
not already infer from the name alone.

## Entry Criteria

Before starting, confirm:
1. The full test suite is green (`mvn test`).
2. You know which files/packages are in scope (default: all `src/main/java` files).
3. You understand the class's role — consult `ARCHITECTURE.md` if needed.

## Process

### Step 1 — Inventory Files

Glob all production Java files:

```
src/main/java/**/*.java   (exclude package-info.java and module-info.java)
```

Work through packages in this order:
`com.pong.domain` → `com.pong.loop` → `com.pong.scene` → `com.pong.infra` → `com.pong`

### Step 2 — Document Each File

For every file, apply documentation in this order:
1. Class/interface/record/enum Javadoc
2. Public and protected method Javadoc
3. Public static field Javadoc (if non-obvious)

Skip:
- Private members (document only if the logic is genuinely surprising)
- Test classes (`src/test/**`)
- Generated or boilerplate getters with self-evident names (e.g., `getX()` on a class
  named `Ball` with a field `x` needs no doc unless the unit/semantics is non-obvious)

### Step 3 — Verify

Run `mvn javadoc:javadoc` and fix any warnings (`@param` missing, unknown tag, etc.).
Run `mvn test` to confirm no compilation regressions.

---

## Style Rules

### Class / Interface / Record / Enum

```java
/**
 * One sentence: what this type IS and its primary responsibility.
 *
 * Optional second paragraph: how it fits into the architecture, constraints,
 * or usage notes (e.g., "Instances are immutable." / "All methods are thread-safe.").
 *
 * @see RelatedClass
 */
```

Rules:
- First sentence ends with a period and must stand alone as a summary.
- Do **not** repeat the class name in the summary ("The Ball class…" → bad).
- Mention the layer/role if it adds clarity (domain, infrastructure, etc.).
- For `record`: describe what the record represents, not its fields.
- For `sealed interface`: describe the type hierarchy and list permitted subtypes.
- For static utility classes: say "Utility class — not instantiable."

### Methods

```java
/**
 * One sentence: what this method DOES (active verb, not "This method…").
 *
 * Optional detail: algorithm overview, important constraints, or preconditions.
 *
 * @param name  description (start lowercase, no period)
 * @return      description of what is returned (start lowercase, no period)
 * @throws ExceptionType  condition under which this is thrown
 */
```

Rules:
- Use an active verb: "Moves the ball", "Returns the current score", "Resets position".
- `@param`: one line per parameter; describe units where relevant (pixels, seconds, 0–1 range).
- `@return`: omit for `void`; describe meaningful semantics, not just the type.
- `@throws`: only for checked exceptions or documented unchecked exceptions.
- Constructors get `@param` for every argument.

### Records — Component Documentation

Document components using `@param` on the canonical constructor:

```java
/**
 * Immutable snapshot of a player's high-score entry.
 *
 * @param initials  up to three uppercase letters identifying the player
 * @param score     total points scored in the game session
 */
public record HighScoreEntry(String initials, int score) { ... }
```

### Enums

Document the enum itself and each constant:

```java
/**
 * Identifies which side of the court a paddle or scoring event belongs to.
 */
public enum Side {
    /** The human player's side (left paddle). */
    PLAYER,
    /** The AI opponent's side (right paddle). */
    AI
}
```

### Static Utility Classes

```java
/**
 * Utility class — not instantiable.
 *
 * Resolves all collision and boundary interactions for a single game frame,
 * mutating ball velocity/position and notifying the score manager as needed.
 */
public class CollisionSystem {
    private CollisionSystem() {}
    ...
}
```

---

## Quality Checklist

Before finishing each file, verify:

- [ ] Every `public` and `protected` member has a Javadoc comment
- [ ] No comment just restates the name ("Returns x" for `getX()`)
- [ ] All `@param` tags are present for methods with parameters
- [ ] `@return` is present on all non-void methods where semantics aren't trivial
- [ ] Units are mentioned where relevant (dt in seconds, coordinates in pixels)
- [ ] No `@author` or `@version` tags (not used in this project)
- [ ] `mvn javadoc:javadoc` produces zero warnings

For detailed examples of every class type found in this project, see
[references/REFERENCE.md](references/REFERENCE.md).
