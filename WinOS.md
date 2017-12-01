1. [Package](#package)
1. [Test](#test)
1. [Submit](#submit)

Shipping to the Windows App Store requires that you sign up as a Windows
Developer and create the Store application. It also requires you to build
and test on a Windows 10 device.

## Package <a name="package" />

Extra resources like icons are needed to ship a binary to the
Windows 10 App Store. These are created as part of development and stored
in a `win` directory to be used by the build commands below.
The commands below refer to the following static resources:
```
   win/AppxManifest.xml
   win/OpenAL32.dll
   win/org50x50.png
   win/PROJ.ico
   win/PROJ.rc
   win/icon150x150.png
   win/icon44x44.png
```

Refer to the Windows Developer documentation as to the contents of these files.

Notes:
*  You will need an Windows Developer Account (one time) in order
   to upload apps to the Windows App Store.
* `PROJ` is replaced with your `$HOME/go/src/proj` project name.
* `XXX`, `YYY` are replaced with your developer and distribution code signing names.

```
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
    # Assumes assets have been zipped into target/assets.zip.
    cp target/jok.raw target/PROJ.bundle/jok.exe
    cp target/assets.zip target/PROJ.bundle/Assets/
    cp win/OpenAL32.dll target/PROJ.bundle/VFS/SystemX64/
    cp win/Appxmanifest.xml target/PROJ.bundle/AppxManifest.xml
    cp win/org50x50.png target/PROJ.bundle/
    cp win/icon150x150.png target/PROJ.bundle/
    cp win/icon44x44.png target/PROJ.bundle/
    makeappx pack -d target/PROJ.bundle -p target/PROJ.appx

    # Build a separate exe that will work outside the store.
    # Combine the exe and the assets. Need to redirect output for cat to work.
    cat target/PROJ target/assets.zip > target/PROJZ
    zip -A target/PROJZ
    mv target/PROJZ target/PROJ.exe
```

Disclaimer: the above command line zip utility used on windows was
from [Info-Zip](http://www.info-zip.org).

## Test <a name="test" />

Run the test suite on your build output to ensure it will pass
basic Windows Store validation.
```bash
    appcert reset
    appcert test -appxpackagepath /c/Users/Fe/code/src/jok/etc/target/JoK.appx \
                 -reportoutputpath /c/Users/Fe/code/src/jok/etc/target/appcert.xml
```

## Submit <a name="submit" />

Windows apps must be submitted for review before they can be sold on the
Windows App store. This can be done from the Dashboard while logged in as
a Windows Developer.
