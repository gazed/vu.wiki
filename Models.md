
A Model is a set of verticies, grouped into triangles, that form a 3D shape.
Model verticies are in local space, meaning relative to the center of the model.
Models are associated with a [Part](Parts) in order to be positioned in world
space, meaning relative to the center of the virtual world.

[MakeModel](https://godoc.org/github.com/gazed/vu#Ent.MakeModel) is the
entity method for loading assets, like model vertex data, into the engine.
`MakeModel` relies on convention in order to combine multiple assets into a
renderable model.
```
    floor := bb.scene.AddPart()                         // Create the Part.
    floor.MakeModel("gouraud", "msh:floor", "mat:gray") // Associate a model.
                      ^          ^   ^        ^   ^
                      |          |   |        |   └ material asset file gray.mtl
                      |          |   |        └ tag for material .MTL file.
                      |          |   └ model asset file name floor.obj
                      |          └ tag for static .OBJ file.
                      └ shader files gouraud.vsh, grouraud.fsh from vu/shader.go
```

The most critical model asset, and first parameter is the name of the shader.
The remaining, variable number of parameters, specify, in no particular order,
the assets needed by the shader. For example the `gouraud` shader expects model
verticies which are supplied by the `floor` model. The `gouraud` model also needs
information on how to color the model and this is supplied by the `gray` material.

A different shader often implies a different set of assets. It is your
responsibility to match a shader with its required assets.
```
    kb := kc.ui.AddPart().SetScale(900, 255, 0).SetAt(450, 185, 0)
    kb.MakeModel("uv", "msh:icon", "tex:keyboard")
                  ^      ^   ^       ^   ^
                  |      |   |       |   └ texture image file name keyboard.png
                  |      |   |       └ tag for texture .PNG file.
                  |      |   └ model asset file name icon.obj
                  |      └ tag for static .OBJ file.
                  └ texture mapping shader uv.vsh, uv.fsh from vu/shader.go
```

Refer to the following sections to see different how different models,
ie: different combinations of shaders and 3D assets produce different
visual effects.
* [Strings](Strings) are used to display text in either 2D or 3D scenes.
* [Animations](Animations) are used to animated models.
* [Particles](Particles) are used to show effects using lots of small moving images.
