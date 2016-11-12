1. <a href="#overview">Design Overview</a>
2. <a href="#aspects">Design Aspects</a>
  * <a href="#concurrency">Concurrency</a>
  * <a href="#entities">Entity Component System</a>
  * <a href="#scenes">Scenes</a>

<a name="overview" />
## Design Overview

The design overview is intended as a roadmap, identifying the major
pieces of functionality and how they relate to one another.
Package specifics are documented using godoc.

[[images/design-overview.png]]

From top to bottom:
* The 3D app is for you to create.
  Look at the <tt>vu/eg</tt> package for examples of small apps.
* Core packages are used and wrapped by the <tt>vu</tt> engine package which adds
  value and presents a unified API.
* Utility packages are optional support packages for 3D applications.
  They are not used by the core engine packages.
* The engine interacts with the user through a platform dependent OS.

<a name="aspects" />
## Design Aspects

Some engine design aspects affect multiple files within the core vu package.
The following sections provide some pointers of where to look when dealing with these other design aspects.

<a name="concurrency" />
#### Concurrency

Vu concurrency attempts to follow the Go best practice
of ["share memory by communicating"](https://blog.golang.org/share-memory-by-communicating).
There are 3 goroutines that pass ownership of data over channels:
* machine <tt>vu.go</tt>. Device facing main thread that handles all OS/GPU interaction.
* engine <tt>eng.go</tt>. Application facing state updater. All application visible API methods are handled here.
* loader <tt>loader.go</tt>. Disk based asset importer used to transform file assets into memory resident data.

<a name="entities" />
#### Entity Component System

Vu internally groups application created instances for easier processing.
For example, physics bodies are grouped so they can be processed by the physics simulation each update.
The Vu entity component system is centered in the following two classes:
* <tt>pov.go</tt> Application facing API allowing the creation of engine instances
                  like models, physics bodies, lights, etc.
                  Internally it calls <tt>eng</tt> to group the instances.
* <tt>eng.go</tt> Groups different application instances for easier processing.

<a name="scenes" />
#### Scenes

A scene is the engines intermediate view of application created instances
that have been associated with loaded assets.
Processing a scene involves transforming scene data so it can be easily managed by video and audio devices.
The scene graph (transform hierarchy) and scene manager can be found in:
* <tt>eng.go</tt> High level control of the timing loop that determines when to call Application update
                  and when to render. Holds the root of the transform hierarchy.
* <tt>pov.go</tt> Transform hierarchy nodes created by the Application. The hierarchy can be traversed
                  to position 3D objects in world space.
* <tt>frame.go</tt> Scene and frame manager responsible for turning application created instances into render system draw calls.