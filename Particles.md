1. [CPU Particles](#cpu)
1. [GPU Particles](#gpu)

Particles are used to create transient or animated 3D effects using
multiple individually controlled verticies.
Each particle in the vu engine is represented by a single vertex.
Particles currently use the geometry portion of the rendering pipeline to expand
each vertex to quad which can be textured.
The texture can be a texture atlas.

There is limited vu engine support. Limited to single vertex particles that are
expanded in the geometry stage.

See the [Particles vu/ps.go](Examples#ps) example.
![eg/ps.go](images/ps.png)]

_So much more can be done here. There are marvelous particle effects
 in many games._

## CPU Particles <a name="cpu" />

CPU particles are created and controlled by the 3D application. Each update
adds, deletes, and moves particles as necessary to achieve the desired affect.

## GPU Particles <a name="gpu" />

GPU particles are controlled almost entirely within the shader code.
The shader can still expect resources, like verticies, to be created
by the application.
