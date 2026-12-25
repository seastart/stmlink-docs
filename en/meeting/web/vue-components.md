---
title: "Vue components"
description: "@seastart/smeeting-vue: a Vue 3 component library built on the Web conferencing SDK. On top of the srtc-vue generic components, it adds a meeting state layer plus composables and components for the member list, raise hand, chat, live captions, recording status, and the meeting control bar. Read this first when building a meeting UI with Vue 3."
---

### Overview

`@seastart/smeeting-vue` is a Vue 3 component library for the [Web conferencing SDK](/en/meeting/web/integration) (`@seastart/smeeting-web-sdk`), available since `0.1.0`.
Generic components such as video, layouts, devices, and the control bar are reused directly from SRTC's [`@seastart/srtc-vue`](/en/rtc/web/vue-components); this package provides:

+ **Meeting state layer** `MeetingState`: implements srtc-vue's state layer interface `MediaRoom`; once provided, all srtc-vue components work on the meeting page as is
+ **Meeting composables**: room info and host settings, members, my role, raise hand, host approvals, chat, live captions, recording, and sharing
+ **Meeting components**: member list, raised-hand list, chat panel, caption bar, recording indicator, and meeting control bar

Design constraints (same as srtc-vue):

+ No dependency on any UI library; theming uses `--srtc-*` CSS variables, state is exposed through `data-*` attributes, class names have the `smeeting-` prefix, and all components provide slots
+ Chinese and English strings are built in; a single `provideSmeetingLocale` call switches the language of both srtc-vue and this package
+ All media operations go through the public SMeeting API, and meeting controls (the host muting you, camera off for everyone, etc.) are enforced by the SDK
+ `vue`, `@seastart/srtc-vue`, `@seastart/smeeting-web-sdk`, and `@seastart/srtc-web-sdk` are peer dependencies and aren't bundled

---

### Installation

Requires `@seastart/smeeting-web-sdk` `0.7.1` or later (`<0.8.0`), `@seastart/srtc-vue` `0.2.x`, `@seastart/srtc-web-sdk` `0.7.14` or later (earlier versions have no sound after the speaker is turned on), and Vue `3.4` or later.

```bash
npm i @seastart/smeeting-vue @seastart/srtc-vue @seastart/smeeting-web-sdk @seastart/srtc-web-sdk vue
```

```typescript
// main.ts: import both stylesheets (srtc-vue provides the theme variables and generic component styles)
import "@seastart/srtc-vue/style.css";
import "@seastart/smeeting-vue/style.css";
```

---

### Minimal example

Call `provideMeeting` in the root component of the meeting page; descendant components get state and actions through the `useXxx` composables.

```vue
<!-- MeetingPage.vue: root component of the meeting page -->
<script setup lang="ts">
import { markRaw } from "vue";
import { SMeeting } from "@seastart/smeeting-web-sdk";
import { provideMeeting, provideSmeetingLocale } from "@seastart/smeeting-vue";
import MeetingRoom from "./MeetingRoom.vue";

// The SDK instance must be markRaw (a deep proxy breaks object identity comparisons inside the SDK);
// autoPlayDialog: false — when the browser blocks mixed audio, SrtcRoomAudio shows the prompt instead of the SDK's built-in dialog
const meeting = markRaw(new SMeeting({ autoPlayDialog: false }));
provideSmeetingLocale("zh");
// Create the meeting state layer and provide it to descendants (srtc-vue components work there too); destroyed automatically when this component unmounts (doesn't exit the meeting)
provideMeeting(meeting);
// Then meeting.login(token) → meeting.enterRoom({ room_no, nickname }); provide works before or after enterRoom
</script>

<template><MeetingRoom /></template>
```

```vue
<!-- MeetingRoom.vue: in-meeting page (provide only reaches descendants, hence two levels) -->
<script setup lang="ts">
import { ref } from "vue";
import { SrtcFocusLayout, SrtcRoomAudio } from "@seastart/srtc-vue";
import {
  SmeetingChatPanel,
  SmeetingControlBar,
  SmeetingMemberList,
  SmeetingRecordingIndicator,
  SmeetingSubtitleBar,
  useMyRole,
} from "@seastart/smeeting-vue";

const panel = ref<"members" | "chat">();
const { canManage } = useMyRole();
const emit = defineEmits<{ (e: "leave"): void }>();
</script>

<template>
  <SmeetingRecordingIndicator timer />
  <SrtcFocusLayout />
  <SmeetingSubtitleBar />
  <SmeetingMemberList v-if="panel === 'members'">
    <!-- Your app provides the host action menu -->
    <template v-if="canManage" #actions="{ participant }">
      <MyMemberMenu :participant="participant" />
    </template>
  </SmeetingMemberList>
  <SmeetingChatPanel v-else-if="panel === 'chat'" />
  <!-- Exiting only emits: your app decides on confirmation and on the host's "end meeting" -->
  <SmeetingControlBar
    :panel="panel"
    @members="panel = panel === 'members' ? undefined : 'members'"
    @chat="panel = panel === 'chat' ? undefined : 'chat'"
    @leave="emit('leave')"
  />
  <SrtcRoomAudio />
</template>
```

