---
title: "Types"
description: "Public types of the SRTC Swift SDK: JoinOptions, ChannelInfo, UserInfo, TrackInfo, codec and state enums, capture presets, ScreenCaptureMode, DeviceInfo, the iOS audio route types, call quality and active speaker types, and ReceiveStreamStatus. Look up field meanings here."
---

This page doesn't replicate every internal implementation field from the source code; it covers the public types most commonly used and most important to understand when integrating.

---

### JoinOptions

Optional parameters for joining a channel.

| Field | Type | Description |
| --- | --- | --- |
| `autoSubscribeAudio` | `Bool` | Whether to auto-subscribe to existing remote audio; default `false` |
| `autoSubscribeVideo` | `Bool` | Whether to auto-subscribe to existing remote video; default `false` |
| `preferVideoCodec` | `Codec?` | Preferred video codec |
| `preferAudioCodec` | `Codec?` | Preferred audio codec |
| `userName` | `String?` | User name |
| `props` | `[String: String]?` | Custom business properties |

Example:

```swift
let options = JoinOptions(
    autoSubscribeAudio: true,
    autoSubscribeVideo: false,
    userName: "alice"
)
```

---

### ChannelInfo

Channel info.

| Field | Type | Description |
| --- | --- | --- |
| `appId` | `String` | App ID |
| `channel` | `String` | Channel name |
| `streamVendor` | `String?` | The current media streaming engine |
| `props` | `[String: AnyCodable]?` | Custom channel properties |
| `whiteBoard` | `String?` | Whiteboard page URL with the authorization code already appended; just load it in a `WKWebView`—see [Whiteboard](/en/rtc/whiteboard) |
| `createdAt` | `TimeInterval?` | Creation time |
| `updatedAt` | `TimeInterval?` | Update time |

---

### UserInfo

User info.

| Field | Type | Description |
| --- | --- | --- |
| `uid` | `String` | User ID |
| `sid` | `String?` | Session ID |
| `name` | `String?` | User name |
| `deviceType` | `DeviceType?` | Device type |
| `deviceId` | `String?` | Device ID |
| `version` | `String?` | SDK version |
| `network` | `String?` | Network type |
| `streamTracks` | `[TrackInfo]?` | Tracks the user has published |
| `props` | `[String: AnyCodable]?` | Custom user properties |

---

### TrackInfo

Track description.

| Field | Type | Description |
| --- | --- | --- |
| `id` | `String` | Track ID |
| `desc` | `String` | Track description, such as `mic`, `screen`, or `camera_big` |
| `kind` | `TrackKind` | `audio` or `video` |
| `codec` | `Codec?` | Codec |
| `width` / `height` | `Int?` | Video width and height |
| `fps` | `Int?` | Frame rate |
| `angle` | `Int?` | Video angle |
| `maxBitrate` | `Int?` | Maximum bitrate |
| `sampleRate` | `Int?` | Audio sample rate |
| `channels` | `Int?` | Number of audio channels |
| `props` | `[String: String]?` | Custom properties |
| `simulcasts` | `[SimulcastInfo]?` | Simulcast encoding layer info |

---

### Codec

Codec enum.

| Enum value | Description |
| --- | --- |
| `h264` | H.264 video codec |
| `h265` | H.265 video codec |
| `vp8` | VP8 video codec |
| `vp9` | VP9 video codec |
| `av1` | AV1 video codec |
| `aac` | AAC audio codec |
| `opus` | Opus audio codec |

---

### VideoRotation

Video frame rotation, used by `pushFrame(_:rotation:timestampNs:)` and `VideoFrame`.

| Enum value | Raw value | Description |
| --- | --- | --- |
| `_0` | `0` | No rotation (default) |
| `_90` | `90` | 90 degrees clockwise |
| `_180` | `180` | 180 degrees |
| `_270` | `270` | 270 degrees clockwise |

The raw value is the angle, using the same convention as the `rotation` parameter of `inputData` on Android.

---

### StreamVendor

Media streaming engine vendor.

| Enum value | Raw value | Description |
| --- | --- | --- |
| `seastart` | `"seastart"` | SeaStart in-house SFU engine |
| `wangsuCDN` | `"wangsucdn"` | Wangsu CDN engine |

The SDK automatically selects the engine based on `stream_vendor` in the token / join response.

---

### ConnectionState

