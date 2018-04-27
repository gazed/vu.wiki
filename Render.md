1. [Shadows](#shadows)
1. [Render to Texture](#portals)

A render pass is a traversal of all the [Scenes](Scenes), [Parts](Parts)
and associated [Models](Models) to generate the low level draw information
needed by the GPU and the [Shaders](Shaders). There may be more than one render
pass where later render passes consume output from previous render passes.
Examples of multiple rendering passes are rendering shadows and rendering
to a texture.

## Shadows <a name="shadows" />

Shadows are created by using one render pass to render objects from the
point of view of a light instead of the camera. This information is captured
in a shadow map and is used in a subsequent render pass to see if a shadow
is rendered on a surface or not.

Rendering shadows requires two different shaders: one shader that understands
how to generate shadow map information and another shader that displays shadows
by using the shadow map information. A vu engine implementation of these shaders
are called `castShadow` and `showShadow` are can be found
in [`vu/shadow.go`](https://github.com/gazed/vu/blob/master/shadow.go)

See [`Ent.SetShadows`](https://godoc.org/github.com/gazed/vu#Ent.SetShadows)
and the [Shadow Map](Examples#sm) example.

![eg/sm.go](images/sm.png)

## Render to Texture <a name="portals" />

Render to texture is rendering a scene, the same scene or different scene,
but instead of rendering to the screen, the render output is used to create
a texture image. This image can then be used as an input texture in a second
render pass by a different camera and a different scene.
```go
    scene0 := eng.AddScene().AsTex(true)  // render scene0 to a texture.
    ...
    scene1 := eng.AddScene()
    frame := scene1.AddPart()
    model := frame.MakeModel("textured", "msh:flipboard")
    model.SetTex(scene0) // use texture rendered from scene0.
```

This rendering technique is the essence of the popular Portal game.

See the [Render to Texture](Examples#tt) example.

![eg/tt.go](images/tt.png)

> __Future Possibilties__: _More render passes are needed to enable other
> rendering effects. Part of the work in adding render passes will be the design
> of an intuitive and generalized API for controlling and sequencing the render
> passes._
