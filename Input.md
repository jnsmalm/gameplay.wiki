There are currently two types of input devies supported, keyboard and mouse. Before using any of these input API's, a `Window` object needs to exist.

### Keyboard

```javascript
// let window = ...
let keyboard = new $.Keyboard(window)
```

To function as expected, the keyboard object needs to be updated every frame. This is so the keyboard object knows if the state of a key has been changed.

```javascript
keyboard.update()
```

To check if the state of a key is currently down, use `isKeyDown`. If you instead want to know if the state of a key was changed to down, use `isKeyPress`.

```javascript
if (keyboard.isKeyDown($.KeyCode.Left)) {
  // Returns 'true' when current state of the key is 'down'.
}
if (keyboard.isKeyPress($.KeyCode.Space)) {
  // Returns 'true' when current state of the key is 'down' and the previous state was not.
}
```

### Mouse

The `Mouse` works very similar to the `Keyboard`. It also needs it's `update` method to be called every frame and to check the state of the buttons, use `isButtonDown` and `isButtonPress`. To get the position of the mouse cursor relative to the window, use `position`.

```javascript
// let window = ...
let mouse = new $.Mouse(window)

if (mouse.isButtonDown($.MouseButton.Left)) {
  // Returns 'true' when current state of the button is 'down'.
}
if (mouse.isButtonPress($.MouseButton.Right)) {
  // Returns 'true' when current state of the button is 'down' and the previous state was not.
}

// Gets the x, y position of the mouse cursor relative to the window.
let { x, y } = mouse.position
```

There are different types of modes in which the mouse cursor behaves.
* `Normal` behaves like a standard mouse cursor
* `Disabled` will hide the mouse cursor, and it's movement is unlimited (which is useful when implementing mouse motion based controls)
* `Hidden` will hide the mouse cursor when over the window

```javascript
// Hide the mouse cursor when over the window
mouse.setMode($.MouseMode.Hidden)
```