| Enum value | Description |
| --- | --- |
| `disconnected` | Initial state or not connected |
| `connected` | Connected |
| `reconnecting` | Reconnecting |
| `left` | Left |

### DisconnectReason

| Enum value | Raw value | Description |
| --- | --- | --- |
| `error` | `-1` | Disconnected due to an error |
| `self` | `1` | Left voluntarily |
| `kicked` | `2` | Removed from the channel |
| `replaced` | `3` | Replaced by another session with the same uid |
| `timeout` | `4` | Disconnected due to timeout |
| `destroyed` | `5` | The channel was destroyed |

---

### Preset types

#### MicPreset

Common presets:

+ `.speech`
+ `.music`
+ `.musicStereo`
+ `.musicHighQuality`
+ `.musicHighQualityStereo`

#### CameraPreset

Common presets:

+ `.h180p`
+ `.h360p`
+ `.h720p`
+ `.h1080p`

#### ScreenPreset

Common presets:

+ `.h720p`
+ `.h1080p`

#### ScreenAudioPreset

Common presets:

+ `.default`

These presets are essentially combinations of "capture parameters + publishing parameters". In other words, a preset isn't syntactic sugar; it packages a set of sensible defaults into one object, reducing repeated configuration in your app.

---

### ScreenCaptureMode

iOS screen capture mode, passed to `createLocalScreenTrack(mode:)`. Ignored on macOS (which always uses `ScreenCaptureKit`).

| Value | Description |
| --- | --- |
| `.inApp` | Default. In-app capture with no extra integration, but it **can capture only your own app's content** |
| `.broadcast(appGroup: String)` | Full-screen capture of the entire system screen; requires integrating a Broadcast Upload Extension and an App Group |

```swift
let track = srtc.createLocalScreenTrack(
    preset: .h720p,
    mode: .broadcast(appGroup: "group.your.app.group")
)
```

For integration steps, see [Screen sharing](/en/rtc/swift/advanced/screen-sharing).

---

### DeviceInfo

The unified device structure returned by the device manager.

| Field | Type | Description |
| --- | --- | --- |
| `deviceId` | `String` | Unique device identifier |
| `name` | `String` | Device name |
| `kind` | `DeviceInfo.DeviceKind` | Device type |
| `isDefault` | `Bool` | Whether it's the default device |

Possible values of `DeviceKind`:

+ `audioInput`
+ `audioOutput`
+ `videoInput`

<Note>
On iOS, `getDevices(kind: .audioOutput)` returns an empty array—the system doesn't expose output device enumeration.
To control where output goes, use the audio route types below—see [Audio routing](/en/rtc/swift/advanced/audio-routing).
</Note>

---

### AudioRoute

**iOS only.** The current audio output route, **read-only, for reporting**, with five states.

| Value | Description |
| --- | --- |
| `speaker` | Built-in speaker (speakerphone) |
| `receiver` | Built-in receiver |
| `bluetooth` | Bluetooth headphones |
| `headset` | Wired headphones (3.5 mm / Lightning / USB) |
| `unknown` | Other outputs (AirPlay, CarPlay, HDMI, etc.) |

Helper properties:

| Member | Type | Description |
| --- | --- | --- |
| `displayName` | `String` | Route name, usable directly in the UI; follows the system language—Chinese on Chinese systems, English otherwise (since 1.5.1; always Chinese before) |
| `isBuiltIn` | `Bool` | Whether it's a built-in route (speaker / receiver) |
| `isExternal` | `Bool` | Whether it's an external route (Bluetooth / wired) |

---

### AudioRouteTarget

**iOS only.** Route targets you can **switch to actively**, with only two states.

| Value | Description |
| --- | --- |
| `speaker` | Speaker (speakerphone) |
| `earpiece` | Receiver |

It's deliberately separate from `AudioRoute`: iOS doesn't provide the ability to switch to a specific Bluetooth / wired device; external devices are taken over by the system,
and the SDK can only control "built-in speaker or receiver". `asRoute` maps back to `AudioRoute` (`.earpiece` → `.receiver`).

---

### AudioRouteInfo

**iOS only.** A snapshot of a system audio port, **for diagnostics / display**, not a list to choose from.

| Field | Type | Description |
| --- | --- | --- |
| `id` | `String` | Port UID; the fixed value `"speaker"` for the speaker |
| `route` | `AudioRoute` | The semantic route this port corresponds to |
| `name` | `String` | Port name, such as "AirPods Pro" |
| `isActive` | `Bool` | Whether it's the route currently in effect |

