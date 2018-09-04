1. [AI](#ai)
   * [Paths](#paths)
   * [Flow Field](#flowfield)
1. [Ray Casting](#raycast)
1. [Sky Dome](#skydome)
1. [Procedural Generation](#synth)

Addition elements may be useful for some 3D applications.
These are provided by the vu engine as non-core utility methods and classes.
As per the wiki guidelines, each section is intended as the starting point
for further research and exploration.

## AI <a name="ai" />

Artificial Intelligence is used to make autonomous agents. It can also be used
to aid player character interaction where the player dictates a general goal
like "move to here" and the AI handles the rest.

Autonomous agents can appear to make decisions based on rules in behaviour trees.
See the behaviour classes in the [`vu/ai`](https://godoc.org/github.com/gazed/vu/ai)
package.

### Paths<a name="paths" />

Calculating paths from one location to the next is often used when
moving around in 2D levels with doors, walls, and other static elements that
block the way. Pathing can be used to move autonomous agents towards individual
goals and around any blocking elements.

See the astar.go `Find` method in the [`vu/ai`](https://godoc.org/github.com/gazed/vu/ai)
package.

### Flow Field <a name="flowfield" />

Flow fields are used to calculate all possible paths to a single goal.
This is used when there are many objects trying to get to the same place.
Flow fields can more efficient than calculating individual paths for
individual autonomouse agents. Flow fields needs to be regenerated when
the goal position changes.

The [Flow Field](Examples#ff) example demonstrates multiple objects traversing
a maze to reach a goal.

## Ray Casting <a name="raycast" />

Ray casting, also called mouse-picking, deals with using user-input,
like a mouse, to select something in a 3D scene. The mouse location is
used to generate a ray into the 3D scene. The ray is then intersected with
the objects in the scene and the closest object is the one hit.

The [Ray Cast](Examples#rc) example demonstrates this.

## Sky Dome <a name="skydome" />

A sky dome is used to add a background to a 3D scene. It is done using a camera
that is fixed in the center of a box or dome object. The box or dome object has
textures on the inside that look like a sky or some other desired backdrop.

```go
scene.AddSky().MakeModel("textured", "msh:dome", "tex:sky")
        ^                   ^          ^           ^
        |                   |          |           └ sky dome texture.
        |                   |          └ sky dome model.
        |                   └ standard texture shader.
        └ sky domes are drawn first using a special camera.
```
A sky dome is added using the [`Ent.AddSky`](https://godoc.org/github.com/gazed/vu#Ent.AddSky)
method so that the sky dome is drawn first and appears behind the 3D scene.
The sky dome camera uses the same orientation as the main scene camera so
that the sky is updated as the main camera spins around to look at the scene.

The [Sky Dome](Examples#sd) example demonstrates this.

## Procedural Generation <a name="synth" />

Procedural generation is the use of algorithms to create 3D assets like models
and textures. The [`vu/synth`](https://godoc.org/github.com/gazed/vu/synth)
package is a collection of utility classes and methods that help with
procedural generation.

[Terrain Map](Examples#tm) is an example of a randomly generated
height map that is used to create a model.

[Super Shapes](Examples#ss) is an example of using an algorithm to
generate 3D shapes.

[Random Level](Examples#rl) is an example of generating different 2D level
layouts, highlighting the [grid](https://godoc.org/github.com/gazed/vu/grid)
package.
