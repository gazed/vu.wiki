1. [Loading](#loading)
1. [Positioning](#positioning)
1. [Scaling](#scaling)
1. [Children](#children)
1. [Culling](#cull)

A Model is a set of verticies, grouped into triangles, that form a 3D shape.
Model verticies are in local space, meaning relative to the center of the model.

## Loading <a name="loading" />

[`Entity.MakeModel`](https://godoc.org/github.com/gazed/vu#Entity.MakeModel) is the
entity method for loading model [Assets](Assets), like model vertex data,
into the engine. `MakeModel` relies on convention in order to combine multiple
assets into a renderable model.
```go
    eng.ImportAssets("pbr0.shd", "monkey0.glb")                    // load assets
    scene := eng.AddScene(vu.Scene3D)                              // create scene
    mh := scene.AddModel("shd:pbr0", "msh:monkey0", "mat:monkey0") // create model from assets
                            ^          ^              ^
                            |          |              └ material
                            |          └ mesh vertices 
                            └ shader 
```
Asset names are based on the file they were loaded from.
In this example the model mesh and and material assets were loaded from 
the `monkey0.glb` file.

Different combinations of shaders and 3D assets, produce different visual effects.

## Positioning <a name="positioning" />

A model Entity has a location in 3D space. The location can be set once for
static objects or continuously updated for dynamic objects. Changing the
location of a model affects any children models.
See [`Entity.SetAt`](https://godoc.org/github.com/gazed/vu#Entity.SetAt)

Similarly a the model orientation can be changed.
See [`Entity.SetSpin`](https://godoc.org/github.com/gazed/vu#Entity.SetSpin)

## Scaling <a name="scaling" />

Changing the default scale (1,1,1) of a model also affects any children.
Scaling values larger than 1 make an model larger. Use positive fractional amounts,
between 0 and 1, to make a model smaller.
See [`Entity.SetScale`](https://godoc.org/github.com/gazed/vu#Entity.SetScale)

## Children <a name="children" />

A model can have child models or other entities, ie: 
[`Entity.AddModel`](https://godoc.org/github.com/gazed/vu#Entity.AddModel) method
on an existing model. Any position or orientation changes to a parent 
also apply to all children.

## Culling <a name="cull" />

Culling is used to control which models are rendered to a scene at any given time.
A model can be culled which removes the model and all its children from rendering.
See [`Entity.Cull`](https://godoc.org/github.com/gazed/vu#Entity.Cull)