---

### AudioCallState

**iOS only.** The system call state, from CallKit. The SDK uses it to decide when it can recover after an audio interruption.

| Value | Description |
| --- | --- |
| `dialing` | Outgoing call dialing |
| `incoming` | Incoming call ringing |
| `connected` | Call connected |
| `disconnected` | No call / call ended |
| `unknown` | Unknown |

---

### ConnectionQuality

Connection quality level, parsed from the reports sent by the server.

| Value | Description |
| --- | --- |
| `unknown` | Initial placeholder; no report yet |
| `excellent` | Excellent |
| `good` | Good |
| `poor` | Poor |
| `lost` | Lost |

When comparing which level is worse, the order is `unknown` < `excellent` < `good` < `poor` < `lost`.

---

### QualitySample

A snapshot of quality values in one direction; a signal-strength icon / network panel can render directly from these fields.

| Field | Type | Description |
| --- | --- | --- |
| `level` | `ConnectionQuality` | Level given by the server |
| `score` | `Int` | 0–100, higher is better |
| `mos` | `Double` | 1.0–4.5, higher is better |
| `loss` | `Double` | Packet loss rate as a **ratio** (0–1, not a percentage) |
| `rtt` | `Double` | Round-trip time, in milliseconds |
| `jitter` | `Double` | Jitter, in milliseconds |
| `packets` | `Int` | Number of packets included in this round of statistics |
| `bitrate` | `Int` | Average bitrate, in kbps |
| `bytes` | `Int` | Bytes in this window |

---

### QualityReport

A complete quality report. The SDK emits one each time the server sends a report.

| Field | Type | Description |
| --- | --- | --- |
| `ts` | `Int64` | Unix timestamp in milliseconds when the server generated the report |
| `pub` | `QualitySample` | Uplink (client to SFU) |
| `sub` | `QualitySample` | Downlink (SFU to client) |

---

### QualityEvaluation

A simplified level evaluation snapshot, used by `getConnectionQuality()` and the level-change event.

| Field | Type | Description |
| --- | --- | --- |
| `uplink` | `ConnectionQuality` | Uplink level |
| `downlink` | `ConnectionQuality` | Downlink level |
| `overall` | `ConnectionQuality` | The **worse** of the uplink and downlink levels |
| `mos` | `Double` | The smaller of the uplink and downlink values, reflecting the side the user perceives as weakest |
| `timestamp` | `Int64` | The `ts` of the corresponding report (the local sampling time on Wangsu channels) |

