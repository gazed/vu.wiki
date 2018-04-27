1. [Texture Mapping](#uv)
1. [Billboards](#billboards)
1. [Texture Atlas](#atlas)
1. [Generated Textures](#gentex)

Textures are 2D images: art or photos, used in a number of possible ways
within a 3D application. A 3D application can also prodcedurally generate
a texture or create a texture by rendering to a texture instead of the screen.

The following sections describe some of the different aspects related to
3D application textures.

## Texture Mapping <a name='uv'/>

Texture mapping is used to apply 2D images to 3D [Models](Models).
The mapping data is provided as part of the `.OBJ` or `.IQM` asset files.
The texture mapping information can be created using the same tool that created
the model. Basically each model vertex is assigned a 2D location in the texture
so that each triangle of 3 verticies gets a portion of the overall texture image.
```go
    block := scene.AddPart()
    block.MakeModel("textured", "msh:icon", "tex:wall")
```
The `textured` shader above is a texture mapping aware shader that maps the
`wall` texture onto the `icon` model. The `textured` shader code can be found in
[`vu/shader.go`](https://github.com/gazed/vu/blob/master/shader.go).

Texture images for 3D [Models](Models) are intended to work with a particular
model and not as a standalone art piece, ie: the rat texture in the
[Model Animation](Examples#ma) example.

![](images/rat0.png)

## Billboards <a name='billboards'/>

Billboards are 2D images that always face the viewer. Billboards give the
impression of a 3D object, while being very effecient in 3D resources.
For example the spinning orange ball in the [Billboard](Examples#bb) example
uses only 4 verticies while an actual sphere would need 100's of verticies in
order to appear round.

Using billboards implies using a billboard aware shader that properly presents
the 2D images. [Particle](Particles) systems also make use of billboards ensuring
the backing quad for each particle always faces the user.

## Texture Atlas <a name='atlas'/>

A texture atlas combines multiple images into a single texture file.
This allows texture assets to load quicker. It also speeds up rendering
because the GPU can reuse a single texture for multiple 3D objects.
A texture atlas is also used for bitmapped [fonts](Assets#fonts).
A texture atlas can also be used to group image assets like icons. It is
far easier to manage one asset file with 64 icons than 64 icon asset files.

3D applications can benefit from utility methods that know how to deal
with a texture atlas. For example the following snippet associates a given
icon from the icon atlas for the icon model:
```go
    icon := o.root.AddPart()
    iconFromAtlas(icon, iconAtlas, playIcon, iconCols, iconRows)
```
The above code is helped by the following 3D client side functions:
```go
// iconFromAtlas creates a 2D icon using texture data from a texture atlas.
// Icons are expected to be square. Indicies start at the top left and move
// across columns before decending to the next row.
func iconFromAtlas(icon *vu.Ent, atlas string, index, rows, cols int) {
    model := icon.MakeModel("textured", "tex:"+atlas)
    model.GenMesh("icon" + strconv.Itoa(index))
    initIconMesh(model.Mesh())                    // called once.
    setIconImage(model.Mesh(), index, rows, cols) // called to change image.
}

// initIconMesh creates a mesh for displaying an image from an icon atlas.
// Which part of the atlas is determined by a followup call to setIconImage.
func initIconMesh(m *vu.Mesh) {
    vb := []float32{-0.5, 0.5, 0.0, 0.5, 0.5, 0.0, -0.5, -0.5, 0.0, 0.5, -0.5, 0.0}
    fb := []uint16{0, 2, 1, 1, 2, 3}
    m.InitData(0, 3, render.StaticDraw, false).SetData(0, vb)
    m.InitData(2, 2, render.StaticDraw, false) // SetData in setIconImage.
    m.InitFaces(render.StaticDraw).SetFaces(fb)
}

// setIconImage updates the mesh data texture coords to pick a particular
// image from an icon atlas. This will cause the mesh data to be resent to
// the GPU.
func setIconImage(m *vu.Mesh, index, rows, cols int) {
    w := 1.0 / float32(cols) // Number of rows in atlas.
    h := 1.0 / float32(rows) // Number of columns in atlas.
    u, v := float32(index%cols)*w, float32(index/cols)*h
    u1, v1 := u+w, v+h
    m.SetData(2, []float32{u, v, u1, v, u, v1, u1, v1})
}
```
Eventually, client side helper functions, like the above, may be included
as part of the vu engine. This will happen as more vu based applications are
created and common patterns emerge.

## Generated Textures <a name='gentex'/>

Textures can be created on the fly. This can be done to display images generated
from other scenes, ie: [`Ent.SetTex`](https://godoc.org/github.com/gazed/vu#Ent.SetTex)
It can also be done by creating images within your 3D application using
the standard Go [image](https://golang.org/pkg/image) package and then calling
the vu [`Texture.Set`](https://godoc.org/github.com/gazed/vu#Texture) method to
associate the image with a texture.
