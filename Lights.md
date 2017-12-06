
Lights are added to emulate real world light sources. The vu engine sees a
light as a position in 3D space combined with other properties like a
light color.

Currently the vu engine supports a single light which is treated as a sun
at infinite distance. The light added to an existing Part to give it a position
and orientation in the virtual world.
```go
    sun := cr.scene.AddPart().SetAt(0, 10, 10)
    sun.MakeLight().SetLightColor(0.8, 0.8, 0.8)
```

Lighting effects require light aware shaders. See `gouraud` and `phong` shaders
from [shader.go](https://github.com/gazed/vu/blob/master/shader.go).

See the [Lighting](Examples#ps) example.

![eg/lt.go](images/lt.png)]

> _This is an area for lots of future work. More complicated lighting
>  support involves enhancing the engine, possible with more render pass
>  support and creating specialized shaders that can handle multiple
>  light sources._
