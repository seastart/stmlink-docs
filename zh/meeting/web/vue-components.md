---
title: "Vue 组件库"
description: "@seastart/smeeting-vue：基于会议 Web SDK 的 Vue 3 组件库，在 srtc-vue 通用组件之上提供会议状态层与成员列表、举手、聊天、字幕、录制状态、会议控制栏等组件和 composables。用 Vue 3 做会议界面时先读这页。"
---

### 概述

`@seastart/smeeting-vue` 是 [Web 会议 SDK](/zh/meeting/web/integration)（`@seastart/smeeting-web-sdk`）的 Vue 3 组件库，自 `0.1.0` 起提供。
画面、布局、设备、控制栏等通用组件直接复用 SRTC 的 [`@seastart/srtc-vue`](/zh/rtc/web/vue-components)，本包提供：

+ **会议状态层** `MeetingState`：实现 srtc-vue 的状态层接口 `MediaRoom`，注入后 srtc-vue 的全部组件可直接用在会议页
+ **会议 composables**：房间信息与主持人设置、成员、我的角色、举手、主持人放行、聊天、字幕、录制、共享
+ **会议组件**：成员列表、举手列表、聊天面板、字幕条、录制标识、会议控制栏

设计约束（与 srtc-vue 一致）：

+ 不依赖任何 UI 库；主题用 `--srtc-*` CSS 变量，状态通过 `data-*` 属性暴露，类名前缀 `smeeting-`，组件均提供插槽
+ 文案内置中英，`provideSmeetingLocale` 一个开关同时切换 srtc-vue 与本包的语言
+ 媒体操作一律走 SMeeting 公开接口，会控（主持人关麦、禁画等）由 SDK 保证
+ `vue`、`@seastart/srtc-vue`、`@seastart/smeeting-web-sdk`、`@seastart/srtc-web-sdk` 为 peer 依赖，不打进产物

---

### 安装

要求 `@seastart/smeeting-web-sdk` `0.7.1` 及以上（`<0.8.0`）、`@seastart/srtc-vue` `0.2.x`、`@seastart/srtc-web-sdk` `0.7.14` 及以上（更早的版本打开扬声器后听不到声音）、Vue `3.4` 及以上。

```bash
npm i @seastart/smeeting-vue @seastart/srtc-vue @seastart/smeeting-web-sdk @seastart/srtc-web-sdk vue
```

```typescript
// main.ts：两份样式都要引入（srtc-vue 提供主题变量与通用组件样式）
import "@seastart/srtc-vue/style.css";
import "@seastart/smeeting-vue/style.css";
```

---

### 最小示例

在会议页根组件里调用 `provideMeeting`，后代组件用各 `useXxx` 取状态与操作。

```vue
<!-- MeetingPage.vue：会议页根组件 -->
<script setup lang="ts">
import { markRaw } from "vue";
import { SMeeting } from "@seastart/smeeting-web-sdk";
import { provideMeeting, provideSmeetingLocale } from "@seastart/smeeting-vue";
import MeetingRoom from "./MeetingRoom.vue";

// SDK 实例必须 markRaw（深度代理会破坏 SDK 内部的对象身份比较）；
// autoPlayDialog: false —— 混音被浏览器拦截时交给 SrtcRoomAudio 提示，而不是 SDK 自带弹窗
const meeting = markRaw(new SMeeting({ autoPlayDialog: false }));
provideSmeetingLocale("zh");
// 创建会议状态层并注入后代（srtc-vue 的组件在后代也能直接用）；本组件卸载时自动销毁（不负责离会）
provideMeeting(meeting);
// 之后 meeting.login(token) → meeting.enterRoom({ room_no, nickname })；enterRoom 前后 provide 都行
</script>

<template><MeetingRoom /></template>
```

