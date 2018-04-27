1. [GLSL](#glsl)
1. [Uniforms](#uniforms)

A shader is a set of programs that run on the graphics card (GPU).
These are mandatory. Without shaders nothing appears on the screen.
Each [Model](Models) can be associated with a different shader in order to create
a particular visual effect. For example [animated models](Animations#bones) need
a shader that handles animation data, models colored with textures
need a shader that handles [texture mapping](Textures#uv) coordinates, specific
shader code is needed to handle virtual [lights](Lights). Some shaders need to
do all of those and more. Ultimately one or more shaders must exist in order to
render models into a 3D scene.

Currently the vu engine supports [GLSL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language)
shaders used by [OpenGL](https://www.opengl.org). Eventual Vu engine support of
different GPU API's may require different shader program formats, or different
build steps, eg: [Vulkan](https://www.khronos.org/vulkan/)([SPIR-V](https://www.khronos.org/spir/)).

Shader programming is different from CPU programming in a number of ways:
* A shader is composed of multiple smaller programs that run at
  different stages of the graphics pipeline.
* Many instances of a shader program are run in parallel in order
  efficiently process each model vertex and screen pixel.

The vu engine provides some shaders
from [`shader.go`](https://github.com/gazed/vu/blob/master/shader.go).
These are set on [Models](Models) as part of the
[`Ent.MakeModel`](https://godoc.org/github.com/gazed/vu#Ent.MakeModel),
[`Ent.MakeLabel`](https://godoc.org/github.com/gazed/vu#Ent.MakeLabel),
[`Ent.MakeEffect`](https://godoc.org/github.com/gazed/vu#Ent.MakeEffect),
and [`Ent.MakeActor`](https://godoc.org/github.com/gazed/vu#Ent.MakeActor) methods.
[`Ent.SetUniform`](https://godoc.org/github.com/gazed/vu#Ent.SetUniform) is used
to directly set a value for a shader variable.

## GLSL <a name='glsl'/>

OpenGL shaders are written in a programming language
called [GLSL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language) .
A shader is comprised of different programs that run at different
stages of the GPU graphics pipeline. The pipeline is responsible for
turning objects, like triangles, into screen pixels.

The vertex shader is runs first to transform `in_v` local-space model
verticies into world space using `pm,vm,mm` transform matricies. The transform
matricies are set by the vu engine from the models world-space [Part](Parts)
and the [Scenes](Scenes) [`Camera`](https://godoc.org/github.com/gazed/vu#Camera).
```glsl
uniform mat4 pm; // Projection matrix
uniform mat4 vm; // View (camera) matrix
uniform mat4 mm; // Model matrix

layout(location=0) in vec3 in_v; // Vertex position.
layout(location=3) in vec4 in_c; // Vertex color.

out vec4 v_color;

void main(void) {
   v_color = in_c;
   gl_Position = pm * vm * mm * vec4(in_v, 1.0);
}
```
The example glsl vertex program above expects a 3 x,y,z position floats for each
`in_v` vertex and a corresponding per-vertex 4 `in_c` r,g,b,a color floats.
It outputs vertex postion and color information, needed by the fragment shader below.
```glsl
in  vec4 v_color; // Interpolated vertex color.
out vec4 f_color; // Fragment color.

void main(void) {
   f_color = v_color;
}
```
The fragment shader above outputs the color for a given screen pixel.
The above shader programs are used to draw the [Triangle](Examples#tr) example.

## Uniforms <a name='uniforms'/>

Shaders, as programs, expect input data and parameters.
The shaders and data comes from 3D [Assets](Assets) loaded by the vu engine using
the [`Ent.MakeModel`](https://godoc.org/github.com/gazed/vu#Ent.MakeModel) method.
`MakeModel` links a shader with 3D asset data. The model and asset data is combined
in the engine to provide the input parameters expected by a shader.
Shader input generally takes two forms:
* model specific vertex data, indicated by the `in` keyword. This is vertex
  related data, originally from the 3D model asset file.
* variables, called uniforms, set by the engine and the application.

The vu engine tries to match the uniforms expected by the shader with
the uniform data provided by the application code. Some shader uniform
variables set automatically by the vu engine are:
* `pm   ` for projection matrix. Camera type, ie: Perspective or Orthographic.
* `vm   ` for view matrix. Camera location and orienation.
* `mm   ` for model matrix. Model location, orientation, and scale.
* `sm   ` shadow map generated texture for model shadows.
* `dbm  ` depth bias matrix used for shadows.
* `bpos ` bone position information for animated models.
* `alpha` model transparency value.
* `time ` time in seconds since model creation.
* `l    ` light position: 3 x,y,z floats.
* `lc   ` light color: 3 r,g,b floats.
* `kd   ` model color: 3 r,g,b floats.
* `ks   ` model specular color: 3 r,g,b floats.
* `ka   ` model ambient color: 3 r,g,b floats.

Other shader uniforms are set directly by your 3D application using
the [`Ent.SetUniform`](https://godoc.org/github.com/gazed/vu#Ent.SetUniform) method.
For example the following snippet shows the `ratio` uniform expected
by the `land` shader being set to the value of `textureRatio`.
```go
    textureRatio := 256.0 / 1024.0
    ground := scene.AddPart()
    ground.MakeModel("land", "tex:land", "mat:tint").GenMesh("land")
    ground.SetUniform("ratio", textureRatio)
```

See the `bindUniforms` method
in [`vu/render/opengl.go`](https://github.com/gazed/vu/blob/master/render/opengl.go)
for some engine implementation details related to mapping program
variables to shader uniforms.
