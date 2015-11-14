<a name='whyEngine'/>
## Why create a new engine?

In general the first rule of creating a game engine is: "don't create a game engine".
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
old hardware and have minimal processing impact on more recent machines-
and this will only get better.

Minimizing optimization specific code is part of keeping the Vu code base maintainable.

<a name='newFeatures'/>
## I need a feature? 

Always happy to help.
Raise a github issue or email problem.solved at galvanizedlogic.com.
