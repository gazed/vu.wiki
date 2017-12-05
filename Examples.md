Examples are small working programs used to demonstrate and test specific areas
of engine functionality. Examples are added and updated as engine functionality
is added or changed. Please refer to the individual example source code for
more information.

1. [Base Package Examples](#noEngine)
1. [Engine Examples](#vuEngine)

## Base Package Examples <a name='noEngine'/>

Base engine examples do not use the top level vu engine package, relying
directly on the render and device packages. They are used to test the base
packages and ensure usefulness independent from the main engine vu package.

[![eg/tr.go](images/tr.png)](https://github.com/gazed/vu/blob/master/eg/tr.go)
[eg/tr.go](https://github.com/gazed/vu/blob/master/eg/tr.go)
Render a spinning coloured triangle using OpenGL. Demonstrates how to allocate,
populate, and bind vertex buffers as well as shader programs. Demonstrates
rotation using quaternions. A form of "hello world" for 3D programs.

[![eg/sf.go](images/sf.png)](https://github.com/gazed/vu/blob/master/eg/sf.go)
[eg/sf.go](https://github.com/gazed/vu/blob/master/eg/sf.go)
Demonstrates shader only rendering using a shader that was once available
on [https://www.shadertoy.com](https://www.shadertoy.com).

[![eg/rt.go](images/rt.png)](https://github.com/gazed/vu/blob/master/eg/rt.go)
[eg/rt.go](https://github.com/gazed/vu/blob/master/eg/rt.go)
Included as a reminder of how raytracing, based on a classic example, is very
different from a normal rendering engine.

## Engine Examples <a name='vuEngine'/>

Engine examples take advantage of the main vu package. These examples create and
register with the vu engine. They then communicate with the engine through the
Create and Update methods on the Eng and Pov instances.

#### Billboards & Banners [bb.go](https://github.com/gazed/vu/blob/master/eg/bb.go) <a name='bb'/>

Demonstrates rendering strings in 2D and 3D. Also demonstrates billboards which
are 2D images that always face the viewer so that they appear 3D.
<div style="float:right"><img src="images/bb.png"></div>

[![eg/lt.go](images/lt.png)](https://github.com/gazed/vu/blob/master/eg/lt.go)
[eg/lt.go](https://github.com/gazed/vu/blob/master/eg/lt.go)
Demonstrates different lighting shaders. Diffuse, Gouraud, Phong, and Normal Map.
Shader code in [shader.go](https://github.com/gazed/vu/blob/master/shader.go)

[![eg/rl.go](images/rl.png)](https://github.com/gazed/vu/blob/master/eg/rl.go)
[eg/rl.go](https://github.com/gazed/vu/blob/master/eg/rl.go)
Demonstrates a 2D overlay representing a 3D maze based on a 2D generated grid.
This also shows model culling based on distance to camera.

[![eg/hx.go](images/hx.png)](https://github.com/gazed/vu/blob/master/eg/hx.go)
[eg/hx.go](https://github.com/gazed/vu/blob/master/eg/hx.go)
Demonstrates potential handling for 2D hex grid based games.

## sg.go <a name='sg'/>

[eg/sg.go](https://github.com/gazed/vu/blob/master/eg/sg.go) demonstrates the
engine scene graph. Rotating or moving a parent object affects the child objects.
[![eg/sg.go](images/sg.png)](https://github.com/gazed/vu/blob/master/eg/sg.go)

[![eg/cr.go](images/cr.png)](https://github.com/gazed/vu/blob/master/eg/cr.go)
[eg/cr.go](https://github.com/gazed/vu/blob/master/eg/cr.go)
Demonstrates physics collisions for spheres and boxes.

[![eg/tm.go](images/tm.png)](https://github.com/gazed/vu/blob/master/eg/tm.go)
[eg/tm.go](https://github.com/gazed/vu/blob/master/eg/tm.go)
Demonstrates a 3D terrain mesh generated from a procedurally generated height map.

[![eg/ps.go](images/ps.png)](https://github.com/gazed/vu/blob/master/eg/ps.go)
[eg/ps.go](https://github.com/gazed/vu/blob/master/eg/ps.go)
Demonstrates both GPU based and CPU based particles. Particles are generally
expected to be lightweight, using but a single vertex per particle.

[![eg/rc.go](images/rc.png)](https://github.com/gazed/vu/blob/master/eg/rc.go)
[eg/rc.go](https://github.com/gazed/vu/blob/master/eg/rc.go)
Demonstrates mouse picking which is the ability to figure out which 3D objects
are hit when clicking the mouse.

[![eg/sd.go](images/sd.png)](https://github.com/gazed/vu/blob/master/eg/sd.go)
[eg/sd.go](https://github.com/gazed/vu/blob/master/eg/sd.go)
Demonstrates adding a sky-dome to a 3D scene. It also demonstrates flying around
using a combination of the right mouse and keys.

[![eg/ma.go](images/ma.png)](https://github.com/gazed/vu/blob/master/eg/ma.go)
[eg/ma.go](https://github.com/gazed/vu/blob/master/eg/ma.go)
Demonstrates models being animated using a separate bone system. Engine support
for model animations can be found in all major engine systems: loading animation
data, updating the animation data each tick, and using animation aware shaders.

[![eg/ff.go](images/ff.png)](https://github.com/gazed/vu/blob/master/eg/ff.go)
[eg/ff.go](https://github.com/gazed/vu/blob/master/eg/ff.go)
Demonstrates a flow field AI where multiple objects are able to find their way
to a single goal.

[![eg/tt.go](images/tt.png)](https://github.com/gazed/vu/blob/master/eg/tt.go)
[eg/tt.go](https://github.com/gazed/vu/blob/master/eg/tt.go)
Demonstrates a multi-render pass technique of rendering one object to a texture
and then using the texture in as a UV mapped texture on a second object.

[![eg/sm.go](images/sm.png)](https://github.com/gazed/vu/blob/master/eg/sm.go)
[eg/sm.go](https://github.com/gazed/vu/blob/master/eg/sm.go)
Demonstrates a multi-render pass technique where some objects are rendered from
the point of view of the light and the resulting depth data is used in a shader
to determine shadows on another object.

[![eg/ss.go](images/ss.png)](https://github.com/gazed/vu/blob/master/eg/ss.go)
[eg/ss.go](https://github.com/gazed/vu/blob/master/eg/ss.go)
Explores procedurally generating and rendering shapes.