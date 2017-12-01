1. [Setup](#setup)
1. [Install](#install)
   * [MacOS](#macos)
   * [Windows](#windows)
   * [Vu](#vu)
1. [First Program](#hello)

# Setup <a name="setup" />

Setup the tools and libraries needed to create 3D applications with the vu engine:
the Go programming languague, developer tools like a complirer, a command line terminal,
and a text editor. Development assumes 64bit OS's and devices.

Ensure Go and the OS developer tools are installed before installing
the vu engine.

## Install <a name="install" />

The first step is to ensure the Go programming language is installed.
Download Go from [https://golang.org/doc/install](https://golang.org/doc/install)
using any browser.

If you've followed the go ["Test Your Installation"](https://golang.org/doc/install#testing)
instructions then your home go directory is ``$HOME\go`` and each directory
in ``$HOME\go\src`` is a separate go project.

### MacOS <a name="macos"/>

MacOS ships with a default terminal. MacOS needs gcc and git, both of which
are available in Xcode command line tools. Typing `gcc --version` or `git version`
from the terminal command line will prompt to install Xcode tools if it is not
already installed.

If you are developing for iOS then you will need the full
[XCode](https://developer.apple.com/xcode) install in order to cross compile
and create the ARM64 binaries needed by the iOS app store.

### Windows <a name="windows" />

Windows needs a terminal, gcc, git, and OpenAL.
One good possiblity for a terminal is the that comes with
[Git for windows](https://git-scm.com/download/win)
solving 2 tool dependencies with one download.

Windows also needs a gcc compiler. The one used to develop the engine is
from [http://tdm-gcc.tdragon.net](http://tdm-gcc.tdragon.net)
and installed at `c:/mingw64`.

Windows also needs to have OpenAL installed and the DLL made available to
the gcc compiler. Install [OpenAL](http://openal.org/downloads). Also copy the
64bit `OpenAL32.dll` to `c:/mingw64/x86_64-w64-mingw32/lib/OpenAL32.dll`

### Vu <a name="vu" />

Install the vu engine locally. The vu engine is available
from [github.com/gazed/vu](https://github.com/gazed/vu).
There are a couple of options to install it.

#### Option 1

Use `go get` to fetch a local copy of the vu engine code base.
vu will be installed in `$HOME/go/src/github.com/gazed/vu`
```bash
   go get github.com/gazed/vu
   go install github.com/gazed/vu
```

For this option, your vu based projects will have import statements like:
```go
import (
    "github.com/gazed/vu"
    "github.com/gazed/vu/math/lin"
)
```

The above import statements will also work if vu is vendored by creating
a copy in each project at:
```bash
   $HOME/go/src/(your project)/vendor/github.com/gazed/vu
```
Vendoring allows each of your projects to reference a different copy of the
vu code base. This ensures that your project will continue to work
even if the github version of the vu engine is updated.

#### Option 2

For more serious and long term development treat the vu code as your own
and place it at the same level as your other go projects.
```bash
   cd $HOME/go/src
   git clone github.com/gazed/vu
   go install vu
```
Note that this changes the import statements for your vu based projects
as follows:
```go
import (
    "vu"
    "vu/math/lin"
)
```

#### Run the Vu examples <a name="examples" />

First ensure the OS specific installations are complete.
See MacOS or Windows below. Then run the `vu/engine` examples.
```bash
   cd $HOME/go/src/github.com/gazed/vu/eg # (option 1)
   or
   cd $HOME/go/src/vu/eg # (option 2)

   go build
   ./eg tr
```

## First Program <a name="hello" />

Create a vu based project which opens a blank window labelled "Hello World".
This will work if the vu example programs work.
Create a `hello` project.
```bash
mkdir $HOME/go/hello
cd $HOME/go/hello
```

Create a file hello.go containing the following code:
```go
package main

import (
    "log" // standard Go libraries at the top of the imports.

    // separated from 3rd party libraries with a blank line.
    "vu" //  custom or 3rd party libraries at the bottom.
)

// main is startup method for a Go program. In this case program control is
// handed to the vu engine. The engine will initialize, and then call the
// hello.Create method once. The engine then repeatedly calls the hello.Update
// method many times a second.
func main() {
    if err := vu.Run(&hello{}); err != nil {
        log.Printf("hello: error starting engine %s", err)
    }
}

// User created structure that implements the vu.App interface.
type hello struct{}

// Create is called once to initialize program specific 3D and audio assets.
// This create opens a blank green window labelled "Hello World".
func (h *hello) Create(eng vu.Eng, s *vu.State) {
    eng.Set(vu.Title("Hello World"), vu.Color(0.1, 0.5, 0.1, 1))
}

// Update is called many (50 or so) times a second. It is used to
// change (animate) assets based on user input.
func (h *hello) Update(eng vu.Eng, in *vu.Input, s *vu.State) {}
```

Compile and run the program from the command line as follows:
```bash
go build
./hello
```
A small window will appear. It will have a green background and "Hello World"
as the title.
