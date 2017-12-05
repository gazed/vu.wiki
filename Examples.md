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

<div>

### Triangle: [tr.go](https://github.com/gazed/vu/blob/master/eg/tr.go) <a name='tr'/>

<img align="right" src="images/tr.png height=100 width= 100" />
Triangle renders a spinning coloured triangle using OpenGL. Demonstrates
how to allocate, populate, and bind vertex buffers as well as shader programs.
Demonstrates rotation using quaternions. A form of "hello world" for 3D programs.

</div>

### Shader Fire [sf.go](https://github.com/gazed/vu/blob/master/eg/sf.go) <a name='sf'/>

Demonstrates shader only rendering using a shader that was once available
on [https://www.shadertoy.com](https://www.shadertoy.com).

<div align="right"><img src="images/sf.png" /></div>

### Ray Trace [rt.go](https://github.com/gazed/vu/blob/master/eg/rt.go) <a name='rt'/>

Included as a reminder of how raytracing, based on a classic
example, is very different from a normal rendering engine.

<div align="right"><img src="images/rt.png" /></div>

## Engine Examples <a name='vuEngine'/>

Engine examples take advantage of the main vu package. These examples create and
register with the vu engine. They then communicate with the engine through the
Create and Update methods on the Eng and Pov instances.

### Billboarding & Banners [bb.go](https://github.com/gazed/vu/blob/master/eg/bb.go) <a name='bb'/>

Demonstrates rendering strings in 2D and 3D. Also demonstrates billboards which
are 2D images that always face the viewer so that they appear 3D.

<div align="right"><img src="images/bb.png" /></div>

### Lighting [lt.go](https://github.com/gazed/vu/blob/master/eg/lt.go). <a name='lt'/>

Demonstrates different lighting shaders. Diffuse, Gouraud, Phong, and Normal Map.
Shader code in [shader.go](https://github.com/gazed/vu/blob/master/shader.go)

<div align="right"><img src="images/lt.png" /></div>

**Random Levels** [rl.go](https://github.com/gazed/vu/blob/master/eg/rl.go). <a name='rl'/>
Demonstrates a 2D overlay representing a 3D maze based on a 2D generated grid.
This also shows model culling based on distance to camera.
<img align="right" src="images/rl.png">

**Hex Grid** [hg.go](https://github.com/gazed/vu/blob/master/eg/hg.go). <a name='hg'/>
Demonstrates potential handling for 2D hex grid based games.
<img align="right" src="images/hg.png">

**Scene Graph** [sg.go](https://github.com/gazed/vu/blob/master/eg/sg.go). <a name='sg'/>
Demonstrates the engine scene graph. Rotating or moving a parent object affects the child objects.
<img align="right" src="images/sg.png">

**Collision Resolution** [cr.go](https://github.com/gazed/vu/blob/master/eg/cr.go). <a name='cr'/>
Demonstrates physics collisions for spheres and boxes.
<img align="right" src="images/cr.png">

**Terrain Map** [tm.go](https://github.com/gazed/vu/blob/master/eg/tm.go). <a name='tm'/>
Demonstrates a 3D terrain mesh generated from a procedurally generated height map.
<img align="right" src="images/tm.png">

**Particle System** [ps.go](https://github.com/gazed/vu/blob/master/eg/ps.go). <a name='ps'/>
Demonstrates both GPU based and CPU based particles. Particles are generally
expected to be lightweight, using but a single vertex per particle.
<img align="right" src="images/ps.png">

**Ray Cast** [rc.go](https://github.com/gazed/vu/blob/master/eg/rc.go). <a name='rc'/>
Demonstrates mouse picking which is the ability to figure out which 3D objects
are hit when clicking the mouse.
<img align="right" src="images/rc.png">

**Sky Dome** [sd.go](https://github.com/gazed/vu/blob/master/eg/sd.go). <a name='sd'/>
Demonstrates adding a sky-dome to a 3D scene. It also demonstrates flying around
using a combination of the right mouse and keys.
<img align="right" src="images/sd.png">

**Model Animation** [ma.go](https://github.com/gazed/vu/blob/master/eg/ma.go). <a name='ma'/>
Demonstrates models being animated using a separate bone system. Engine support
for model animations can be found in all major engine systems: loading animation
data, updating the animation data each tick, and using animation aware shaders.
<img align="right" src="images/ma.png">

**Flow Field** [ff.go](https://github.com/gazed/vu/blob/master/eg/ff.go). <a name='ff'/>
Demonstrates a flow field AI where multiple objects are able to find their way
to a single goal.
<img align="right" src="images/ff.png">

**Render to Texture** [tt.go](https://github.com/gazed/vu/blob/master/eg/tt.go). <a name='tt'/>
Demonstrates a multi-render pass technique of rendering one object to a texture
and then using the texture in as a UV mapped texture on a second object.
<img align="right" src="images/tt.png">

**Shadow Map** [sm.go](https://github.com/gazed/vu/blob/master/eg/sm.go). <a name='sm'/>
Demonstrates a multi-render pass technique where some objects are rendered from
the point of view of the light and the resulting depth data is used in a shader
to determine shadows on another object.
<img align="right" src="images/sm.png">

**Super Shapes** [ss.go](https://github.com/gazed/vu/blob/master/eg/ss.go). <a name='ss'/>
Explores procedurally generating and rendering shapes.
<img align="right" src="images/ss.png">