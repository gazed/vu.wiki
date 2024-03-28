
Physics determines when one virtual object collides with another.
It can be useful to prevent an object representing a virtual avatar from
walking through a virtual wall.

Physics works by associating an extra invisible shape with a given [Model](Models).
To appear realistic, the physics shape is sized to be roughly the same as the virtual model.
```go
    box := cene.AddModel("shd:pbr0", "msh:box0")           // create model
    box.SetScale(2, 2, 2).SetAt(lx, ly, lz)                // scale model
    box.AddToSimulation(vu.Box(2, 2, 2, vu.KinematicSim))  // add a physics body for the model 
```

The vu engine currently supports spheres and boxes.

See the [Collision Resolution](Examples#cr) example.

![eg/cr.go](images/cr.png)
