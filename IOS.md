1. [Package](#package)
1. [Test](#test)
1. [Submit](#submit)


Packaging an application for the iOS App Store can be done by issuing
a sequence of commands from a terminal as shown below.
The commands are guidelines, not intended for copy-paste.
Please try each command by hand to ensure it works as expected before adding
them to your final build script.

Shipping to the iOS App Store requires that you are registered for an Apple
Developer Account (annual fee). This allows you to to create an application
placeholder in the store and and upload your binary. It is also necessary
to build on a Mac and test on an iOS device.

## Package <a name="package" />

Extra resources like icons are needed to ship a binary to the iOS App Store.
These are created as part of development and stored in an `ios` directory to
be used by the build commands below. The commands below refer to the following
static resources:
```
   ios/Contents.json
   ios/Default-568h@2x.png
   ios/Info.plist
   ios/assetcatalog.plist
   ios/entitlements-dist.plist
   ios/entitlements.plist
   ios/icon_1024x1024.png
   ios/icon_120x120.png
   ios/icon_167x167.png
   ios/icon_76x76.png
   ios/icon_76x76x2.png
   ios/dev.mobileprovision
   ios/dist.mobileprovision
```
Refer to the Apple documentation as to the contents of the above files.

Notes:
* All of the xcrun tools are available as part of Xcode.
* `PROJ` is replaced with your `$HOME/go/src/proj` project name.
* `XXX`, `YYY` are replaced with your developer and distribution code signing names.
* The commands below assume the executable and assets have already
  been created as per the [Build](Build) section.
* The commands below place all build output in a `target` directory.
  Cleaning up after a build can be done by deleting the `target` directory.

```bash
# Create the necessary directory structure for packaging `$HOME/go/src/PROJ`.
mkdir target/ios/PROJ.app
mkdir target/ios/PROJ.pkg/Payload
mkdir target/ios/Images.xcassets/AppIcon.appiconset

# Move the binary and the zipped assets into the ios app package directory.
mv target/PROJ target/ios/PROJ.app/PROJ
cp target/assets.zip target/ios/PROJ.app/assets.zip
xcrun copypng -compress -strip-PNG-text ios/Default-568h@2x.png target/ios/PROJ.app/Default-568h@2x.png

# A minimum amount of application icons must be provided in order to pass
# application validation. Copy prepared icon assets and compile the asset catalog.
cp ios/Contents.json target/ios/Images.xcassets/AppIcon.appiconset/
cp ios/icon_120x120.png target/ios/Images.xcassets/AppIcon.appiconset/
cp ios/icon_167x167.png target/ios/Images.xcassets/AppIcon.appiconset/
cp ios/icon_76x76.png target/ios/Images.xcassets/AppIcon.appiconset/
cp ios/icon_76x76x2.png target/ios/Images.xcassets/AppIcon.appiconset/
cp ios/icon_1024x1024.png target/ios/Images.xcassets/AppIcon.appiconset/
xcrun actool --output-format human-readable-text --notices --warnings --output-partial-info-plist ios/assetcatalog.plist --app-icon AppIcon --compress-pngs --enable-on-demand-resources YES --target-device iphone --target-device ipad --minimum-deployment-target 11.0 --platform iphoneos --product-type com.apple.product-type.application --compile target/ios/PROJ.app target/ios/Images.xcassets

# Create the developer app. Note: could use plutil to convert the plist to binary.
cp ios/Info.plist target/ios/PROJ.app/Info.plist

# Use the developer profile to create a developer copy for testing.
# Note dev.mobileprovision was selected from ~/Library/MobileDevice/Provisioning\ Profiles/*.mobileprovision
cp ios/dev.mobileprovision target/ios/PROJ.app/embedded.mobileprovision
codesign -f --sign "iPhone Developer: XXX" --entitlements ios/entitlements.plist --timestamp=none target/ios/PROJ.app

# Create a separate app store submission. Use the distribution provisioning profile
# and the distribution entitilements. Note: dist.mobileprovision was selected from
# ~/Library/MobileDevice/Provisioning\ Profiles/*.mobileprovision
cp -r target/ios/PROJ.app target/ios/PROJ.pkg/Payload
cp ios/dist.mobileprovision target/ios/PROJ.pkg/Payload/PROJ.app/embedded.mobileprovision
codesign -vvv -f --sign "iPhone Distribution: YYY" --entitlements ios/entitlements-dist.plist --preserve-metadata=identifier,flags target/ios/PROJ.pkg/Payload/PROJ.app
# ditto instead of zip to produce an ipa binary recognized by the file command.
ditto -V -c -k --norsrc target/ios/PROJ.pkg target/ios/PROJ.ipa
```

## Test <a name="test" />

Testing is done on an iOS device: iPhone or iPad (A watch has yet to be tried).
The device also needs to have been added to your developer provisioning profile
using iTunes Connect.  Unlock your test iOS device and connect it to your
development computer.

Open `Xcode menu : Window : Devices and Simulators`

Select your device and install the developer package `target/ios/PROJ.app`.

## Submit <a name="submit" />

IOS apps must be submitted for review before they can be sold on the App store.
This can be done from an Xcode Tool called Application Loader:

`Xcode menu : Open Developer Tool : Application Loader`

From within Application Loader upload the signed app store submission
`target/ios/PROJ.ipa`.
