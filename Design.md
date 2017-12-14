1. [Design Overview](#overview)
1. [Design Principles](#principles)
2. [Design Aspects](#aspects)
   * [Entities](#entities)
   * [Scenes](#scenes)
   * [Concurrency](#concurrency)

## Design Overview <a name="overview" />

The design overview is intended as a roadmap, identifying the major
pieces of functionality and how they relate to one another.
Refer to the [godoc](https://godoc.org/github.com/gazed/vu) for package specifics.

[[images/design-overview.png]]

From top to bottom:
* The 3D app is for you to create.
  Look at the `vu/eg` package for examples of small apps.
* Core packages are used and wrapped by the `vu` engine package which adds
  value and presents a unified API.
* Utility packages are optional support packages for 3D applications.
  They are not used by the core engine packages.
* The engine interacts with the user through a platform dependent OS.

## Design Principles <a name="principles" />

By design Vu is small, in total less than 25,000 lines of code, and partitioned
into recognizable areas like asset loading, OS integration, physics, etc.
The idea is that a tiny modular code base is more maintainable and usable by
a small team. Vu applies the
["Less is More"](http://commandcenter.blogspot.ca/2012/06/less-is-exponentially-more.html)
philosophy of Go to a 3D engine.

By design Vu is self contained. Vu not only actively avoids 3rd party dependencies,
but also attempts to minimize the technology base by using Go wherever possible.
Other languages are used only when necessary for OS or render specific integration.
Ideally being self contained with fewer dependencies and technologies results in:
* Quicker developer setup time.
* Less technology for developers to master.
* Complete control over the application and engine.

By design Vu is programmer centric.
For example, there is no 3D asset editor. A working application is used as an
editor replacement. Programmers create a working application with stub 3D assets.
Artists and modellers then polish and finish the application by replacing the
stub assets.

## Design Aspects <a name="aspects" />

Some engine design aspects  affect multiple files within the core `vu` package.
The following sections provide some pointers of where to look when dealing with
these core engine design aspects.

#### Entities <a name="entities" />

Vu internally groups application created instances, called [Entities](#Entities),
for easier processing. For example, physics bodies are grouped so they can be
processed by the physics simulation each update. The Vu entity component system
is centered in the following two classes:
* [`app.go`](https://github.com/gazed/vu/blob/master/app.go) Application facing
  API and overall entity component manager. Each entity component has its own
  specific manager.
* [`ent.go`](https://github.com/gazed/vu/blob/master/ent.go) Base entity class.

While entity component design can be used for optimization, the main goal
of it within Vu is to help with code composition and maintainability.

#### Scenes <a name="scenes" />

A scene is the engines intermediate view of application created instances
that have been associated with loaded assets. Processing a scene involves
transforming scene data so it can be easily managed by video and audio devices.
The scene graph (transform hierarchy) and scene manager can be found in:
* [`eng.go`](https://github.com/gazed/vu/blob/master/eng.go)  High level control
  of the timing loop that determines when to call Application update and when to
  render. Holds the root of the transform hierarchy.
* [`pov.go`](https://github.com/gazed/vu/blob/master/pov.go) Transform hierarchy
  nodes created by the Application. The hierarchy can be traversed to position
  3D objects in world space.
* [`scene.go`](https://github.com/gazed/vu/blob/master/scene.go) Scene and frame
  manager responsible for turning application created instances into render system draw calls.

#### Concurrency <a name="concurrency" />

Vu concurrency attempts to follow the Go best practice
of ["share memory by communicating"](https://blog.golang.org/share-memory-by-communicating).
There is one main thread and 2 goroutines that pass ownership of data
over channels:
* [`eng.go`](https://github.com/gazed/vu/blob/master/eng.go) Device facing main
  thread that handles all OS/GPU interaction.
* [`app.go`](https://github.com/gazed/vu/blob/master/app.go) Application facing
  state updater goroutine. All application visible API methods are handled here.
* [`loader.go`](https://github.com/gazed/vu/blob/master/loader.go) Disk based asset
  importer goroutine. Transform file assets into memory resident data.
