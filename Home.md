[[images/logo-white.png]]

1. <a href="#intro">Vu</a>
1. <a href="#purpose">Why Use Vu?</a>
1. <a href="#problem">What Problem Does Vu Solve?</a>
1. <a href="#principles">Design Principles</a>
1. <a href="#how">How To Use Vu?</a>

<a name="intro" />
## Vu

Vu , virtual universe, provides 3D application support.
While Vu can be used to create computer games,
it can equally be used for scientific visualization, research purposes,
or as platform for teaching and learning 3D programming.

#### Vu History

Vu originated from the desire to create 3D applications using the Go language.
Started in 2012 when Go version 1 became available, the engine, and example
application (game) Bampf were published on github in Sep of 2013.

#### Thank You

The initial versions of Vu are open source in appreciation for the blogs
and articles made available by the truly incredible and talented 3D and Go
programming communities. The code base is scattered with links to
background information and future possibilities.

Anything worthwhile in Vu can be attributed directly to this wealth of online support.
Any problems in Vu are purely the responsiblity of the author.

<a name="purpose" />
## Why Use Vu?

Vu is intended for high velocity delivery of small 3D applications from individuals
or small teams of developers.
* Setting up the development environment can be as easy as installing Go and an OS specific compiler.
* Minimal dependencies - if it could be included in Vu it was - at least some of it.
  There is a math library, physics simulation, os device layer, rendering, asset loading, etc.
* Easy to extended. Individual applications are likely to need specific functionality.
  Vu is intended to be downloaded and modified to handle application specific support.

Vu attempts to benefit from Go - a modern general purpose programming language that provides:
* Excellent concurrency support.
* Excellent build, testing, and profiling support.
* Fast compiles.
* Programmer productivity.

<a name="problem" />
## What Problem Does Vu Solve?

Vu provides an alternative for small agile teams wishing to program 3D
applications in a modern systems language. There are plenty of large,
capable, and fully featured 3D engines, both commercial and open source,
that can meet the needs of larger teams wishing to use legacy languages.

Vu is for programmers that want to feel productive coding 3D applications instead of pushing
buttons in a 3D editor and/or OS specific IDE. Whether the feeling of productivity is justified
can be debated, and is likely related to the size of the application, since 3D editors and IDEs
do provide a heap of ready to use functionality.

<a name="principles" />
## Design Principles

By design Vu is small, less than 22000 lines of code, and partitioned into recognizable
areas like asset loading, OS integration, physics, etc. The idea is that the smaller
and more layered the code base, the more maintainable the code base by a small team.
This is also an attempt at applying the "Less is More" philosophy of Go.

By design Vu is self contained. Vu not only actively avoids 3rd party dependencies,
but also attempts to minimize the technology base. Go is used everywhere possible.
Other languages are used only where necessary for OS or render specific integration.
Ideally fewer dependencies and technologies results in:
* Quicker developer setup time.
* Less technology for developers to master.
* Complete control over the application and engine.

The cost of being small and self-contained is lack of functionality.
Attempting to provide more functionality increases the size and complexity...
and this has already been done by other 3D engines.
A side benefit of keeping to a small core set of functionality is that
the application itself will remain small.

<a name="how" />
## How To Use Vu?

Vu is very programmer centric.
While Vu is provided on github as a library, the intent is that each dev team will
download a copy and modify it to suit the need of their application suite.

#### The Game IS The Editor

Apologies up front to level designers and asset creators. There is a distinct lack of an application editor.
While less than ideal, indeed downright ugly, the lack of an editor can be worked around by using a
working application as a makeshift editor. Once provided with a working application and stub 3D assets,
artists and modellers can modify the stub assets to finalize the application.
