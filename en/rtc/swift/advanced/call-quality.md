---
title: "Call quality and active speakers"
description: "Read network quality values and levels in the SRTC Swift SDK, show a \"poor network\" prompt and downgrade proactively, highlight active speakers, and switch simulcast layers manually. These events exist only on the SeaStart (SFU) engine."
---

### Overview

The SFU periodically sends a set of control-plane messages, which the SDK turns into four `ChannelDelegate` events:

| Event | Content | Typical use |
| --- | --- | --- |
| `didReceiveQualityReport` | Raw uplink and downlink values (packet loss, RTT, jitter, bitrate, MOS) | Signal-strength icon, diagnostics panel |
| `didChangeConnectionQuality` | A **level change** in quality | "Poor network" prompt, proactive downgrade |
| `didChangeActiveSpeakers` | A full snapshot of active speakers | Speaker highlighting, voice-activated layout |
| `didSwitchLayer` | Result of a simulcast layer switch | Troubleshooting sudden changes in video quality |

There's also `didUpdateLocalQuality` (since 1.9.0), which is **available on both engines** and computed locally by the SDK; see [Local network quality](#local-network-quality) below.

<Note>
`didReceiveQualityReport` **exists only on the SeaStart (SFU) engine**: it travels over the signaling DataChannel on the subscribing PeerConnection, and the Wangsu (CDN) engine has no such path. The other events are also available on Wangsu channels, where the SDK produces them locally:

+ `didChangeConnectionQuality` / `getConnectionQuality()` (since 1.25.0): converted from local quality samples; for how the values are measured, see [Connection quality on Wangsu channels](#connection-quality-on-wangsu-channels);
+ `didSwitchLayer` (since 1.25.0): fires only when a manual `switchLayer` completes (Wangsu has no automatic server-side downgrade); see [Simulcast layer switching](#simulcast-switch-layers-manually);
+ `didChangeActiveSpeakers`: the SDK computes remote speakers locally, covering subscribed audio only.

Use `Channel.streamVendor` to tell the current engine—see [Types](/en/rtc/swift/types#streamvendor).
</Note>

All callbacks have default empty implementations, so implement only the ones you care about. Register the same way as for other channel events:

```swift
channel.delegates.add(delegate: self)
```

---

### Network quality: two event streams, don't mix them up

Quality uses **two event streams**, because the two kinds of needs differ in trigger frequency by an order of magnitude:

+ `didReceiveQualityReport`—**fires on every server report**; it's a stream of raw values
+ `didChangeConnectionQuality`—**fires only when the level changes**; it signals a state change

```swift
extension CallController: ChannelDelegate {

    // Value stream: drives the signal-strength icon and diagnostics panel
    func channel(_ channel: Channel, didReceiveQualityReport report: QualityReport) {
        signalBars.update(
            level: report.sub.level,          // Downlink level: whether the user "sees/hears well"
            rtt: report.sub.rtt,
            loss: report.sub.loss
        )
    }

    // Level change: drives prompts and downgrading
    func channel(_ channel: Channel, didChangeConnectionQuality change: ConnectionQualityChange) {
        switch change.evaluation.overall {
        case .poor, .lost:
            showToast("Poor network connection")
            // Proactive downgrade: switch to the low stream (see "Simulcast" below), or unsubscribe from remote video that's out of view
            try? channel.switchLayer(pubUid: uid, trackId: trackId, targetTrackId: lowLayerId)
        case .excellent, .good:
            hideToast()
        case .unknown:
            break
        }
    }
}
```

<Warning>
**Don't use `didReceiveQualityReport` to drive toasts or downgrade decisions.** It fires every report cycle, and when the level jitters between two values, prompts flash repeatedly and downgrading flip-flops back and forth. For the meaning "the network got worse", use `didChangeConnectionQuality`; the SDK already does the level-change detection inside it.
</Warning>

`QualityReport` has two `QualitySample` values, `pub` (uplink, client to SFU) and `sub` (downlink, SFU to client); for field meanings, see [Types](/en/rtc/swift/types#qualitysample). Key points:

+ `level` is the level given by the server; for both `score` (0–100) and `mos` (1.0–4.5), higher is better
+ `loss` is a ratio (0–1), not a percentage
+ `rtt` and `jitter` are in milliseconds; `bitrate` is in kbps
+ When figuring out "whose problem it is", look at both sides: a poor `pub` means a problem with your own uplink; a poor `sub` means a problem with the downlink or the remote side's uplink

`evaluation.overall` in `ConnectionQualityChange` takes the **worse** of the uplink and downlink levels (`unknown` < `excellent` < `good` < `poor` < `lost`), and `evaluation.mos` takes the smaller of the two—both follow "the side the user perceives as weakest". `previous` is the level before the change, and is `.unknown` on the first change.

#### Cold start: show the level as soon as the page opens

Events arrive only on changes, so when the UI is first created you have no value yet. Call `getConnectionQuality()` once to fill in the current snapshot:

```swift
if let evaluation = channel.getConnectionQuality() {
    signalBars.update(level: evaluation.overall)
}
```

It returns `nil` when no report has been received yet (which is different from "a report was received but the level is `unknown`").

<Note>
After a reconnect, the SDK clears the quality cache (latest evaluation, level-change baseline, speaker snapshot), so the UI doesn't keep showing a stale `poor` level after recovery. So after a reconnect, `getConnectionQuality()` briefly returns `nil` until a new report arrives—this is intentional; just treat it as "no data yet" in the UI.
</Note>

---

### Connection quality on Wangsu channels

Since 1.25.0, `getConnectionQuality()` and `didChangeConnectionQuality` also have values on Wangsu (CDN) channels. Wangsu has no SFU quality reports, so the SDK converts the same sampling round used by [Local network quality](#local-network-quality) (about every 2 seconds). The structure is still `QualityEvaluation`, but the values are measured differently from SeaStart:

| Field | Meaning on Wangsu channels |
| --- | --- |
| `uplink` / `downlink` | The level of each direction from local sampling: `excellent` (RTT < 100ms and packet loss < 2%), `good` (< 200ms / < 5%), `poor` (everything else; the local `bad` level is also folded into `poor`), `lost` (connection failed), `unknown` (no connection in that direction) |
| `overall` | The worse of the uplink and downlink levels; `unknown` doesn't override the other side |
| `mos` | Estimated from RTT, jitter, and packet loss (simplified E-model, 1.0–4.5), taking the smaller of uplink and downlink; 0 when neither side has data |
| `timestamp` | The local sampling time (on SeaStart it's the time of the SFU report) |

It returns `nil` before the first sampling round after joining (about 2 seconds). `didReceiveQualityReport` is still unavailable on Wangsu channels.

### Local network quality

`didUpdateLocalQuality` (since 1.9.0) is computed by the SDK locally from WebRTC statistics, about every 2 seconds, and **fires on both the SeaStart and Wangsu (CDN) engines**. Wangsu channels have no server-side quality reports, so signal-strength icons and network details panels can only use it.

```swift
func channel(_ channel: Channel, didUpdateLocalQuality snapshot: LocalQualitySnapshot) {
    // Called on a background thread; switch to the main thread before updating the UI
    DispatchQueue.main.async {
        signalBars.update(level: snapshot.overall)          // The worse level of uplink and downlink
        latencyLabel.text = snapshot.rttMs.map { "\(Int($0.rounded()))ms" } ?? "--ms"
    }
}
```

When entering a screen, read the latest sample once with `channel.getLocalQuality()`. It returns `nil` before the first sampling round completes after joining (about 2 seconds) or after you leave the channel.

A few notes:

+ It measures the segment **from your device to the access point** (round-trip time comes from ICE connectivity checks) and doesn't include the remote side; it tells you "how my network is doing".
+ Round-trip time and packet loss are each mapped to a level, and the worse one is used; for thresholds see [`LocalQualityLevel`](/en/rtc/swift/types#localqualitylevel).
+ **When you're neither publishing nor subscribing to any track, both directions are `unknown`**: there's no media connection to measure, and it isn't a fault—for example, when you're alone in the channel with the microphone and camera off.
+ It's independent of `didReceiveQualityReport` sent by the SFU. SeaStart channels have both, but their values are measured differently, so don't compare them directly.

---

### Active speakers

```swift
func channel(_ channel: Channel, didChangeActiveSpeakers snapshot: ActiveSpeakersSnapshot) {
    // Full snapshot, already sorted by volume in descending order — overwrite directly, don't accumulate yourself
    highlightedUids = Set(snapshot.speakers.map(\.uid))
    loudestUid = snapshot.speakers.first?.uid
}
```

`snapshot.speakers` is the **full list**: the SDK has already merged the server's incremental protocol (who started speaking, who stopped) into a complete snapshot, sorted by `level` in descending order. So:

+ Your app just overwrites the UI state as a whole; you **don't need** to maintain a set of "who is still speaking" yourself
+ When nobody is speaking, `speakers` is an empty array—the event isn't skipped
+ `level` is a normalized linear volume (0–1), which you can use directly to draw a volume bar

Each `ActiveSpeakerInfo` carries `uid` and `trackId`—the same user may have multiple audio tracks, so use the latter when you need to pinpoint the exact track.

#### Your own volume (since 1.6.0)

The snapshot **includes you as well**: the entry with `isLocal == true`, whose `trackId` is your published audio track. It appears only while you are publishing audio, not muted, and actually speaking—matching what the remote side hears. The server doesn't send your volume back to you, so the SDK computes this entry locally with **the same algorithm** the server uses to detect speakers. It is therefore on the same scale as remote speakers (both quantized in steps of 1/8), and one threshold is enough:

```swift
let speakingLevel = 0.125   // shared by remote speakers and you

func channel(_ channel: Channel, didChangeActiveSpeakers snapshot: ActiveSpeakersSnapshot) {
    selfLevel = snapshot.speakers.first(where: \.isLocal)?.level ?? 0
    selfSpeaking = selfLevel >= speakingLevel
    remoteLevels = Dictionary(snapshot.speakers.filter { !$0.isLocal }.map { ($0.uid, $0.level) },
                              uniquingKeysWith: max)
}
```

Tune your own entry with `srtc.activeSpeakerOptions`:

| Parameter | Default | Description |
| --- | --- | --- |
| `includeLocal` | `true` | Whether to include you in the snapshot; `false` means remote speakers only |
| `interval` | `0.5` | Local sampling interval (seconds), read when joining a channel |
| `silenceThreshold` | `0.01` | Local silence threshold (about -40 dBFS); below it you are left out of the snapshot |

<Note>
In 1.5.5 and earlier, your own volume required implementing an `AudioProcessor` and attaching it to `audioCaptureProcessor` to compute from captured audio. After upgrading, simply remove that code. Keeping it causes no conflict (the SDK's metering and your processor run in the same chain without replacing each other), but the volume you compute yourself is not on the same scale as remote speakers.
</Note>

---

### Per-track send and receive statistics

`didUpdateMediaStats` (since 1.20.0) is sampled in the same round as local network quality and fires right after it, about every 2 seconds, on both engines. Use it for a video statistics overlay or to detect a weak network:

```swift
func channel(_ channel: Channel, didUpdateMediaStats snapshot: MediaStatsSnapshot) {
    for video in snapshot.localVideo {
        for layer in video.layers {
            // layer.layer: 0 high stream / 1 low stream; qualityLimitationReason == .bandwidth means not enough bandwidth
            print(video.desc, layer.layer, layer.width ?? 0, layer.framesPerSecond ?? 0,
                  layer.bitrateKbps ?? 0, layer.qualityLimitationReason?.rawValue ?? "-")
        }
    }
    for remote in snapshot.remoteVideo {
        // hitTrackId is the layer actually being received (SeaStart)
        print(remote.uid, remote.width ?? 0, remote.bitrateKbps ?? 0, remote.lossRate ?? 0)
    }
}
```

When entering a screen, you can read them once with `channel.getMediaStats()`. The available uplink bandwidth is in `LocalQualitySnapshot.uplink.availableBitrateKbps`; compare it with the sum of each layer's `bitrateKbps` to tell whether the bandwidth is enough for the current bitrate.

---

### Adjust encoding parameters after publishing

`Channel.updateVideoEncoding(_:layers:degradationPreference:)` (since 1.20.0) changes encoding parameters per layer after publishing, without renegotiation and transparently to the remote side. It suits apps that step down quality on their own based on the statistics above:

```swift
// High stream 720P → 540P, bitrate down to 800 kbps
try await channel.updateVideoEncoding(cameraTrack, layers: [
    VideoLayerEncoding(layer: 0, maxBitrate: 800_000, width: 960)
])
// Network gets worse: stop sending the high stream, keep only the low stream
try await channel.updateVideoEncoding(cameraTrack, layers: [VideoLayerEncoding(layer: 0, active: false)])
// Make screen sharing smoothness-first (lower resolution, keep frame rate) and set a minimum bitrate
try await channel.updateVideoEncoding(screenTrack, layers: [
    VideoLayerEncoding(layer: 0, minBitrate: 800_000, maxFramerate: 15)
], degradationPreference: .maintainFramerate)
```

+ Only fields that are not `nil` in the passed layers are changed. `width` is converted from the track's actual capture width; if capture hasn't started yet, `invalidState` is thrown.
+ Bitrate, frame rate, resolution, and degradation preference are remembered and reused when republishing after a reconnect. `active` and an explicitly given `scaleResolutionDownBy` are not remembered: after a reconnect the layer resumes sending, so call it again after the reconnect succeeds if needed.
+ An out-of-range layer index or invalid parameter throws `invalidArgument`, an unpublished track throws `trackNotPublished`, and a transport that isn't ready throws `transportNotReady`.

A degradation preference and minimum bitrate decided at publish time go in `degradationPreference` and `minBitrate` of `VideoPublishOptions`.

---

### Simulcast: switch layers manually

When the publisher has simulcast enabled, the same video has multiple layers. By default the SFU selects a layer automatically based on bandwidth, and notifies you through `didSwitchLayer` after switching (`reason` is a server reason such as `bwe_down` / `bwe_up`):

```swift
func channel(_ channel: Channel, didSwitchLayer info: LayerSwitchedInfo) {
    // info.reason is the server reason; info.latencyMs is the time taken to switch
    logger.debug("Layer switch \(info.fromTrackId ?? "-") → \(info.toTrackId), reason \(info.reason)")
}
```

When your UI knows that "this video is now shown only as a small tile", you can request a lower layer yourself to save bandwidth and decoding cost:

```swift
try channel.switchLayer(
    pubUid: uid,
    trackId: trackId,            // The stable handle used when subscribing
    targetTrackId: lowLayerId    // The target layer to switch to
)
```

When a manual layer switch completes, `didSwitchLayer` fires as well, with `reason` set to `client`.

<Warning>
SeaStart channels: `targetTrackId` must be within the candidate layers declared when subscribing; **the SDK doesn't validate it again** (to avoid maintaining a duplicate copy of state). An out-of-range value doesn't raise an error immediately—the server just doesn't switch to it. To check which layer is actually being served right now, use `channel.getSubscribeHit(uid:trackId:)`.
</Warning>

**Wangsu (CDN) channels (since 1.25.0)**: on Wangsu each layer is a separate CDN stream and there's no server-side layer selection, so the SDK performs the switch. Usage is exactly the same for your app:

+ The subscription handle `trackId` stays the same. The SDK starts pulling the target layer's stream and moves it onto the handle **only after the target layer produces its first frame**, then drops the original layer—there's no black screen in between, and bound render views don't need to be rebound;
+ The call returns immediately, and consecutive calls within about 150ms are coalesced so only the last one runs; when the switch completes, `didSwitchLayer` fires (`reason` is `client`), and `getSubscribeHit` then returns the target layer;
+ If connecting to the target layer fails, the connection drops, or no frame arrives within 10 seconds, the SDK stays on the original layer and retries with backoff (2, 4, 8… seconds), up to 5 times;
+ If the remote side unpublishes the layer currently being received, the SDK switches back to the handle's own layer automatically; unsubscribing or leaving cleans up automatically;
+ Two layers are pulled at the same time briefly during the switch; only one remains after it completes.

**Throws:**

+ `SRTCError.transportNotReady`—the SeaStart signaling channel isn't ready yet (just joined, or reconnecting)
+ `SRTCError.webrtcError(_:)`—sending on the SeaStart signaling channel failed (usually buffer congestion)
+ `SRTCError.invalidState(_:)`—Wangsu: this stream hasn't been subscribed yet
+ `SRTCError.trackNotFound(_:)`—Wangsu: `targetTrackId` is neither the handle itself nor one of its secondary layers (`fallbackIds`)
+ `SRTCError.engineNotSupported(_:)`—the current engine doesn't support layer switching (since 1.25.0, both SeaStart and Wangsu support it)

The typical usage covers three scenarios: "switching between large and small tiles, pagination, and downgrading in the background". Switch once manually when the layout changes, and leave the rest to the SFU's automatic policy.

---

### Related pages

+ [Events](/en/rtc/swift/events)
+ [Types](/en/rtc/swift/types)
+ [Mute vs. unpublish](/en/rtc/swift/advanced/mute-vs-unpublish)
+ [Multi-channel](/en/rtc/swift/advanced/multi-channel)
