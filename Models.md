1. [Loading](#loading)
1. [Positioning](#positioning)
1. [Scaling](#scaling)
1. [Children](#children)
1. [Culling](#cull)

Models are sets of verticies, grouped into triangles, that form a 3D shape.
Model verticies are in local space, meaning relative to the center of
the model. Models need to be associated with a point-of-view (PoV) in order to
be positioned in world space, meaning relative to the center of the virtual world.

A PoV is a point-of-view, meaning that it is both a position in virtual space and
has a particular orientation. Moving a PoV that has a model will reposition all
the models verticies by the same amount, effectively placing the entire model
at a particular spot in a virtual world. Similarly a model can be oriented to
face a particular direction. A PoV also serves as the primary API
for loading assets, like model vertex data, into the engine.

A PoV is either created from a [Scene](Scenes) or another PoV using
the [AddPart](https://godoc.org/github.com/gazed/vu#Ent.AddPart) method.

A PoV by itself does nothing. By default a new PoV is positioned at the
origin (0,0,0) looking down the positive X axis. A PoV is expected to be
either associated with a 3D asset, or have children PoV's that are associated
with 3D assets.

## Loading <a name="loading" />

Loading model assets is done using [MakeModel](https://godoc.org/github.com/gazed/vu#Ent.MakeModel).
This method relies on convention in order to combine multiple assets into
a displayable model.
```
    floor := bb.scene.AddPart()                         // Create the PoV.
    floor.MakeModel("gouraud", "msh:floor", "mat:gray") // Associate a model.
                      ^          ^   ^        ^   ^
                      |          |   |        |   └ material asset file name gray.mtl
                      |          |   |        └ tag for material .MTL file.
                      |          |   └ model asset file name floor.obj
                      |          └ tag for static .OBJ file.
                      └ shader asset files gouraud.vsh, grouraud.fsh from vu/shader.go
```

The most critical asset, and first parameter is the name of the shader.
The remaining parameters specify the assets needed by the shader. For example the
gouraud shader expects model verticies which are supplied by the floor model.
The gouraud model also needs information on how to color the model and
this is supplied by the gray material.

A different shader often implies a different set of assets. It is the coders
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

Refer to the following sections to see different how different combinations of
shaders and 3D produce different visual effects.

* [Strings](Strings) are used to display text in either 2D or 3D scenes.
* [Animations](Animations) are used to animated models.
* [Particles](Particles) are used to animated models.

## Positioning <a name="positioning" />

A PoV has a location in 3D space. The location can be set once for static objects
or continuously updated for dynamic objects. Changing the location of a PoV
affects its associated model and all models of any child PoVs.
See [SetAt](https://godoc.org/github.com/gazed/vu#Ent.SetAt)

It is important to understand the difference between different coordinate spaces. 
For example model verticies are in local space, meaning relative to the center of
the model. PoVs are positioned in the world space, meaning relative to the center
of the virtual world. Moving a PoV that has a model will reposition all the models
verticies by the same amount, effectively placing the entire model at a particular
spot in a virtual world.
See [World](https://godoc.org/github.com/gazed/vu#Ent.World)

Similarly a PoV has an orientation. Changing the direction it faces
affects its associated model and all models of any child PoVs.
See [SetSpin](https://godoc.org/github.com/gazed/vu#Ent.SetSpin)

## Scaling <a name="scaling" />

Changing the default scale (1,1,1) of a PoV affects its associated model
and all models of any child PoVs. Scaling values larger than 1 make an model
larger. Use fractional amounts to make a model smaller. For example using
scale values of 0.5 shrinks a model to half size, using values of 2 doubles
a models size.
See [SetScale](https://godoc.org/github.com/gazed/vu#Ent.SetScale)

## Children <a name="children" />

A PoV can have child PoVs.
See [AddPart](https://godoc.org/github.com/gazed/vu#Ent.AddPart)
Any position or orientation changes apply to all child PoVs.

See the [Scene Graph vu/sg.go](Examples#sg) example for how changing the position and orientation
of a parent object also affects child objects.

## Culling <a name="cull" />

A PoV can be culled, which means any associated model is not rendered.
See [Cull](https://godoc.org/github.com/gazed/vu#Ent.Cull)

One technique is to have a parent PoV as the root of all others so that
an entire group of child PoV models can be quickly removed from the display.
This works because culling a PoV also culls all of its children.

An example of this is [Random Level vu/rl.go](Examples#rl). As each level
is created, all other levels are culled so they no longer appear on the screen.
