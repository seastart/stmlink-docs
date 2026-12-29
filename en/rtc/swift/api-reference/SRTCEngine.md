---
title: "SRTCEngine"
description: "API reference for SRTCEngine, the main entry point of the SRTC Swift SDK: joining and leaving one or more channels, creating microphone, camera, screen, and custom tracks, log level, audio processors, default video processors, and the virtual background methods."
---

`SRTCEngine` is the main entry point of the Swift SDK. It's responsible for joining channels, leaving channels, creating local tracks, and configuring logging and audio processors.

---

### Initialization

#### `init()`

Creates an SDK instance and completes the underlying WebRTC initialization.

```swift
let srtc = SRTCEngine()
```

---

### Properties

#### `logLevel`

Sets the SDK log level.

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `logLevel` | `LogLevel` | No | Possible values include `debug`, `info`, `warning`, and `error` |

Example:

```swift
srtc.logLevel = .debug
```

`logLevel` only controls local output (the Xcode console / system log). Starting with 1.13.0, after joining a channel the SDK also uploads logs at debug level and above to the server-side log center (its address comes with the join token, so private deployments work too), where you can look them up by uid in the operations console. **Uploading is not affected by `logLevel`.** When the network is unavailable, logs are cached locally and uploaded the next time the same channel is joined. To turn uploading off:

```swift
SRTCLogger.shared.uploadToLogCenter = false   // defaults to true
```

#### `language`

SDK language, of type `String?` (a BCP 47 language tag such as `"en"` or `"zh-CN"`). Defaults to `nil`, which follows the system language. Available since 1.5.0.

It only affects the `Accept-Language` header on requests to the backend, that is, **the language of backend business error messages (codes 1000–99999)**. The SDK's own errors (`SRTCError.message`) are always in English and don't change with it. Like `logLevel`, it's a process-wide global setting; set it before `joinChannel` / `enableIm`.

```swift
srtc.language = "en"
```

#### `currentLanguage`

The language actually in effect, of type `String`, read-only: `language` if it's set, otherwise the system's preferred language, or `"zh"` if that can't be determined. Available since 1.5.0.

For error codes and how to handle them, see [Error codes](/en/rtc/swift/error-codes).

#### `trustDeployCa`

Whether to additionally trust server certificates issued by the company's private-deployment root certificate (seastart development CA). Type `Bool`, **static property**, default `true`. Available since 1.12.0.

The SDK ships with this root certificate's public certificate. When enabled, it is trusted in addition to the certificates the system trusts, so private deployments served on an IP address with such a certificate don't need a certificate installed on the device. The certificate chain, validity period, and host name are still verified, so this does not skip certificate verification, and servers with publicly trusted certificates are unaffected. It applies to joining and to connecting / publishing / subscribing on the media server; it is a process-wide setting that SMeeting also reads. To stop trusting it, set it to `false` before `joinChannel` / `enableIm`:

```swift
SRTCEngine.trustDeployCa = false
```

<Note>
**The iOS host app must also add an ATS exception in Info.plist.** ATS (App Transport Security) is on by default, and the system rejects certificates it does not recognize before the SDK ever sees them (error `-1200`). Add an exception for every private-deployment server address the SDK talks to (the SDK still verifies the certificate):

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSExceptionDomains</key>
    <dict>
        <!-- One entry per server address; an IP address or a domain both work -->
        <key>192.168.1.100</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
    </dict>
