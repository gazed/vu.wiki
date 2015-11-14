[[images/logo-white.png]]

1. <a href="#intro">Vu</a>
1. <a href="#purpose">Why Use Vu?</a>
1. <a href="#problem">What Problem Does Vu Solve?</a>
1. <a href="#principles">Design Principles</a>
1. <a href="#how">How To Use Vu?</a>

<a name="intro" />
## Vu

Vu, virtual universe, provides 3D application support.
While Vu can be used to create computer games,
it can equally be used for scientific visualization, research purposes,
and as platform for teaching and learning 3D programming.

#### Vu History

Vu originated from the desire to create 3D applications using the Go language.
Started in 2012 when Go version 1 became available, the engine, and example
application (game) Bampf were first published on github in Sep of 2013.

Vu is currently used by Galvanized Logic to create 3D applications and games.

#### Thank You

Drops of Vu are made open source as a thank you and appreciation for the blogs
and articles from the truly incredible and talented 3D and Go programming communities.
The code base is scattered with links to background information and future possibilities.

Anything worthwhile in Vu can be attributed directly to this wealth of online support.
Any problems in Vu are purely the responsiblity of the author.

<a name="purpose" />
## Why Use Vu?

Vu is intended for high velocity delivery of small 3D applications from individuals
or small teams of developers.
* Setting up the development environment can be as easy as installing Go and an OS specific compiler.
* There are minimal dependencies in order to avoid transitive dependency issues.
  If it could be included in Vu, it was - at least some of it.
  There is a math library, physics simulation, os device layer, rendering, asset loading, etc.
* Easy to extended. Vu is intended to be copied locally and modified to handle application specific needs.

Vu attempts to benefit from Go - a modern general purpose programming language that provides:
* Excellent concurrency support.
* Excellent build, testing, and profiling support.
* Improved programmer productivity.
* Fast compiles.

<a name="problem" />
## What Problem Does Vu Solve?

Vu provides an alternative for small agile teams wishing to program 3D
applications in a modern systems language. There are plenty of large,
capable, and fully featured 3D engines, both commercial and open source,
able to meet the needs of larger teams wishing to use legacy languages.

<a name="principles" />
## Design Principles

By design Vu is small, less than 22,000 lines of code, and partitioned into recognizable
areas like asset loading, OS integration, physics, etc. The idea is that a smaller
and layered code base is more maintainable by a small team. This is also an attempt at applying the
["Less is More"](http://commandcenter.blogspot.ca/2012/06/less-is-exponentially-more.html)
philosophy of Go.

By design Vu is self contained. Vu not only actively avoids 3rd party dependencies,
but also attempts to minimize the technology base by using Go whereever possible.
Other languages are used only where necessary for OS or render specific integration.
Ideally being self containted with fewer dependencies and technologies results in:
* Quicker developer setup time.
* Less technology for developers to master.
* Complete control over the application and engine.

The cost of being small and self-contained is lack of functionality by 
missing out on fully featured third party libraries.
Attempts to provide more functionality internally increases code size and complexity...
and this has already been done by other 3D engines.
Applications feeling constrained by the lack of functionality may just be signalling
the need to move to a more fully featured engine.

<a name="how" />
## How To Use Vu?

Vu is very programmer centric.
While Vu is provided on github as a library, the intent is that each dev team will
download a copy and modify it to suit the need of a specific application suite.

#### The Game IS The Editor

Apologies up front to level designers and asset creators. There is a distinct lack of an application editor.
While less than ideal, indeed downright ugly, the lack of an editor can be worked around by using a
working application as a makeshift editor. Once provided with a working application and stub 3D assets,
artists and modellers can modify the stub assets to finalize the application.
