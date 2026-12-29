---
title: "Media control"
description: "API reference for SMeeting Swift SDK media methods on SMeetingEngine: camera and microphone, screen sharing including the macOS source overload and iOS full-screen broadcast, view capture, remote video and audio subscription and playback, and the MCU composite. Look up parameters and throws here."
---

The APIs on this page are all on `SMeetingEngine`. For usage, see [Media control](/en/meeting/swift/advanced/media-control) and [Video rendering](/en/meeting/swift/advanced/video-rendering).

`NativeVideoView` is an alias the SDK defines for rendering views; the actual type is SRTC's `SRTCVideoRenderer`.

---

### Camera

#### `requestOpenCamera(view:deviceId:preset:byAdmin:adminUid:publish:)`

Turns on the camera: asks the meeting for permission → starts capture → publishes. With `publish: false` it only captures for a preview, for device checks and settings page previews.

```swift
let track = try await meeting.requestOpenCamera()

// Preview only, without sending it to anyone (works before and during a meeting)
let preview = try await meeting.requestOpenCamera(view: previewView, publish: false)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView?` | No | Local preview view. In SwiftUI, pass `nil` and use `SRTCVideoView(track:)` instead |
| `deviceId` | `String?` | No | The camera to use, taken from `getDevices(kind: .videoInput)`; omit to use the default device |
| `preset` | `CameraPreset` | No | Capture preset, default `.h720p` |
| `byAdmin` | `Bool` | No | Whether this responds to the host's turn-on request, default `false` |
| `adminUid` | `String?` | No | ID of the host who sent the request; must be passed together when `byAdmin` is `true` |
| `publish` | `Bool` | No | Whether to open it as the meeting camera and publish it, default `true`; `false` only captures for a preview. Available since 1.9.0 |

**Returns:** `LocalCameraTrack` (you can ignore it, or read `meeting.cameraTrack` at any time)

**Throws:**

