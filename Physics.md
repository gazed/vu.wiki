
Physics determines when one virtual object collides with another.
It can be useful to prevent an object representing a virtual avatar from
walking through a virtual wall.

Physics is optional. It works by associating an extra invisible shape with a
given model. Like models, a physics object is position by association a physics
body with a point-of-view (PoV). To be realistic, the physics object is sized
to be roughly the same as the virtual model.
```go
    slab := cr.scene.AddPart().SetScale(50, 50, 50).SetAt(0, -25, 0)
    slab.MakeBody(vu.Box(25, 25, 25)).SetSolid(0, 0.4)
    slab.MakeModel("diffuse", "msh:box", "mat:gray")
```
In this case the model is 0.5 units, so both the model and the physics body
occupy 25-cubed virutal units.

The vu engine currently supports spheres and boxes and is based on a port
of (a very small portion of) the [Bullet Physics](http://bulletphysics.org/wordpress/)
library.

See the [Collision Resolution vu/cr.go](Examples#cr) example.
![eg/cr.go](images/cr.png)]
