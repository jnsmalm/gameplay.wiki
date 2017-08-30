The `Game` object handles the boilerplate code needed to get the game up and running. It creates a window (needed for drawing graphics) and input devices, and also sets up the game loop which calls `update` and `draw` at specified intervals. The `Game` object has to be initialized with `init` before it can start running the game loop.

```javascript
const $ = require("gameplay/lib")

$.Game.init({
  window: {
    fullscreen: false
  }
})
```

### Game loop

> A game loop runs continuously during gameplay. Each turn of the loop, it processes user input without blocking, updates the game state, and renders the game. It tracks the passage of time to control the rate of gameplay.

The above quote is from gameprogrammingpatterns.com. When using the `Game` object, it controls when the game state is updated and rendered. Use `update` to process user input and control game state changes.

```javascript
$.Game.update = (elapsedTime) => {
  console.log(`${elapsedTime} number of seconds since last update`)
}
```

When rendering your game, use `draw`.

```javascript
$.Game.draw = () => {
  console.log("Draw your game here")
}
```

To start running the game loop, use `run()`. When it starts running, `update` and `draw` will be called at specified intervals depending on which time step method is used.