</dict>
```
</Note>


#### `serverUrl`

The SRTC server address the SDK is connected to (`String`), a read-only **static property**. It's the `client_api` in the token used for the most recent channel join, or an empty string if no channel has been joined. Available since 1.15.0. Licensed plugins read it automatically; your app usually doesn't need it. To listen for changes, use `SRTCEngine.addServerUrlObserver(_:)`, which returns a function that stops listening.

#### `audioCaptureProcessor`

Audio processor applied after microphone capture (`AudioProcessor?`), usable for voice changing, noise suppression, and similar processing. There is one globally; the SDK's own local level metering runs after it, and the two don't interfere. Since 1.6.0 you no longer need it to compute your own volume—see `activeSpeakerOptions`.

The SDK holds the processor **weakly**, so your code must keep the instance; otherwise it is released immediately after being set. If the processor also conforms to `AudioProcessingDeclaring` (since 1.8.0), the SDK adjusts WebRTC's built-in 3A according to its declared [`AudioProcessingConstraints`](/en/rtc/swift/types#audioprocessingconstraints) when it's set, and restores the defaults when it's replaced or cleared. For the official plugins, see [AI noise suppression](/en/rtc/swift/advanced/deepfilternet) and [Voice changer](/en/rtc/swift/advanced/voice-changer). To attach several at once, chain them with [`AudioProcessorChain`](/en/rtc/swift/types#audioprocessorchain) (since 1.15.0).

#### `softwareAutoGainControl`

Software automatic gain control switch, of type `Bool`, default `false`. Available since 1.14.0.

On Apple platforms, capture by default relies on the system voice processing (Voice-Processing I/O) for echo cancellation, noise suppression, and automatic gain control. When enabled, the SDK adds WebRTC's software automatic gain control on top of it, for cases where the microphone's raw level is low (for example, some headset microphones) and others hear you too quietly. It is a process-wide global setting that you can set before or after joining a channel, and it applies immediately to the microphone being captured; setting or removing `audioCaptureProcessor` doesn't change it. If the processor declares `autoGainControl: false`, the processor takes precedence.

```swift
srtc.softwareAutoGainControl = true
```

<Warning>
With two layers of automatic gain stacked, ambient background noise during pauses in speech may be amplified as well. Compare how it sounds with the switch on and off on real devices before deciding whether to enable it by default.
</Warning>

#### `voiceProcessing`

How echo cancellation, noise suppression, and automatic gain control are handled. **Static property**, macOS only, available since 1.17.0. Set it before creating the first `SRTCEngine`; later changes have no effect.

+ `.system` (default): handled by the system voice processing. Switching, plugging in, or unplugging an audio device interrupts sent and received audio for 3 to 6 seconds
+ `.software`: handled by the SDK in software. Switching devices interrupts audio for only about 0.1 seconds. It includes automatic gain control, so `softwareAutoGainControl` has no effect in this mode

For usage and caveats, see [Device management](/en/rtc/swift/advanced/device-management#switch-devices-without-interrupting-the-call-on-macos).

#### `activeSpeakerOptions`

`ActiveSpeakerOptions`, parameters for your own entry in the `didChangeActiveSpeakers` snapshot, available since 1.6.0: `includeLocal` (default `true`), `interval` (local sampling interval, default 0.5 s, read when joining a channel), and `silenceThreshold` (default 0.01). See [Call quality and active speakers](/en/rtc/swift/advanced/call-quality).

#### `audioRenderProcessor`

Processor applied to remote audio before playback, usable for playback-side audio enhancement.

#### Local playback audio

Use this when audio your app plays itself (courseware videos, recordings, and so on) should **go through the same playback path as the call audio**. Available since 1.21.0. If you play it directly through `AVPlayer` on the speaker, the microphone of an unmuted participant picks up the playback and sends it to the remote side (who then hears it twice), local recording doesn't capture it, and on iOS the call session also ducks its volume. When the SDK plays it instead:

- It serves as the reference signal for echo cancellation, so it isn't sent back to the remote side by the microphone when you're unmuted on the speaker;
- It doesn't go through capture processing such as AI noise suppression or voice changing;
- It's automatically recorded into the remote audio of macOS local recording (`createLocalCompositeRecorder()`);
- On iOS it plays at the same volume as remote speech and isn't ducked.

The remote side **can't hear** this audio (it doesn't enter the send path). For content everyone needs to hear, have each client play it locally. Use it inside a channel; if the channel has no remote audio yet, the SDK starts playback automatically.

```swift
let source = srtc.createLocalPlaybackSource()   // owned by your app; call release() when done
source.push(pcmBuffer)      // AVAudioPCMBuffer of any sample rate / channel count / format; can be called on the real-time audio thread
source.volume = 0.8         // affects only this source
source.isMuted = false
source.flush()              // clears the backlog on seek, resume after pause, or source change
source.release()
```

For `AVPlayer`, connect it directly with `PlayerItemPlaybackTap`. It takes the audio decoded by the player, pushes it to `source`, and zeroes the player's own output (so the audio comes only from the SDK):

```swift
let tap = PlayerItemPlaybackTap(source: source)
let item = AVPlayerItem(url: url)
try await tap.attach(to: item)   // before play()
player.replaceCurrentItem(with: item)
player.play()
// When finished: tap.detach(from: item); source.release()
```

<Note>
`PlayerItemPlaybackTap` supports only file-based assets (mp4 / mov / m4a and so on, local or HTTP progressive download). HLS (m3u8) doesn't expose the audio track, so `attach` throws `noAudioTrack`; in that case fall back to letting the player output audio directly. Audio lags the picture by about 40 to 120 milliseconds (buffering plus device output); if lip sync matters, compensate on your side. The player's `volume` doesn't affect the audio pushed to the SDK; use `source.volume` to adjust the volume.
</Note>

#### Media audio in web pages

Use `WebMediaPlaybackCapture` to route the audio of `<video>` / `<audio>` elements inside a `WKWebView` (for example, courseware played in a web whiteboard) into local playback audio, with the same effects as above. Available since 1.22.0. Web media plays in WebKit's own processes, so `PlayerItemPlaybackTap` can't attach to it. `WebMediaPlaybackCapture` injects a script into the page that takes over the audio of each media element with Web Audio (the element itself no longer outputs audio directly) and hands it to the SDK in 10-millisecond blocks, one `LocalPlaybackSource` per media element. The backlog is cleared automatically on play, pause, and seek, and muting in the page is synced over.

```swift
let capture = WebMediaPlaybackCapture(engine: srtc)               // SMeeting: meeting.createWebMediaPlaybackCapture()
capture.onEvent = { event in print(event) }                         // captured / not captured / removed events, optional
capture.install(into: webView.configuration.userContentController)  // before load
webView.load(request)

