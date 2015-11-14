## Design Aspects

Some engine design parts, like physics, rendering, loading, can be separately packaged.
and documented using go docs. Other engine design aspects are more nebulous
and spread over multiple files. The following sections provide some pointers
of what and where to look when dealing with these other design aspects.

1. <a href="#concurrency">Concurrency</a>
1. <a href="#entities">Entity Component System</a>
1. <a href="#scenes">Scenes</a>

<a name="concurrency" />
## Concurrency

Vu concurrency attempts to follow the Go best practice of ["share memory by communicating"](https://blog.golang.org/share-memory-by-communicating).
There are 3 goroutines that pass ownership of data over channels:
* machine (<tt>vu.go</tt>) Device facing main thread that handles all (OS/GPU) interaction.
* engine (<tt>eng.go</tt>) Applicationn facing state updater. All application visible API methods are handled here.
* loader (<tt>loader.go</tt>) Disk based asset importer used to transform file assets into memory based data.

<a name="entities" />
## Entity Component System

Internally Vu groups application created instances for easier processing.
For example, physics bodies are grouped and so they can be easily
processed by the physics simulation each update.
The Vu entity component system is centered in the following two classes:
* <tt>pov.go</tt> allows application to create engine instances like models, physics bodies, lights, etc.
         Internally it calls eng which slots the intances into different groups.
* <tt>eng.go</tt> groups different application instance for easier processing. Currently these are:

<a name="scenes" />
## Scenes

Rendered scenes are handled by the following classes:
* <tt>eng.go</tt> High level control of the timing loop that determines when to call Application update
                  and when to render. Holds the root of the transform hierachy (scene graph).
* <tt>pov.go</tt> Transform hierarchy nodes created by the Application. The hierarchy can be traversed
                  to position 3D objects in world space.
* <tt>scene.go>/tt> Scene manager responsible for turning application created instances into render system draw calls.