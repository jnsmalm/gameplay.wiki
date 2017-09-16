At it's core, Gameplay.js uses OpenGL for drawing graphics. On top of the lower level API's found in OpenGL, Gameplay.js has it's own (higher level) functionality for drawing graphics which are more easy to use.

To explain the concepts involved when drawing something on screen, we'll go through the steps needed to draw a single triangle. Even though you rarely want to draw just a single triangle on screen in a real application, everything here can be applied when drawing more advanced graphics.

### Vertex Specification

> Vertex Specification is the process of setting up the necessary objects for rendering with a particular shader program, as well as the process of using those objects to render.

When creating a vertex specification, the attributes and layout of the vertex data needs to be specified. In this case, we want each vertex in the triangle to have a position and color. Both position and color will be defined as `vec3` because both have three elements in them: position (x, y, z) and color (r, g, b).

```typescript
import * as $ from "gameplay/lib"

let vertexSpec = new $.VertexSpecification([
  $.VertexAttribute.vec3,
  $.VertexAttribute.vec3
])
```

### Vertex Data

Vertex data is specified as an array of floats. The order of the vertex data elements matches the layout of the vertex specification attributes. The triangle contains of three vertices, each with a position (x, y, z) and color (r, g, b). In total, our vertex data array contains 18 elements.

```typescript
// Vertex attributes layout (x, y, z, r, g, b)
vertexSpec.setVertexData(new Float32Array([
  // Vertex 1
  -0.5,-0.5, 0.0, 1.0, 0.0, 0.0,
  // Vertex 2
   0.5,-0.5, 0.0, 0.0, 1.0, 0.0,
  // Vertex 3
   0.0, 0.5, 0.0, 0.0, 0.0, 1.0
]))
```

### Index Data

When drawing primitives that share vertices, you use indicies (which is specified as an array of integers). For example, if you would draw a quad (2 triangles with shared vertices) you only need 4 different vertices.

```typescript
// Vertex attributes layout (x, y, z, r, g, b)
vertexSpec.setVertexData(new Float32Array([
  // Vertex 1
  -0.5,-0.5, 0.0, 1.0, 0.0, 0.0,
  // Vertex 2
  -0.5, 0.5, 0.0, 0.0, 1.0, 0.0,
  // Vertex 3
   0.5,-0.5, 0.0, 0.0, 0.0, 1.0,
  // Vertex 4
   0.5, 0.5, 0.0, 1.0, 1.0, 1.0
]))

vertexSpec.setIndexData(new Uint32Array([
  0, 2, 1, 2, 3, 1
]))
```

### Shader

A shader is used for controlling how the vertex data will be drawn. When creating a shader, two arguments is used: vertex shader and fragment shader.

```typescript
let shader = $.Shader.createFromFile("path/to/vertex.glsl", "path/to/fragment.glsl")
```

Note that the layout in the vertex shader (below) matches the elements defined in the vertex specification (above).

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

out vec4 color;

in VS_OUT {
  vec3 color;
} fs_in;

void main() {
  color = vec4(fs_in.color, 1);
}
```

Writing shader-code is nothing specific to Gameplay.js, for a more general understanding of GLSL (OpenGL Shading Language), visit https://open.gl/drawing

### Uniforms

A uniform is a global GLSL variable that act as a parameter that the user of a shader program can pass to that program. Let's add a uniform to our fragment shader which will control the opacity of the triangle. We also modify the main function to use the set opacity.

```glsl
uniform float opacity;

void main() {
  color = vec4(fs_in.color, opacity);
}
```

To change the opacity we simply set it's value.

```typescript
shader.uniform["opacity"] = 0.3
```

Before drawing with the shader we need to use it.

```typescript
shader.use()
```

### Drawing

Now everything has been set up to actually draw the triangle. We tell the function that we are drawing a triangle with three vertices.

```typescript
vertexSpec.draw($.PrimitiveType.Triangles, 3)
```

If we would draw the quad using indicies, we draw indexed with six indicies.

```typescript
vertexSpec.drawIndexed($.PrimitiveType.Triangles, 6)
```