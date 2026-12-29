# MirrorFlyCallKit 2.0.3-beta.1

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
| MirrorFlyCallKit | 2.0.3 | Call SDK |
| Realm | 10.54.6 | Call log database |
| RealmSwift | 10.54.6 | Call log database |
| LiveKitWebRTC | 1.0 | WebRTC |
| RustLiveKitUniFFI | - | Headers required by MirrorFlyCallKit |

Xcode downloads the frameworks from this version's release and verifies their checksums.

## Checking the version

The package version is shown in Xcode under Package Dependencies.

## Note

The package ships its own Realm and RealmSwift. Do not add another copy of Realm to the same app
(through Swift Package Manager or CocoaPods).

Third-party licenses are in the `LICENSE-*` and `NOTICE` files.
