[[images/logo-white.png]]

1. [Vu](#intro)
1. [What Problem Does Vu Solve?](#problem)
1. [Design Principles](#principles)
1. [Guidelines](#guidelines)
1. [Background](#background)

## Vu <a name="intro" />

Vu, virtual universe, is a 3D engine that accelerates the creation of 3D applications.
Vu can be used for creating computer games, 3D scientific research visualization platforms,
and as a base for teaching and learning 3D programming.

Vu is intended for high velocity delivery of small 3D applications by individuals
or small teams of developers.
* **Fast setup**. Setting up the development environment can be as easy as installing
  Go and an OS specific compiler.
* **Minimal dependencies**. Everything is included to minimize dependencies and
  avoid transitive dependency issues. There is a math library, physics simulation,
  OS device layer, rendering, asset loading, etc.
* **Easy to extend**. Vu is intended to be copied locally and modified to handle
  application specific needs.

Vu strengths and design are based on Go - a modern general purpose programming language that provides:
* Excellent concurrency support.
* Excellent core library, build, testing, and profiling support.
* A keen focus on programmer productivity that includes blazing compile times.

## What Problem Does Vu Solve?  <a name="problem" />

There was no agile small-team 3D engine based on a modern programming language.
There are plenty of large, capable, and fully featured 3D engines,
both commercial and open source, able to meet the needs of big teams
wishing to use legacy languages.

Vu directly addressed this problem.
* Vu is based on a modern compiled language with a [spec](https://golang.org/ref/spec) that
  can be read in an afternoon.
* Vu uses a small technology footprint such that Vu, a text editor, and a compiler is all
  that is necessary to build and ship a game. Vu avoids the time investment needed
  to master platform specific IDEs and game engine editors.
* Vu is maintainable and extendable. Given that the largest module is less than 2,500 lines of code,
  a single programmer is able to form a good understanding of any given part in a few days.
* Vu provides small working examples to explore each 3D programming concept:
  audio, rendering, physics, loading assets, devices, scene graphs, lighting, shaders, etc..

## Design Principles <a name="principles" />

By design Vu is small, in total less than 25,000 lines of code, and partitioned into recognizable
areas like asset loading, OS integration, physics, etc. The idea is that a tiny
modular code base is more maintainable and usable by a small team.
Vu applies the ["Less is More"](http://commandcenter.blogspot.ca/2012/06/less-is-exponentially-more.html)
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
Artists and modellers then polish and finish the application by replacing the stub assets.

## Guidelines <a name="guidelines" />

The wiki pages are guidelines. The intent of the wiki is to provide brief
introductions to 3D programming subject matter areas with respect to the Vu engine.
Each subject area, like Physics, Shaders, or shipping to an App Store, will need
to be supplemented with copiuous amounts of general background search engine
based reading.

For the most part, the wiki pages attempt to be brief and provide links
to engine examples as the starting place for further study.

## Background <a name="background" />

Vu originated from the desire to create 3D applications using the Go language.
Started in 2012 when Go version 1 became available, the engine and an example
application (game) Bampf were first published on github in Sept of 2013.

Vu is currently used by Galvanized Logic to create 3D applications and games.

#### Thank You

Drops of Vu are made open source as a thank you and appreciation for the blogs
and articles from the truly incredible and talented 3D and Go programming communities.
The code base has additional links to background information and future possibilities.

Anything worthwhile in Vu can be attributed directly to this wealth of online support.
Any problems in Vu are purely the responsibility of the author.
