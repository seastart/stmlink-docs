---
title: "SRTC"
description: "API reference for SRTC, the Web SDK's main entry class: constructor, joining and leaving channels, channel and user info, network quality queries, device enumeration, creating local tracks, publishing and subscribing, IM, event callbacks, and destroy."
---

SRTC is the main entry point of the Web SDK. Create an instance with `new SRTC(initParams)`.

The channel-level methods on this page (publishing, subscribing, user queries, `leave`, etc.) are **equivalent** to the methods of the same name on the Channel object returned by `join`, and act on the current (default) channel. When you join multiple channels at once, call them on each Channel object instead to specify the target. See [Multi-channel](/en/rtc/web/advanced/multi-channel).

---

### constructor

```typescript
constructor(initParams: SdkInitParams)
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `initParams` | `SdkInitParams` | Yes | Initialization parameters; see [SdkInitParams](/en/rtc/web/types#sdkinitparams) |

---

### SRTC.serverUrl

Static read-only property: the SRTC server address the SDK is connected to. It's the `client_api` in the token used for the most recent successful channel join, or an empty string if no channel has been joined. Licensed plugins read it automatically; your app usually doesn't need it (since v0.7.11).

```typescript
static get serverUrl(): string
```

### SRTC.onServerUrlChange

Static method: listens for changes to `SRTC.serverUrl` and returns a function that stops listening (since v0.7.11).

```typescript
static onServerUrlChange(cb: (url: string) => void): () => void
```

---

### buildInfo

Gets the SDK build information.

```typescript
buildInfo(): BuildInfo
```

---

### getEnvInfo

Gets the WebRTC capability detection result for the current browser. We recommend calling it as early as possible after initialization.

```typescript
getEnvInfo(): EnvWebInfo
```

**Returns:** `EnvWebInfo`; see [EnvWebInfo](/en/rtc/web/types#envwebinfo)

---

### networkCheck

Pre-call network check: call it **before joining**. It doesn't require joining a channel and doesn't use token authentication. It checks 5 items in order (network permission, network connection, MTU, DNS resolution, server connectivity), calls `onItem` each time an item completes, and finally returns a summary. Each item times out after 3 seconds by default (adjustable with `timeoutMs`). Within the server connectivity item, the SDK API is tested first, then signaling and media in parallel, so the whole check takes at most about 3 item timeouts (about 9 seconds by default).

```typescript
networkCheck(options: NetworkCheckOptions): Promise<NetworkCheckResult>
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `options` | `NetworkCheckOptions` | Yes | Check parameters: `appId` + `serverUrl` (the `client_api` in the token), or pass `token` directly; see [NetworkCheckOptions](/en/rtc/web/types#networkcheckoptions) |

**Return value:** `Promise<NetworkCheckResult>`, always 5 items in a fixed order; see [Pre-call network check types](/en/rtc/web/types#pre-call-network-check-types)

```typescript
const srtc = new SRTC({});
const result = await srtc.networkCheck({
  appId: 'your_app_id',
  serverUrl: 'https://rtc.example.com/client/', // the client_api in the token
  onItem: (item) => console.log(item.id, item.status, item.message),
});
if (result.status === 'fail') {
  const bad = result.items.find((i) => i.status === 'fail');
  showTip(bad?.message); // message is a Chinese description you can show to users directly
}
```

- Web platform limitations: browsers have no queryable network permission, can't access raw UDP, and can't resolve domain names on their own, so the `permission`, `mtu`, and `dns` items are always `unsupported` (DNS resolution failures show up in the server connectivity item). Signaling is tested over WebSocket only.
- When the server's streaming media isn't seastart, the media sub-check in the server connectivity item is `skipped` (`vendor_not_supported`).
- The server must provide the network check API. With an older server version that lacks it, the server connectivity item is `fail` (`api_unreachable`, with `data.api.httpStatus` `404`), and the signaling and media sub-checks are `skipped`.
- An instance can run only one check at a time; calling it again while a check is in progress throws `106005`. When canceled by [cancelNetworkCheck](#cancelnetworkcheck), it throws `106026`. When `appId` / `serverUrl` is missing and `token` can't be decoded, it throws `106031`. `destroy()` automatically cancels a check in progress.

---

### cancelNetworkCheck

Cancels the network check in progress; `networkCheck` then ends with `106026` (`Cancelled`). Has no effect when no check is running.

```typescript
cancelNetworkCheck(): void
```

---

### onNotifyChannelEvent

In-channel event callback. We recommend registering it before `join`.

```typescript
onNotifyChannelEvent?: ((event: ChannelEvent) => void) | null
```

For the full list of event types, see [Events](/en/rtc/web/events).

---

### onNotifyImEvent

Out-of-channel IM event callback.

```typescript
onNotifyImEvent?: ((event: ImEvent) => void) | null
```

---

### on / once / off

Listens for channel events; multiple listeners are supported and don't affect `onNotifyChannelEvent` (since v0.7.13). The events received are the same as `onNotifyChannelEvent`: channel events of the default channel, plus channel-independent events such as device plug/unplug and track muted / ended.

```typescript
on<K extends keyof ChannelEventDataMap>(type: K, listener: (event: ChannelEventOf<K>) => void): () => void
on(type: '*', listener: (event: ChannelEvent) => void): () => void
once(type, listener): () => void
off(type, listener): void
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `type` | `string` | Yes | Event type (`ChannelEventType.XXX`); `'*'` means all channel events |
| `listener` | `(event) => void` | Yes | Listener function; `event.data` is narrowed automatically by `type` |

**Return value:** `on` / `once` return a function that removes the listener (only this registration); `off` removes every registration of this function for the type, and `'*'` removes only the wildcard registrations.

On dispatch, `onNotifyChannelEvent` is called first, then listeners in registration order (type-specific ones first, `'*'` last); a listener that throws is only logged and doesn't affect other listeners or the SDK flow. For usage, see [Events · Multiple listeners](/en/rtc/web/events#multiple-listeners).

---

### onIm / onceIm / offIm

Listens for out-of-channel IM events, with the same semantics as `on` / `once` / `off` (since v0.7.13); pass `ImEventType.XXX` or `'*'` as `type`. IM events share some type names with channel events (`reconnecting` / `disconnected`, etc.), so they have a separate set of methods.

```typescript
onIm<K extends keyof ImEventDataMap>(type: K, listener: (event: ImEventOf<K>) => void): () => void
onIm(type: '*', listener: (event: ImEvent) => void): () => void
onceIm(type, listener): () => void
offIm(type, listener): void
```

---

### join

Joins a channel and returns that channel's **Channel object**. Get the channel info with `channel.getInfo()`.

```typescript
join(token: string, options?: JoinOptions): Promise<Channel>
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `token` | `string` | Yes | Token for joining the channel, issued by the server |
| `options` | `JoinOptions` | No | Join options; see [JoinOptions](/en/rtc/web/types#joinoptions) |

You can call it multiple times to join several channels at once. Single-channel apps can ignore the return value and keep using the channel-level methods on the `srtc` instance (which act on the current channel). For the Channel object's methods and multi-channel usage, see [Multi-channel](/en/rtc/web/advanced/multi-channel).

> Migrating from older versions: `join` used to return `ChannelInfo` and now returns a Channel object; the old return value is equivalent to `(await srtc.join(token)).getInfo()`.

---

### leave

Leaves the channel. For local tracks, the SDK automatically stops capture, stops playback, or removes play views after leaving.

```typescript
leave(): Promise<void>
```

With multiple channels, it acts on the earliest-joined channel and is equivalent to that channel's `channel.leave()`; to leave a specific channel, call `leave()` on its Channel object directly.

---

### getChannelInfo

Gets the current channel info. Returns `null` when not in a channel.

```typescript
getChannelInfo(): ChannelInfo | null
```

---

### getUserInfo

Gets the info of a given user in the channel.

```typescript
getUserInfo(uid: string): UserInfo
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `uid` | `string` | Yes | User ID |

---

### getUsersInfo

Gets the info of all users in the channel, as either an array or a map.

```typescript
getUsersInfo(map: true): Record<string, UserInfo>
getUsersInfo(map: false): UserInfo[]
```

---

### getStreamMetric

Gets the current full media metric snapshot, including overall network statistics and a `TrackMetric` for each local/remote track.

```typescript
getStreamMetric(): StreamMetric | undefined
```

> Throws if called when not in a channel. For field details, see [Network quality](/en/rtc/web/network-quality).

---

### getNetworkStats

Gets the current overall network statistics. Use it when you only care about the network overview (bitrate, packet loss, RTT, available bandwidth); it's lighter than `getStreamMetric`.

```typescript
getNetworkStats(): NetworkStats | undefined
```

> Throws if called when not in a channel.

---

### getConnectionQuality

Gets the current connection quality evaluation, returning the uplink/downlink levels, the overall level, MOS, and the triggering reasons. The SDK evaluates internally over a 2-second sliding window.

```typescript
getConnectionQuality(): QualityEvaluation | undefined
```

> Throws if called when not in a channel. For apps, we recommend subscribing to the `ChannelEventType.CONNECTION_QUALITY_CHANGED` event to be notified of changes passively.

---

### getDevices

Enumerates media devices.

```typescript
getDevices(kind?: MediaDeviceKind, requestPermissions?: boolean): Promise<MediaDeviceInfo[]>
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `kind` | `'audioinput' \| 'audiooutput' \| 'videoinput'` | No | If omitted, devices of all types are returned |
| `requestPermissions` | `boolean` | No | Whether to request media permissions proactively; defaults to `true` |

---

### createLocalMicTrack

Creates a microphone audio track.

```typescript
createLocalMicTrack(preset?: MicPreset): LocalMicTrack
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `preset` | `MicPreset` | No | Microphone preset; defaults to `MicPresets.music` |

---

### createLocalCustomAudioTrack

Creates a local audio track from a custom `MediaStreamTrack`.

```typescript
createLocalCustomAudioTrack(msTrack: MediaStreamTrack): LocalAudioTrack
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `msTrack` | `MediaStreamTrack` | Yes | An audio `MediaStreamTrack` |

---

### createLocalCameraTrack

Creates a camera video track.

```typescript
createLocalCameraTrack(preset?: CameraPreset): LocalCameraTrack
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `preset` | `CameraPreset` | No | Camera preset; defaults to `CameraPresets['720p']` |

---

### createLocalScreenTrack

Creates a screen sharing video track.

```typescript
createLocalScreenTrack(preset?: ScreenPreset, audioPreset?: ScreenAudioPreset): LocalScreenTrack
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `preset` | `ScreenPreset` | No | Video preset; defaults to `ScreenPresets['1080p']` |
| `audioPreset` | `ScreenAudioPreset` | No | System audio preset; defaults to `ScreenAudioPresets.default` |

> A system audio track is created as well by default. Whether system audio can actually be captured also depends on the browser's capabilities and on whether the user checks "Share audio" in the system sharing dialog.

---

### createLocalCustomVideoTrack

Creates a local video track from a custom `MediaStreamTrack`.

```typescript
createLocalCustomVideoTrack(msTrack: MediaStreamTrack): LocalVideoTrack
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `msTrack` | `MediaStreamTrack` | Yes | A video `MediaStreamTrack` |

---

### createLocalCompositeRecorder

Creates a local composite recorder, used in the browser to composite the video tiles and audio tracks that the current page needs to record into a local recording file.

```typescript
createLocalCompositeRecorder(): LocalCompositeRecorder
```

The returned `LocalCompositeRecorder` is only responsible for media compositing and the `MediaRecorder` lifecycle; your app computes the view—video grids, paging, speaker layout, screen sharing priority, and so on—and passes it in through `videoItems` and `updateVideoItems(...)`.

> For detailed usage, see [Local recording](/en/rtc/web/advanced/local-recording).

---

### publishLocalTrack

Publishes a local track to the channel; after publishing, remote users can subscribe to it.

```typescript
publishLocalTrack(
  track: LocalAudioTrack | LocalVideoTrack,
  opt?: Partial<AudioPublishOptions> | Partial<VideoPublishOptions>
): Promise<TrackInfo>
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `track` | `LocalAudioTrack \| LocalVideoTrack` | Yes | The local track to publish |
| `opt` | `Partial<AudioPublishOptions> \| Partial<VideoPublishOptions>` | No | Publish parameters, merged with the preset parameters given when the track was created |

**Returns:** `TrackInfo`, a snapshot of this publication's track description in the channel; to get the latest value later, use `channel.getPublishInfo(track)`.

<Warning>
Within one channel, only one track per `desc` can be published. Publishing the same `desc` again with **a different** track (for example, a `mic` track is already published and you publish a second `mic`) throws; publishing the same track again is unaffected and remains idempotent.

So serialize entry points such as turning on the microphone or camera yourself: if you publish again before the previous `publishLocalTrack` has finished awaiting, two tracks publish at the same time, and you usually only keep a reference to the one created later, so the one published first can never be unpublished.
</Warning>

---

### unpublishLocalTrack

Unpublishes a local track; remote users receive the `USER_TRACK_REMOVE` event.

```typescript
unpublishLocalTrack(track: LocalAudioTrack | LocalVideoTrack): Promise<void>
```

---

### enableLocalTrack

Resumes sending data for a paused local track.

```typescript
enableLocalTrack(track: LocalAudioTrack | LocalVideoTrack): Promise<void>
```

> Remote users receive the `TRACK_UNMUTED` event. For how it differs from `publishLocalTrack`, see [Mute vs. unpublish](/en/rtc/web/advanced/mute-vs-unpublish).

---

### disableLocalTrack

Pauses sending data for a local track without unpublishing it.

```typescript
disableLocalTrack(track: LocalAudioTrack | LocalVideoTrack): void
```

> Remote users receive the `TRACK_MUTED` event. For how it differs from `unpublishLocalTrack`, see [Mute vs. unpublish](/en/rtc/web/advanced/mute-vs-unpublish).

---

### subscribeRemoteAudioMixTrack

Subscribes to the channel-wide mixed audio track.

```typescript
subscribeRemoteAudioMixTrack(
  filter?: string[] | ((track: BaseTrack) => boolean)
): Promise<RemoteAudioMixTrack>
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `filter` | `string[] \| ((track: BaseTrack) => boolean)` | No | Pass `string[]` to exclude by UID; pass a function to decide per track whether to filter it out |

Filtered-out voices don't enter the mix, and with automatic audio subscription (`autoSubscribeAudio`) on they aren't subscribed automatically either (since v0.7.12). When the filter function stops excluding someone (for example, once you've attached a receiver-side processor to them), call `subscribeRemoteAudioTrack` to subscribe to their voice and it joins the mix.

---

### subscribeRemoteAudioTrack

Subscribes to a single audio stream of a given user.

```typescript
subscribeRemoteAudioTrack(uid: string, id: string): Promise<RemoteAudioTrack>
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `uid` | `string` | Yes | User ID |
| `id` | `string` | Yes | Track ID, available from `TrackInfo.id` |

---

### subscribeRemoteVideoTrack

Subscribes to a given user's video stream.

```typescript
subscribeRemoteVideoTrack(uid: string, id: string): Promise<RemoteVideoTrack>
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `uid` | `string` | Yes | User ID |
| `id` | `string` | Yes | Track ID, available from `TrackInfo.id` |

---

### subscribeRemoteVideoMcuTrack

Subscribes to the remote composite video stream.

```typescript
subscribeRemoteVideoMcuTrack(): Promise<RemoteVideoMcuTrack>
```

> `RemoteVideoMcuTrack` extends `RemoteVideoTrack` and can be used like a regular remote video track.

---

### unsubscribeRemoteTrack

Unsubscribes from a remote stream.

```typescript
unsubscribeRemoteTrack(
  track: RemoteAudioMixTrack | RemoteAudioTrack | RemoteVideoTrack
): Promise<void>
```

---

### getRemoteTrack

Gets a remote track instance by user ID and either track ID or track description. It also works when the remote user has published but you haven't subscribed yet, so you can attach a processor (`setProcessor`) first and subscribe afterwards. Since v0.7.12, the Channel object has a method of the same name.

```typescript
getRemoteTrack(uid: string, id?: string, desc?: string): RemoteAudioTrack | RemoteVideoTrack
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `uid` | `string` | Yes | User ID |
| `id` | `string` | No | Track ID; pass either this or `desc` |
| `desc` | `string` | No | Track description; pass either this or `id` |

> You must pass at least one of `id` and `desc`; otherwise it throws.

---

### setRemoteUserVolume

Sets the playback volume of a remote user. It only affects how loud you hear that user locally and does not affect other members. A typical use is simultaneous interpretation: lower the speaker's original voice while the interpretation audio plays, and restore it afterward.

```typescript
setRemoteUserVolume(uid: string, volume: number, rampMs?: number): boolean
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `uid` | `string` | Yes | Remote user ID |
| `volume` | `number` | Yes | Volume, from 0 to 1: `0` is muted and `1` is the original volume. Out-of-range values are clamped to the bounds; a non-number throws `InvalidArgument` |
| `rampMs` | `number` | No | Volume ramp duration (ms), default `150`; pass `0` to apply immediately |

**Return value**: whether the setting took effect. Returns `false` (with a warn log, no exception) when the channel uses server-side mixing or you have already left the channel.

+ Applies to **all audio tracks** of the user (microphone + system audio from screen sharing), and audio tracks the user publishes later pick it up automatically. The setting is cleared when the user leaves the channel; the user has the original volume after joining again
+ When playing through [`subscribeRemoteAudioMixTrack`](#subscriberemoteaudiomixtrack), the volume is adjusted per user, with a ramp and no popping, and the setting survives resubscribing to the mixed audio track. When playing tracks individually through `subscribeRemoteAudioTrack`, it sets the playback volume of that track (no ramp)
+ Per-user adjustment isn't possible with server-side mixing (only one mixed audio stream) or the composite video stream; in that case it returns `false`
+ Parameters are validated before the checks above: invalid parameters always throw

> Calling it on the `srtc` instance before joining a channel throws `NotInChannel`.

---

### getRemoteUserVolume

Gets the playback volume of a remote user.

```typescript
getRemoteUserVolume(uid: string): number
```

**Return value**: from 0 to 1; returns `1` if never set (or the user has left).

---

### playAudioClip

Plays an audio clip into your local audio output (such as interpretation audio for simultaneous interpretation). Only you hear it; it isn't published to the channel.

```typescript
playAudioClip(data: AudioClipSource, opt?: AudioClipOptions): Promise<AudioClipHandle>
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `data` | `ArrayBuffer \| Blob \| string` | Yes | Audio file content (wav, mp3, or another format the browser can decode), or an audio URL (cross-origin reads must be allowed) |
| `opt` | `AudioClipOptions` | No | Clip volume, output device, and whether to disable the autoplay dialog; see [Types · Audio clip](/en/rtc/web/types#audio-clip-types) |

**Return value**: a clip handle `AudioClipHandle`, with `duration` (length in seconds), `stop()` (stops immediately; safe to call repeatedly), and `ended` (resolves when playback finishes or is stopped; never rejects).

+ While the mixed audio track from [`subscribeRemoteAudioMixTrack`](#subscriberemoteaudiomixtrack) is playing, the clip is merged into the mix and comes out of the same speaker as remote voices (following the mix's output device)
+ In other cases (server-side mixing, per-track playback, or the mixed audio track not yet started with `startPlay`), the clip plays through a separate `<audio>` element. The output device is `opt.deviceId`; if not passed, it uses the device specified in the last `startPlay` of the mixed audio track
+ When the browser blocks autoplay, the SDK's built-in prompt dialog appears and playback starts after the user clicks. With `opt.disableAutoPlayDialog: true`, no dialog appears and the call rejects with `PlayFailed`
+ **No queuing**: multiple calls play simultaneously on top of each other; queue or interrupt clips in your own code
+ When you leave the channel, all clips in progress stop (and `ended` resolves)

**Exceptions**:

| Error code | When |
| --- | --- |
| `NotInChannel` | Called after leaving the channel, or you left the channel while the audio was downloading or decoding (nothing is played) |
| `PlayFailed` | Download failed (CORS, network down, HTTP status not 200), decoding failed, playback failed, or autoplay was blocked with the dialog disabled |
| `InvalidArgument` | `data` isn't an `ArrayBuffer` / `Blob` / `string`, or `opt.volume` isn't a number |

```typescript
const mix = await srtc.subscribeRemoteAudioMixTrack();
await mix.startPlay();

// Lower the speaker's original voice to 20% while the interpretation audio plays, then restore it
srtc.setRemoteUserVolume(speakerUid, 0.2);
const clip = await srtc.playAudioClip(audioUrl);
await clip.ended;
srtc.setRemoteUserVolume(speakerUid, 1);
```

---

### enableIm

Enables out-of-channel IM messages.

```typescript
enableIm(token: string): Promise<string>
```

| Parameter | Type | Required | Description |
| --- | --- | :---: | --- |
| `token` | `string` | Yes | IM enable token |

**Returns:** `Promise<string>`, the IM session `sid`.

---

### disableIm

Disables out-of-channel IM messages.

```typescript
disableIm(): Promise<void>
```

---

### destroy

Fully releases the SRTC instance: leaves all channels in turn, disables IM, and removes the listeners the instance registered on browser global objects (device plug/unplug, page visibility). It's idempotent—repeated calls return immediately; calling the instance's methods afterward throws.

```typescript
destroy(): Promise<void>
```

Without `destroy()`, the global listeners keep holding a reference to the instance so it can't be garbage-collected. So you **must call it** before an SPA route navigates away from the audio/video page, before a component unmounts, or before you create a new SRTC instance; apps whose instance lives as long as the page don't need to call it.

For everyday joining and leaving of channels, `leave()` (or `channel.leave()`) is enough, and the instance can be reused to `join` again.
