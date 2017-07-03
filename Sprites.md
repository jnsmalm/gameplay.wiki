Sprites are textured quads that are commonly used for representing 2D elements such as UI and text, but can also be used for creating whole games (e.g. 2D platformers).

### SpriteBatch

SpriteBatch is used for drawing a lot of sprites in batches (sorted by texture) to reduce draw calls and improve performance.

```typescript
import * as $ from "gameplay/lib"

// The camera is used for controlling the view of the sprites.
let camera = $.Camera.createDefault($.Game.window)

let spriteBatch = new $.SpriteBatch(camera)
```

### Creating and drawing a sprite

```typescript
let texture = $.Texture2D.createFromFile("path/to/image")

// Creates a sprite which will use the specified sprite batch and texture when drawn.
let sprite = new $.Sprite(spriteBatch, texture)

spriteBatch.add(sprite)

// Draws and removes all the added sprites.
spriteBatch.draw()
```