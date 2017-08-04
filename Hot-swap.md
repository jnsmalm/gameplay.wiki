Hot swap is a technique that can be used for changing the script of an object at runtime. This can be useful when you quickly want to try different ideas without having to restart your game. 

*enemy.js*

```javascript
const $ = require("gameplay/lib")

class Enemy {
  constructor() {
    $.HotSwap.enable(this, module)
  }
  init() {
    // This method will be called every time this file is changed.
  }
  attack() {
    console.log("Attack with 5 damage")
  }
}

exports.Enemy = Enemy;
```

*game.js*

```javascript
const $ = require("gameplay/lib");
const { Enemy } = require("./enemy");

let enemy = new Enemy();

$.Game.init();
$.Game.update = (elapsedTime) => {
  if ($.Game.mouse.isButtonPress($.MouseButton.Left)) {
    enemy.attack();
  }
};
$.Game.run();
```

Start the application with `bin/gameplay game.js`. Pressing the left mouse button will output "Attack with 5 damage". Keep the application running and change the file *enemy.js* to:

```javascript
console.log("Attack with 7 damage")
```

Pressing the left mouse button without restarting the application will now instead print "Attack with 7 damage".