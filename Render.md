1. [Shadows](#shadows)
1. [Render to Texture](#portals)

A render pass is a single traversal of all the Scenes, Parts
and associated models. Multiple render passes are needed when a render
pass needs information that can only be created by a previous render pass.
Good examples of this are shadows and rendering to a texture.

## Shadows <a name="shadows" />

Shadows are created by using one render pass to rendering objects from the
point of view of a light. This information is captured in a shadow map
and can be used in a subsequent render pass to see if a shadow should
be rendered on a surface or not. The shadow map information is captured
using the color values in a texture.

This takes a dedicated shader that understands how to generate shadow
map information and another shader that understands how to use shadow
map information in order to render shadows.

See [SetShadows](https://godoc.org/github.com/gazed/vu#Ent.SetShadows)

See the [Shadow Map](Examples#sm) example.

![eg/sm.go](images/sm.png)]

## Render to Texture <a name="portals" />

Render to texture is rendering a scene, the same scene or different scene,
but instead of rendering to the screen, the output is used to create
a texture image. This image can then be used as a texture in a second render
pass by a different camera and a different scene.

This rendering technique is the essence of the popular Portal game.

See the [Render to Texture](Examples#tt) example.

![eg/tt.go](images/tt.png)]
