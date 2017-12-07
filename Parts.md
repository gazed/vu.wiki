1. [Positioning](#positioning)
1. [Scaling](#scaling)
1. [Children](#children)
1. [Culling](#cull)

A Part (entity), always created with [AddPart](https://godoc.org/github.com/gazed/vu#Ent.AddPart),
has both a position and orientation in virtual space. Moving a Part that
has an associated [Model](Models) will reposition all the models verticies by
the same amount, effectively placing the entire model at a particular spot in
a virtual world.  Similarly a model can be oriented to face a particular direction.

A Part is either created using the [AddPart](https://godoc.org/github.com/gazed/vu#Ent.AddPart)
method either from a [Scene](Scenes) or another Part.

A Part by itself does nothing. By default a new Part is positioned at the
origin (0,0,0) oriented facing the positive X axis. A Part is expected to be
either associated with a 3D asset, or have child Parts associated
with 3D assets.

### Positioning <a name="positioning" />

A Part has a location in 3D space. The location can be set once for static objects
or continuously updated for dynamic objects. Changing the location of a Part
affects its associated model and all models of any child Parts.
See [SetAt](https://godoc.org/github.com/gazed/vu#Ent.SetAt)

Similarly a Part has an orientation. Changing the direction it faces
affects its associated model and all models of any child Parts.
See [SetSpin](https://godoc.org/github.com/gazed/vu#Ent.SetSpin)

### Scaling <a name="scaling" />

Changing the default scale (1,1,1) of a Part affects its associated model
and all models of any child Parts. Scaling values larger than 1 make an model
larger. Use positive fractional amounts, between 0 and 1, to make a model smaller.
For example using scale values of 0.5 shrinks a model to half size, using values
of 2 doubles a models size.
See [SetScale](https://godoc.org/github.com/gazed/vu#Ent.SetScale)

### Children <a name="children" />

A Part can have child Parts. A child Part is created when calling the
[AddPart](https://godoc.org/github.com/gazed/vu#Ent.AddPart) method on a Part entity.

can be used to call the `AddPart` method on itself to create a child part.
Any position or orientation changes to a parent Part apply to all child Parts.

See the [Scene Graph](Examples#sg) example for how changing the position and orientation
of a parent object also affects its child objects.

### Culling <a name="cull" />

Culling is used to control which models are rendered to a scene at any given time.
A Part can be culled, which means any associated model, and all child Parts
are not rendered.  See [Cull](https://godoc.org/github.com/gazed/vu#Ent.Cull)

One technique is to have a parent Part as the root of all others so that
an entire group of child Part models can be quickly removed from the display.
This works because culling a Part also culls all of its children.

An example of this is [Random Level](Examples#-random-levels-rlgo). As each level
is created, all other levels are culled so they no longer appear on the screen.
