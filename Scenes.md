1. [Camera](#camera)
1. [3D Scenes](#3D)
1. [2D Scenes](#2D)
1. [Lights](#lights)

Scenes organize 3D application objects for rendering by grouping 
[Models](Models) with a camera.
```go
    scene3D := eng.AddScene(vu.Scene3D) // Perspective projection.
    scene2D := eng.AddScene(vu.Scene2D) // Orthographic projection.
```

## Camera  <a name='Camera'/>

A [`Camera`](https://godoc.org/github.com/gazed/vu#Camera) represents the
location of the viewer. There is one camera for each scene.
2D and 3D scenes are created using different camera settings.

## 3D Scenes  <a name='3D'/>

A 3D scene groups 3D models with a 3D perspective camera. Cameras for 3D scenes
are positioned and rotated independently from models. Achieving smooth
and intuitive camera movement, often in response to user input, is one of your
3D application programming challenges.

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

Note that 2D cameras are not positioned. The X and Y values used to position
objects correspond to screen positions in pixels and are relative to the
top left corner of the screen.

## Lights <a name='lights'/>

Lights are added to a scene and work with shaders that support lighting.
Lights are positioned and oriented in 3D space. Lights and combined with
other properties like color and intensity. Light information is passed to
[Shaders](Shaders) where it is combined with a [Models](Models) color
information to create the final output color for a pixel.
