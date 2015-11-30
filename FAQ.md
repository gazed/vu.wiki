<a name='getStarted'/>
## How do I get started?

Go get the vu engine and run the examples as per the project README.
After that it depends on what you want to do. Some examples only use
subpackages like <tt>vu/device</tt> and <tt>vu/render/gl</tt>,
eg: <tt>rt.go tr.go</tt>. These have a main loop as seen below:
``` go
dev := device.New("App Title", 400, 400, 512, 512)
initialize()            // app specific: init render layer, scene, etc...
dev.Open()              // open window.
for dev.IsAlive() {
	updateState(dev)    // app specific.
	drawScene()         // app specific.
	dev.SwapBuffers()
}
dev.Dispose()
```

Most examples use the <tt>vu</tt> engine package and startup like.
``` go
app := &app{}
vu.New(app, "App Title", 400, 100, 800, 600)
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

<a name='whyEngine'/>
## Why create a new 3D engine?

In general the first rule of creating a 3D engine is: "don't create a 3D engine".
However, in the case of Vu, why is explained by the addictive
simplicity of the Go language: nicely commented on in
["F*ck you golang" by Roberto Zanotto](http://grokbase.com/t/gg/golang-nuts/157qh4h4wx/go-nuts-f-ck-you-golang).
Flee now to an engine with legacy language support while you still can.

<a name='garbageCollection'/>
## What about garbage collection?

Vu carefully allocates and keeps per update variables to avoid
garbage collection - since updates happen 50-60 times a second.

The other approach to garbage collection is to leave memory allocation to the Application.
For example all linear math instances, like vectors and matricies, must be explicitly created
thus avoiding side-effect or implicit allocation.

<a name='optimization'/>
## Is the engine optimized?

Enough for small applications. Internal optimization is overshadowed by application
and device specific needs related to the number of draw-calls and verticies.
For example mobile applications likely want to deal with hundreds of objects and thousands
of verticies rather than thousands of objects, and tens-of-thousands verticies
that a desktop can handle.

Additionally there is a cunning plan to take advantage of rapid hardware performance
improvements. The small applications created with Vu run quite well on 5 year
old hardware and have minimal processing impact on more recent machines
and this will only get better.

Minimizing optimization specific code is part of keeping the Vu code base maintainable.

<a name='newFeatures'/>
## What if I need a feature?

Always happy to help.
Raise a github issue or email problem.solved at galvanizedlogic.com.
