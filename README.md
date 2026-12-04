# OpenPaaS

[SUD OpenPaaS](https://developer.sud.tech)

## Requirements

- iOS 15.0+ for the current binary SDK integration
- Xcode with the iOS SDK
- CocoaPods for the CocoaPods installation or the bundled QuickStart

## Installation

### Swift Package Manager

1. In Xcode, choose **File > Add Package Dependencies…** and enter the package URL.
2. Set the dependency rule shown below and add the product to your app target.

| Package URL | Dependency rule | Product |
| --- | --- | --- |
| `https://github.com/SUD-GLOBAL/sud-gi-ios.git` | Exact Version `3.1.0` | `SUDOPWrappedClientKit` |
| `https://github.com/SUD-GLOBAL/sud-gi-ios.git` | Exact Version `3.1.0` | `SUDGI` |
| `https://github.com/SUD-GLOBAL/sud-m-ios.git` | Exact Version `3.1.0` | `SUDM-admob` |

Add `SUDOPWrappedClientKit` to use the wrapper. It brings in `SUDGI 3.1.0`, `SUDCoreKit`, and `SUDReport` automatically. For direct SDK integration, add the `SUDGI` product. For a local checkout, choose **Add Local…** and select the `sud-gi-ios` root directory.

For AdMob advertising, add `SUDM-admob` to the same target. Add `-ObjC` under **Other Linker Flags** and keep `$(inherited)`. Set `GADApplicationIdentifier` and the applicable `SKAdNetworkItems` in your app's `Info.plist`. [AdMob setup guide](https://developers.google.com/admob/ios/quick-start#update_your_infoplist)

Use a single installation of the wrapper and its SDK dependencies in each app target. The bundled QuickStart uses CocoaPods. [Run QuickStart](#run-quickstart)

### CocoaPods

SUD SDK podspecs are published in the SUD public Specs repository. Keep the CocoaPods CDN source for third-party dependencies. Add the following to your `Podfile`, replacing `YourAppTarget` with your app target name:

```ruby
source 'https://github.com/SUD-GLOBAL/Specs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '15.0'
use_frameworks!

target 'YourAppTarget' do
  pod 'SUDGI', '~> 3.1.0'

  # Include this subspec when using AdMob advertising.
  pod 'SUDM/admob', '~> 3.1.0'
end
```

`SUDGI` brings in `SUDCoreKit` and `SUDReport`. `SUDM/admob` also brings in the Google Mobile Ads SDK. You do not need to declare the core or reporting components separately.

Then run:

```bash
pod install --repo-update
```

Open the generated `.xcworkspace` file instead of the `.xcodeproj` file.

## Run QuickStart

From the repository root:

```bash
cd project/Example/QuickStart
pod install --repo-update
open QuickStart.xcworkspace
```

Select the `QuickStart` scheme and an iOS 15.0+ simulator or device. For a device build, configure your development team and signing in Xcode.

The sample uses published `SUDGI` and `SUDM/admob` 3.1.x releases. `SUDOPWrappedClientKit` remains a local dependency at `../../SUDOPWrappedClientKit/` and is included in this repository.

To use local SDKs for development, place the SDK artifacts in `project/SUDSDK/`, uncomment the four local dependency lines in the sample Podfile and comment out the two remote SDK lines. Do not enable local and remote declarations for the same SDK at the same time. Run `pod install` after switching.

## Import

For the SwiftPM wrapper, use `@import SUDOPWrappedClientKit;` in Objective-C or `import SUDOPWrappedClientKit` in Swift.

In Objective-C, import the OpenPaaS header.

```objc
#import <SUDGI/SUDOP.h>
```

In Swift, import the SDK module.

```swift
import SUDGI
```

## Troubleshooting

If CocoaPods cannot find `SUDGI (~> 3.1.0)` or another newly published SDK version, check the public Specs source in your Podfile and run `pod install --repo-update`.

SUD SDK 3.1.x specifications are distributed through `https://github.com/SUD-GLOBAL/Specs.git`. Include this source before the CocoaPods CDN source; searching only the default CocoaPods source will not find these releases. The SUD Specs repository is public and requires no repository credentials.

For sample-specific instructions, see [QuickStart (中文)](project/Example/QuickStart/README.md) or [QuickStart (English)](project/Example/QuickStart/README_en.md).