capture.isEnabled = false                       // when not in a channel: captured media goes back to playing through the page
await capture.pauseAllMedia(in: webView)        // pause all media in the page (for example, on an incoming call)
capture.uninstall()                             // when no longer needed
```

`Configuration` options:

| Property | Default | Description |
| --- | --- | --- |
| `forcesAnonymousCrossOrigin` | `true` | Sets `crossOrigin = "anonymous"` before loading on cross-origin media that has no `crossorigin` attribute |
| `mainFrameOnly` | `true` | Injects into the main frame only; set to `false` to also capture media inside iframes |
| `sampleRate` | `48000` | Sample rate of capture on the page side |
| `batchMilliseconds` | `20` | How many milliseconds of audio are batched per message to the app; smaller means higher CPU, larger means more audio delay |

`statistics` returns, for each media element, the number of blocks received, gaps, transit time, buffered duration, and the estimated number of milliseconds audio lags the picture, for troubleshooting.

<Warning>
**Cross-origin media requires CORS headers from the server.** Web Audio can only read audio from same-origin media or media allowed by CORS. For cross-origin media without a `crossorigin` attribute (such as signed object storage URLs), the SDK adds `crossOrigin = "anonymous"`, and the media server must then return `Access-Control-Allow-Origin` (and allow the `range` request header). If the server has no CORS configured, the media fails to load; the SDK removes `crossorigin`, reloads it so the page plays it directly, and calls back `mediaSkipped(reason: .crossOrigin)`. Playback is unaffected; it just goes back to the behavior without capture.
</Warning>

<Note>
- On iOS, WebKit plays web media with an exclusive playback session, which **interrupts a non-mixable call session and stops microphone capture** (regardless of whether this feature is used). Apps whose web pages play media should set `AudioRouteSession.shared.mixWithOthers = true` before joining.
- The page's `AudioContext` must be able to start automatically: set `WKWebViewConfiguration.mediaTypesRequiringUserActionForPlayback` to empty; otherwise capture starts only after the user taps the page, and until then the page plays audio directly.
- Audio lags the picture by about 50 milliseconds (measured on iPhone 13 / iPhone XS Max). Within the first second or two after playback first starts, echo cancellation is still converging and brief echo is possible.
- Only media elements are captured. Audio the page synthesizes itself with Web Audio and elements whose `srcObject` is a MediaStream aren't captured. On iOS, setting a media element's `volume` in a web page has no effect anyway.
</Note>

#### Audio diagnostics

Use this to troubleshoot echo, choppy audio, distortion, and low volume. Available since 1.18.0. Once started, the SDK writes three audio signals to WAV files on the same timeline, and every 10 seconds logs audio levels, clipping, dropouts, and network statistics at the `info` level.

```swift
try srtc.startAudioDiagnostics(directory: directory)   // Can be called before or after joining
srtc.stopAudioDiagnostics()                            // Files are complete when this returns
srtc.isAudioDiagnosticsRunning                         // Whether recording is in progress
```

| Channel | Content |
| --- | --- |
| 1 | Remote audio about to be played, with all remote users mixed |
| 2 | Microphone audio, before `audioCaptureProcessor` (AI noise suppression, voice changer) |
| 3 | Audio that is sent |

Files are 16 kHz with three channels, one per minute, and only the last 10 minutes are kept (about 58 MB). The setting is global, and calling start again while recording does nothing. If the directory can't be created, the system file error is thrown.

<Warning>
Recordings contain the speech of everyone in the call, so nothing is recorded by default. Get the user's consent before you start, and stop recording and delete the files promptly when you're done. The SDK doesn't delete the directory.
</Warning>

#### `createLocalCompositeRecorder()`

Creates a local recorder that composites local and remote video in a custom layout, mixes in the call audio, and records to a local MP4 file. macOS only, available since 1.19.0. For usage, see [Local recording](/en/rtc/swift/advanced/local-recording).

```swift
let recorder = srtc.createLocalCompositeRecorder()
```

#### `channels`

The list of channels that have been joined and are still live (`[Channel]`), ordered by join time. An empty array means you're not in any channel.

#### `defaultChannel`

The default channel (`Channel?`): the earliest-joined one that's still live; once you leave it, the next one takes its place. The no-argument
`leaveChannel()` applies to it. See [Multi-channel](/en/rtc/swift/advanced/multi-channel) for details.

---

### Methods

#### `joinChannel(token:options:)`

Joins a channel and returns a `Channel` instance. You can call it multiple times to join several channels at once; each channel's publishing, subscriptions, users, and
events are independent of each other. It throws `alreadyJoined` only when **the same channel name** has already been joined (or a join is in progress).

```swift
let channel = try await srtc.joinChannel(
    token: token,
    options: JoinOptions(autoSubscribeAudio: true)
)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `token` | `String` | Yes | Base64-encoded channel token |
| `options` | `JoinOptions` | No | Join options; default `JoinOptions()` |

