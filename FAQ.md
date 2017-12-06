1. [How do I get started?](#getStarted)
1. [Why create a new 3D engine?](#whyEngine)
1. [What about garbage collection?](#garbageCollection)
1. [Is the engine optimized?](#optimization)
1. [What if I need a feature?](#newFeatures)

## How do I get started?  <a name='getStarted'/>

Go get the Vu engine and run the examples as per the project README.
After that it depends on what you want to do. Some examples only use
sub-packages like `vu/device` and `vu/render/gl`.
Most examples use the `vu` engine package and startup like.
``` go
vu.Run(&app{})
```
and run within the `vu.App` interface engine callbacks:
``` go
func (a *app) Create(eng vu.Eng, s *vu.State) {
    // app specific: one time callback to initialize state.
}
func (a *app) Update(eng vu.Eng, in *vu.Input, s *vu.State) {
    // app specific: recurring callback to update state.
}
```

## Why create a new 3D engine?  <a name='whyEngine'/>

In general the first rule of creating a 3D engine is: "don't create a 3D engine".
However, in the case of Vu, why is explained by the addictive
simplicity and productivity of the Go language. For small 3D applications,
often with minimal assets, a small technology stack can be more productive.
The Vu engine, based on Go and a simple command line edit-build-run work
cycle, meets the need for a small productive tech stack until something better,
even simpler, comes along.

The Vu engine, started when Go 1.0 was released, also had a goal of determining
whether or not Go was suitable for 3D application development? The answer is yes.

## What about garbage collection?  <a name='garbageCollection'/>

Vu carefully allocates and keeps per update variables to avoid
recurring allocation and garbage collection.

Where possible, memory allocation is explicit and left to the Application.
For example all linear math instances, like vectors and matricies,
must be explicitly created by the Application.

## Is the engine optimized?  <a name='optimization'/>

Enough for small applications. Internal optimization is overshadowed by application
and device specific needs related to the number of draw-calls and verticies.
For example mobile applications likely want to deal with hundreds of objects
and thousands of verticies rather than thousands of objects, and tens-of-thousands
vertices that a desktop can handle.
Minimizing optimization specific code is part of keeping the Vu code base maintainable.

Additionally there is a cunning plan to take advantage of rapid hardware performance
improvements. The small applications created with Vu run quite well on 5 year
old hardware and have minimal processing impact on more recent machines.
This will only get better.

## What if I need a feature?  <a name='newFeatures'/>

Always happy to help.
Raise a github issue or email problem.solved at galvanizedlogic.com.
