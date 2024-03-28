Examples are small working programs used to demonstrate and test specific areas
of engine functionality. Please refer to the individual example source code for
more information.

1. [Base Package Examples](#noEngine)
1. [Engine Examples](#vuEngine)

## Base Package Examples <a name='noEngine'/>

Base engine examples are used to directly test the engine packages.

### <a name='au'></a> Audio: [au.go](https://github.com/gazed/vu/blob/master/eg/au.go) 

Audio plays a sound using only the `vu/audio` package.

### <a name='vv'></a> Vulkan Version [vv.go](https://github.com/gazed/vu/blob/master/eg/vv.go)

Tests the `vu/render` package by initializing Vulkan and printing the version on the console.
Essentially checks that Vulkan is available.

### <a name='sh'></a> Shell [sh.go](https://github.com/gazed/vu/blob/master/eg/sh.go)

Tests that the `vu/device` layer is working by creating a window and dumping
user input to the console.

## Engine Examples <a name='vuEngine'/>

Engine examples use the main engine game loop and all the engine sub-packages.

### <a name='kc'></a> Keyboard Controller [kc.go](https://github.com/gazed/vu/blob/master/eg/kc.go)

Demonstrates using the keyboard as a game controller.

![](images/kc.png)

### <a name='mh'></a> Monkey Heads [mh.go](https://github.com/gazed/vu/blob/master/eg/mh.go)

Demonstrates loading binary GLTF (GLB) files and rendering with Physically Based Render (PBR) shaders. 

![](images/mh.png)

### <a name='cr'></a> Collision Resolution [cr.go](https://github.com/gazed/vu/blob/master/eg/cr.go)

Demonstrates physics collisions for spheres and boxes.

![](images/cr.png)

### <a name='is'></a> Instanced Stars [is.go](https://github.com/gazed/vu/blob/master/eg/is.go)

Demonstrates instanced rendering by drawing over 9000 stars with a single Vulkan draw call.

![](images/is.png)
