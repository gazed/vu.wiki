1. [Labels](#labels)
1. [Signed Distance Field](#sdf)

Strings deals with displaying text strings in a 3D application.
Strings can be used to display information as a 2D overlay on top of
the rendered 3D scene, or as 3D strings on 3D surfaces. Strings are
displayed as a sequence of bitmapped character images. The vu engine helps
by generating a displayable image from string characters.

## Labels <a name='labels' />

Labels are created in the vu engine using
the [`Ent.MakeLabel`](https://godoc.org/github.com/gazed/vu#Ent.MakeLabel) method.
`MakeLabel` is a helper method that associates a normal string shader
with a bitmapped font image and a text font layout file.
For example:
```go
    banner = bb.ui.AddPart().SetAt(100, 100, 0)
    banner.MakeLabel("labeled", font).SetStr("Overlay Text")
                       ^         ^      ^
                       |         |      └ set the string to be displayed.
                       |         └ name of font file source/font.fnt and texture atlas images/font.png 
                       └ default string shader from vu/shader.go
```
The string in this case is being displayed as part of a 2D scene so the
z position is always 0. The x,y position values are specified in pixels
and relative to the bottom left corner of the screen.

See the [Billboards and Banners](Examples#bb) example for different types of
display strings.

![eg/bb.go](images/bb.png)

## Signed Distance Field <a name='sdf'/>

Signed distance fields help to display 3D strings, like lettering on walls.
Signed distance fields is a [Shader](Shaders) based algorithm combined with
specially generated font bit-mapped [Texture Atlas](Textures#atlas).
SDF mitigates the effects of pixelization when 3D fonts are viewed close-up.

Dealing with SDF strings instead of regular strings means:
* Using a a SDF aware shader: ie: `sdf` from [`shader.go`](https://github.com/gazed/vu/blob/master/shader.go).
* Creating and using corresponding SDF bitmapped font images.

Also refer to the [sdf](https://godoc.org/github.com/gazed/vu/tools/sdf)
utility which helps with generating SDF images and font files from
standard [BmFont](http://www.angelcode.com/products/bmfont) asset files.
