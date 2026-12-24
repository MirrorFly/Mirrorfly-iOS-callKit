# MirrorFlyCallKit 2.0.0

Binary Swift package of the MirrorFly call SDK for iOS. No source code is included.

## Requirements

- iOS 15 or later
- Built with Xcode 26.2; use this version of Xcode or later

## Installation

1. In Xcode choose File > Add Package Dependencies.
2. Add this package and select the `MirrorFlyCallKit` product for your app target.
3. `import MirrorFlyCallKit`

## Contents

| Framework | Version | Purpose |
|---|---|---|
| MirrorFlyCallKit | 2.0.0 | Call SDK |
| Realm | 10.54.6 | Call log database |
| RealmSwift | 10.54.6 | Call log database |
| LiveKitWebRTC | 1.0 | WebRTC |
| RustLiveKitUniFFI | - | Headers required by MirrorFlyCallKit |

`xcframeworks/` holds the frameworks used by a local package. `zips/` holds the same frameworks
compressed, for hosting on a server.

## Checking the version

```bash
/usr/libexec/PlistBuddy -c 'Print :CFBundleShortVersionString' \
  xcframeworks/MirrorFlyCallKit.xcframework/ios-arm64/MirrorFlyCallKit.framework/Info.plist
```

## Note

The package ships its own Realm and RealmSwift. Do not add another copy of Realm to the same app
(through Swift Package Manager or CocoaPods).

Third-party licenses are in the `LICENSE-*` and `NOTICE` files.
