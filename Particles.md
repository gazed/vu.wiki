1. [CPU Particles](#cpu)
1. [GPU Particles](#gpu)

Particles are used to create transient or animated 3D effects using multiple
individually controlled verticies. Each particle in the vu engine is represented
by a single vertex. Particles currently use the geometry portion of the
rendering pipeline to expand each vertex to quad which can be textured.
The texture can be a texture atlas as long it is combined with a correspondingly
capable [Shader](Shaders).

See the [Particles](Examples#ps) example.

![eg/ps.go](images/ps.png)

> __Future Possibilties__: _There is much more to be done here to support the
> marvelous particle effects seen in many games. This may take the form of a
> separate particle effect asset creation tool._

## CPU Particles <a name="cpu" />

CPU particles are created and controlled by the 3D application. Each update the
application adds, deletes, and moves particles as necessary to achieve the desired
affect. The [`Ent.SetMover`](https://godoc.org/github.com/gazed/vu#Ent.SetMover)
method is used to register the engine callback. In the code snippet below it is
the `ps.fall` callback method that is responsible for manipulating the particle
position and lifespans each update.
```go
    cpu := ps.scene.AddPart()
    cpu.MakeEffect("effect", "particle").SetMover(ps.fall, 250)
```

## GPU Particles <a name="gpu" />

GPU particles are controlled from within the shader code.
The shader still expects resources, like verticies, to be created
by the application.
```go
    gpu := ps.scene.AddPart()
    gpu.MakeEffect("particle", "particle")
```
