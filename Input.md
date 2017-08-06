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