**Returns:** `Channel`

**Throws:**

+ `SRTCError.alreadyJoined`
+ `SRTCError.tokenExpired`
+ `SRTCError.tokenInvalid`
+ Other network, signaling, and media streaming connection errors

---

#### `leaveChannel()`

Leaves the default channel (the earliest-joined one that's still live).

```swift
await srtc.leaveChannel()
```

If no channel is currently joined, the call is safely ignored.

#### `leaveChannel(_:)`

Leaves the specified channel, equivalent to `channel.leave()`; other channels aren't affected. With multiple channels we recommend this version,
to avoid ambiguity from "the default channel moving to the next one".

```swift
await srtc.leaveChannel(groupChannel)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `channel` | `Channel` | Yes | The channel to leave |

---

#### `createLocalMicTrack(preset:)`

Creates a local microphone track.

```swift
let micTrack = srtc.createLocalMicTrack(preset: .music)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `preset` | `MicPreset` | No | Default `.music` |

**Returns:** `LocalMicTrack`

---

#### `createLocalCameraTrack(preset:)`

Creates a local camera track.

```swift
let cameraTrack = srtc.createLocalCameraTrack(preset: .h720p)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `preset` | `CameraPreset` | No | Default `.h720p` |

**Returns:** `LocalCameraTrack`

---

#### `createLocalScreenTrack(preset:audioPreset:mode:)`

Creates a local screen-sharing track.

```swift
let screenTrack = srtc.createLocalScreenTrack(
    preset: .h1080p,
    audioPreset: .default
)

// iOS full-screen capture (requires integrating a Broadcast Upload Extension first)
let fullScreen = srtc.createLocalScreenTrack(
    preset: .h720p,
    mode: .broadcast(appGroup: "group.your.app.group")
)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `preset` | `ScreenPreset` | No | Screen-sharing video preset; default `.h1080p` |
| `audioPreset` | `ScreenAudioPreset?` | No | On macOS, can be used to enable screen audio |
| `mode` | `ScreenCaptureMode` | No | iOS only; default `.inApp` (in-app capture); `.broadcast(appGroup:)` is full-screen capture—see [Screen sharing](/en/rtc/swift/advanced/screen-sharing) |

**Returns:** `LocalScreenTrack`

<Note>
With iOS full-screen capture, a successful `startCapture()` only means the SDK has started listening; video is transmitted only after the user starts the broadcast from the system UI.
The actual start / end is notified through `TrackDelegate.screenBroadcastDidStart` /
`screenBroadcastDidFinish(_:reason:)`.
</Note>

#### `createLocalScreenTrack(source:preset:audioPreset:excludedWindowIds:excludesCurrentApplication:additionalWindowIds:)`

Overload for macOS 12.3+ only, used to specify a display or window source.

```swift
let track = srtc.createLocalScreenTrack(
    source: selectedSource,
    preset: .h1080p,
    audioPreset: .default
)

// Share the full display while cutting out your own windows that render this shared content
let previewWindowIds = NSApplication.shared.windows
    .filter { $0.isVisible && $0.identifier?.rawValue == "meeting-room" }
    .map { UInt32($0.windowNumber) }
let shared = srtc.createLocalScreenTrack(
    source: display,
    excludedWindowIds: previewWindowIds
)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `source` | `ScreenCaptureSource?` | No | `DisplaySource` or `WindowSource`; defaults to the main display when empty |
| `preset` | `ScreenPreset` | No | Default `.h1080p` |
| `audioPreset` | `ScreenAudioPreset?` | No | Whether to capture system audio |
| `excludedWindowIds` | `[UInt32]` | No | Your own windows to cut out when sharing a full display, as `UInt32(NSWindow.windowNumber)`; meaningless when capturing a single window. Default `[]` |
| `excludesCurrentApplication` | `Bool` | No | Set to `true` to go back to the old behavior of excluding the entire app from the capture; `excludedWindowIds` is then ignored. Default `false` |
| `additionalWindowIds` | `[UInt32]` | No | Your own windows to capture together with a single captured window (such as an annotation overlay); add or remove them during sharing with `LocalScreenTrack.updateAdditionalWindowIds(_:)`. Meaningless when sharing a full display. Default `[]`; available since 1.24.0 |

**Returns:** `LocalScreenTrack`

When capturing a single window, the video is scaled proportionally from the window's actual pixels, with the long side no larger than the larger of the `preset` width and height (since 1.24.0); with `audioPreset`, system-wide audio is captured (excluding your own app's audio).

<Warning>
Since 1.4.2, full-display sharing **includes your own app's windows by default**. Put every window that renders this shared content into `excludedWindowIds`; otherwise you get an infinite mirror. The window list is snapshotted once at `startCapture()`, and windows opened afterward all appear in the capture.
</Warning>

---

#### `createLocalCustomVideoTrack(desc:)`

Creates a custom video track, for scenarios where frames are pushed from outside.

```swift
let customVideoTrack = srtc.createLocalCustomVideoTrack(desc: "canvas")
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `desc` | `String` | No | Track description; default `"custom"` |

**Returns:** `LocalVideoTrack`

After calling it, you can inject `CVPixelBuffer` values through `pushFrame(...)`.

---

#### Creating a track with a specified track ID (1.5.5+)

`createLocalCustomVideoTrack(desc:trackId:)`, `createLocalScreenTrack(preset:audioPreset:mode:trackId:)`, and, on macOS, `createLocalScreenTrack(source:preset:audioPreset:excludedWindowIds:excludesCurrentApplication:additionalWindowIds:trackId:)` are the same as the methods of the same name, except for an extra `trackId: String` parameter that is used as the track ID instead of a randomly generated one.

Use them when the same feed switches capture sources: several track objects capture separately and are published **one at a time**, but always appear under the same track ID. With the Wangsu CDN, the stream name is derived from the track ID, and cloud recording only pulls the stream that existed when recording started; if the ID changes, recording treats the stream as interrupted. Unpublishing and then republishing under the same ID isn't affected.

```swift
let id = UUID().uuidString
let viewTrack = srtc.createLocalCustomVideoTrack(desc: "screen", trackId: id)
let screenTrack = srtc.createLocalScreenTrack(preset: .h1080p, trackId: id)
// Publish screenTrack only after viewTrack is unpublished; the two can't be published at the same time
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `trackId` | `String` | Yes | Track ID |

Only one object with a given ID can be published at a time: calling `publishLocalTrack` while another one is still published throws `invalidState`. Unpublishing only affects the object that is currently published; calling `unpublishLocalTrack` on an old object that has been replaced returns immediately and doesn't affect the new track.

---

#### `createLocalCustomAudioTrack(desc:)`

Creates a custom audio track, for scenarios with external PCM input.

```swift
let customAudioTrack = srtc.createLocalCustomAudioTrack(desc: "bgm")
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `desc` | `String` | No | Track description; default `"custom"` |

**Returns:** `LocalAudioTrack`

After calling it, you can inject `AVAudioPCMBuffer` values through `pushAudioBuffer(...)`.

---

### Video preprocessing

#### `defaultVideoProcessors`

The default video processor pipeline. Configure it once here, and **every camera track created afterward picks it up automatically**.

```swift
srtc.defaultVideoProcessors = [myProcessor]
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `defaultVideoProcessors` | `[VideoProcessor]` | No | Empty by default |

A camera track is created anew every time the camera is turned on (turning the camera off destroys it), so if you set processors only on the track, the effect is gone the next time the camera is turned on—this property exists for exactly that reason. It affects only tracks created **afterward** and doesn't apply retroactively to existing tracks; custom video tracks aren't affected (frames on that path are pushed by you via `pushFrame`, so you decide whether they go through processors).

When the camera switches (`switchCamera()` / `changeDeviceId(_:)`), the SDK calls `videoSourceDidChange()` on every processor in the pipeline (since `1.11.0`; the protocol provides an empty default implementation), so processors with inter-frame state can clear it there.

---

### Virtual background

Starting with `1.11.0`, `SRTCEngine` **no longer has virtual background APIs** (`installVirtualBackground`, `enableVirtualBackground`, `setVirtualBackgroundBlur`, `virtualBackground`, and the rest have been removed). Virtual background is now the optional `SRTCVisionKit` plugin, available on both iOS and macOS: add it, then put `SRTCVirtualBackground.shared` in `defaultVideoProcessors` above.

```swift
import SRTCVisionKit

let vb = SRTCVirtualBackground.shared
try vb.install()                     // takes hundreds of milliseconds; don't call it on the main thread / capture thread
srtc.defaultVideoProcessors = [vb]   // zero-overhead passthrough when not enabled, so you can leave it attached
vb.setBlur(level: 5)
try vb.setEnabled(true)
```

The plugin also provides person masking with `setAnonymize(style:level:target:)` and the license APIs `setLicense(_:)` and `licenseStatus(_:)` (since 1.15.0). Both may require a purchased license; contact SeaStart. For the full API, tuning settings, and the mapping table for migrating from 1.10.x, see [Virtual background and person masking](/en/rtc/swift/advanced/virtual-background).

---

### Pre-call network check

#### `networkCheck(appId:serverUrl:timeoutMs:onItem:)`

Pre-call network check, available since 1.10.0. Runs the checks in a fixed order, `permission` (network permission) → `connectivity` (network connection) → `mtu` → `dns` (DNS resolution) → `server` (API / signaling / media servers), calls `onItem` (on the main thread) as each one completes, and returns the result when all are done. **Call it before joining**: it doesn't require joining a channel or token authentication. When everything is normal, it takes about 1–5 seconds.

```swift
let result = try await srtc.networkCheck(appId: appId, serverUrl: clientApi) { item in
    print(item.id, item.status, item.message)
}
print(result.status)   // .ok / .warning / .fail
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `appId` | `String` | Yes | App ID (the same as `app_id` in the token) |
| `serverUrl` | `String` | Yes | RTC server address, i.e. `client_api` in the token (such as `https://host/client/`) |
| `timeoutMs` | `Int` | No | Per-item timeout in milliseconds, default `3000` |
| `onItem` | `(@Sendable (NetworkCheckItem) -> Void)?` | No | Called once each item completes, on the main thread |

**Returns:** [`NetworkCheckResult`](/en/rtc/swift/types#networkcheckresult) (`async throws`)

**May throw:** `SRTCError.invalidArgument` (empty parameter), `.alreadyJoined` (a check is already running; only one can run at a time), `.cancelled` (cancelled by `cancelNetworkCheck()` or by cancelling the caller's task)

<Note>
The API check in `server` requires server-side support for the pre-call network check. If the server hasn't been upgraded, that check is `fail` (`api_unreachable`), and `mtu` and the signaling and media checks are `skipped`; other items are unaffected.
</Note>

---

#### `networkCheck(token:timeoutMs:onItem:)`

A convenience form for when you already have a join or IM token: it takes `app_id` and `client_api` from the token; everything else is the same as above. The token is only read for the addresses, not used for authentication, so **an expired token works too**. Throws `SRTCError.invalidArgument` if the token can't be decoded. Available since 1.10.0.

```swift
let result = try await srtc.networkCheck(token: token)
```

---

#### `cancelNetworkCheck()`

Cancels the running network check; the pending `networkCheck` then throws `SRTCError.cancelled`. Does nothing if no check is running. Available since 1.10.0.

---

### Related pages

+ [Key concepts](/en/rtc/swift/key-concepts)
+ [Virtual background](/en/rtc/swift/advanced/virtual-background)
+ [Channel and Track](/en/rtc/swift/api-reference/media-tracks)
+ [Events](/en/rtc/swift/events)
