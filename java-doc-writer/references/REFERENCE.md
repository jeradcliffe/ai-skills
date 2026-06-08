# Java Doc Writer — Reference Examples

Concrete Javadoc samples for each class type present in this project.
Use these as templates; adapt descriptions to the actual semantics of the code.

---

## 1. Mutable Domain Object — `Ball`

```java
/**
 * Represents the pong ball: its position, velocity, and bounding dimensions.
 *
 * The ball moves in a straight line each frame via {@link #move(double)}.
 * Velocity changes are applied externally by {@link com.pong.domain.CollisionSystem}.
 * All coordinates are in pixels; the origin is the top-left corner of the screen.
 */
public class Ball {

    /**
     * Creates a ball with a given initial state.
     *
     * @param x            initial x position in pixels
     * @param y            initial y position in pixels
     * @param vx           initial horizontal velocity in pixels per second
     * @param vy           initial vertical velocity in pixels per second
     * @param width        ball width in pixels
     * @param height       ball height in pixels
     * @param screenWidth  width of the play area in pixels (used for reset centring)
     * @param screenHeight height of the play area in pixels (used for reset centring)
     */
    public Ball(double x, double y, double vx, double vy,
                double width, double height,
                double screenWidth, double screenHeight) { ... }

    /**
     * Advances the ball's position by one timestep.
     *
     * @param dt elapsed time since the last frame, in seconds
     */
    public void move(double dt) { ... }

    /**
     * Resets the ball to the screen centre with its original velocity.
     * Called after a point is scored.
     */
    public void reset() { ... }

    /**
     * Returns the ball's axis-aligned bounding box for collision detection.
     *
     * @return a {@link Rectangle} at the current position with the ball's dimensions
     */
    public Rectangle getRect() { ... }

    /**
     * Overrides both velocity components.
     *
     * @param vx new horizontal velocity in pixels per second
     * @param vy new vertical velocity in pixels per second
     */
    public void setVelocity(double vx, double vy) { ... }
}
```

---

## 2. Static Utility Class — `CollisionSystem`

```java
/**
 * Utility class — not instantiable.
 *
 * Resolves all boundary and paddle collisions for a single game frame.
 * Mutates the ball's velocity, resets its position on a score, and
 * notifies the {@link ScoreManager} when a point is awarded.
 *
 * <p>Angle perturbation: paddle hits offset {@code vy} proportionally to
 * how far the ball strikes from the paddle's centre, producing varied return angles.
 */
public class CollisionSystem {

    private CollisionSystem() {}

    /**
     * Applies all collision rules for the current frame.
     *
     * Checks in priority order: left boundary (AI scores), right boundary
     * (player scores), top wall, bottom wall, player paddle, AI paddle.
     * Returns after the first matching rule to avoid double-processing.
     *
     * @param ball         the ball whose position and velocity may be mutated
     * @param player       the human player's paddle
     * @param ai           the AI opponent's paddle
     * @param scoreManager score tracker notified when a point is scored
     * @param screenHeight total height of the play area in pixels
     */
    public static void resolve(Ball ball, PlayerPaddle player, AIPaddle ai,
                                ScoreManager scoreManager, double screenHeight) { ... }
}
```

---

## 3. Record — `GameConfig`

```java
/**
 * Immutable configuration snapshot for a single game session.
 *
 * Created on the menu screen and passed through the scene hierarchy.
 * All values are validated at construction time.
 *
 * @param difficulty    AI reaction speed: 0.3 (Easy), 0.6 (Medium), 0.9 (Hard)
 * @param winScore      number of points required to end the game
 * @param screenWidth   width of the play area in pixels
 * @param screenHeight  height of the play area in pixels
 */
public record GameConfig(double difficulty, int winScore,
                          double screenWidth, double screenHeight) { }
```

---

## 4. Sealed Interface — `GameScene`

```java
/**
 * Marker interface for scenes managed by {@link com.pong.loop.SceneManager}.
 *
 * <p>The sealed hierarchy enables exhaustive {@code switch} expressions:
 * <ul>
 *   <li>{@link MenuScene} — difficulty selection and game-start prompt</li>
 *   <li>{@link PlayingScene} — active gameplay loop</li>
 *   <li>{@link GameOverScene} — score display and high-score entry</li>
 * </ul>
 *
 * Each scene owns its own update/render logic and signals transitions
 * by returning a new {@code GameScene} instance from its update method.
 */
public sealed interface GameScene
        permits MenuScene, PlayingScene, GameOverScene { }
```

---

## 5. Enum — `Side`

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

---

## 6. Infrastructure Class with JavaFX Dependency — `Renderer`

```java
/**
 * Draws all game visuals onto a JavaFX {@link javafx.scene.canvas.Canvas}.
 *
 * This is the only class permitted to use {@link javafx.scene.canvas.GraphicsContext}.
 * All draw methods clear and repaint the entire canvas, so call exactly one
 * draw method per frame.
 */
public class Renderer {

    /**
     * Creates a renderer bound to the given graphics context.
     *
     * @param gc     the JavaFX graphics context to draw into
     * @param width  canvas width in pixels
     * @param height canvas height in pixels
     */
    public Renderer(GraphicsContext gc, double width, double height) { ... }

    /**
     * Draws the in-game frame: black background, centre dashed line,
     * both paddles, the ball, and both scores.
     *
     * @param ball    the ball to draw
     * @param player  the human player's paddle
     * @param ai      the AI opponent's paddle
     * @param scores  two-element array where {@code scores[0]} is the player's
     *                score and {@code scores[1]} is the AI's score
     */
    public void drawGame(Ball ball, PlayerPaddle player, AIPaddle ai, int[] scores) { ... }

    /**
     * Draws the main menu: title, difficulty selector, and keyboard hints.
     *
     * @param difficulty index of the currently selected difficulty
     *                   (0 = Easy, 1 = Medium, 2 = Hard)
     */
    public void drawMenu(int difficulty) { ... }

    /**
     * Draws the game-over screen: result, final scores, initials input field,
     * and the high-score leaderboard.
     *
     * @param scores         two-element array of final scores (player, AI)
     * @param highScores     current top entries to display on the leaderboard
     * @param initialsBuffer player's in-progress initials entry (up to 3 chars)
     */
    public void drawGameOver(int[] scores, List<HighScoreEntry> highScores,
                              String initialsBuffer) { ... }
}
```

---

## 7. Abstract Base Class — `Paddle`

```java
/**
 * Base class for both paddle types, encapsulating shared position, dimensions,
 * and vertical movement logic.
 *
 * Subclasses provide movement input via {@link #move(double)} by reading
 * from an {@link InputSource}.
 */
public abstract class Paddle {

    /**
     * Creates a paddle at the given initial position.
     *
     * @param x            horizontal position (fixed for the lifetime of the paddle) in pixels
     * @param y            initial vertical position in pixels
     * @param width        paddle width in pixels
     * @param height       paddle height in pixels
     * @param speed        maximum movement speed in pixels per second
     * @param screenHeight height of the play area, used to clamp vertical position
     */
    public Paddle(double x, double y, double width, double height,
                  double speed, double screenHeight) { ... }

    /**
     * Updates the paddle's vertical position for one frame.
     *
     * @param dt elapsed time since the last frame, in seconds
     */
    public abstract void move(double dt);

    /**
     * Returns the paddle's axis-aligned bounding box for collision detection.
     *
     * @return a {@link Rectangle} at the current position with the paddle's dimensions
     */
    public Rectangle getRect() { ... }
}
```
