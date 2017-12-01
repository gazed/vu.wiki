1. [Package](#package)
1. [Test](#test)
1. [Submit](#submit)

What follows are the commands needed to create and ship a MacOS Go application.

These are more guidelines than an just copying and pasing the commands below.
Try each command by hand to ensure it works, adding them to your build script
as you progress.

Likewise you will need to create the static resources needed
to package your application. The commands below used the following:

## Package <a name="package" />

Extra resources like icons are needed to ship a binary to the Mac App Store.
These are created as part of development and stored in an `macos` directory to
be used by the build commands below. The commands below refer to the following
static resources:
```
   macos/Entitlements.plist
   macos/Info.plist
   macos/PROJ.icns
```

Refer to the Apple documentation as to the contents of the above files.

Notes:
*  You will need an Apple Developer Account (yearly fee) in order
   to create the necessary provisioning profiles and code signing identities.
* `PROJ` is replaced with your `$HOME/go/src/proj` project name.
* `XXX`, `YYY` are replaced with your developer and distribution code signing names.

```bash
    # create the OSX application bundle directory structure.
    mkdir target/macos/PROJ.app/Contents/MacOS
    mkdir target/macos/PROJ.app/Contents/Resources

    # create the osx bundle by putting everything in the proper directories.
    cp macos/Info.plist  target/macos/PROJ.app/Contents/
    cp target/PROJ       target/macos/PROJ.app/Contents/MacOS/PROJ
    cp target/assets.zip target/macos/PROJ.app/Contents/Resources/
    cp macos/PROJ.icns   target/macos/PROJ.app/Contents/Resources/PROJ.icns

    # Create a signed copy for self distribution.
    mkdir target/macos/dist
    cp -r target/macos/PROJ.app target/macos/dist/PROJ.app
    codesign -fv --entitlements macos/Entitlements.plist -s "Developer ID Application: XXX" target/macos/dist/PROJ.app
    productbuild --version 1.1 --sign "Developer ID Installer: XXX" --component target/macos/dist/PROJ.app /Applications target/macos/dist/PROJ.pkg

    # Create a signed copy for app store submission.
    mkdir target/macos/app
    cp -r target/macos/PROJ.app target/macos/app/PROJ.app
    codesign -fv --entitlements macos/Entitlements.plist -s "3rd Party Mac Developer Application: YYY" target/macos/app/PROJ.app
    productbuild --version 1.1 --sign "3rd Party Mac Developer Installer: YYY" --component target/macos/app/PROJ.app /Applications target/macos/app/PROJ.pkg
```

## Test <a name="test" />

Testing on a PC can be done by running the executable.

Checking signing compliance can be dome with:
```bash
    codesign --verify --deep --strict --verbose=2 target/PROJ.app
```

## Submit <a name="submit" />

MacOS apps must be submitted for review before they can be sold on the Mac App store.
This can be done from an Xcode Tool called Application Loader:
`Xcode menu : Open Developer Tool : Application Loader`

Alternatively you can download just the Application Loader from Apple instead of
a full Xcode download. From within Application Loader upload the signed app
store submission `target/macos/app/PROJ.pkg`.
