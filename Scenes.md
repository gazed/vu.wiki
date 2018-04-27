1. [Camera](#camera)
1. [3D Scenes](#3D)
1. [2D Scenes](#2D)

Scenes organize 3D application objects for [Rendering](Render) by grouping a
collection of [Parts](Parts) and associated [Models](Models) with a camera.
```go
   scene3D = eng.AddScene()         // Perspective projection.
   scene2D = eng.AddScene().SetUI() // Orthographic projection.
```
The vu engine renders, roughly once per display refresh, using the scenes camera
and iterating over all the Part and Models in the scene.

## Camera  <a name='Camera'/>

A [`Camera`](https://godoc.org/github.com/gazed/vu#Camera) represents the
location of the viewer. There is one camera for each scene.
2D and 3D scenes are created using different camera settings.

## 3D Scenes  <a name='3D'/>

A 3D scene groups 3D models with a 3D perspective camera. Cameras for 3D scenes
are positioned and rotated independently from [Parts](Parts). Achieving smooth
and intuitive camera movement, often in response to user input, is one of your
3D application programming challenges. Note that rotating a camera around a
scene of 3D models is equivalent to rotating the entire scene in the opposite
direction.
```go
    scene := eng.AddScene()   // Scenes are 3D by default.
    scene.Cam().SetClip(0.1, 100).SetFov(60).SetAt(0, 10, 25)
```
3D cameras need a position and an orientation, ie: cameras are in a specific
location facing a specific direction. By default a camera is at the origin
(0,0,0) looking down the -Z axis.

By conventation a camera is always at the origin (0,0,0) in virtual space.
Moving a camera one way is accomplished by the vu engine moving the scene in the
opposite direction of the camera move. This way the camera stays at the same
spot, but appears to move. Camera rotations are handled in a similar manner.

## 2D Scenes  <a name='2D'/>

A 2D scene groups 2D or 3D models with an orthographic camera.
A 2D scene does not have depth. A common use for a 2D scene is to overlay
information on top of a 3D scene.
```go
    ui := eng.AddScene().SetUI() // SetUI says this is a 2D scene.
    ui.Cam().SetClip(0, 10)      // 2D scenes only need clip information.
```

Note that 2D cameras are not positioned. The X and Y values used to position
objects correspond to screen positions in pixels and are relative to the
bottom left corner of the screen.
```go
    banner = ui.AddPart().SetAt(100, 100, 0)
    banner.MakeLabel("labeled", font).SetStr("Overlay Text")
```
The above code places a string label at position `100,100`, the bottom
left part of the display screen.
