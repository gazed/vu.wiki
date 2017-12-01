1. [Render Passes](#passes)
1. [Shadows](#shadows)
1. [Render to Texture](#portals)

## "Render Passes" <a name="passes" />

One render pass is a single traversal of all the Scenes, PoV's
and associated models. Multiple render passes are needed when some
of the models information is needed for a future effect.
Good examples of this are shadows and rendering to a texture.

## Shadows <a name="shadows" />

Shadows are created by using one render pass to rendering objects from the
point of view of a light. This information is captured in what is called a
shadow map and can be used in a subsequent render pass to see if a shadow
should be rendered on a surface or not. The shadow map information is captured
using the color values in a texture.

This takes a dedicated shader that understands how to generate shadow
map information and another shader that understands how to use shadow
map information.

See [SetShadows](https://godoc.org/github.com/gazed/vu#Ent.SetShadows)

See the [Shadow Map vu/ps.go](Examples#ps) example.
![eg/ps.go](images/ps.png)]

## Render to Texture <a name="portals" />

Render to texture is rendering a scene, the same scene or different scene, from
one camera, but instead of rendering to the screen, the output is used to create
a texture image. This image can then be used as a texture in a second render pass
from a differnt camera and a different scene.

This rendering technique is the essence of the popular Portal game.

See the [Render to Texture vu/tt.go](Examples#tt) example.
![eg/tt.go](images/tt.png)]