```vue
<!-- MeetingRoom.vue：会中页面（provide 只对后代生效，所以分两层） -->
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
    <!-- 主持人操作菜单由业务接入 -->
    <template v-if="canManage" #actions="{ participant }">
      <MyMemberMenu :participant="participant" />
    </template>
  </SmeetingMemberList>
  <SmeetingChatPanel v-else-if="panel === 'chat'" />
  <!-- 离会只 emit：二次确认、主持人「结束会议」由业务决定 -->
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
**初始化时传 `autoPlayDialog: false`**。远端声音被浏览器自动播放策略拦截时，SDK 默认弹自带的「点击播放」弹窗；关掉后 SDK 改发 `TRACK_AUTOPLAY_FAIL` 事件，
状态层据此把混音标记为被拦截，由 `SrtcRoomAudio`（以及控制栏）显示组件库自己的提示，用户点击后恢复播放。不关的话两套提示会同时出现，状态层也检测不到拦截。
</Note>

`provideMeeting(meeting, options?)` 的 `options`：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `videoPolicy` | `MeetingVideoPolicy` | 否 | 远端视频选流策略，默认 `defaultMeetingVideoPolicy`（共享优先，其次摄像头大流）。签名 `(participant, hint, { streamVendor })` |
| `autoPlayMixAudio` | `boolean` | 否 | 入会后自动播放混音，默认 `true` |
| `micPreset` / `cameraPreset` / `screenPreset` | 预设 | 否 | 麦克风 / 摄像头 / 屏幕共享预设，默认用 SDK 默认值 |
| `networkPollInterval` | `number` | 否 | 网络统计轮询间隔，单位 ms，默认 `2000` |
| `subtitleMaxLines` | `number` | 否 | 字幕保留的最近句数，默认 `3` |
| `subtitleTransLang` | `() => string` | 否 | 字幕取哪种语言的译文，返回空串不过滤；默认同传开启时取 `getMyInterpLang()`，否则不过滤 |
| `chatPageSize` | `number` | 否 | 聊天历史每页条数，默认 `20` |

---

### 多语言

会议页**用 `provideSmeetingLocale` 切换语言**，它会同时设置 srtc-vue 通用组件与本包会议组件的文案。只调 srtc-vue 的 `provideSrtcLocale` 的话，画面、控制栏等会切过去，但会议组件仍停在中文。

```typescript
import { ref } from "vue";
import { provideSmeetingLocale } from "@seastart/smeeting-vue";

