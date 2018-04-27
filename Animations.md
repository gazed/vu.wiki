1. [Interpolation](#interpolation)
1. [Animated Models](#bones)

Animations are used to gradually illustrate changes to a [Model](model) over a
number of updates rather than, for example, instantly moving a model from one
spot to another in a single update.

## Interpolation <a name="interpolation" />

Any [Model](model) can appear to be animated by changing its properties,
position, orientation, and scale, over time. Each time the engine calls
[`App.Update`](https://godoc.org/github.com/gazed/vu#App) the animation
advances by some amount.

Animations of 3D models can be done within your 3D application.
Animations work with some form of interpolation, the simplest being linear
interpolation. For example:
```go
// animate the 2D position.
func (a *moveFocus) animate() (done bool) {
    lint := float64(a.tick) / float64(a.maxTicks) // linear interpolation 0->1.

    // Interpolate position.
    rx := a.x0 + (a.x1-a.x0)*lint // x position linear interpolation.
    ry := a.y0 + (a.y1-a.y0)*lint // y position linear interpolation.
    a.focus.SetAt(rx, ry, a.z)    // The object being moved.

    // Return true if animation is finished.
    a.tick++
    return a.tick > a.maxTicks
}
```
The above code is part of an application specific animation class that is
called once to set some variables, and then called each update until
it finishes.

## Animated Models <a name="bones" />

Animated models changes the position of a models verticies from one pose to another. 
It is possible to have multiple animations for a single model. These can be used to 
make a 3D avatar appear to running or jumping.

Animated models are created in the vu engine using
[`Ent.MakeActor`](https://godoc.org/github.com/gazed/vu#Ent.MakeActor).
`MakeActor` is a helper method that associates a animation capable shader
with the model and animation assets. For example:
```go
    scene := eng.AddScene()
    part := scene.AddPart()
    part.MakeActor("animated", "runner")
```
Associates the `animated` shader from [`vu/shader.go`](https://github.com/gazed/vu/blob/master/shader.go)
with the animation asset available from `models/runner.iqm` and the model
texture asset from `models/runner0.png`.

An animated model requires the following:
* Model data and animation data created using a 3rd party tool like [Blender](https://www.blender.org).
* A shader that understands animation data. See the `anim` shader
  in [`vu/shader.go`](https://github.com/gazed/vu/blob/master/shader.go).
* Vu engine methods to create and control animations:
  [`Ent.EntMakeActor`](https://godoc.org/github.com/gazed/vu#Ent.MakeActor),
  [`Ent.EntAnimate`](https://godoc.org/github.com/gazed/vu#Ent.Animate),
  [`Ent.EntAction`](https://godoc.org/github.com/gazed/vu#Ent.Action),
  [`Ent.EntActions`](https://godoc.org/github.com/gazed/vu#Ent.Actions), and
  [`Ent.EntPose`](https://godoc.org/github.com/gazed/vu#Ent.Pose).

See the [Animated Models](Examples#ma) example.

![eg/ma.go](images/ma.png)
