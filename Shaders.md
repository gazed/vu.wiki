1. [GLSL](#glsl)
1. [Attributes and Uniforms](#uniforms)

A shader is a set of programs that run on the graphics card (GPU).
one or more shaders must exist in order to render models into a 3D scene.
Each [Model](Models) can be associated with a different shader in order to create
a particular visual effect. For example models colored with textures
need a shader that handles [texture mapping](Textures#uv) coordinates.

Currently the vu engine uses `spir-v` shaders compiled from
[GLSL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language).
These are located in `vu/assets/shaders`

## Attributes and Uniforms <a name='uniforms'/>

Shader programs expect attribute and uniform data. The data.
comes from the 3D [Assets](Assets) loaded by the vu engine.

The vu engine matches the attributes and uniforms expected by the shader with
with the application assets using shader configuration files `vu/assets/shaders/*.shd`.
