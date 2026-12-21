---
title: "Vue components"
description: "@seastart/srtc-vue: a Vue 3 component library built on the Web SDK, with composables for participants, local media, remote video, devices, active speakers, and network quality, plus components for video, participant tiles, toggles, device selection, grid / focus layouts, pre-join preview, and the control bar; the state layer is replaceable (provideMediaRoom). Read this first when building a call UI with Vue 3 or upgrading from 0.1.x."
---

### Overview

`@seastart/srtc-vue` is a Vue 3 component library for the [Web SDK](/en/rtc/web/integration) (`@seastart/srtc-web-sdk`), available since `0.1.0` (currently `0.2.0`; to upgrade from 0.1.x, see [Upgrading to 0.2.0](#upgrading-to-0-2-0)). It has two layers:

+ **Composables**: participant list, local microphone / camera / screen sharing, on-demand subscription to remote video, mixed audio playback, device lists, active speaker levels, network quality, and video / audio effects
+ **Components**: video view, participant tile, microphone level, network signal, toggle buttons, device selection, grid / focus layouts, mixed audio autoplay prompt, pre-join preview, and in-call control bar

Design constraints:

+ No dependency on any UI library; dialogs and prompts are emitted as events for your app to handle
+ Theming uses CSS variables (`--srtc-*`), and state is exposed through `data-*` attributes; styles ship as a separate CSS file, and without it the components are unstyled skeletons
+ Chinese and English strings are built in; switch or override them with `provideSrtcLocale`, with no dependency on vue-i18n
+ `vue` and `@seastart/srtc-web-sdk` are peer dependencies and aren't bundled
+ Components and composables depend only on the state layer interface `MediaRoom`: the default implementation is the RTC-layer `RoomState`, and other business layers can implement their own and inject it with `provideMediaRoom` (this is how the SMeeting [Vue components](/en/meeting/web/vue-components) reuse this library's components)

---

### Installation

Requires `@seastart/srtc-web-sdk` `0.7.13` or later (`<0.8.0`) and Vue `3.4` or later.

```bash
npm i @seastart/srtc-vue @seastart/srtc-web-sdk vue
```

```typescript
// main.ts
import "@seastart/srtc-vue/style.css"; // Optional: default dark theme; without it the components are unstyled
```

---

### Minimal example

Call `provideRoom` in the root component of the room page; descendant components get state and actions through the `useXxx` composables.

```vue
<!-- Room.vue (root component of the room page) -->
<script setup lang="ts">
import { SRTC } from "@seastart/srtc-web-sdk";
import { markRaw, onMounted } from "vue";
import { provideRoom } from "@seastart/srtc-vue";
import RoomContent from "./RoomContent.vue";

const srtc = markRaw(new SRTC()); // Always markRaw the SDK instance; don't put it in reactive / Pinia state
provideRoom(srtc, { uid: myUid }); // Can be called before or after join; destroyed automatically when this component unmounts (doesn't leave the channel)
onMounted(() => srtc.join(token));
</script>
<template><RoomContent @leave="srtc.leave()" /></template>
```

```vue
<!-- RoomContent.vue (descendant component: provide only reaches descendants, so the component that calls provideRoom can't inject it itself) -->
<script setup lang="ts">
import { SrtcControlBar, SrtcGridLayout, SrtcRoomAudio } from "@seastart/srtc-vue";

const emit = defineEmits<{ leave: [] }>();
</script>
<template>
  <div class="room">
    <SrtcGridLayout class="room__stage" />
    <!-- The leave button only emits; your app handles leaving the channel -->
    <SrtcControlBar @leave="emit('leave')" />
    <SrtcRoomAudio />
  </div>
</template>
```

By default, `SrtcGridLayout` arranges a grid by participant count with one `SrtcParticipantTile` per cell (video + avatar placeholder + name bar + audio level); remote video is subscribed when a tile mounts and released when you page away or it unmounts. `SrtcControlBar` provides microphone / camera / sharing toggles and device menus; `SrtcRoomAudio` handles the browser blocking mixed audio autoplay. The root element of a layout component must have a definite width and height.

`options` for `provideRoom`:

| Field | Type | Required | Description |
| --- | --- | :---: | --- |
| `uid` | `string` | Yes | Your own uid (the uid used to request the token); the SDK's public API can't tell which user is you |
| `subscriptionPolicy` | `SubscriptionPolicy` | No | Remote video subscription policy; defaults to `preferScreenShare` (when someone shares, only their share is shown) |
| `quickToggle` | `boolean` | No | Initial value of quick toggle; defaults to `false`; change it anytime with `setQuickToggle` |
| `autoPlayMixAudio` | `boolean` | No | Subscribe to and play mixed audio automatically after joining; defaults to `true` |
| `autoPlayDialog` | `boolean` | No | Whether the SDK's built-in "click to play" dialog appears when mixed audio autoplay is blocked; defaults to `true`. While `SrtcRoomAudio` is mounted, the dialog never appears regardless of this value |
| `micPreset` / `cameraPreset` / `screenPreset` | Presets | No | Microphone / camera (default 720p) / screen sharing (default 1080p) presets |
| `networkPollInterval` | `number` | No | Network statistics polling interval in ms; defaults to `2000` |

---

### Composables

Return values are read-only refs / computeds (remember `.value` when you put them in a plain object in a template; destructuring them to the top level unwraps them automatically). Call them synchronously in `setup` of a descendant of the component that calls `provideRoom`.

| Composable | Returns | Description |
| --- | --- | --- |
| `provideRoom(srtc, options)` / `provideRoom(room)` | `RoomState` | Creates and provides the state layer, destroyed when the component unmounts; when you pass an existing `RoomState`, you manage its lifecycle |
| `provideMediaRoom(room)` | The instance passed in | Provides any `MediaRoom` implementation (see [Custom state layer](#custom-state-layer)); the caller manages its lifecycle (since 0.2.0) |
| `useRoom()` | `MediaRoom` | Gets the injected state layer (interface type); throws if not provided. The component that calls `provideRoom` / `provideMediaRoom` can't get it this way; use their return value |
| `useRoomState()` | `RoomState` | Same as `useRoom()`, but returns the RTC-layer `RoomState` for its specific capabilities (`setBeforePublish`, `setAutoPlayDialog`, `getRemoteVideo`, etc.); throws if what was injected isn't a `RoomState` (since 0.2.0) |
| `useRoomSnapshot<S>()` | `Readonly<ShallowRef<S>>` | Main snapshot (`joined`, `participants`, etc.), typed `MediaRoomSnapshot` by default; to read `channel` in the RTC layer, write `useRoomSnapshot<RoomSnapshot>()` |
| `useRoomError(handler)` | — | Internal async errors (auto-subscription, switching on device plug/unplug, auto-publishing after joining, etc.), `handler(error, action)`; removed automatically on unmount |
| `useParticipants()` | `ComputedRef<AnyParticipant[]>` | Participant list with yourself first. Each participant includes `uid`, `name`, `props`, `isLocal`, `isAudience`, `micOn`, `cameraOn`, `screenOn`, and `info` (the SDK's `UserInfo` in the RTC layer); the track list exists only on the RTC-layer participant `RtcParticipant` |
| `useLocalParticipant()` | `ComputedRef<AnyParticipant \| undefined>` | Yourself |
| `useLocalMedia()` | `micOn` / `cameraOn` / `screenOn`, `micTrack` / `cameraTrack` / `screenTrack`, `micDeviceId` / `cameraDeviceId`, `quickToggle`, `xxxPending`; `openMic` / `closeMic` / `toggleMic` / `switchMic`, the camera methods of the same names, `openScreen` / `closeScreen` / `toggleScreen`, `setQuickToggle` | Local media toggles. Before joining, opening a device only captures without publishing; it's published automatically after you join. Actions are async and reject with the SDK's original error on failure |
| `useRemoteVideo(uid, hint?)` | `video`, `track`, `muted`, `loading` | Subscribes on demand when mounted, switches when uid / view hint changes, releases on unmount or when deactivated inside `<KeepAlive>` (unsubscribes when nobody is watching), and resubscribes when activated. `hint` is a view hint `VideoHint` (see below); the same user can be referenced by different hints at once, each subscribed separately; when switching streams, the old one keeps showing until the new one arrives, with no blank gap |
| `useMixAudio()` | `speakerOn`, `speakerDeviceId`, `track`, `blocked`; `play` / `resume` / `stop` / `toggle` / `setSpeaker` | Mixed audio playback (plays automatically after joining by default); `blocked` means the browser blocked autoplay |
| `useDevices()` | `microphones` / `cameras` / `speakers`, `permissionDenied`; `refresh(kind?, requestPermissions?)` | Device lists; doesn't show a permission prompt by default |
| `useActiveSpeakers()` / `useSpeakingLevel(uid)` | Map of uid → 0–1 / one user's 0–1 | Speaking levels sent by the server; only supported by the SeaStart SFU |
| `useMicLevel()` | `Readonly<ShallowRef<number>>` | Local microphone level; sampled only while a component uses it |
| `useNetworkQuality(uid?)` | `quality`, `evaluation`, `stats` | Without uid it's yourself (the SDK currently only provides your own network quality); polled only while a component uses it |
| `useMediaEffects({ video?, audio? })` | `supported`, `videoSupported` / `audioSupported`, `videoEnabled` / `audioEnabled`, `busy`; `setVideoEnabled(on)` / `setAudioEnabled(on)` | Video / audio effects; see [Effect plugins](#effect-plugins) below |

**View hint `VideoHint`** (since 0.2.0): `{ kind?: 'camera' | 'screen', small?: boolean }`. `kind` asks for only the camera or only the share; without it the subscription policy decides (by default, the share when someone is sharing). `small` hints that the video is shown small, so the state layer may pick a low-quality stream (the RTC layer ignores it). Subscriptions are reference-counted by "uid + view hint": for example, the main view shows someone's share while a thumbnail shows their camera; both streams coexist, and releasing one doesn't affect the other.

High-frequency data (speaking levels, local level, network quality) lives in separate small stores that are subscribed only in the components that use them, so they don't re-render the whole page; when a component is deactivated inside `<KeepAlive>`, sampling / polling stops automatically and resumes when it's activated.

---

### Components

All component names have the `Srtc` prefix and must be used inside descendants of `provideRoom` (except `SrtcVideoView` and the display-only modes of `SrtcMicLevel` / `SrtcNetworkQuality`).

| Component | Main props | Events / slots | Description |
| --- | --- | --- | --- |
| `SrtcVideoView` | `track`, `fit` (`cover` default / `contain`), `mirror` | Exposes `container`, `playing` | Renders a local or remote video track. One track can render into several VideoViews at once without interfering. `mirror` applies only to this view; when omitted it follows the SDK (local front camera mirrored, kept in sync by the track event `'mirror_changed'`) |
| `SrtcParticipantTile` | `participant` or `uid`, `trackSource` (`auto` default / `camera` / `screen`), `small`, `fit`, `mirror`, `pip` / `popout`, `speakingThreshold` (default 0.05) | `click`, `error`; slots `avatar`, `name`, `overlay`, `placeholder` | Participant tile: video + avatar placeholder (`props.avatar` image, otherwise the first letter of the name) + name bar (level / mute icon) + network signal (yourself only) + loading state. Remote tiles subscribe on mount and release on unmount. When `trackSource` is `camera` / `screen`, it's passed to the state layer as the view hint and only that kind is subscribed (since 0.2.0, `camera` subscribes to the camera even while that user is sharing; previously the tile showed the placeholder); `small` hints that the tile is shown small. Your own tile with `auto` shows only the camera, so pass `screen` to see your own share. Add `class="srtc-tile--fill"` to fill a fixed-size parent |
| `SrtcMicLevel` | `level`, `muted`, `uid` | — | Fills the microphone icon from bottom to top by level. Passing `level` makes it display-only; passing `uid` shows that user's speaking level; with neither it shows your local level |
| `SrtcNetworkQuality` | `quality`, `uid` | — | 4-bar signal. Passing `quality` makes it display-only; renders nothing when there's no data |
| `SrtcTrackToggle` | `source` (`mic` / `camera` / `screen`), `label` (default `true`) | `error`; slot `default({ on, pending })` | Toggle button, disabled while an action is in progress. The microphone button's icon is the local level meter |
| `SrtcDeviceSelect` | `kind` (`microphone` / `camera` / `speaker`), `requestPermission` (default `false`) | `change(deviceId)`, `error` | Native `<select>`. When the device isn't on, it only records the choice; on failure it reverts to the previous value. Without permission, device names are empty and placeholders such as "麦克风 1" (*Microphone 1*) are shown |
| `SrtcGridLayout` | `participants` (defaults to all participants), `pageSize` (default 9), `aspectRatio` (default 16/9), `v-model:page` (starts at 1) | Slot `default({ participant })` | Adaptive grid by participant count, paginated when it overflows. Only the current page is rendered; video of participants paged away is released automatically |
| `SrtcFocusLayout` | `participants`, `v-model:focusUid` (`undefined` for automatic), `stripPosition` (`right` default / `left` / `top` / `bottom`), `autoFocusScreen` (default `true`), `holdTime` (default 3000 ms), `speakingThreshold`, `unpinButton` (default `true`) | Slot `default({ participant, focused })` | One large view plus thumbnails. Automatic focus priority: remote screen sharer > loudest remote speaker > keep current > first remote participant > yourself; clicking a thumbnail pins it, and an "Unpin" button appears at the top of the main view (hide it with `unpinButton=false` if you manage focus yourself). The thumbnail strip renders only tiles near the visible area, and invisible ones aren't subscribed; below 600 px wide, a vertical strip (`right` / `left`) moves to the bottom automatically |
| `SrtcRoomAudio` | `overlay` (default `true`) | `autoplay-blocked`, `error`; slot `default({ blocked, resume })` | When the browser blocks mixed audio autoplay, shows its own overlay (or your slot) instead of the SDK dialog and resumes playback after the user clicks. Use one per room, ideally mounted before joining |
| `SrtcPreJoin` | `v-model:name` (the name input appears only when passed), `defaultMicOn` (default `false`), `defaultCameraOn` (default `true`), `joining` | `join(SrtcPreJoinResult)`, `error`; slots `header`, `actions({ join, canJoin })`, `footer` | Pre-join preview: camera video, microphone level, and device selection. See [Pre-join preview](#pre-join-preview) below |
| `SrtcControlBar` | `sources` (default `['mic','camera','screen']`), `deviceMenu` (default `true`), `leave` (default `true`) | `leave`, `error`; slots `start`, `end` | In-call control bar: toggle buttons + device menus (the microphone menu includes speakers) + leave button (only emits; your app handles leaving). On narrow screens (≤480 px) only icons are shown |

The pure function `computeGridLayout(count, width, height, gap?, aspect?)` is also exported; it returns the grid column count and cell size, so custom layouts can reuse it.

#### Pre-join preview

Call `provideRoom` **before** joining, and put `SrtcPreJoin` inside its descendants. A microphone / camera turned on before joining is only captured, not published, and is published automatically once you join; device selections also take effect. So in the `join` event you usually only need to fetch a token with the name and join:

```vue
<!-- Room.vue: the component that calls provideRoom -->
<script setup lang="ts">
const room = provideRoom(srtc, { uid }); // Created before joining
async function onJoin() {
  joining.value = true;
  try {
    await srtc.join(await fetchToken(name.value)); // Microphone / camera left on in the preview are published automatically after joining
    joined.value = true;
  } finally {
    joining.value = false;
  }
}
</script>
<template>
  <SrtcPreJoin v-if="!joined" v-model:name="name" :joining="joining" @join="onJoin" />
  <RoomContent v-else />
</template>
```

If the user cancels joining but you keep the `RoomState` (you only hide the preview), call `closeCamera()` / `closeMic()` from `useLocalMedia()` yourself to close the devices opened by the preview; otherwise they stay in use and are published automatically the next time you join.

---

### Custom state layer

All components and composables depend only on the state layer interface `MediaRoom` (`RoomState` is its RTC-layer implementation). When another business layer sits on top of SRTC (and media operations must go through its own API), implement `MediaRoom` yourself and inject it with `provideMediaRoom`; the components work as is:

```typescript
import { Store, provideMediaRoom } from "@seastart/srtc-vue";
import type { MediaRoom, MediaRoomSnapshot, NetworkSnapshot } from "@seastart/srtc-vue";

class MyRoom implements MediaRoom<MediaRoomSnapshot> {
  private store = new Store<MediaRoomSnapshot>(initialSnapshot);
  readonly speakers = new Store<Record<string, number>>({});
  readonly micLevel = new Store(0);
  readonly network = new Store<NetworkSnapshot>({ quality: {} });
  subscribe = this.store.subscribe;
  getSnapshot = this.store.getSnapshot;
  // openMic / closeMic / switchMic / openCamera / … / acquireVideo / selectVideoTrack / refreshDevices / onError
}

// In setup of the room page's root component
const room = provideMediaRoom(new MyRoom(/* ... */)); // Doesn't take over the lifecycle; destroy it yourself when needed
```

Implementation notes:

+ Snapshots are immutable (each change produces a new object, and unchanged parts keep reference equality); you can reuse `Store`. Active operations reject with the original error on failure, and internal async errors are reported through `onError`
+ Participants are `Participant<TInfo>`: `info` holds your implementation's user info; common fields such as `micOn` / `cameraOn` / `screenOn` are computed by the implementation
+ Local media: `openMic` / `openCamera` / `openScreen` called before joining only capture for preview, and the implementation publishes them automatically after joining (`SrtcPreJoin` relies on this); `switchMic` / `switchCamera` / `setSpeaker` only record the choice when the device isn't on and apply it next time it opens, and **must not throw** (`SrtcDeviceSelect` relies on this)
+ Remote video: `acquireVideo(uid, hint?)` is reference-counted by "uid + view hint"; select a stream per view hint, subscribe to the union, and write the result into the snapshot's `remoteVideos` (keyed by `remoteVideoId(uid, key)`; the exported `VideoRefs` can do the bookkeeping). Each stream is identified by a video source `{ key, desc, kind }`: `key` is up to the implementation (the track id in the RTC layer), and `kind` (`camera` / `screen`) is derived by the implementation; the UI uses only it to tell camera from sharing
+ `selectVideoTrack(participant, hint?)` returns the stream that view hint would pick right now (without subscribing), and `undefined` when `hint.kind` is given and the result's kind doesn't match; the result must depend only on the participant entry passed in and the view hint, so room-level state (such as "the single sharer in the room") must first be folded into the participant's `screenOn` and similar fields
+ The three small stores for speaking levels, local level, and network quality are required; without a data source, provide a `Store` with a constant value
+ Optional capabilities (marked `?` in the interface) degrade the components when missing:

| Capability | When missing |
| --- | --- |
| `setQuickToggle` | `useLocalMedia().setQuickToggle` throws; the snapshot's `local.quickToggle` should always be `false` |
| `setProcessor` | `useMediaEffects`'s `supported` is `false`, and the toggles reject |
| `resumeMixAudio` | Resuming in `useMixAudio().resume` / `SrtcRoomAudio` calls `playMixAudio()` instead |
| `claimAutoPlay` | `SrtcRoomAudio` doesn't take over the implementation's own blocked prompt, and shows its overlay only when the snapshot's `mixAudioBlocked` is set |
| Snapshot `mixAudioBlocked` | If not set, treated as not blocked; `SrtcRoomAudio` / `SrtcControlBar` show no blocked prompt |

Utilities you can reuse in a custom UI: `useExternalStore` (binds any `subscribe` / `getSnapshot` source to a `shallowRef`), `usePending` (in-progress state of async actions), `useElementSize`, `computeGridLayout`, `initialsOf` / `avatarColorOf` (initial-letter avatars matching participant tiles), and `SrtcIcon*` icon components (`SrtcIconCamera`, `SrtcIconLeave`, `SrtcIconPip` / `SrtcIconPopout` / `SrtcIconPopin`, etc.).

---

### Effect plugins

Processors such as virtual background / person masking, voice changer, and noise suppression are created by your app and passed to `useMediaEffects`; the component library itself doesn't depend on any plugin package. You can pass an instance, an array of instances (chained in order), or a (possibly async) factory that returns them, so plugins can load on demand:

```typescript
import { useMediaEffects } from "@seastart/srtc-vue";

const effects = useMediaEffects({
  video: async () => {
    const { VisionKitProcessor } = await import("@seastart/srtc-plugin-visionkit");
    return new VisionKitProcessor({ model, ort: { wasmPaths }, background: { type: "blur", level: 5 } });
  },
});

await effects.setVideoEnabled(true); // Takes effect immediately if the camera is on; afterwards it's attached before publishing every time the camera turns on
```

Change effect parameters (background, voice, etc.) directly on the plugin instance. For the plugins themselves, see [Virtual background and person masking](/en/rtc/web/advanced/virtual-background), [Voice changer](/en/rtc/web/advanced/voice-changer), and [AI noise suppression](/en/rtc/web/advanced/deepfilternet).

**Fail closed: the original video or voice is never sent**:

+ If attaching fails when enabling, nothing is published; if enabling fails on a camera / microphone that's already on, the call rejects, the device is closed (unpublished and capture stopped), the effect state goes back to disabled, and `useRoomError` is notified (action `setProcessor`)
+ When you switch devices or front/rear cameras with a processor attached (including the default device being restored automatically after a device is unplugged), the SDK sends only black frames / silence while switching sources and sends processed content after the processor is rebuilt on the new device; if the rebuild fails, the device is likewise closed, the effect state goes back to disabled, and `useRoomError` is notified (action `processorRebuild`)
+ When toggled rapidly, the last call wins; enabling the same instance again doesn't detach and reattach it
+ Processor settings live on `RoomState` and aren't removed when a component unmounts; use `useMediaEffects` in only one place per room

---

### Theming

The default theme is dark, and all colors and sizes use `--srtc-*` CSS variables; override them on any ancestor element:

```css
.my-room {
  --srtc-accent: #ff6a00;
  --srtc-radius: 4px;
}
```

| Variable | Description |
| --- | --- |
| `--srtc-bg` / `--srtc-video-bg` | Background of video containers / placeholders; background before video loads and of letterboxing |
| `--srtc-bg-elevated` / `--srtc-bg-elevated-hover` | Background of overlays such as name bars and toolbars, and its hover color |
| `--srtc-fg` / `--srtc-fg-muted` | Primary text and icon color; secondary text color |
| `--srtc-accent` / `--srtc-danger` | Accent color (active, selected); danger color (microphone off, errors) |
| `--srtc-speaking` / `--srtc-speaking-width` | Outline color and width for the participant who is speaking |
| `--srtc-tile-aspect-ratio` | Default aspect ratio of participant tiles; defaults to `16 / 9` |
| `--srtc-avatar-size` / `--srtc-avatar-fg` | Placeholder avatar diameter and initial-letter color |
| `--srtc-loading-mask` / `--srtc-spinner-track` | Loading mask and spinner track colors |
| `--srtc-icon-size` / `--srtc-mic-level` | Small icon size; microphone level fill color |
| `--srtc-quality-good` / `-poor` / `-lost` / `-off` | Network signal bars: good / poor / lost / unlit |
| `--srtc-radius` / `--srtc-gap` | Corner radius; grid gap |
| `--srtc-control-bg` / `--srtc-control-bg-hover` / `--srtc-panel-bg` | Background of buttons and inputs; background of the control bar and preview card |
| `--srtc-strip-size` | Width (right) or height (bottom) of the focus layout's thumbnail strip |
| `--srtc-font-family` / `--srtc-font-size` | Font |

Component state is exposed through `data-*` attributes on the root element; use attribute selectors directly in your styles:

| Component | Attributes |
| --- | --- |
| `SrtcParticipantTile` | `data-local`, `data-speaking`, `data-mic-off`, `data-camera-off`, `data-screen`, `data-video`, `data-loading`, `data-pip`, `data-popout` |
| `SrtcVideoView` | `data-fit`, `data-playing`, `data-mirror` |
| `SrtcMicLevel` | `data-muted`, `data-active` |
| `SrtcNetworkQuality` | `data-quality`, `data-bars` |
| `SrtcTrackToggle` | `data-source`, `data-on`, `data-pending` |
| `SrtcDeviceSelect` | `data-kind`, `data-pending`, `data-empty` |
| `SrtcGridLayout` | `data-page-count`, `data-count` |
| `SrtcFocusLayout` | `data-strip`, `data-pinned`, `data-empty` |
| `SrtcPreJoin` (preview area) | `data-camera-off` |
| `SrtcControlBar` | `data-audio-blocked` |

Styles aren't scoped, and all class names have the `srtc-` prefix (BEM, e.g., `srtc-tile__bar`); when overriding, a selector with specificity no lower than the original rule is enough. Icons are inline SVG (`currentColor`); use slots to replace them.

---

### Localization

Chinese (default) and English strings are built in. Call this in `setup` of the root component or any ancestor component; it takes effect for components in that subtree:

```typescript
import { provideSrtcLocale } from "@seastart/srtc-vue";

provideSrtcLocale("en");                                                    // Built-in English
provideSrtcLocale({ control: { mic: "话筒" } });                             // Override some entries on top of Chinese
provideSrtcLocale("en", { participant: { localName: "{name} (Myself)" } }); // Override on top of English
provideSrtcLocale(langRef);                                                 // Pass a ref / getter; components update when the language changes
```

---

### Upgrading to 0.2.0

0.2.0 turns the state layer into the `MediaRoom` interface and supports subscribing to several videos of one user at once, with the following breaking changes. Projects that only use the components and regular composables such as `useLocalMedia` / `useRemoteVideo` usually don't need changes:

| Change | Migration |
| --- | --- |
| `useRoom()` returns `MediaRoom` instead of `RoomState` | If you call `RoomState`-specific methods such as `setBeforePublish`, `setAutoPlayDialog`, `getRemoteVideo`, `refresh`, or `destroy`, use `useRoomState()` instead; `setQuickToggle`, `setProcessor`, `resumeMixAudio`, and `claimAutoPlay` are optional on the interface, so calling them through `useRoom()` reports "possibly undefined" under TS strict; use `useRoomState()` for them too |
| `useRoomSnapshot()` returns `MediaRoomSnapshot` by default (no `channel`) | To read `channel`, write `useRoomSnapshot<RoomSnapshot>()` |
| `Participant` becomes the generic `Participant<TInfo>` without `tracks`; the RTC-layer participant type with `tracks` is `RtcParticipant`. `useParticipants()` / `useLocalParticipant()`, the components' `participant` prop, and slot parameters become `AnyParticipant` | In custom subscription policies annotated `(p: Participant)`, change it to `RtcParticipant` (or just use the `SubscriptionPolicy` type); read participants' track lists from `useRoomSnapshot<RoomSnapshot>().value.participants` |
| The remote video record's `RemoteVideo.trackId` is renamed `key`, and `kind` (`camera` / `screen`) is added; `RoomState.selectVideoTrack()` returns `{ key, desc, kind }` (previously the SDK's `TrackInfo`) | Read `key` instead of `trackId` / `id`; tell camera from sharing by `kind` instead of comparing `desc === "screen"` |
| The snapshot's `remoteVideos` is keyed by `remoteVideoId(uid, key)` instead of `uid` (one user can have several streams) | Replace `remoteVideos[uid]` with `useRemoteVideo(uid, hint)`; iterating `Object.values(remoteVideos)` is unaffected |
| `SubscriptionPolicy` takes a second parameter `hint: VideoHint` | Custom policies should respect `hint.kind`; a returned track of the wrong kind is treated as no subscription |

Other changes in this version: when the control bar's side slots hold a lot of content, they no longer cover the middle buttons on narrow screens (they wrap when there's no room); when every microphone / camera is unplugged, the corresponding device is closed automatically.

---

### Notes

+ **`RoomState` is the only entry point for local media and remote subscriptions**: once it takes over, don't call the SDK's publish, subscribe, or capture APIs directly (such as `publishLocalTrack`, `subscribeRemoteVideoTrack`), or the state gets out of sync; unrelated capabilities such as IM and whiteboard still use the SDK as usual
+ **Always `markRaw` the SDK instance**; don't put it in `reactive` / `ref` / Pinia state, or Vue wraps the SDK's internal objects in proxies
+ When the component that calls `provideRoom` unmounts, it destroys `RoomState` and stops local capture, but doesn't leave the channel; call `srtc.leave()` to leave
+ Get `RoomState`-specific capabilities (`setBeforePublish`, `setAutoPlayDialog`, etc.) through `useRoomState()`
+ Peer dependencies: `@seastart/srtc-web-sdk` `>=0.7.13 <0.8.0`, `vue` `^3.4.0`. Behaviors such as not leaking original video or voice when switching devices, and staying paused when switching devices during a quick-toggle pause, depend on SDK `0.7.13`
