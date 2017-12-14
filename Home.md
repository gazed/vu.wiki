[[images/logo-white.png]]

1. [Vu](#intro)
   * [Problem Domain](#problem)
   * [Background](#background)
   * [Thank You](#thanks)
2. [Manual](#manual)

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

### Problem Domain <a name="problem" />

There are plenty of large, capable, IDE based, and fully featured 3D engines,
both commercial and open source, able to meet the needs of big teams wishing
to use legacy languages. There was no agile, small-team, 3D engine based
on a modern programming language.

Vu directly addressed this problem.
* Vu is based on a modern compiled language with a [spec](https://golang.org/ref/spec) that
  can be read in an afternoon.
* Vu uses a small technology footprint such that Vu, a text editor, and a compiler is all
  that is necessary to build and ship a game. Vu avoids the time investment needed
  to master platform specific IDEs and game engine editors.
* Vu is maintainable and extendable. Given that the largest module is less than
  2,500 lines of code, a single programmer is able to form a good understanding
  of any given part in a few days.
* Vu provides small working examples to explore each 3D programming concept:
  audio, rendering, physics, loading assets, devices, scene graphs, lighting,
  shaders, etc..

### Background <a name="background" />

Vu originated from the desire to create 3D applications using the Go language.
Started in 2012 when Go version 1 became available, the engine and an example
application (game) Bampf were published on github in Sept of 2013.

Vu is currently used by [Galvanized Logic](http://galvanizedlogic.com)
to create 3D applications and games.

### Thank You <a name="thanks" />

Drops of Vu are made open source as a thank you and appreciation for the blogs
and articles from the truly incredible and talented 3D and Go programming communities.
The code base has links to background information and future possibilities.

Anything worthwhile in Vu can be attributed directly to this wealth of online support.
Any problems in Vu are purely the responsibility of the author.

## Manual <a name="manual" />

This wiki forms the manual for the vu engine. Its intent is to provide brief
introductions and overviews to the main 3D programming subject matter areas.
Based on your application needs and background experience, some subject areas,
like [Physics](#Physics), [Shaders](#Shaders), or shipping to an App Store,
may need to be supplemented with general search engine based research.

For the most part, the wiki pages attempt to be brief and provide links
to engine examples as the starting point for further study. API details are
available in the [godocs](https://godoc.org/github.com/gazed/vu).
