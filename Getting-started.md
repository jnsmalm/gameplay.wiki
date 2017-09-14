Download the [latest version](https://github.com/jnsmalm/gameplay/releases) of Gameplay.js and extract the files wherever you choose. Create a new file *box.js* in the same folder.

*box.js*

```javascript
// Import everything in the library
const $ = require("gameplay/lib");

// Create window and setup graphic context
$.Game.init();

let camera = $.Camera.createDefault($.Game.window);
let shader = new $.BasicShader();

// Load 3D box from file
let box = $.Assimp.createModelFromFile($.Assimp.boxFilePath, shader)

$.Game.draw = function() {
    // Shader needs to be updated with view and projection
    shader.setView(camera.getView());
    shader.setProjection(camera.getProjection());

    box.draw();
};

$.Game.update = function(elapsedTime) {
    // Rotate the box a bit every step
    box.transform.localRotation.rotateY(1);
};

// Start running the game loop
$.Game.run();
```

Run the script with the bundled Node.js runtime (located in the *bin* folder). If everything has gone well you should see a spinning 3D box.

```
% bin/node box.js
```

### TypeScript

> TypeScript is a free and open-source programming language developed and maintained by Microsoft. It is a strict superset of JavaScript, and adds optional static typing and class-based object-oriented programming to the language. Learn more about it at https://www.typescriptlang.org

It's recommended that you use TypeScript instead of JavaScript for several reasons:

- Really good code completion and intellisense
- Flexible as JavaScript but with optionally static type checks
- Catch many errors before running your application

To run the above example in Typescript you need to download the [latest version](https://www.typescriptlang.org/#download-links) of TypeScript. It's also recommended that you download [Visual Studio Code](https://code.visualstudio.com). Then follow these steps:

1. Start Visual Studio Code and open the Gameplay.js folder
2. Create a new file *box.ts* with the same contents as *box.js*
3. Change the line `const $ = require("gameplay/lib")`to `import * as $ from "gameplay/lib"`
4. You will now get all the benefits (like intellisense) from using TypeScript
5. Open the integrated terminal and type `tsc` (to compile) or `tsc -w` (to compile and continuously check for file changes)
6. TypeScript compiler should now have compiled *box.ts* to *box.js*
7. Run the script with the Node runtime `% bin/node box.js`
