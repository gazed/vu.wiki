<a name='whyEngine'/>
## Why create a new engine?

In general the first rule of creating a game engine is: "don't create a game engine".
However, in the case of Vu, the why is nicely summarized in
["F*ck you golang" by Roberto Zanotto](http://grokbase.com/t/gg/golang-nuts/157qh4h4wx/go-nuts-f-ck-you-golang)
Its to late for me to be a successful C++/C# game programmer, but it may not be to late for you.
Flee now to one of the commercial engines while you still can.

<a name='garbageCollection'/>
## What about garbage collection?

This is a concern and is being handled mostly by carefully allocating and keeping anything
that needs to be reused each update - since updates happend 50-60 times a second.
Be aware of it, but overall there are likely many other areas for engine optimization
that need to be profiled and dealt with before garbage collection is an issue.

This is also handled by leaving memory allocation under control of the application.
This approach is apparent in the Vu linear math library where there is no side-effect or implicit allocation.

<a name='optimization'/>
## Is the engine optimized?

Minimal at best. In one sense, optimization is application specific,
related to the number of draw-calls and verticies. Mobile applications
likely deal with hundreds of objects and thousands of verticies rather
than thousands of objects, and tens-of-thousands verticies that a desktop can handle.

In another sense, performance is device dependent. Performance of the Vu engine
can be easily and massively increased by moving to a more powerfull machine.
The small applications that have been created with Vu run quite well on 5 year
old hardware and are have minimal processing impact on more recent machines
- and this will only get better.

Minimizing optimization specific code to where it best suits an the application
is part of keeping the Vu code base maintainable.
