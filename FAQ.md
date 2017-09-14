1. [How do I get started?](#getStarted)
1. [Why create a new 3D engine?](#whyEngine)
1. [What about garbage collection?](#garbageCollection)
1. [Is the engine optimized?](#optimization)
1. [What if I need a feature?](#newFeatures)

## How do I get started?  <a name='getStarted'/>

Go get the vu engine and run the examples as per the project README.
After that it depends on what you want to do. Some examples only use
sub-packages like <tt>vu/device</tt> and <tt>vu/render/gl</tt>.
Most examples use the <tt>vu</tt> engine package and startup like.
``` go
vu.Run(&app{})
```
and run within the <tt>vu.App</tt> interface engine callbacks:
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
simplicity and productivity of the Go language: nicely commented on in
["F*ck you golang" by Roberto Zanotto](http://grokbase.com/t/gg/golang-nuts/157qh4h4wx/go-nuts-f-ck-you-golang).

For small 3D applications, often with minimal assets, I find I am more productive
with a small technology stack, mainly Go in this case, and a simple command line
edit-build-run work cycle. Vu was created to meet that need until something better
comes along.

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