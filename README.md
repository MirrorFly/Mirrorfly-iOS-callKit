<p align="center"><img src="https://dasa7d6hxd0bp.cloudfront.net/images/mirrorfly.webp" alt="MirrorFly" width="260"></p>

# MirrorFly iOS SDK For Video & Voice Calls

Add enterprise-grade voice and video calling to your iOS app with this step-by-step implementation guide.
This readme covers requirements, installation, project setup and the calling features.

## 🤹 Key Product Offerings

MirrorFly helps build omni-channel communication apps for any kind of business

- 🎯 [HD Video Calling](https://www.mirrorfly.com/video-call-solution.php) - Engage users over face-to-face conversations anytime, and from anywhere.
- 🦾 [HQ Voice Calling](https://www.mirrorfly.com/voice-call-solution.php) - Deliver crystal clear audio calling experiences with latency as low as 3ms.

## ⚒️ Call SDK for iOS

## Requirements

- iOS 15.0 or later
- Xcode 26.2 or later

The SDK is a binary Swift package. It contains the calling engine and its API, not a call screen; your app
builds the user interface.

## Things To Be Noted Before You Get Started

### SDK License Key

To integrate the MirrorFly SDK into your app, you need an SDK License Key. The MirrorFly server uses this
key to authenticate the SDK in your application.

To get the License Key:

1. Register [here](https://www.mirrorfly.com/contact-sales.php) to get a MirrorFly User account.
2. [Login](https://console.mirrorfly.com/) to your account.
3. Get the License key from the application **Info** section.

<p align="center"><img src="https://www.mirrorfly.com/docs/assets/images/license-key-a1173e922ebff14b6ae1a2428f822eec.png" alt="License key" width="520"></p>

## Integrate the SDK


**Step 1: Add the MirrorFlyCallKit package**

1. Open your project in Xcode and choose **File > Add Package Dependencies**.
2. Paste this URL in the search field:

```text
https://github.com/MirrorFly/Mirrorfly-iOS-callKit
```

3. Set **Dependency Rule** to **Exact Version** and enter `2.0.3`.
4. Click **Add Package**.
5. Select the **MirrorFlyCallKit** product, choose your app target and click **Add Package**.

**Step 2: Add the MirrorFlySDK package**

Repeat the same steps with this URL, **Exact Version** `1.0.1` and the **MirrorFlySDK** product:

```text
https://github.com/MirrorFly/MirrorFlyChatSDK
```

MirrorFlySDK configures the Call SDK and handles signalling. Initialize it with your license key and
register the user before making calls. MirrorFlySDK `1.0.1` works with MirrorFlyCallKit `2.0.3`; change
the two versions together.

Using `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/MirrorFly/Mirrorfly-iOS-callKit", exact: "2.0.3"),
    .package(url: "https://github.com/MirrorFly/MirrorFlyChatSDK", exact: "1.0.1"),
]
```

**Step 3:** Complete the project setup.

`Info.plist`:

| Key | Purpose |
|---|---|
| `NSCameraUsageDescription` | Video calls |
| `NSMicrophoneUsageDescription` | Audio and video calls |

Signing & Capabilities:

- **Background Modes:** Audio, Voice over IP, Remote notifications
- **Push Notifications**
- **App Groups** (needed for screen share and app extensions)

## Required permissions

```swift
import MirrorFlyCallKit

func checkCallPermissions() async -> Bool {
    let audio = await FlyCallManager.checkAudioPermission()
    let video = await FlyCallManager.checkVideoPermission()
    return audio && video
}
```

## Call events

Set the delegates once, for example after login.

```swift
import MirrorFlyCallKit

final class CallEvents: FlyCallDelegate {
    func didActiveParticipants(participant: [CallParticipant]) { /* build the call screen */ }
    func didParticipantConnected(participant: CallParticipant) { /* add a tile */ }
    func didParticipantDisConnected(participant: CallParticipant) { /* remove a tile */ }
    func didFailure(error: FlyCallException) { print(error.message) }
    func didCallSwitch(action: CallSwitchAction, fromUser: String, toUser: String) { /* audio to video */ }
    func didRoomIsRecording(isRecording: Bool, participant: CallParticipant?, status: String?) { }
}

let callEvents = CallEvents()   // keep a strong reference

func registerCallEvents() {
    FlyCallManager.setCallDelegate(callEvents)
}
```

Per participant changes (mute, video, speaking, status) come from `CallParticipantDelegate`:
call `participant.add(delegate:)`.

## Make your first call

```swift
import MirrorFlyCallKit

func startCall(to userId: String, video: Bool) {
    let params = FlySingleCallParams(calleeId: userId, isCameraEnabled: video, isMicrophoneEnabled: true)
    FlyCallManager.makeCall(flyCallParams: params) { isSuccess, participants, error in
        DispatchQueue.main.async {
            if isSuccess {
                // open your call screen with `participants`
            } else {
                print(error?.message ?? "Call failed")
            }
        }
    }
}
```


## Receive your first call

Incoming calls arrive as VoIP pushes. Register with PushKit, send the VoIP token to your server, and pass
each push to the SDK. iOS requires every VoIP push to be reported.

```swift
import MirrorFlyCallKit
import PushKit

final class VoIPPush: NSObject, PKPushRegistryDelegate {
    private let registry = PKPushRegistry(queue: .main)

    func start() {
        registry.delegate = self
        registry.desiredPushTypes = [.voIP]
    }

    func pushRegistry(_ registry: PKPushRegistry, didUpdate credentials: PKPushCredentials,
                      for type: PKPushType) {
        let token = credentials.token.map { String(format: "%02X", $0) }.joined()
        _ = token   // send this token to your server
    }

    func pushRegistry(_ registry: PKPushRegistry, didReceiveIncomingPushWith payload: PKPushPayload,
                      for type: PKPushType, completion: @escaping () -> Void) {
        let aps = payload.dictionaryPayload["aps"] as? [String: Any]
        if aps?["serverType"] as? String == "mf-callkit" {
            FlyCallVOIPManager.shared.processCallPayload(payload.dictionaryPayload, completion: completion)
        } else {
            FlyCallVOIPManager.shared.reportUnknownPush(completion: completion)
        }
    }
}
```

The SDK shows the system call screen. The user answers or declines there.

To show your own call screen once the call is answered:

```swift
import MirrorFlyCallKit

func observeIncomingCallUI() {
    presentInComingCallUICompletion = { participants, isSuccess in
        DispatchQueue.main.async { /* present your call screen */ }
    }
    dismissInComingCallUICompletion = {
        DispatchQueue.main.async { /* dismiss it */ }
    }
}
```

Missed calls and permission problems are reported through `FlyCallNotificationDelegate`
(`FlyCallManager.setCallNotificationDelegate(_:)`).

## Group call

```swift
import MirrorFlyCallKit

func startGroupCall(userIds: [String], groupId: String, video: Bool) {
    let params = FlyGroupCallParams(calleeIdList: userIds, groupId: groupId,
                                    isCameraEnabled: video, isMicrophoneEnabled: true)
    FlyCallManager.makeGroupCall(flyCallParams: params) { isSuccess, _, error in
        if !isSuccess { print(error?.message ?? "Group call failed") }
    }
}

func invite(userIds: [String]) {
    FlyCallManager.inviteParticipants(inviteUserList: userIds) { isSuccess, _, error in
        if !isSuccess { print(error?.message ?? "Invite failed") }
    }
}
```

## Meet link

A meet link is created before any call, to share and join later.

```swift
import MirrorFlyCallKit

func createMeeting() {
    FlyCallManager.createMeetLink { joinUri, error in
        if let error { print(error.message) } else { print(joinUri) }
    }
}
```

To join with a link:

```swift
import MirrorFlyCallKit

// Step 1: look up the call behind a link (who is already in it).
func previewCall(link: String) {
    FlyCallManager.subscribeCallEvent(callLink: link) { isSuccess, participants, error in
        if !isSuccess { print(error?.message ?? "Invalid link") }
    }
}

// Step 2: join.
func join(microphone: Bool, camera: Bool) {
    FlyCallManager.joinLink(isMicrophoneEnabled: microphone, isCameraEnabled: camera) { isSuccess, _, error in
        if !isSuccess { print(error?.message ?? "Join failed") }
    }
}
```

Scheduled and instant meetings are available from `FlyScheduleMeetingManager.shared`.

## Screen share

Full screen sharing (including other apps) needs a **Broadcast Upload Extension**. It captures the screen
and passes the frames to your app through a shared App Group.

### 1. Add the extension target

In Xcode choose File > New > Target > **Broadcast Upload Extension**. Untick "Include UI Extension".

| Item | Value |
|---|---|
| Bundle identifier | `<app bundle id>.broadcast` |
| Deployment target | iOS 15 or later |

### 2. App Group

Under Signing & Capabilities add **App Groups** to **both** the app and the extension, with the same group,
for example `group.<app bundle id>`. Register the extension App ID in your Apple Developer account, enable
App Groups for it and refresh the provisioning profiles.

### 3. Info.plist keys

App `Info.plist`:

```xml
<key>RTCAppGroupIdentifier</key>
<string>group.com.example.app</string>
<key>RTCScreenSharingExtension</key>
<string>com.example.app.broadcast</string>
```

Extension `Info.plist`:

```xml
<key>RTCAppGroupIdentifier</key>
<string>group.com.example.app</string>
<key>NSExtension</key>
<dict>
    <key>NSExtensionPointIdentifier</key>
    <string>com.apple.broadcast-services-upload</string>
    <key>NSExtensionPrincipalClass</key>
    <string>$(PRODUCT_MODULE_NAME).SampleHandler</string>
    <key>RPBroadcastProcessMode</key>
    <string>RPBroadcastProcessModeSampleBuffer</string>
</dict>
```

Do **not** add MirrorFlyCallKit or MirrorFlySDK to the extension target. iOS limits a broadcast extension
to 50 MB of memory.

### 4. Start and stop from the app

```swift
import MirrorFlyCallKit

func startSharing() {
    guard FlyCallManager.canStartLocalScreenShare() else { return }
    FlyCallManager.startScreenCapture { result in
        if case .failure(let error) = result { print(error.message) }
    }
}

func stopSharing() {
    FlyCallManager.stopScreenCapture()
}
```

iOS asks the user to start the broadcast. State changes arrive in
`didLocalScreenShareStateChanged(state:)`. The user can also stop from Control Center or the status bar.

### 5. Test

Use a real device; screen broadcast does not work on the simulator.

| Problem | Check |
|---|---|
| Broadcast starts but the others see nothing | App and extension use the same App Group, in capabilities and in both `Info.plist` files |
| Only your own app is shared | The extension is missing from the built app, or `RTCScreenSharingExtension` does not match its bundle id |
| Broadcast stops immediately | The extension links a large framework and exceeds the memory limit |

## Call recording

```swift
import MirrorFlyCallKit

func startRecording() {
    guard FlyCallManager.canStartCallRecording() else { return }
    FlyCallManager.startCallRecording { isSuccess, error in
        if !isSuccess { print(error?.message ?? "Recording failed") }
    }
}

func stopRecording() {
    FlyCallManager.stopCallRecording { isSuccess, error in
        if !isSuccess { print(error?.message ?? "Could not stop recording") }
    }
}
```

Everyone in the call is informed through `didRoomIsRecording(isRecording:participant:status:)`. Show a
recording indicator. Saved recordings are listed with `FlyScheduleMeetingManager.shared.getRecordings`.

## Call log

```swift
import MirrorFlyCallKit

let callLogQuery = FetchCallLogHistoryQuery(
    param: FlyCallLogParam(lastSyncTime: 0, direction: .backward, limit: 20))

func loadCallLog() {
    callLogQuery.getCallLog { isSuccess, logs, error in            // local database
        print(isSuccess, logs?.count ?? 0, error?.message ?? "")
    }
    callLogQuery.fetchAndPersistFromServer { isSuccess, logs, _ in  // refresh from server
        print(isSuccess, logs?.count ?? 0)
    }
}

func searchCallLog(_ text: String) {
    callLogQuery.searchCallLog(query: text) { _, logs, _ in print(logs?.count ?? 0) }
}

func deleteCallLog(ids: [Int64]) {
    callLogQuery.deleteCallLog(callIds: ids, clearAll: false)
}

func markAllRead() {
    callLogQuery.updateSeenStatusForCallLog(markAll: true)
    FlyCallManager.removeMissedCallCount()
}
```

For live updates implement `FlyCallLogDelegate` and register it with `FlyCallManager.setCallLogDelegate(_:)`.
The unread missed call count is `FlyCallManager.getMissedCallCount()`.

## Included frameworks

| Framework | Version | Purpose |
|---|---|---|
| MirrorFlyCallKit | 2.0.3 | Call SDK |
| Realm, RealmSwift | 10.54.6 | Call log database |
| LiveKitWebRTC | bundled | WebRTC |
| RustLiveKitUniFFI | bundled | Headers required by MirrorFlyCallKit |

Xcode downloads the frameworks from this version's release and verifies their checksums.

## Important

The package ships its own Realm and RealmSwift. Do not add another copy of Realm to the same app
(through Swift Package Manager or CocoaPods).

Third-party licenses are in the `LICENSE-*` and `NOTICE` files.
