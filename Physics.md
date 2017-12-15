
Physics determines when one virtual object collides with another.
It can be useful to prevent an object representing a virtual avatar from
walking through a virtual wall.

Physics is optional. It works by associating an extra invisible shape with a
given [Model](Models). Like models, a physics object is positioned and oriented
by associating a physics body with a [Part](Parts). To appear realistic, the physics
object is sized to be roughly the same as the virtual model.
```go
    slab := cr.scene.AddPart().SetScale(50, 50, 50)
    slab.MakeBody(vu.Box(25, 25, 25)).SetSolid(0, 0.4)
    slab.MakeModel("diffuse", "msh:box", "mat:gray")
```
In this case the model is 0.5 units scale, so both the model and the physics
body occupy 25-cubed virtual units.

The vu engine currently supports spheres and boxes and is based on porting a
very small portion of the [Bullet Physics](http://bulletphysics.org/wordpress/)
library.

See the [Collision Resolution](Examples#cr) example.

![eg/cr.go](images/cr.png)

> __Future Possibilties__: _Physics is an area for lots of future work. One possible
> direction is to support a single type of a convex hull collision rather than
> implementing collisions for different shapes._
