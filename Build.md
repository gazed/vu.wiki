1. [Building](#building)
1. [OSX](#osx)
1. [WIN](#win)
1. [IOS](#ios)
1. [Assets](#assets)
1. [Extras](#extras)

Building is defined as the creation of the 3D application executable and
zipping the related 3D assets. The executable and assets are packaged as
part of a separate process, ie: when shipping to a specific App Store.

## Building <a name="building" />

Builds with Go can be done with terminal commands. This means a build can be
scripted using a language like `bash` or `Python`. Using a scripting language
avoids having to recompile build script changes.

Builds can be versioned in order to track user feedback and reproduce bug
reports. This is done by setting a global variable eg: `var version string`
at build time. The final version value can be edited directly in the build script
or can come from source control tags, eg: the output of `git describe`.

OS specific code is handled using default `go build` file conventions
and build constraints. For example the `$HOME/go/src/proj` client project
could have 3 files each with the same OS specific function. Only the file
appropriate for the OS/Device is included by `go build`.

```go
// file: os_windows.go
// savedir gives the application directory location for Windows.
//    win  : C:\Users\[USER]\AppData\Local\Proj\proj.save
func savedir() string {
    return path.Join(os.Getenv("LOCALAPPDATA"), "Proj")
}

// file: os_darwin_amd64.go
// savedir gives the application directory location for OSX.
//    osx   : /Users/[USER]/Library/Application\ Support/Proj/
func savedir() string {
    return path.Join(os.Getenv("HOME"), "Library/Application Support/Proj/")
}

// file: os_darwin_arm64.go
// savedir gives the application directory location for IOS.
//    ios   : /Users/[USER]/Library/Application\ Support/Proj/
func savedir() string {
    return path.Join(os.Getenv("HOME"), "Library/Application Support/Proj/")
}
```

## OSX <a name="osx" />

Builds on OSX need to use the system linker to produce a binary that is acceptable
to the Mac App Store.
```
go build -ldflags "-s -X main.version=1.0.0 -linkmode=external" -o target/proj proj
                               ^               ^                    ^          ^
                               |               |                    |          └ Your project ie: $HOME/go/src/proj
                               |               |                    └ Put the output executable somewhere disposable. 
                               |               └ OSX needs the clang linker to produce a valid binary.
                               └ You can set a program variable during the build!
```

## WIN <a name="win" />

Builds for Windows 10 PC's needs an extra flag to avoid having
a command console popup in addition to the application window.
```
go build -ldflags "-s -X main.version=1.0.0 -H windowsgui" -o target/proj proj
                          ^                     ^                    ^     ^
                          |                     |                    |     └ Your project ie: $HOME/go/src/proj
                          |                     |                    └ Put the output executable somewhere disposable. 
                          |                     └ Avoid consoles popping up when running.
                          └ You can set a program variable during the build!
```

## IOS <a name="ios" />

Building a Go executable for IOS involves cross compiling. The executable needs
to run on a ARM64 processor, but is built on a Mac that has a AMD64 processor.
A full download of Xcode provides the necessary ARM64 binaries. The long build command
below mainly deals with the paths to the right compiler and SDK libraries.
Each time Xcode is updated these paths can be found using:
```bash
xcrun --sdk iphoneos --find clang
xcrun --sdk iphoneos --show-sdk-path
```

The full build command sets environment variables as part of the command context.
```bash
env GOOS=darwin GOARCH=arm64 \\
CC=/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang \\
CXX=/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang \\ 
CGO_CFLAGS="-isysroot /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS11.1.sdk -arch arm64 -miphoneos-version-min=10.0" \\
CGO_LDFLAGS="-isysroot /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS11.1.sdk -arch arm64 -miphoneos-version-min=10.0" \\
CGO_ENABLED=1 \\
go build -ldflags "-s -w -X main.version=1.0.0" -o target/PROJ PROJ
```

## Assets <a name="assets" />

Creating and sharing a 3D Go program needs to ensure that the 3D [Assets](Assets)
are included as part of the build and that the assets can be located at runtime.
The vu engine handles this by convention, looking for the 3D assets
in multiple places:
* IOS expects to find `assets.zip` in the same directory as the executuable.
* MacOS expects to find `../Resources/assets.zip`
* Windows App Store builds `Assets/assests.zip`. Internally this is referenced
  as an absolute path based on the exe install location.
* Casual builds may include `assets.zip` as part of the binary as follows.
```bash
cat target/PROJ target/assets.zip > target/PROJwithZip
zip -A target/PROJwithZip
mv target/PROJwithZip target/PROJ
```
Note that production binaries expect to find all assets in a zip file with
the name `assets.zip`. Failing to find `assets.zip` in the above locations,
the vu engine asset loader looks for the files on disk as per
the [Assets](Assets) section.

Creating `assets.zip` is done as follows:
```bash
cp $HOME/go/src/PROJ
zip target/assets.zip models/* source/* images/* audio/*
```

## Extras <a name="extras"/>

A build script is a handy location for running consistency checks on
the project code. For example:
```bash
go fmt PROJ # A catch all for code formatting.
golint PROJ # golint is from https://github.com/golang/lint
```
