1. [CPU Particles](#cpu)
1. [GPU Particles](#gpu)

Particles are used to create transient or animated 3D effects using
multiple individually controlled verticies.
Each particle in the vu engine is represented by a single vertex.
Particles currently use the geometry portion of the rendering pipeline to expand
each vertex to quad which can be textured.
The texture can be a texture atlas.

See the [Particles](Examples#ps) example.

![eg/ps.go](images/ps.png)]

> _Vu engine support is limited to single vertex particles that are
> expanded in the geometry stage. There is much more to be done here
> to support the marvelous particle effects seen in many games._

## CPU Particles <a name="cpu" />

CPU particles are created and controlled by the 3D application. Each update
adds, deletes, and moves particles as necessary to achieve the desired affect.
For CPU particles the [`SetMover`](https://godoc.org/github.com/gazed/vu#Ent.SetMover)
method is used to create an engine callback. The callback is responsible for
manipulating the particle position and lifespans each update.

## GPU Particles <a name="gpu" />

GPU particles are controlled from within the shader code.
The shader still expects resources, like verticies, to be created
by the application.
