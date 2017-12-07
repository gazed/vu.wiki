1. [Package](#package)
1. [Test](#test)
1. [Submit](#submit)

Packaging an application for the Windows 10 Store can be done by issuing
a sequence of commands from a terminal as shown below.
The commands are guidelines, not intended for copy-paste.
Please try each command by hand to ensure it works as expected before adding
them to your final build script.

Shipping to the Windows App Store requires that you are registered as a Windows
Developer. This allows you to to create an application placeholder in the
store and and upload your binary. It is also necessary to build and test on a
Windows 10 device.

## Package <a name="package" />

Extra resources like icons are needed to ship a binary to the
Windows 10 App Store. These are created as part of development and stored
in a `win` directory to be used by the build commands below.
The commands below refer to the following static resources:
```
   win/AppxManifest.xml  # XML describing your application.
   win/OpenAL32.dll      # Ship OpenAL with the app. Its not on Win10 by default.
   win/org50x50.png      # Company logo.
   win/PROJ.ico          # program icon.
   win/PROJ.rc           # winres resource build directives.
   win/icon150x150.png
   win/icon44x44.png
```
Refer to the Windows Developer documentation for details about
the contents of these files.

Notes:
* `PROJ` is replaced with your `$HOME/go/src/proj` project name.
* The commands below assume the binary and assets have already
  been created as per the [Build](Build) section.
* The commands below place all build output in a `target` directory.
  Cleaning up after a build can be done by deleting the `target` directory.

```bash
# Create the WIN application bundle directory structure.
mkdir target/PROJ.bundle/VFS
mkdir target/PROJ.bundle/VFS/SystemX64
mkdir target/PROJ.bundle/Assets

# Create the icon resource to include with the binary.
# then build the raw binary and cleanup the generated icon (windows resource) file.
windres win/PROJ.rc -O coff -o ../resources.syso
go build -ldflags "-s -X main.version=1.0.0 -H windowsgui" -o target/PROJ PROJ
rm ../resources.syso

# Create the WIN bundle by putting everything in the proper directories.
cp target/PROJ target/PROJ.bundle/PROJ.exe
cp target/assets.zip target/PROJ.bundle/Assets/
cp win/OpenAL32.dll target/PROJ.bundle/VFS/SystemX64/
cp win/Appxmanifest.xml target/PROJ.bundle/AppxManifest.xml
cp win/org50x50.png target/PROJ.bundle/
cp win/icon150x150.png target/PROJ.bundle/
cp win/icon44x44.png target/PROJ.bundle/
makeappx pack -d target/PROJ.bundle -p target/PROJ.appx

# Build a separate exe that will work outside the store.
# by combining the exe and the assets.
cat target/PROJ target/assets.zip > target/PROJZ
zip -A target/PROJZ
mv target/PROJZ target/PROJ.exe
```
Disclaimer: the above command line `zip` utility used on windows was
from [Info-Zip](http://www.info-zip.org). Not every `zip` command was
able to handle zipping the assets together with the executable.

## Test <a name="test" />

Testing can be done by running the executable on a windows 10 device.
You can also run the test suite on your build output to ensure it will pass
basic Windows Store validation.
```bash
appcert reset
appcert test -appxpackagepath /c/Users/Fe/code/src/PROJ/etc/target/PROJ.appx \
             -reportoutputpath /c/Users/Fe/code/src/PROJ/etc/target/appcert.xml
```

## Submit <a name="submit" />

Windows apps must be submitted for review before they can be sold on the
Windows App store. This can be done from the Dashboard while logged in as
a Windows developer. Upload the `target/PROJ.appx` file.
