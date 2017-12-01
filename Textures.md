1. [Texture Mapping](#uv)
1. [Billboards](#billboards)
1. [Texture Atlas](#atlas)
1. [Generated Textures](#gentex)

Textures are 2D images used in a number of possible ways within a 3D application.

## Texture Mapping <a name='uv'/>

Texture mapping is used to apply 2D square textures to 3D models.
and is provided as part of the `.OBJ` or `.IQM` model data.
The texture mapping information can be created using the same tool that created
the model. Basically each model vertex is assigned a 2D location in the texture
so that each triangle of 3 verticies gets a portion of the overal texture image.

Texture images for models don't always make sense as a standalone image.
For example the rat texture in the [vu/ma.go](Examples#ma):
[[https://github.com/gazed/vu/blob/master/eg/images/rat0.png]]

## Billboards <a name='billboards'/>

Billboards are 2D images that always face the viewer, giving the impression
of a 3D object while being very effecient in 3D resources. For example the
the spinning orange ball in [vu/bb.go](Examples#bb) uses only 4 verticies
while an actual sphere will need 100's of verticies in order to appear round.

Using billboards means using a billboard aware shader with 2D images.

Particles systems can make use of billboards such that the quad for
each particle always faces the user.

## Texture Atlas <a name='atlas'/>

A texture atlas combines multiple images into a single texture file.
This allows texture assets to load quicker and it also speeds up rendering
because the GPU only has to load a single texture for multiple 3D objects.
A texture atlas is used for bitmapped fonts.

An texture atlas can also be used to group image assets like icons. It is
far easier to manage 1 asset file with 64 icons than 64 icon asset files.

Code needs to know how to deal with a texture atlas.
and often need helper methods can be used as follows:
```go
    play := o.root.AddPart()
    iconFromAtlas(play, iconAtlas, playIcon, iconCols, iconRows)
```

Eventually include the client side helper functions, like the
following, will be included as part of the vu engine. This will happen as more
applications are created using vu and common patterns emerge.

```go
// iconFromAtlas creates a 2D icon using texture data from a texture atlas.
// Icons are expected to be square. Indicies start at the top left and move
// across columns before decending to the next row.
func iconFromAtlas(icon *vu.Ent, atlas string, index, rows, cols int) {
    model := icon.MakeModel("uv", "tex:"+atlas)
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

## Generated Textures <a name='gentex'/>

Textures can be created on the fly. This is done internally with vu engine
support for shadows. It can be done to display images generated from other
scenes, ie: [SetTex](https://godoc.org/github.com/gazed/vu#Ent.SetTex)

It can also be done within your 3D application using the
the [Set](https://godoc.org/github.com/gazed/vu#Texture) method to
associate a procedurally generated runtime texture with a model.