const lang = ref<"zh" | "en">("zh");
// 传 ref 即可动态切换（lang.value = "en"）；不要再单独调 provideSrtcLocale
provideSmeetingLocale(lang, {
  srtc: { participant: { localName: "{name} (Me)" } }, // 可选：覆盖 srtc-vue 组件文案
  meeting: {}, // 可选：覆盖本包会议组件文案
});
```

---

### Composables

都须在 `provideMeeting` 的后代组件 `setup` 里同步调用（未 provide 时抛错）。数据是只读的 computed / ref，操作是 async、失败原样抛出 SDK 的错误（不弹窗，由页面决定怎么提示）。

| 名称 | 内容 |
| --- | --- |
| `provideMeeting(meeting, options?)` | 创建 `MeetingState` 并注入（同时经 srtc-vue 的 `provideMediaRoom` 注入），组件卸载时 destroy；返回 `MeetingState` |
| `useMeeting()` / `useMeetingSnapshot()` | 注入的 `MeetingState` / 会议主快照 |
| `useMeetingInfo()` | 房间信息：标题、会议号、锁定、全员禁言 / 静音 / 禁画 / 禁共享、禁止自行解除静音 / 开摄像头；主持人设置 `setLocked`、`setChatDisabled`、`setMicDisabled`、`setSelfUnmuteMicDisabled`、`setCameraDisabled`、`setSelfUnmuteCameraDisabled`、`setShareDisabled` |
| `useMembers({ sort, keyword })` | 成员列表；排序 `default`（我 → 主持人 → 联席 → 其余）/ `active`（再按举手、开麦、开摄像头；不看发言，免得列表跳动）/ `none` / 比较函数 |
| `useMyRole()` | 我的角色、`isHost` / `isCoHost` / `canManage`、我的成员条目 |
| `useHandup()` | 我的举手 `mine` / `request` / `cancel` / `canRequest`（设备已开时不能申请）；主持人的待处理列表 `list` / `approve` / `reject` |
| `useInvites()` | 主持人放行（举手被同意 / 邀请开麦、开摄像头、共享）`list`；`accept(type)` 以主持人身份打开（全员静音且禁止自行解除也能开）、`decline(type)` |
| `useChat()` | 消息、`hasMore` / `loadMore`、`send(msg, targetId?)`（私聊）、`muted`（被禁言） |
| `useSubtitles()` | 字幕句子 `lines`、转写开关 `enabled` / 翻译语言、主持人 `start` / `stop` |
| `useRecording()` | 录制状态、主持人 `start(req?)` / `stop` |
| `useShare()` | 房间共享者、我是否在共享、`start` / `stop` / `toggle`、`disabled`（禁止共享） |

srtc-vue 的 composables（`useLocalMedia`、`useDevices`、`useMixAudio`、`useActiveSpeakers`、`useRemoteVideo` 等）在会议页同样可用，说明见 [SRTC Vue 组件库](/zh/rtc/web/vue-components#composables)。

---

### 组件

失败统一 emit `error(err, action)`。

| 组件 | 说明 | 插槽 |
| --- | --- | --- |
| `SmeetingMemberList` | 成员行（头像 / 首字母、名字、角色与「我」标签、举手 / 共享 / 摄像头 / 麦克风图标）+ 搜索（`v-model:keyword`）；`avatarResolver`（头像标识 → 地址，非地址且无解析器时显示首字母）、`roleLabel`（外部角色名）、`hideCamera`（语音会议） | `item`、`avatar`、`tags`、`actions`（主持人菜单）、`empty` |
| `SmeetingHandupList` | 待处理举手，主持人可同意 / 拒绝（进行中禁用按钮）；普通成员只显示空态 | `item`（带 `approve` / `reject` / `pending`）、`empty` |
| `SmeetingChatPanel` | 消息（自己 / 他人 / 私聊样式、时间）、Enter 发送 / Shift+Enter 换行、禁言时禁用；发送时先清空输入、失败放回。`history` 开启历史（入会首次自动加载 + 加载更多）、`recipients` 开启私聊对象选择（`v-model:target`），两者默认关，见[已知限制](#已知限制) | `message`（带上一条 `prev`）、`toolbar`（上传入口等）、`composer`（替换整个输入区）、`empty` |
| `SmeetingSubtitleBar` | 字幕条（说话人 + 原文 + 译文），无字幕时隐藏（读屏只播报定稿句） | `line` |
| `SmeetingRecordingIndicator` | 录制中标识（红点 + 可选计时 `timer` / `startedAt` / `serverNow`），不在录制时不显示 | 默认插槽 |
| `SmeetingControlBar` | 在 `SrtcControlBar` 基础上加举手（普通成员；设备已开时禁用）/ 成员（主持人看举手角标）/ 聊天（`unread` 角标）；离开只 emit；≤768px 只显示图标 | `start`、`end` |

会议组件新增的主题变量（`--srtc-border`、`--srtc-chat-bubble-bg`、`--srtc-chat-bubble-local-bg`、`--srtc-chat-private`、`--srtc-subtitle-bg`、`--srtc-subtitle-trans`、`--srtc-recording`、`--srtc-handup`、`--srtc-list-avatar-size` 等）与 srtc-vue 同一套 `--srtc-*` 前缀，可在任意祖先元素上覆盖，其余主题变量见 [SRTC Vue 组件库 · 主题](/zh/rtc/web/vue-components#主题)。

---

### 注意事项

+ **`MeetingState` 是本地媒体与远端订阅的唯一操作入口**：不要再对它正在订阅的同一路（同一 uid + 轨道描述）直接调 SDK 的 `startPlayRemoteVideo` / `subscribeRemoteVideoTrack`。SDK 里是同一条订阅，状态层释放或换订时退订会把业务那边的画面一起断掉
+ **SDK 实例务必 `markRaw`**，不要放进 `reactive` / `ref` / Pinia state
+ `provideMeeting` 所在组件卸载时 destroy 状态层，但不负责离会，离会请调 `meeting.exitRoom()`
+ 入会前打开的麦克风 / 摄像头只采集预览，入会（`ROOM_ENTERED`）后自动转为发布；被会控拒绝则关掉预览并经 `useRoomError` 通知
+ 入会前不能开屏幕共享（SDK 无法把会前采集的共享入会后补发布），未入会时 `openScreen` 直接 reject
+ 状态层依赖 SDK 0.7.0 的 `ROOM_ENTERED` / `ROOM_EXITED` / `USER_INFO_UPDATED` 等事件，所以 `@seastart/smeeting-web-sdk` 须为 0.7.0 及以上

---

### 已知限制

+ **聊天历史与私聊入口默认关闭**：SMeeting 服务端 v1.17.0 之前，私聊入库不记接收人、历史接口也不过滤，开启 `history` 后任何成员都能在历史里看到别人的私聊（还会被当成公开消息显示）。
  服务端升级到 v1.17.0 及以上后（历史只返回公开消息与本人收发的私聊，并带接收人 `target_id`），可以开启 `history` 与 `recipients`，私聊会按 `target_id` 标出；
  升级前产生的旧私聊无法区分，仍会被当成公开消息显示。详见 [聊天与文件消息 · 拉历史消息](/zh/meeting/web/advanced/chat#拉历史消息)
+ **举手与放行状态刷新即丢**：「我的举手」与主持人放行（`useInvites`）服务端没有快照，由本端维护，刷新页面后丢失；
  主持人的待处理举手列表来自 SDK 的 `getHandupList()`，中途升为主持人看不到之前的举手，断线重连期间的举手也可能丢失
+ **录制计时**：不传 `startedAt` 时从组件看到「开始录制」起算，页面中途打开会偏短。中途进入时取录制详情：

  ```typescript
  import { McuTaskStatus } from "@seastart/smeeting-web-sdk";

  const d = await meeting.mcuRecordDetail(); // 会议从未录制过时为 null
  if (d?.task_status === McuTaskStatus.Running) {
    startedAt.value = d.began_at || d.mcu_at; // 老服务端只有已废弃的 mcu_at
    serverNow.value = d.now; // 校正本机时钟
  }
  ```

  ```vue
  <SmeetingRecordingIndicator timer :started-at="startedAt" :server-now="serverNow" />
  ```
