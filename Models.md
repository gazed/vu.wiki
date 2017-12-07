1. [Loading](#loading)
1. [Positioning](#positioning)
1. [Scaling](#scaling)
1. [Children](#children)
1. [Culling](#cull)
1. [Entities](#ent)

Models are sets of verticies, grouped into triangles, that form a 3D shape.
Model verticies are in local space, meaning relative to the center of
the model. Models need to be associated with a [Part](https://godoc.org/github.com/gazed/vu#Ent.AddPart)
in order to be positioned in world space, meaning relative to the center of the virtual world.

A Part has both a position and orientation in virtual space. Moving a Part that
has a model will reposition all the models verticies by the same amount,
effectively placing the entire model at a particular spot in a virtual world.
Similarly a model can be oriented to face a particular direction. A Part also
serves as the primary API for loading assets, like model vertex data, into the engine.

A Part is either created from a [Scene](Scenes) or another Part using
the [AddPart](https://godoc.org/github.com/gazed/vu#Ent.AddPart) method.

A Part by itself does nothing. By default a new Part is positioned at the
origin (0,0,0) looking down the positive X axis. A Part is expected to be
either associated with a 3D asset, or have children Parts associated
with 3D assets.

## Loading <a name="loading" />

Loading model assets is done using [MakeModel](https://godoc.org/github.com/gazed/vu#Ent.MakeModel)
on a Part. This method relies on convention in order to combine multiple assets into
a displayable model.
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

The most critical asset, and first parameter is the name of the shader.
The remaining variable number of parameters specify, in no particular order,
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

Refer to the following sections to see different how different combinations of
shaders and 3D produce different visual effects.
* [Strings](Strings) are used to display text in either 2D or 3D scenes.
* [Animations](Animations) are used to animated models.
* [Particles](Particles) are used to show effects using lots of small moving images.

## Positioning <a name="positioning" />

A Part has a location in 3D space. The location can be set once for static objects
or continuously updated for dynamic objects. Changing the location of a Part
affects its associated model and all models of any child Parts.
See [SetAt](https://godoc.org/github.com/gazed/vu#Ent.SetAt)

Similarly a Part has an orientation. Changing the direction it faces
affects its associated model and all models of any child Parts.
See [SetSpin](https://godoc.org/github.com/gazed/vu#Ent.SetSpin)

## Scaling <a name="scaling" />

Changing the default scale (1,1,1) of a Part affects its associated model
and all models of any child Parts. Scaling values larger than 1 make an model
larger. Use positive fractional amounts, between 0 and 1, to make a model smaller.
For example using scale values of 0.5 shrinks a model to half size, using values
of 2 doubles a models size.
See [SetScale](https://godoc.org/github.com/gazed/vu#Ent.SetScale)

## Children <a name="children" />

A Part can have child Parts. A Part is created with [AddPart](https://godoc.org/github.com/gazed/vu#Ent.AddPart)
can be used to call the `AddPart` method on itself to create a child part.
Any position or orientation changes to a parent Part apply to all child Parts.

See the [Scene Graph](Examples#sg) example for how changing the position and orientation
of a parent object also affects its child objects.

## Culling <a name="cull" />

A Part can be culled, which means any associated model is not rendered.
See [Cull](https://godoc.org/github.com/gazed/vu#Ent.Cull)

One technique is to have a parent Part as the root of all others so that
an entire group of child Part models can be quickly removed from the display.
This works because culling a Part also culls all of its children.

An example of this is [Random Level](Examples#-random-levels-rlgo). As each level
is created, all other levels are culled so they no longer appear on the screen.

## Entities <a name="ent" />

A model is an entity. A Scene is an entity. Most objects created by the vu
engine client code are considered entities. An entity is
an [`Ent`](https://godoc.org/github.com/gazed/vu#Ent) and is used to group
one or more pieces of client functionality.

It is your responsiblity to track which entities have been created with what
functional pieces. Methods on an `Ent` will work when the entity has been
initialized with the corresponding piece that supports the method.
An error is logged when a method does not find its expected functionality piece
within an entity.  For example Some entity methods like [Exists](https://godoc.org/github.com/gazed/vu#Ent.Exists)
work for any entity. Other methods like [Cam](https://godoc.org/github.com/gazed/vu#Ent.Cam)
only work for a Scene entity created with [AddScene](https://godoc.org/github.com/gazed/vu#Eng)
Both Scenes and Parts respond to the [AddPart](https://godoc.org/github.com/gazed/vu#Ent.AddPart)
method.

A Part based entity, representing a location and an orientation, can be
added to with following `Make*` methods:
```go
func (e *Ent) MakeActor(shader, actor string) *Ent
func (e *Ent) MakeBody(b Body) *Ent
func (e *Ent) MakeEffect(shader, texture string) *Ent
func (e *Ent) MakeLabel(shader, font string) *Ent
func (e *Ent) MakeLight() *Ent
func (e *Ent) MakeModel(shader string, attrs ...string) *Ent
```
The entity now responds to the methods specific to the added piece.
Some common entity combinations are:
* A Part by itself.
* A Part with a Model.
* A Part with a Model and a Body.
* A Part with an Actor.
* A Part with an Actor and a Body.
* A Part with a Label.
* A Part with a Light.
* A Scene by itself.