<Note>
**Pass `autoPlayDialog: false` when initializing.** When the browser's autoplay policy blocks remote audio, the SDK shows its built-in "click to play" dialog by default; with it turned off, the SDK emits the `TRACK_AUTOPLAY_FAIL` event instead,
the state layer marks mixed audio as blocked, and `SrtcRoomAudio` (and the control bar) show the component library's own prompt, resuming playback after the user clicks. If you leave it on, both prompts appear at once and the state layer can't detect the block.
</Note>

`options` for `provideMeeting(meeting, options?)`:

| Field | Type | Required | Description |
| --- | --- | :---: | --- |
| `videoPolicy` | `MeetingVideoPolicy` | No | Remote video stream selection policy; defaults to `defaultMeetingVideoPolicy` (sharing first, then the camera's high-quality stream). Signature `(participant, hint, { streamVendor })` |
| `autoPlayMixAudio` | `boolean` | No | Play mixed audio automatically after entering the meeting; defaults to `true` |
| `micPreset` / `cameraPreset` / `screenPreset` | Presets | No | Microphone / camera / screen sharing presets; default to the SDK defaults |
| `networkPollInterval` | `number` | No | Network statistics polling interval in ms; defaults to `2000` |
| `subtitleMaxLines` | `number` | No | Number of recent caption sentences kept; defaults to `3` |
| `subtitleTransLang` | `() => string` | No | Which language's translation the captions use; return an empty string for no filtering. By default, `getMyInterpLang()` while simultaneous interpretation is on, otherwise no filtering |
| `chatPageSize` | `number` | No | Chat history page size; defaults to `20` |

---

### Localization

On a meeting page, **switch the language with `provideSmeetingLocale`**; it sets the strings of both the srtc-vue generic components and this package's meeting components. If you only call srtc-vue's `provideSrtcLocale`, video, the control bar, and so on switch, but the meeting components stay in Chinese.

```typescript
import { ref } from "vue";
import { provideSmeetingLocale } from "@seastart/smeeting-vue";

const lang = ref<"zh" | "en">("zh");
// Pass a ref to switch dynamically (lang.value = "en"); don't call provideSrtcLocale separately
provideSmeetingLocale(lang, {
  srtc: { participant: { localName: "{name} (Me)" } }, // Optional: override srtc-vue component strings
  meeting: {}, // Optional: override this package's meeting component strings
});
```

---

### Composables

Call them synchronously in `setup` of a descendant of the component that calls `provideMeeting` (they throw if nothing is provided). Data is read-only computed / ref; actions are async and throw the SDK's original error on failure (no dialogs; your page decides how to show it).

| Name | Contents |
| --- | --- |
| `provideMeeting(meeting, options?)` | Creates and provides `MeetingState` (also provided through srtc-vue's `provideMediaRoom`), destroyed when the component unmounts; returns `MeetingState` |
| `useMeeting()` / `useMeetingSnapshot()` | The provided `MeetingState` / main meeting snapshot |
| `useMeetingInfo()` | Room info: title, room number, locked, chat disabled / mute all / camera off for everyone / sharing disabled for everyone, members prevented from unmuting themselves / turning their cameras back on themselves; host settings `setLocked`, `setChatDisabled`, `setMicDisabled`, `setSelfUnmuteMicDisabled`, `setCameraDisabled`, `setSelfUnmuteCameraDisabled`, `setShareDisabled` |
| `useMembers({ sort, keyword })` | Member list; sort `default` (me → host → co-hosts → others) / `active` (then by raised hand, mic on, camera on; ignores speaking so the list doesn't jump) / `none` / a compare function |
| `useMyRole()` | My role, `isHost` / `isCoHost` / `canManage`, and my member entry |
| `useHandup()` | My raised hands `mine` / `request` / `cancel` / `canRequest` (you can't request while the device is already on); the host's pending list `list` / `approve` / `reject` |
| `useInvites()` | Host approvals (raised hand approved / asked to unmute, turn on the camera, or share) `list`; `accept(type)` opens the device as approved by the host (works even when everyone is muted and prevented from unmuting themselves), `decline(type)` |
| `useChat()` | Messages, `hasMore` / `loadMore`, `send(msg, targetId?)` (private chat), `muted` (chat disabled for you) |
| `useSubtitles()` | Caption sentences `lines`, transcription switch `enabled` / translation language, host `start` / `stop` |
| `useRecording()` | Recording status, host `start(req?)` / `stop` |
| `useShare()` | Room sharer, whether I'm sharing, `start` / `stop` / `toggle`, `disabled` (sharing disabled) |

srtc-vue composables (`useLocalMedia`, `useDevices`, `useMixAudio`, `useActiveSpeakers`, `useRemoteVideo`, etc.) work on the meeting page too; see [SRTC Vue components](/en/rtc/web/vue-components#composables).

---

### Components

Failures are always emitted as `error(err, action)`.

| Component | Description | Slots |
| --- | --- | --- |
| `SmeetingMemberList` | Member rows (avatar / initial, name, role and "me" tags, raised hand / sharing / camera / microphone icons) + search (`v-model:keyword`); `avatarResolver` (avatar identifier → URL; without a resolver, non-URL values show the initial), `roleLabel` (external role name), `hideCamera` (audio-only meetings) | `item`, `avatar`, `tags`, `actions` (host menu), `empty` |
| `SmeetingHandupList` | Pending raised hands; the host can approve / reject (buttons disabled while in progress); regular members see only the empty state | `item` (with `approve` / `reject` / `pending`), `empty` |
| `SmeetingChatPanel` | Messages (own / others / private styles, time), Enter to send / Shift+Enter for a new line, disabled when chat is disabled for you; the input is cleared on send and restored on failure. `history` turns on history (loaded automatically the first time after entering the meeting + load more), `recipients` turns on choosing a private chat recipient (`v-model:target`); both are off by default, see [Known limitations](#known-limitations) | `message` (with the previous message `prev`), `toolbar` (upload entry, etc.), `composer` (replaces the whole input area), `empty` |
| `SmeetingSubtitleBar` | Caption bar (speaker + original text + translation), hidden when there are no captions (screen readers announce only finalized sentences) | `line` |
| `SmeetingRecordingIndicator` | Recording indicator (red dot + optional timer `timer` / `startedAt` / `serverNow`); hidden when not recording | Default slot |
| `SmeetingControlBar` | `SrtcControlBar` plus raise hand (regular members; disabled while the device is on) / members (the host sees a raised-hand badge) / chat (`unread` badge); exiting only emits; at ≤768 px only icons are shown | `start`, `end` |

The theme variables added by the meeting components (`--srtc-border`, `--srtc-chat-bubble-bg`, `--srtc-chat-bubble-local-bg`, `--srtc-chat-private`, `--srtc-subtitle-bg`, `--srtc-subtitle-trans`, `--srtc-recording`, `--srtc-handup`, `--srtc-list-avatar-size`, etc.) share srtc-vue's `--srtc-*` prefix and can be overridden on any ancestor element; for the other theme variables, see [SRTC Vue components · Theming](/en/rtc/web/vue-components#theming).

---

### Notes

+ **`MeetingState` is the only entry point for local media and remote subscriptions**: don't call the SDK's `startPlayRemoteVideo` / `subscribeRemoteVideoTrack` directly for a stream it's already subscribing to (same uid + track description). In the SDK it's the same subscription, so when the state layer releases or switches it, unsubscribing also cuts off the video on your side
+ **Always `markRaw` the SDK instance**; don't put it in `reactive` / `ref` / Pinia state
+ When the component that calls `provideMeeting` unmounts, it destroys the state layer but doesn't exit the meeting; call `meeting.exitRoom()` to exit
+ A microphone / camera opened before entering the meeting is only captured for preview and is published automatically after entering (`ROOM_ENTERED`); if meeting controls reject it, the preview is closed and `useRoomError` is notified
+ Screen sharing can't be started before entering the meeting (the SDK can't publish a share captured beforehand once you enter), so `openScreen` rejects immediately when you haven't entered
+ The state layer relies on SDK 0.7.0 events such as `ROOM_ENTERED` / `ROOM_EXITED` / `USER_INFO_UPDATED`, so `@seastart/smeeting-web-sdk` must be 0.7.0 or later

---

### Known limitations

+ **Chat history and the private chat entry are off by default**: before SMeeting server v1.17.0, private messages were stored without a recipient and the history API didn't filter them, so with `history` turned on any member could see other members' private messages in the history (shown as public messages, too).
  After the server is upgraded to v1.17.0 or later (history returns only public messages and the private messages you sent or received, with the recipient `target_id`), you can turn on `history` and `recipients`, and private messages are marked by `target_id`;
  private messages created before the upgrade can't be told apart and are still shown as public messages. See [Chat and file messages · Fetch message history](/en/meeting/web/advanced/chat#fetch-message-history)
+ **Raised-hand and approval state is lost on refresh**: the server has no snapshot of "my raised hands" or host approvals (`useInvites`), so they're kept locally and lost when the page is refreshed;
  the host's pending raised-hand list comes from the SDK's `getHandupList()`, so a member who becomes host midway can't see earlier raised hands, and raised hands during a reconnect may also be lost
+ **Recording timer**: without `startedAt`, the timer starts when the component sees "recording started", so it runs short if the page opens midway. When entering midway, fetch the recording details:

  ```typescript
  import { McuTaskStatus } from "@seastart/smeeting-web-sdk";

  const d = await meeting.mcuRecordDetail(); // null if the meeting has never been recorded
  if (d?.task_status === McuTaskStatus.Running) {
    startedAt.value = d.began_at || d.mcu_at; // Older servers only have the deprecated mcu_at
    serverNow.value = d.now; // Corrects the local clock
  }
  ```

  ```vue
  <SmeetingRecordingIndicator timer :started-at="startedAt" :server-now="serverNow" />
  ```
