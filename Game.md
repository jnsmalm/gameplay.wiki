The game object makes it easy to quickly create a window and initialize the 
graphics. It also creates input devices and sets up a game loop, which calls 
update and draw at specified intervals.

```typescript
import * as $ from "gameplay/lib";

// Creates a window and initializes the graphics
$.Game.init();
$.Game.update = (elapsedTime) => {
  // Update game here
}
$.Game.draw = () => {
  // Draw game here
}
// Starts the game loop which calls draw and update
$.Game.run();
```

When initializing the game, you can also specifiy options.

```typescript
$.Game.init({
  isFixedTimeStep: true,
  targetElapsedTime: 1 / 60,
  escapeKeyAsExit: true,
  window: {
    height: 720,
    width: 1280,
    fullscreen: true,
  }
})
```

### Time step

The game object can use two different time steps, fixed-step and variable-step.
When using the fixed-step, the game tries to call update at the specified
interval set using targetElapsedTime. When using variable-step, the game calls 
update as fast as possible.

### Input devices

For convenience, keyboard and mouse input devices are available on the game
object.

```typescript
$.Game.update = (elapsedTime) => {
  if ($.Game.keyboard.isKeyDown($.KeyCode.Space)) {
    // User presses space key
  }
  if ($.Game.mouse.isButtonDown($.MouseButton.Left)) {
    // User presses left button
  }
}
```