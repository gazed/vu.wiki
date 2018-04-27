
Lights are added to emulate real world light sources. The vu engine sees a
light as a position in 3D space combined with other properties like a
light color. Light information is passed to [Shaders](Shaders) where it
is combined with a [Models](Models) color information to create the final
output color for a pixel.

Currently the vu engine supports a single light which is treated as a sun
at infinite distance. The light added to an existing Part to give it a position
and orientation in the virtual world.
```go
    sun := cr.scene.AddPart().SetAt(0, 10, 10)
    sun.MakeLight().SetLightColor(0.8, 0.8, 0.8)
```

Lighting effects require light aware shaders. See `phong` and `normalMapped` shaders
from [`vu/shader.go`](https://github.com/gazed/vu/blob/master/shader.go).
See the [Lighting](Examples#lt) example.

![eg/lt.go](images/lt.png)

> __Future Possibilties__: _This is an area for lots of future work. More
> complicated lighting support involves enhancing the engine to support more
> [render passes](Render) and creating shaders that can handle multiple light
> sources._
