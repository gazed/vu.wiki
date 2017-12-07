1. [Camera](#camera)
1. [3D Scenes](#3D)
1. [2D Scenes](#2D)

Scenes are used to group a collection of [Parts](Parts) with a camera.
All the models associated with Parts in a scene are rendered using the scenes
camera. The camera represents the location of the viewer. Rotating the camera
around a scene of 3D models is equivalent to rotating the entire scene in the
opposite direction.

A scene must be created prior to creating Parts and loading assets.
```go
   scene3D = eng.AddScene()         // Perspective projection.
   scene2D = eng.AddScene().SetUI() // Orthographic projection.
```

A scene is then used to create Parts. The Parts are used to load models.
The vu engine renders, roughly once per display refresh, by iterating
over all the Part/models in each scene.
Parts that have been culled will be ignored.

## Camera  <a name='Camera'/>

There is one [Camera](https://godoc.org/github.com/gazed/vu#Camera) for each
scene. Cameras for 3D scenes are positioned and rotated independently from Parts.
Achieving smooth and intuitive camera movement, often in response to user input,
is one of your challenges for 3D application programming.
Different camera settings are used to render 2D and 3D scenes.

## 3D Scenes  <a name='3D'/>

A 3D scene groups 3D models with a 3D perspective camera.

```go
    scene := eng.AddScene()   // Scenes are 3D by default.
    scene.Cam().SetClip(0.1, 100).SetFov(60).SetAt(0, 10, 25)
```
3D cameras need a position and an orientation, ie: cameras are in a specific
location facing a specific direction. By default a camera is at the origin
(0,0,0) looking down the -Z axis.

By conventation a camera is always at the origin (0,0,0) in virtual space.
Moving a camera one way is done by moving the scene in the opposite direction
of the camera move. This way the camera stays at the same spot, but appears
to move. Camera rotations are handled in the same manner.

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
    banner.MakeLabel("txt", font).Typeset("Overlay Text")
```
The above code places a string label at position `100,100`, the bottom
left part of the display screen.
