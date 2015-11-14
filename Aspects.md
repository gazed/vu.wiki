Some engine design parts, like physics, rendering, loading, etc. are packaged separately
and documented using go docs. Other engine design aspects are more nebulous
and touch multiple files. The following sections provide some pointers
of what and where to look when dealing with these other design aspects.

1. <a href="#concurrency">Concurrency</a>
1. <a href="#entities">Entity Component System</a>
1. <a href="#scenes">Scenes</a>

<a name="concurrency" />
## Concurrency

Vu concurrency attempts to follow the Go best practice
of ["share memory by communicating"](https://blog.golang.org/share-memory-by-communicating).
There are 3 goroutines that pass ownership of data over channels:
* machine (<tt>vu.go</tt>) Device facing main thread that handles all OS/GPU interaction.
* engine (<tt>eng.go</tt>) Application facing state updater. All application visible API methods are handled here.
* loader (<tt>loader.go</tt>) Disk based asset importer used to transform file assets into memory resident data.

<a name="entities" />
## Entity Component System

Vu internally groups application created instances for easier processing.
For example, physics bodies are grouped so they can be processed by the physics simulation each update.
The Vu entity component system is centred in the following two classes:
* <tt>pov.go</tt> Application facing API allowing the creation of engine instances
                  like models, physics bodies, lights, etc.
                  Internally it calls <tt>eng</tt> to group the instances.
* <tt>eng.go</tt> Groups different application instance for easier processing.

<a name="scenes" />
## Scenes

A scene is the engines intermediate view of application created instances associated with loaded assets.
Processing a scene involves massaging scene data into a form easily managed by video and audio devices.
The scene graph (transform hierarchy) and scene manager can be found in:
* <tt>eng.go</tt> High level control of the timing loop that determines when to call Application update
                  and when to render. Holds the root of the transform hierachy.
* <tt>pov.go</tt> Transform hierarchy nodes created by the Application. The hierarchy can be traversed
                  to position 3D objects in world space.
* <tt>scene.go</tt> Scene manager responsible for turning application created instances into render system draw calls.