+ `SMeetingError.unauthorized`—the room has camera off for everyone with members not allowed to turn cameras back on themselves, and you're not the host / a co-host (not thrown with `publish: false`)
+ `SMeetingError.apiError(code:message:)`
+ Underlying errors when capture or publishing fails (the SDK has already rolled back automatically, so you don't need to call `closeCamera()`)

Calling it again while the camera is already on doesn't start another stream; if you pass a different `deviceId`, it switches to the target device.

Behavior of `publish: false`:

+ It doesn't ask the meeting for permission, doesn't publish, and doesn't fire camera state events; it works before and during a meeting. The host turning off your camera or disabling cameras for everyone doesn't affect a preview-only track
+ Calling it again later with `publish: true` "promotes" this track: it asks the meeting for permission and publishes the same track, without restarting capture
+ If the camera is already open as the meeting camera, calling it with `publish: false` just returns the track in use
+ Use [`isCameraOpened`](/en/meeting/swift/api-reference/SMeetingEngine#iscameraopened) to tell the two states apart; always close with `closeCamera()` (no "closed" event is fired for a preview-only camera)

If you opened the camera with the default `publish: true` before entering a meeting, calling it again after entering publishes it to the meeting.

---

#### `closeCamera()`

```swift
await meeting.closeCamera()
```

**Returns:** None; doesn't throw. It unpublishes, removes the renderer views, stops capture, and reports `userCameraStateDidChange`.

---

#### `switchCamera(deviceId:)`

```swift
try await meeting.switchCamera()                     // iOS: switch between front and back cameras
try await meeting.switchCamera(deviceId: deviceId)   // Switch to a specified device
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `deviceId` | `String?` | No | Target camera; when omitted on iOS, switches between the front and back cameras |

**Returns:** None

**Throws:** `SMeetingError.invalidState(_:)`—the camera isn't on yet (`deviceError` in 1.3.10 and earlier)

---

### Microphone

#### `requestOpenMic(deviceId:preset:byAdmin:adminUid:)`

```swift
let micTrack = try await meeting.requestOpenMic()
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `deviceId` | `String?` | No | The microphone to use, taken from `getDevices(kind: .audioInput)` |
| `preset` | `MicPreset` | No | Capture preset, default `.music` |
| `byAdmin` | `Bool` | No | Whether this responds to the host's turn-on request, default `false` |
| `adminUid` | `String?` | No | ID of the host who sent the request |

**Returns:** `LocalMicTrack` (returned since 1.9.0; you can ignore it)

**Throws:**

+ `SMeetingError.unauthorized`—the room has mute all on with members not allowed to unmute themselves, and you're not the host / a co-host
+ `SMeetingError.apiError(code:message:)`
+ Underlying errors when capture or publishing fails (the SDK rolls back automatically)

The microphone has **no** `publish: false`: on Apple platforms the microphone stays muted until it is published, and the recording pipeline outside a meeting doesn't start until you enter one, so testing the mic outside a meeting or capture-only isn't supported yet; see [Device checks](/en/meeting/swift/advanced/device-check).

---

#### `closeMic()`

```swift
await meeting.closeMic()
```

**Returns:** None; doesn't throw. It unpublishes, stops capture, and reports `userMicStateDidChange`.

---

### Screen sharing

> **Change in 1.3.5**: the `messageOnly` parameter and its mode have been removed from `requestShare`. To broadcast only the sharing status, use `requestShare(shareType: .whiteBoard)`; screen sharing still performs normal media capture and publishing. Remove `messageOnly: true` from old code or switch to whiteboard sharing.

#### `requestShare(shareType:preset:audioPreset:view:byAdmin:adminUid:)`

```swift
try await meeting.requestShare()
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `shareType` | `ShareType` | No | `.screen` (default) or `.whiteBoard` |
| `preset` | `ScreenPreset` | No | Capture preset, default `.h1080p` |
| `audioPreset` | `ScreenAudioPreset?` | No | Also share the computer's audio; pass `.default` to turn it on. Default `nil` (no audio). **macOS only**; available since 1.9.0 |
| `view` | `NativeVideoView?` | No | Local preview view |
| `byAdmin` | `Bool` | No | Whether this responds to the host's turn-on request, default `false` |
| `adminUid` | `String?` | No | ID of the host who sent the request |

**Returns:** None

**Throws:**

+ `SMeetingError.unauthorized`—the room has sharing disabled, and you're not the host / a co-host
+ `SMeetingError.invalidState(_:)`—you're already sharing
+ `SMeetingError.apiError(code:message:)`
+ Underlying errors when capture fails (for example, the user denied screen recording permission)

When `shareType` is `.whiteBoard`, no media stream is created; it only broadcasts the sharing status and triggers `roomShareDidStart`.

---

#### `requestShare(source:preset:audioPreset:view:byAdmin:adminUid:excludedWindowIds:excludesCurrentApplication:additionalWindowIds:)`

An overload that specifies the capture source, **macOS 12.3 and later only**.

```swift
let displays = try await ScreenCaptureSources.availableDisplays()
try await meeting.requestShare(source: displays[0])

// Share the whole screen while cutting out in-meeting windows (otherwise testing on the same machine creates an infinite mirror)
let ids = NSApplication.shared.windows
    .filter { $0.isVisible && $0.windowNumber > 0 }
    .map { UInt32($0.windowNumber) }
try await meeting.requestShare(source: displays[0], excludedWindowIds: ids)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `source` | `ScreenCaptureSource` | Yes | `DisplaySource` (display) or `WindowSource` (app window) |
| `preset` | `ScreenPreset` | No | Capture preset, default `.h1080p` |
| `audioPreset` | `ScreenAudioPreset?` | No | Also share the computer's audio; pass `.default` to turn it on. Default `nil`. Available since 1.9.0 |
| `view` | `NativeVideoView?` | No | Local preview view |
| `byAdmin` | `Bool` | No | Whether this responds to the host's turn-on request |
| `adminUid` | `String?` | No | ID of the host who sent the request |
| `excludedWindowIds` | `[UInt32]` | No | Your own windows to cut out when sharing the whole screen, as `UInt32(NSWindow.windowNumber)`; meaningless when capturing a single window. Default `[]` |
| `excludesCurrentApplication` | `Bool` | No | Set to `true` to go back to the old behavior of "not sharing the app at all"; `excludedWindowIds` is then ignored. Default `false` |
| `additionalWindowIds` | `[UInt32]` | No | Your own windows to capture together with a single shared window (such as an annotation overlay); add or remove them during sharing with `screenTrack?.updateAdditionalWindowIds(_:)`. Meaningless when sharing the whole screen. Default `[]`; available since 1.28.0 |

**Returns:** None

**Throws:** Same as the previous overload.

The computer's audio comes from the same capture as the picture: it is published with the share and stops with `stopShare()`. If publishing the audio fails, the share just continues without audio; the picture isn't affected.

<Warning>
Since 1.3.2 (SRTC 1.4.2), whole-screen sharing **includes your app's own windows by default**. The main in-meeting window is usually rendering remote video; if your UI has a sharing preview, or you're testing with two instances on the same machine, be sure to put these windows into `excludedWindowIds`; otherwise you get an infinite mirror.
</Warning>

---

#### `stopShare()`

```swift
await meeting.stopShare()
```

**Returns:** None; doesn't throw.

---

### View capture

The following APIs are available since **1.3.4**. The caller is responsible for rendering the view into `CVPixelBuffer`s and pushing frames continuously; the SDK only creates and publishes the video track, and doesn't grab frames from the view itself or save a local recording file.

#### `startViewCaptureShare()`

```swift
public func startViewCaptureShare() async throws -> LocalVideoTrack
```

**Parameters:** None.

**Returns:** The published `LocalVideoTrack`, with the track description `screen` and a degradation preference that maintains resolution. Calling it again returns the existing track.

**Throws:**

+ `SMeetingError.notInMeeting`—you haven't entered a meeting yet.
+ `SMeetingError.invalidState(_:)`—screen sharing is in progress (published). Having only called `prepareBroadcastShare` to keep a broadcast listener ready, before the user starts broadcasting, doesn't count: since 1.5.2 you can start view capture in that case (1.5.1 and earlier also threw here).
+ Underlying track publishing errors.

This API publishes the media track directly, without going through `requestShare()`'s flow of asking the meeting backend and notifying the sharing status. The caller should manage the sharing status according to its own business logic and make sure view capture and screen sharing are mutually exclusive; to switch to screen sharing, stop view capture first.

#### `stopViewCaptureShare()`

```swift
public func stopViewCaptureShare() async
```

**Parameters:** None.

**Returns:** None; doesn't throw. It tries to unpublish and clears the track and its renderers, without turning off or unpublishing the microphone track. The caller should also stop pushing frames.

View capture must be ended through this API; `stopShare()` can't be used instead.

---

### iOS full-screen sharing

The following APIs are available on iOS only and are used to share the entire system screen (on iOS, `requestShare()` can capture only your own app's content). You must integrate a Broadcast Upload Extension first; for the full steps, see [Screen sharing](/en/meeting/swift/advanced/screen-sharing).

#### `prepareBroadcastShare(appGroup:preset:)`

```swift
try await meeting.prepareBroadcastShare(appGroup: "group.your.app")
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `appGroup` | `String` | Yes | The App Group ID shared by the host app and the extension |
| `preset` | `ScreenPreset` | No | Capture preset, default `.h1080p` |

Sets up the listener for full-screen capture and waits for the user to start broadcasting from the system UI. **It doesn't notify the meeting backend or publish a track**—sharing hasn't started yet at this point. Just call it after entering the meeting; it returns idempotently if already listening or already sharing.

**Returns:** None

**Throws:** Underlying errors when the capture listener fails to be set up (for example, an incorrect App Group configuration).

---

#### `publishBroadcastShare(view:byAdmin:adminUid:)`

```swift
try await meeting.publishBroadcastShare()
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView?` | No | Local preview view, usually not needed |
| `byAdmin` | `Bool` | No | Whether this responds to the host's turn-on request, default `false` |
| `adminUid` | `String?` | No | ID of the host who sent the request |

Publishes the full-screen capture that's already producing frames to the meeting (backend + underlying SRTC channel). **Call it after receiving `shareBroadcastDidStart`**—that's the moment the user actually starts sharing. It returns idempotently if already published.

**Returns:** None

**Throws:**

+ `SMeetingError.invalidState(_:)`—`prepareBroadcastShare` hasn't been called yet
+ `SMeetingError.unauthorized`—the room has sharing disabled, and you're not the host / a co-host
+ `SMeetingError.apiError(code:message:)`

When publishing fails, the SDK rolls back the sharing status automatically.

---

#### `stopBroadcastListening()`

```swift
await meeting.stopBroadcastListening()
```

Stops listening for full-screen capture. Calling it while sharing is equivalent to `stopShare()`, and the listener won't be set up again automatically afterward. `exitRoom()` calls it automatically.

**Returns:** None; doesn't throw.

---

#### `requestShare(broadcastAppGroup:preset:view:byAdmin:adminUid:)`

```swift
try await meeting.requestShare(broadcastAppGroup: "group.your.app")
```

The one-step version: announces sharing to the meeting at the same time as setting up the listener.

<Warning>
The user may never tap the system pill, in which case the meeting is left with a sharing flag that has no video, and you have to withdraw it yourself with a timeout. **For meeting scenarios, use `prepareBroadcastShare` + `publishBroadcastShare`**; this overload is kept only for simple integrations that "don't care about the intermediate state."
</Warning>

---

#### `isShareBroadcastActive`

```swift
if meeting.isShareBroadcastActive { /* The screen is producing frames */ }
```

**Type:** `Bool` (read-only)

Whether iOS full-screen sharing is actually producing frames right now. After `prepareBroadcastShare`, this property stays `false` until the user taps "Start Broadcast" in the system pill. It's always `false` in in-app capture mode.

---

### Remote video

#### `subscribeRemoteVideoTrack(uid:trackDesc:)`

Subscribes to a remote video track without binding a renderer view.

```swift
let track = try await meeting.subscribeRemoteVideoTrack(uid: uid, trackDesc: .cameraBig)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `uid` | `String` | Yes | Remote member ID |
| `trackDesc` | `TrackDesc` | Yes | Track description, such as `.cameraBig` or `.screen` |

**Returns:** `RemoteVideoTrack`

**Throws:**

+ `SMeetingError.notInMeeting`
+ `SMeetingError.remoteTrackUnavailable(uid:desc:)`—the member doesn't have this track

---

#### `unsubscribeRemoteVideoTrack(uid:trackDesc:delayMs:)`

Unsubscribes unconditionally, regardless of whether any renderer view is still using it. The unsubscribe actually takes effect only after `delayMs`; subscribing to the same track again in the meantime cancels this unsubscribe and the video isn't interrupted.

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `uid` | `String` | Yes | Remote member ID |
| `trackDesc` | `TrackDesc` | Yes | Track description |
| `delayMs` | `Int` | No | Delay before release in milliseconds, default 2000 (configurable since 1.24.0); pass 0 to unsubscribe immediately. When paging a video wall, you can pass 3000 for the old page |

**Returns:** None

**Throws:** `SMeetingError.notInMeeting`. Returns silently when the track doesn't exist.

---

#### `startPlayRemoteVideo(view:uid:trackDesc:)`

Subscribes and binds the video to the renderer view you pass in; suited to UIKit / AppKit.

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView` | Yes | A renderer view already attached to the view hierarchy |
| `uid` | `String` | Yes | Remote member ID |
| `trackDesc` | `TrackDesc` | Yes | Track description |

**Returns:** `RemoteVideoTrack`

**Throws:** Same as `subscribeRemoteVideoTrack(uid:trackDesc:)`

---

#### `stopPlayRemoteVideo(view:uid:trackDesc:)`

Unbinds the renderer view. It actually unsubscribes **only when the track no longer has any renderer view**.

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView` | Yes | The renderer view to unbind |
| `uid` | `String` | Yes | Remote member ID |
| `trackDesc` | `TrackDesc` | Yes | Track description |

**Returns:** None

**Throws:** `SMeetingError.notInMeeting`

---

### Simulcast and encoding parameters

Since 1.24.0.

#### `switchRemoteVideoLayer(uid:trackDesc:to:)`

Actively switches the receiving layer of a remote video without resubscribing; the returned `RemoteVideoTrack` stays the same and rendering doesn't need to be rebound. When you subscribe to `.cameraBig`, the SDK has already declared the low stream as a candidate layer, and the SFU steps down automatically based on bandwidth. Use this when your app wants to decide based on the UI (for example, switch to the high stream when enlarging a tile and back to the low stream when returning to the grid). After switching, `meeting(_:didSwitchLayer:)` fires with `reason` set to `client`. The call returns immediately without waiting for the switch to complete.

Wangsu CDN meetings also support it since 1.30.0: the SDK starts pulling the target layer's stream, moves it onto the track **only after the target layer produces its first frame**, and then drops the original layer, so there's no black screen in between; consecutive calls within about 150ms are coalesced so only the last one runs; if connecting to the target layer fails or no frame arrives within 10 seconds, the SDK stays on the original layer and retries with backoff (up to 5 times); if the remote side unpublishes the layer currently being received, the SDK switches back automatically. For details, see [SRTC · Simulcast layer switching](/en/rtc/swift/advanced/call-quality#simulcast-switch-layers-manually).

```swift
try await meeting.subscribeRemoteVideoTrack(uid: uid, trackDesc: .cameraBig)
try meeting.switchRemoteVideoLayer(uid: uid, trackDesc: .cameraBig, to: .cameraSmall)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `uid` | `String` | Yes | Remote member ID |
| `trackDesc` | `TrackDesc` | Yes | The track description used when subscribing, usually `.cameraBig` |
| `target` | `TrackDesc` | Yes | The layer to switch to: `.cameraBig` / `.cameraSmall` |

**Throws:** `SMeetingError.notInMeeting`, `SMeetingError.remoteTrackUnavailable`; `SRTCError.transportNotReady` when the SeaStart signaling channel isn't ready; `SRTCError.invalidState` in Wangsu CDN meetings when this stream hasn't been subscribed yet. In 1.29.0 and earlier, Wangsu CDN meetings throw `SRTCError.engineNotSupported`.

#### `getRemoteVideoSubscribeHit(uid:trackDesc:)`

Returns the layer currently actually received for a subscribed remote video (for example, `.cameraSmall` when a `.cameraBig` subscription has been stepped down to the low stream). Returns `nil` when not subscribed, when no result has arrived yet on SeaStart, or when Wangsu hasn't connected yet (supported in Wangsu CDN meetings since 1.30.0; always `nil` before that).

#### `updateCameraEncoding(layers:degradationPreference:)`

Changes the local camera's encoding parameters per layer after publishing, without renegotiation. Layer 0 = high stream, 1 = low stream. For the `VideoLayerEncoding` parameters and behavior, see [SRTC · Adjust encoding parameters after publishing](/en/rtc/swift/advanced/call-quality#adjust-encoding-parameters-after-publishing).

```swift
// Weak network: high stream 720P → 540P
try await meeting.updateCameraEncoding(layers: [VideoLayerEncoding(layer: 0, maxBitrate: 800_000, width: 960)])
// Worse: stop sending the high stream, keep only the low stream
try await meeting.updateCameraEncoding(layers: [VideoLayerEncoding(layer: 0, active: false)])
```

**Throws:** `SMeetingError.invalidState` when the camera isn't published; otherwise the same as SRTC.

#### `updateScreenEncoding(layers:degradationPreference:)`

Same as above, applied to the shared video being published (screen sharing or view capture sharing). It has only one layer; pass layer 0. Throws `SMeetingError.invalidState` when not sharing.

#### `updateVideoEncoding(track:layers:degradationPreference:)`

Same as above, applied to any published local video track, such as a track published with `publishCustomTrack(track:degradationPreference:)`.

#### Degradation preference

When turning on the camera or screen sharing, the degradation preference follows the preset: if `publishOptions.degradationPreference` of `CameraPreset` / `ScreenPreset` is explicitly specified, it's published with that value; otherwise it's `.maintainResolution` (1.23.0 and earlier always used `.maintainResolution`). For example, to keep the frame rate and lower the resolution on a weak network for the camera:

```swift
let preset = CameraPreset(
    captureOptions: CameraCaptureOptions(width: 1280, height: 720, frameRate: 15),
    publishOptions: VideoPublishOptions(
        desc: "camera_big", maxBitrate: 1_500_000, maxFramerate: 15,
        degradationPreference: .maintainFramerate,
        simulcasts: [CameraSimulcastPreset.smallStream]
    )
)
try await meeting.requestOpenCamera(preset: preset)
```

---

### Remote audio

Remote audio is already subscribed automatically when you enter the meeting; the following APIs are for scenarios that need fine-grained control.

#### `subscribeRemoteAudioTrack(uid:trackDesc:)`

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `uid` | `String` | Yes | Remote member ID |
| `trackDesc` | `TrackDesc` | No | Default `.mic` |

**Returns:** None

**Throws:** `SMeetingError.notInMeeting`, `SMeetingError.remoteTrackUnavailable(uid:desc:)` (the member doesn't have this track)

#### `unsubscribeRemoteAudioTrack(uid:trackDesc:)`

Same parameters as above. Returns silently when the track doesn't exist.

#### `toggleRemoteAudioMute(_:)`

The master switch for remote audio playback (the **speaker switch**: whether you hear others; to turn off your own microphone, use `closeMic()`); it only toggles playback and doesn't change subscriptions. It stays in effect for the rest of the meeting, so members who enter later are muted too (from 1.18.0; earlier versions did not apply it to remote audio subscribed afterwards).

```swift
meeting.toggleRemoteAudioMute(true)   // Mute
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `mute` | `Bool` | Yes | `true` mutes, `false` resumes playback |

**Returns:** None; doesn't throw.

---

### Composite video (MCU)

The composite video is produced by the server-side composite task (`McuTaskType.mix` of `mcuStart`) and published under the reserved identity `__mcu__`. It **doesn't belong to any in-meeting member**, so none of these methods take a uid. The composite task must be running first: if the task starts later than your subscription, subscribe again (idempotent) after `roomMcuTask` reports the composite task as `running`.

#### `subscribeRemoteVideoMcu()`

Subscribes to the server-side composite video (since 1.5.1). In SwiftUI, pass the returned track to `SRTCVideoView(track:)`.

**Returns:** `RemoteVideoTrack`. Repeated calls return the same track, which you can also get through `meeting.mcuTrack`. Receive status is reported through `didChangeReceiveStreamStatus` with `uid` set to `"__mcu__"`.

**Throws:** `SMeetingError.notInMeeting`

#### `unsubscribeRemoteVideoMcu()`

Unsubscribes from the server-side composite video; returns immediately if you never subscribed (since 1.5.1).

#### `startPlayRemoteVideoMcu(view:)`

Subscribes to and plays the server-side composite video (UIKit / AppKit convenience method, since 1.5.1). `view` must already be in the view hierarchy.

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView` | Yes | Renderer view |

**Returns:** `RemoteVideoTrack`

**Throws:** `SMeetingError.notInMeeting`

#### `startPlayRemoteVideoMcu(view:uid:)` (deprecated)

Deprecated since 1.5.1. `uid` is no longer used; equivalent to `startPlayRemoteVideoMcu(view:)`. It used to look up the composite video as some member's camera track, which can't be found in the current pipeline, so it always threw `remoteTrackUnavailable`.

#### `stopPlayRemoteVideoMcu(view:)`

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView` | Yes | The renderer view passed in earlier |

**Returns:** None

---

### Related pages

+ [Media control](/en/meeting/swift/advanced/media-control)
+ [Video rendering](/en/meeting/swift/advanced/video-rendering)
+ [Screen sharing](/en/meeting/swift/advanced/screen-sharing)
