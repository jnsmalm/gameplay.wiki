This section explains core functions used for drawing a triangle and a quad. Even though you rarely want to draw a single triangle on screen in a real application, everything here can be applied when drawing more advanced graphics.

First thing, we need a graphics object (available on the window).

```typescript
// var window = new Window(...)
let graphics = window.graphics;
```

### Vertex Specification

> Vertex Specification is the process of setting up the necessary objects for rendering with a particular shader program, as well as the process of using those objects to render.

When creating a vertex specification, the elements and layout of the vertex data needs to be specified. In this case, we want each vertex in the triangle to have a position and color. Both position and color will be defined as type `"vec3"` because both have 3 elements in them: position (x, y, z) and color (r, g, b).

```typescript
let elements = [
	"vec3", // Position
	"vec3"  // Color
];
let vertexSpec = new VertexSpecification(graphics, elements);
```

An element can be of type `float`, `vec2`, `vec3`, `vec4` or `mat4`.

### Vertex Data

Vertex data is an array with number values. The order of the vertex data matches the layout of the elements. Create vertex data for a triangle (three vertices) where each vertex has a position and a color.

```typescript
// Layout: position (x, y, z) and color (r, g, b)
let vertices = [
    // Vertex 0
    -0.6, -0.8, 0, 0, 0, 1,
    // Vertex 1
    0.6, -0.8, 0, 0, 1, 0,
    // Vertex 2
    0, 0.8, 0, 1, 0, 0,
];

// Usage indicates how often the data will be changed
let usage = "static";

vertexSpec.setVertexData(new Float32Array(vertices), usage);
```

When setting vertex data, the usage specifies how often the data is meant to be changed. It can have any of the following values: `"static"` (never changes), `"dynamic"` (changes sometimes) and `"stream"` (changes all the time).

### Index Data

Index data can be used for drawing primitives that share vertices, it's an array of integers (indicies for the vertices). It's not required to have index data, but it can improve performance (because you can send less data to the gpu). For example, if you want to draw a quad (two triangles which share some vertices) you only need 4 different vertices.

```typescript
// Layout: position (x, y, z) and color (r, g, b)
let vertices = [
    // Vertex 0
    -0.6, -0.8, 0, 0, 0, 1,
    // Vertex 1
    0.6, -0.8, 0, 0, 1, 0,
    // Vertex 2
    0.6, 0.8, 0, 1, 0, 0,
    // Vertex 3
    -0.6, 0.8, 0, 1, 1, 1,
];

// Usage indicates how often the data will be changed
let usage = "static";

vertexSpec.setIndexData(new Int32Array([0, 1, 2, 3, 0, 2]), usage);
vertexSpec.setVertexData(new Float32Array(vertices), usage);
```

### Shader Program

A shader program is used for controlling how the vertex data will be drawn.

```typescript
let shaderProgram = new ShaderProgram(graphics, "path/to/shader");
```

When creating the shader program, a path to the shaders are specified. It's expected that the files *vertex.glsl* (vertex shader) and *fragment.glsl* (fragment shader) are located in that path. The file *geometry.glsl* (geometry shader) will also be used if it exists, but is not required. Note that the layout in the vertex shader matches the elements defined in the vertex specification (above).

*vertex.glsl*

```glsl
#version 330 core

layout (location = 0) in vec3 position;
layout (location = 1) in vec3 color;

out VS_OUT {
	vec3 color;
} vs_out;

void main() {
	gl_Position = vec4(position, 1.0f);
	vs_out.color = color;
}
```

*fragment.glsl*

```glsl
#version 330 core

out vec3 color;

in VS_OUT {
	vec3 color;
} fs_in;

void main() {
	color = fs_in.color;
}
```

Writing shader-code is nothing specific to Gameplay.js, for a more general understanding of GLSL (OpenGL Shading Language), visit https://open.gl/drawing

### Uniforms

A uniform is a global GLSL variable that act as a parameter that the user of a shader program can pass to that program. Let's add a uniform to our fragment shader which will control the brightness of the triangle. We also modify the main function to use brightness together with the color we get from the vertex.

```glsl
uniform float brightness;

void main() {
    color = fs_in.color * brightness;
}
```

Uniform values of type `int`, `float`, `vec2`, `vec3`, `vec4` and `mat4` can be set. All values (except `int` and `float`) are set using the JavaScript type `Float32Array`. To change the brightness we simply set it's value.

```typescript
shaderProgram["brightness"] = 0.5;
```

### Draw Primitives

To draw primitives, both vertex specification and shader program are required to be set.

```typescript
graphics.setShaderProgram(shaderProgram);
graphics.setVertexSpecification(vertexSpec);
```

Now everything has been set up to actually draw the triangle primitive.

```typescript
graphics.drawPrimitives({
	primitiveType: "triangleList",
	primitiveCount: 1
});
```

Primitive type can be set to `"triangleList"`, `"lineList"` or `"pointList"`. Primitive count is 1 because we are only drawing a single triangle. If we instead want to draw a quad (two triangles which share some vertices) we can use the function `drawIndexedPrimitives`. Note that before drawing indexed primitives, we need to set up the indicies with `setIndexData` on the used vertex specification (see above).

```typescript
graphics.drawIndexedPrimitives({
	primitiveType: "triangleList",
	primitiveCount: 2
});
```
Primitive count is 2 because we are drawing two triangles.

### Clear and present

If you're not using the game module (which does this automatically), you need to clear the graphics before drawing and after that present the graphics.

```typescript
// Clear graphics before drawing
graphics.clear("default", { r: 0.3, g: 0.3, b: 0.3, a: 1 });

// graphics.drawPrimitives(...)

// Present graphics after drawing
graphics.present();
```