Since 1.25.0, Wangsu (CDN) channels also have this evaluation, converted from local samples; for how the values are measured, see [Call quality › Connection quality on Wangsu channels](/en/rtc/swift/advanced/call-quality#connection-quality-on-wangsu-channels).

---

### LocalQualitySnapshot

One sample of local network quality (since 1.9.0), delivered by `didUpdateLocalQuality` and read with `Channel.getLocalQuality()`. The SDK computes it locally from WebRTC statistics, on both the SeaStart and Wangsu engines.

| Field | Type | Description |
| --- | --- | --- |
| `timestamp` | `Int64` | Unix timestamp in milliseconds when the sample completed |
| `uplink` | `LocalDirectionQuality` | Uplink (what you publish) |
| `downlink` | `LocalDirectionQuality` | Downlink (what you subscribe to) |
| `overall` | `LocalQualityLevel` | The worse level of uplink and downlink; if one side is `unknown`, the other side is used, and it's `unknown` only when neither side has a level |
| `rttMs` | `Double?` | The larger of the available uplink and downlink round-trip times, in milliseconds |
| `lossRate` | `Double?` | The larger of the available uplink and downlink packet loss rates, as a **ratio** from 0 to 1 |

#### LocalDirectionQuality

Local quality in one direction. A value that isn't available is `nil`; 0 is never used in place of a measured value.

| Field | Type | Description |
| --- | --- | --- |
| `level` | `LocalQualityLevel` | The worst level among the connections in this direction |
| `rttMs` | `Double?` | Round-trip time in milliseconds, the maximum in this direction |
| `lossRate` | `Double?` | Packet loss rate in this sampling window, 0 to 1, the maximum of any single track in this direction |
| `jitterMs` | `Double?` | Jitter in milliseconds, the maximum in this direction |
| `availableBitrateKbps` | `Double?` | Estimated available bandwidth in kbps (since 1.20.0). For uplink, compare it directly with the bitrate you want to send; downlink is usually unavailable and mostly `nil` |

#### LocalQualityLevel

| Value | Meaning |
| --- | --- |
| `unknown` | No reliable assessment: this direction has no connected connection (for example, you haven't published any track), or no values were available in this round |
| `excellent` | Round-trip time < 100ms and packet loss < 2% |
| `good` | Round-trip time < 200ms and packet loss < 5% |
| `poor` | Round-trip time < 400ms and packet loss < 15% |
| `bad` | Round-trip time ≥ 400ms or packet loss ≥ 15% |
| `lost` | A connection in this direction is disconnected (ICE failed); an intentional close doesn't count and is reported as `unknown` |

---

### MediaStatsSnapshot

Per-track send and receive statistics (since 1.20.0), delivered by `didUpdateMediaStats` and read with `Channel.getMediaStats()`. Sampled in the same round as local network quality, about every 2 seconds. Values that aren't available are `nil`; bitrate is computed from the difference between two rounds, so the first snapshot right after a track is published / subscribed has no bitrate.

| Field | Type | Description |
| --- | --- | --- |
| `timestamp` | `Int64` | Unix timestamp in milliseconds when sampling completed |
| `localVideo` | `[LocalVideoStats]` | Video tracks published locally |
| `remoteVideo` | `[RemoteVideoStats]` | Subscribed remote video tracks |

#### LocalVideoStats / LocalVideoLayerStats

| Field | Type | Description |
| --- | --- | --- |
| `trackId` / `desc` | `String` | Track ID and description |
| `layers` | `[LocalVideoLayerStats]` | Per-layer statistics, in ascending layer order |
| `layers[].layer` | `Int` | 0 = primary layer (high stream), 1, 2… = simulcast secondary layers, same as `VideoLayerEncoding.layer` |
| `layers[].width` / `height` | `Int?` | Actual encoded resolution |
| `layers[].framesPerSecond` | `Double?` | Actual sent frame rate |
| `layers[].bitrateKbps` | `Double?` | Actual sent bitrate, kbps |
| `layers[].targetBitrateKbps` | `Double?` | Target bitrate the bandwidth estimator allocates to this layer, kbps |
| `layers[].lossRate` | `Double?` | Packet loss rate reported by the access point, 0 to 1 |
| `layers[].qualityLimitationReason` | `QualityLimitationReason?` | Why encoding is limited: `none` / `cpu` / `bandwidth` / `other` |
| `layers[].isActive` | `Bool?` | Whether this layer is being sent |

#### RemoteVideoStats

| Field | Type | Description |
| --- | --- | --- |
| `uid` / `trackId` / `desc` | `String` | Publisher, and the track ID and description used when subscribing |
| `hitTrackId` | `String?` | The layer actually hit right now (SeaStart; also on Wangsu since 1.25.0); equal to `trackId` means the primary layer is hit |
| `width` / `height` | `Int?` | Decoded resolution |
| `framesPerSecond` | `Double?` | Decoded frame rate |
| `bitrateKbps` | `Double?` | Received bitrate, kbps |
| `lossRate` | `Double?` | Packet loss rate in this round's window, 0 to 1 |
| `jitterMs` | `Double?` | Jitter, milliseconds |

---

### VideoLayerEncoding

Parameters for one layer of `Channel.updateVideoEncoding(_:layers:degradationPreference:)` (since 1.20.0). Only fields that are not `nil` are changed.

| Field | Type | Description |
| --- | --- | --- |
| `layer` | `Int` | 0 = primary layer (high stream), 1, 2… = secondary layers from `simulcasts` in the publish options |
| `maxBitrate` / `minBitrate` | `Int?` | Maximum / minimum bitrate, bps |
| `maxFramerate` | `Int?` | Maximum frame rate |
| `width` | `Int?` | Target width, scaled proportionally from the actual capture width with the height following; never upscales |
| `scaleResolutionDownBy` | `Double?` | Downscale factor relative to the capture resolution, ≥ 1.0; takes precedence when given together with `width` |
| `active` | `Bool?` | Whether to send this layer; `false` stops sending it |

---

### ConnectionQualityChange

| Field | Type | Description |
| --- | --- | --- |
| `evaluation` | `QualityEvaluation` | The evaluation after the change |
| `previous` | `ConnectionQuality` | The level before the change; `unknown` on the first change |

---

### ActiveSpeakerInfo / ActiveSpeakersSnapshot

| Type | Fields |
| --- | --- |
| `ActiveSpeakerInfo` | `uid`, `trackId`, `level` (linear volume, 0–1, quantized in steps of 1/8), `isLocal` (whether it's you, since 1.6.0) |
| `ActiveSpeakersSnapshot` | `ts`, `speakers: [ActiveSpeakerInfo]` |
| `ActiveSpeakerOptions` | `includeLocal` (default `true`), `interval` (seconds, default 0.5), `silenceThreshold` (default 0.01), since 1.6.0 |

`speakers` is the **full list**: the SDK has already merged the server's incremental protocol and sorted it by `level` in descending order; when nobody is speaking, it's an empty array. Since 1.6.0 you are in it too (`isLocal == true`), on the same scale as remote speakers.

---

### LayerSwitchedInfo

| Field | Type | Description |
| --- | --- | --- |
| `subKey` | `String` | Subscription key, in the form `publisherUid:trackId` |
| `fromTrackId` | `String?` | The layer before the switch |
| `toTrackId` | `String` | The layer after the switch |
| `reason` | `String` | Reason given by the server, such as `bwe_down`, `bwe_up`, or `track_ended`; `client` for a manual layer switch by the client |
| `latencyMs` | `Int` | Time from initiating the switch to actually reaching the target layer, in milliseconds |

For how to use the quality-related types above, see [Call quality and active speakers](/en/rtc/swift/advanced/call-quality).

---

### ReceiveStreamStatus

The payload of a receive status change for one remote video, delivered by the `channel(_:didChangeReceiveStreamStatus:)` callback.

| Field | Type | Description |
| --- | --- | --- |
| `uid` | `String` | Identifier of the user publishing the stream |
| `trackId` | `String` | Track identifier |
| `trackDesc` | `String` | Track description (`camera` / `screen`, etc., corresponding to `TrackInfo.desc`) |
| `timedOut` | `Bool` | `true` means receiving has timed out; `false` means receiving has recovered |

It's **judged per track**, looking only at whether this video is producing frames, and is unrelated to the quality level of the whole link—don't use `ConnectionQualityChange` in its place; see [Events](/en/rtc/swift/events) for details.

<Note>
It corresponds to `engineChannel:onReceiveStreamStatusChange:trackId:status:` in the older `RTCEngineKit`; `timedOut` has the same truth value as the old `status` (`true` means timed out), so you don't need to invert it when migrating.
</Note>

---

### AudioProcessingConstraints

A capture processor's requirements for WebRTC's built-in 3A, available since 1.8.0, with the same meaning as the same-named type in the Web SDK. It takes effect when a processor that conforms to the `AudioProcessingDeclaring` protocol (a single read-only property `audioProcessing: AudioProcessingConstraints`) is set as `SRTCEngine.audioCaptureProcessor`.

| Field | Type | Description |
| --- | --- | --- |
| `noiseSuppression` | `Bool?` | Noise suppression |
| `echoCancellation` | `Bool?` | Echo cancellation |
| `autoGainControl` | `Bool?` | Automatic gain control |

`false` requires the feature off; `true` or `nil` leaves the SDK default unchanged. It applies only to WebRTC's software processing; the system's own voice processing on iOS / macOS is unaffected. For usage, see [AI noise suppression](/en/rtc/swift/advanced/deepfilternet#declaring-3a-requirements-in-a-custom-processor).

---

### AudioProcessorChain

Chains several capture processors into one, in order, so you can use AI noise suppression and the voice changer together. Available since 1.15.0. Assign it to `SRTCEngine.audioCaptureProcessor`.

| Member | Description |
| --- | --- |
| `init(_ processors: [AudioProcessor])` | Pass processors in processing order, noise suppression first and the voice changer last |
| `processors: [AudioProcessor]` | Processors in the chain, read-only. To change the combination, create a new chain and attach it |

The SDK holds the chain weakly, so your app must keep it; the chain holds its processors. If any processor declares a 3A feature off, it's off for the whole chain. For usage, see [Voice changer](/en/rtc/swift/advanced/voice-changer#chain-with-ai-noise-suppression).

---

### NetworkCheckResult

The result of the pre-call network check (since 1.10.0), returned by [`networkCheck`](/en/rtc/swift/api-reference/SRTCEngine#pre-call-network-check). All types in this section are `Codable`; field names encoded by `JSONEncoder` match the other platforms, so you can report or log them as is.

| Field | Type | Description |
| --- | --- | --- |
| `status` | `NetworkCheckStatus` | Overall result: `fail` if any item is `fail`; `warning` if no item is `fail` but some are `warning`; otherwise `ok` |
| `items` | `[NetworkCheckItem]` | Always 5 items, in the fixed order `permission` / `connectivity` / `mtu` / `dns` / `server` |
| `costMs` | `Int` | Total duration in milliseconds |

There is also a method `item(_ id: NetworkCheckItemId) -> NetworkCheckItem?` that gets an item by id.

#### NetworkCheckItem

| Field | Type | Description |
| --- | --- | --- |
| `id` | `NetworkCheckItemId` | The check item |
| `status` | `NetworkCheckItemStatus` | Result of this item |
| `reason` | `String` | Machine-readable reason code, an empty string on `pass`; values are listed below |
| `message` | `String` | Human-readable description in Chinese that the app can display directly |
| `costMs` | `Int` | Duration of this item in milliseconds |
| `data` | `NetworkCheckData` | Measurements for this item |

#### NetworkCheckItemId

| Value | What it checks | `reason` on failure / warning |
| --- | --- | --- |
| `permission` | iOS: cellular data permission, which fails only when the device is currently on a cellular network; macOS has no such concept and always reports `pass` | `cellular_restricted` |
| `connectivity` | The system network connection state | `offline` |
| `mtu` | Sends don't-fragment probe packets (1200 / 1300 / 1400 / 1472 bytes) to the media server and takes the largest size that is echoed back | `mtu_too_small`, `udp_blocked`; `unsupported` (`df_not_supported`) when the system can't set don't-fragment |
| `dns` | Resolves the domain names of the API, signaling, and media servers (IP addresses are skipped) | `dns_failed` |
| `server` | Three sub-checks: API (`api`), signaling (`signal`), and media (`media`) | `api_unreachable`, `signal_unreachable`, `udp_blocked`, `media_unavailable` |

When the stream vendor isn't SeaStart, `mtu` and the media check are `skipped` (`vendor_not_supported`); when the server information can't be obtained (the server hasn't been upgraded), `mtu` and the signaling and media checks are `skipped` (`server_info_unavailable`).

#### NetworkCheckStatus / NetworkCheckItemStatus

| Type | Values |
| --- | --- |
| `NetworkCheckStatus` | `ok`, `warning`, `fail` |
| `NetworkCheckItemStatus` | `pass` (passed), `warning` (a potential issue that doesn't affect use), `fail` (failed), `skipped` (no check needed), `unsupported` (not supported on the current platform) |

#### NetworkCheckData

Each item fills in only its own fields; the rest are `nil` and omitted when encoded.

| Field | Type | Item | Description |
| --- | --- | --- | --- |
| `netType` | `String?` | `connectivity` | `"wifi"` / `"cellular"` / `"ethernet"` / `"unknown"` |
| `maxSize` | `Int?` | `mtu` | The largest size echoed back, in bytes; `nil` if none got through |
| `hosts` | `[NetworkCheckHost]?` | `dns` | Resolution result for each domain: `host` (domain name), `ips` (resolved IPs, empty on failure), `costMs` (duration) |
| `api` | `NetworkCheckSubCheck?` | `server` | Whether the API server is reachable |
| `signal` | `NetworkCheckSubCheck?` | `server` | Whether the signaling server can be connected (TCP/TLS, falling back to WebSocket) |
| `media` | `NetworkCheckSubCheck?` | `server` | Whether the media server responds over UDP |

#### NetworkCheckSubCheck

| Field | Type | Description |
| --- | --- | --- |
| `ok` | `Bool` | Whether it's reachable (i.e. `status == .pass`) |
| `status` | `NetworkCheckItemStatus` | Sub-check status; `ok` is `false` for `skipped` / `unsupported`, but they don't count as failures |
| `reason` | `String` | Reason code, an empty string on `pass` |
| `rttMs` | `Int` | Duration in milliseconds; 0 if not run |
| `via` | `String?` | `signal` only: the method that connected (or was last tried), `"tcp"` or `"ws"` |
| `httpStatus` | `Int?` | `api` failures only: the HTTP status code |
| `code` | `Int?` | `api` failures only: the business error code returned by the server (such as app not found / disabled) |
