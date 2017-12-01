1. [Strings](#strings)
1. [Signed Distance Field](#sdf)

## Strings <a name='strings'/>

Strings deals with displaying text strings in a 3D application.
Strings can be used to display information as an 3D overlay ontop of
the rendered 3D scene.

Strings are created in the vu engine using
the [MakeLabel](https://godoc.org/github.com/gazed/vu#Ent.MakeLabel) method.
`MakeLabel` is a helper method that associates a normal string shader
with a bitmapped font image and a text font layout file.
For example:

```go
    banner = bb.ui.AddPart().SetAt(100, 100, 0)
    banner.MakeLabel("txt", font).Typeset("Overlay Text")
                       ^      ^      ^
                       |      |      └ method to set string to be displayed.
                       |      └ name of font file source/font.fnt and texture atlas images/font.png 
                       └ default string shader txt.vsh, txt.fsh from shader.go
```

The string in this case is being displayed as part of a 2D scene and always
sets the Z position to 0. The other position values are specified in pixels
and relative to the bottom left corner of the screen.

See the [Billboards vu/bb.go](Examples#bb) example for different types of strings.
![eg/bb.go](images/bb.png)

## Signed Distance Field <a name='sdf'/>

Signed distance fields are used to display 3D strings, like lettering on walls.
Signed distance fields is a shader based algorithm combined with specially generated
font bit-mapped images to mitigate the effects of pixelization when 3D fonts are
viewed from close distances.

The difference from regular fonts are:

* Use a a SDF aware shader: ie: `sdf` in [shader.go](https://github.com/gazed/vu/blob/master/shader.go).
* Create corresponding SDF bitmapped font images.
