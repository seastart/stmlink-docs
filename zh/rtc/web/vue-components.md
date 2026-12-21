---
title: "Vue 组件库"
description: "@seastart/srtc-vue：基于 Web SDK 的 Vue 3 组件库，提供成员、本地媒体、远端画面、设备、发言者、网络质量等 composables 和画面、成员卡片、开关按钮、设备选择、宫格 / 聚焦布局、入会预览、控制栏等组件。用 Vue 3 做音视频界面时先读这页。"
---

### 概述

`@seastart/srtc-vue` 是 [Web SDK](/zh/rtc/web/integration)（`@seastart/srtc-web-sdk`）的 Vue 3 组件库，自 `0.1.0` 起提供，分两层：

+ **composables**：成员列表、本地麦克风 / 摄像头 / 屏幕共享、远端画面按需订阅、混音播放、设备列表、发言者音量、网络质量、画面 / 声音效果
+ **组件**：画面、成员卡片、麦克风音量、网络信号、开关按钮、设备选择、宫格 / 聚焦布局、混音自动播放提示、入会预览、会中控制栏

设计约束：

+ 不依赖任何 UI 库，弹窗、提示类交互以事件抛给业务
+ 主题用 CSS 变量（`--srtc-*`），状态通过 `data-*` 属性暴露；样式单独一个 css 文件，不引入则为无样式骨架
+ 文案内置中英，用 `provideSrtcLocale` 切换或覆盖，不依赖 vue-i18n
+ `vue`、`@seastart/srtc-web-sdk` 为 peer 依赖，不打进产物

---

### 安装

要求 `@seastart/srtc-web-sdk` `0.7.13` 及以上（`<0.8.0`）、Vue `3.4` 及以上。

```bash
npm i @seastart/srtc-vue @seastart/srtc-web-sdk vue
```

```typescript
// main.ts
import "@seastart/srtc-vue/style.css"; // 可选：默认暗色主题；不引入则组件无样式
```

---

### 最小示例

在房间页根组件里调用 `provideRoom`，后代组件用各 `useXxx` 取状态与操作。

```vue
<!-- Room.vue（房间页根组件） -->
<script setup lang="ts">
import { SRTC } from "@seastart/srtc-web-sdk";
import { markRaw, onMounted } from "vue";
import { provideRoom } from "@seastart/srtc-vue";
import RoomContent from "./RoomContent.vue";

const srtc = markRaw(new SRTC()); // SDK 实例务必 markRaw，不要放进 reactive / Pinia state
provideRoom(srtc, { uid: myUid }); // join 前后调用都行；本组件卸载时自动 destroy（不负责离会）
onMounted(() => srtc.join(token));
</script>
<template><RoomContent @leave="srtc.leave()" /></template>
```

```vue
<!-- RoomContent.vue（后代组件：provide 只对后代生效，调用 provideRoom 的组件自己取不到） -->
<script setup lang="ts">
import { SrtcControlBar, SrtcGridLayout, SrtcRoomAudio } from "@seastart/srtc-vue";

const emit = defineEmits<{ leave: [] }>();
</script>
<template>
  <div class="room">
    <SrtcGridLayout class="room__stage" />
    <!-- 离开按钮只 emit，离会由业务处理 -->
    <SrtcControlBar @leave="emit('leave')" />
    <SrtcRoomAudio />
  </div>
</template>
```

`SrtcGridLayout` 默认按人数排宫格、每格一个 `SrtcParticipantTile`（画面 + 头像空态 + 名字栏 + 音量），远端画面挂载即订阅、翻页或卸载即释放；`SrtcControlBar` 提供麦克风 / 摄像头 / 共享开关和设备菜单；`SrtcRoomAudio` 处理浏览器拦截混音自动播放。布局组件的根元素须有确定的宽高。

`provideRoom` 的 `options`：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `string` | 是 | 自己的 uid（即申请 token 时用的 uid），SDK 公开接口拿不到「哪个成员是自己」 |
| `subscriptionPolicy` | `SubscriptionPolicy` | 否 | 远端视频订阅策略，默认 `preferScreenShare`（对方共享时只看共享） |
| `quickToggle` | `boolean` | 否 | 快速启停初始值，默认 `false`，可用 `setQuickToggle` 随时切换 |
| `autoPlayMixAudio` | `boolean` | 否 | 入会后自动订阅并播放混音，默认 `true` |
| `autoPlayDialog` | `boolean` | 否 | 混音自动播放被拦截时是否弹 SDK 自带的「点击播放」弹窗，默认 `true`；挂了 `SrtcRoomAudio` 时不论此值都不弹 |
| `micPreset` / `cameraPreset` / `screenPreset` | 预设 | 否 | 麦克风 / 摄像头（默认 720p）/ 屏幕共享（默认 1080p）预设 |
| `networkPollInterval` | `number` | 否 | 网络统计轮询间隔，单位 ms，默认 `2000` |

---

### Composables

返回值都是只读 ref / computed（在模板里放进普通对象时记得 `.value`，解构到顶层则自动解包）。须在 `provideRoom` 所在组件的后代里、`setup` 中同步调用。

| composable | 返回 | 说明 |
| --- | --- | --- |
| `provideRoom(srtc, options)` / `provideRoom(room)` | `RoomState` | 创建并注入状态层，组件卸载时 destroy；传入已有 `RoomState` 时由调用方管理生命周期 |
| `useRoom()` | `RoomState` | 取注入的实例，未 provide 时抛错。调用 `provideRoom` 的组件自己拿不到，用 `provideRoom` 的返回值 |
| `useRoomSnapshot()` | `Readonly<ShallowRef<RoomSnapshot>>` | 主快照（`joined`、`channel` 等） |
| `useRoomError(handler)` | — | 内部异步错误（自动订阅、设备插拔切换、入会后自动发布等），`handler(error, action)`，卸载自动取消 |
| `useParticipants()` | `ComputedRef<Participant[]>` | 成员列表，自己排第一。`Participant` 含 `uid`、`name`、`props`、`isLocal`、`isAudience`、`micOn`、`cameraOn`、`screenOn`、`tracks` |
| `useLocalParticipant()` | `ComputedRef<Participant \| undefined>` | 自己 |
| `useLocalMedia()` | `micOn` / `cameraOn` / `screenOn`、`micTrack` / `cameraTrack` / `screenTrack`、`micDeviceId` / `cameraDeviceId`、`quickToggle`、`xxxPending`；`openMic` / `closeMic` / `toggleMic` / `switchMic`、摄像头同名方法、`openScreen` / `closeScreen` / `toggleScreen`、`setQuickToggle` | 本地媒体开关。未入会时打开只采集不发布，入会成功后自动发布。操作为 async，失败 reject SDK 原始错误 |
| `useRemoteVideo(uid)` | `video`、`track`、`muted`、`loading` | 挂载时按需订阅、uid 变化换人、卸载或在 `<KeepAlive>` 里失活时释放（无人看即退订），激活时重新订阅 |
| `useMixAudio()` | `speakerOn`、`speakerDeviceId`、`track`、`blocked`；`play` / `resume` / `stop` / `toggle` / `setSpeaker` | 混音播放（入会后默认自动播放）；`blocked` 表示自动播放被浏览器拦截 |
| `useDevices()` | `microphones` / `cameras` / `speakers`、`permissionDenied`；`refresh(kind?, requestPermissions?)` | 设备列表，默认不弹授权框 |
| `useActiveSpeakers()` / `useSpeakingLevel(uid)` | uid → 0~1 的映射 / 某人 0~1 | 服务端下发的发言音量，仅 SeaStart SFU 支持 |
| `useMicLevel()` | `Readonly<ShallowRef<number>>` | 本地麦克风电平，有组件在用才采样 |
| `useNetworkQuality(uid?)` | `quality`、`evaluation`、`stats` | 不传 uid 为自己（SDK 目前只提供自己的网络质量），有组件在用才轮询 |
| `useMediaEffects({ video?, audio? })` | `supported`、`videoSupported` / `audioSupported`、`videoEnabled` / `audioEnabled`、`busy`；`setVideoEnabled(on)` / `setAudioEnabled(on)` | 画面 / 声音效果，见下文[效果插件](#效果插件) |

高频数据（发言音量、本地电平、网络质量）是独立的小 store，只在用到的组件里订阅，不会带动整页刷新；组件在 `<KeepAlive>` 里失活时自动停止采样 / 轮询，激活时恢复。

---

### 组件

组件名统一前缀 `Srtc`，需在 `provideRoom` 的后代里使用（`SrtcVideoView`、纯展示模式的 `SrtcMicLevel` / `SrtcNetworkQuality` 除外）。

| 组件 | 主要 Props | 事件 / 插槽 | 说明 |
| --- | --- | --- | --- |
| `SrtcVideoView` | `track`、`fit`（`cover` 默认 / `contain`）、`mirror` | 暴露 `container`、`playing` | 渲染一条本地或远端视频轨道。同一轨道可同时渲染到多个 VideoView，互不影响。`mirror` 只作用于本画面，不传时按 SDK（本地前置摄像头镜像，随轨道事件 `'mirror_changed'` 同步） |
| `SrtcParticipantTile` | `participant` 或 `uid`、`trackSource`（`auto` 默认 / `camera` / `screen`）、`fit`、`mirror`、`pip` / `popout`、`speakingThreshold`（默认 0.05） | `click`、`error`；插槽 `avatar`、`name`、`overlay`、`placeholder` | 成员卡片：画面 + 头像空态（`props.avatar` 图片，没有则名字首字母）+ 名字栏（音量 / 静音图标）+ 网络信号（仅自己）+ 加载态。远端格子挂载即订阅、卸载即释放；自己的格子 `auto` 只显示摄像头，要看自己的共享传 `screen`。放进固定尺寸的父元素时加 `class="srtc-tile--fill"` 铺满 |
| `SrtcMicLevel` | `level`、`muted`、`uid` | — | 麦克风图标内由下往上填充音量。传 `level` 即纯展示；传 `uid` 取该成员发言音量；都不传为自己的本地电平 |
| `SrtcNetworkQuality` | `quality`、`uid` | — | 4 格信号。传 `quality` 即纯展示，没有数据时不渲染 |
| `SrtcTrackToggle` | `source`（`mic` / `camera` / `screen`）、`label`（默认 `true`） | `error`；插槽 `default({ on, pending })` | 开关按钮，进行中禁用。麦克风按钮的图标是本地音量柱 |
| `SrtcDeviceSelect` | `kind`（`microphone` / `camera` / `speaker`）、`requestPermission`（默认 `false`） | `change(deviceId)`、`error` | 原生 `<select>`。设备未开启时只记录选择；失败退回原值。未授权时设备名为空，显示「麦克风 1」这类占位 |
| `SrtcGridLayout` | `participants`（不传取全部成员）、`pageSize`（默认 9）、`aspectRatio`（默认 16/9）、`v-model:page`（从 1 开始） | 插槽 `default({ participant })` | 按人数自适应宫格，超出分页。只渲染当前页，翻走的成员画面自动释放 |
| `SrtcFocusLayout` | `participants`、`v-model:focusUid`（`undefined` 为自动）、`stripPosition`（`right` 默认 / `bottom`）、`autoFocusScreen`（默认 `true`）、`holdTime`（默认 3000ms）、`speakingThreshold` | 插槽 `default({ participant, focused })` | 一大多小。自动聚焦优先级：远端屏幕共享者 > 正在说话音量最大的远端成员 > 保持当前 > 第一个远端成员 > 自己；点缩略条即固定。缩略条只渲染可见附近的格子，看不见的不订阅；宽度小于 600px 时缩略条自动放到底部 |
| `SrtcRoomAudio` | `overlay`（默认 `true`） | `autoplay-blocked`、`error`；插槽 `default({ blocked, resume })` | 混音自动播放被浏览器拦截时，用自己的浮层（或业务插槽）代替 SDK 弹窗，用户点击后恢复播放。一个房间放一个，建议入会前就挂载 |
| `SrtcPreJoin` | `v-model:name`（传了才显示昵称输入）、`defaultMicOn`（默认 `false`）、`defaultCameraOn`（默认 `true`）、`joining` | `join(SrtcPreJoinResult)`、`error`；插槽 `header`、`actions({ join, canJoin })`、`footer` | 入会前预览：摄像头画面、麦克风电平、设备选择。见下文[入会预览](#入会预览) |
| `SrtcControlBar` | `sources`（默认 `['mic','camera','screen']`）、`deviceMenu`（默认 `true`）、`leave`（默认 `true`） | `leave`、`error`；插槽 `start`、`end` | 会中控制栏：开关按钮 + 设备菜单（麦克风菜单含扬声器）+ 离开按钮（只 emit，离会由业务处理）。窄屏（≤480px）只显示图标 |

另导出纯函数 `computeGridLayout(count, width, height, gap?, aspect?)`，返回宫格列数与单格尺寸，自定义布局可复用。

#### 入会预览

`provideRoom` 在入会**之前**就调用，`SrtcPreJoin` 放在其后代里。未入会时开启的麦克风 / 摄像头只采集不发布，入会成功后自动发布，设备选择也已生效，所以 `join` 事件里通常只需要用昵称去取 token 再入会：

```vue
<!-- Room.vue：调用 provideRoom 的组件 -->
<script setup lang="ts">
const room = provideRoom(srtc, { uid }); // 入会前创建
async function onJoin() {
  joining.value = true;
  try {
    await srtc.join(await fetchToken(name.value)); // 预览时开着的麦克风 / 摄像头入会后自动发布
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

取消入会但 `RoomState` 还要留用（只是隐藏预览）时，要自己调 `useLocalMedia()` 的 `closeCamera()` / `closeMic()` 关掉预览打开的设备，否则设备一直占用，下次入会还会被自动发布。

---

### 效果插件

虚拟背景 / 人像打码、变声、降噪等处理器由业务创建并传给 `useMediaEffects`，组件库本身不依赖插件包。可以传实例、实例数组（按顺序串联），或返回它们的（异步）工厂函数，以便按需加载：

```typescript
import { useMediaEffects } from "@seastart/srtc-vue";

const effects = useMediaEffects({
  video: async () => {
    const { VisionKitProcessor } = await import("@seastart/srtc-plugin-visionkit");
    return new VisionKitProcessor({ model, ort: { wasmPaths }, background: { type: "blur", level: 5 } });
  },
});

await effects.setVideoEnabled(true); // 摄像头开着立即生效，之后每次开摄像头都在发布前挂上
```

效果参数（换背景、换音色等）直接调插件实例。插件本身的用法见[虚拟背景与人像打码](/zh/rtc/web/advanced/virtual-background)、[变声](/zh/rtc/web/advanced/voice-changer)、[AI 降噪](/zh/rtc/web/advanced/deepfilternet)。

**失败即闭合，不会发出原始画面或原声**：

+ 开启时挂载失败则不发布；对已开着的摄像头 / 麦克风启用失败时 reject、设备被关闭（取消发布并停止采集）、效果状态回到停用，并经 `useRoomError` 通知（action 为 `setProcessor`）
+ 挂着处理器时切换设备 / 前后置（含设备拔出后自动换回默认设备），SDK 换源期间只发黑帧 / 静音，处理器用新设备重建好再发处理后的内容；重建失败同样关闭设备、效果状态回到停用，经 `useRoomError` 通知（action 为 `processorRebuild`）
+ 快速连续开关以最后一次为准；重复启用同一实例不会卸下重挂
+ 处理器设置挂在 `RoomState` 上，组件卸载不自动卸下；一个房间只用一处 `useMediaEffects`

---

### 主题

默认是暗色主题，颜色尺寸都走 `--srtc-*` CSS 变量，在任意祖先元素上覆盖即可：

```css
.my-room {
  --srtc-accent: #ff6a00;
  --srtc-radius: 4px;
}
```

| 变量 | 说明 |
| --- | --- |
| `--srtc-bg` / `--srtc-video-bg` | 画面容器 / 空态底色、视频加载前与黑边底色 |
| `--srtc-bg-elevated` / `--srtc-bg-elevated-hover` | 名字栏、工具条等浮层底色及悬停色 |
| `--srtc-fg` / `--srtc-fg-muted` | 主要文字与图标颜色、辅助文字颜色 |
| `--srtc-accent` / `--srtc-danger` | 强调色（激活、选中）、危险色（关闭麦克风、错误） |
| `--srtc-speaking` / `--srtc-speaking-width` | 正在发言成员的描边颜色与宽度 |
| `--srtc-tile-aspect-ratio` | 成员格子默认宽高比，默认 `16 / 9` |
| `--srtc-avatar-size` / `--srtc-avatar-fg` | 空态头像直径与首字母颜色 |
| `--srtc-loading-mask` / `--srtc-spinner-track` | 加载遮罩与转圈底环颜色 |
| `--srtc-icon-size` / `--srtc-mic-level` | 小图标尺寸、麦克风音量填充色 |
| `--srtc-quality-good` / `-poor` / `-lost` / `-off` | 网络信号格：良好 / 较差 / 断开 / 未点亮 |
| `--srtc-radius` / `--srtc-gap` | 圆角、宫格间距 |
| `--srtc-control-bg` / `--srtc-control-bg-hover` / `--srtc-panel-bg` | 按钮与输入框底色、控制栏与预览卡片底色 |
| `--srtc-strip-size` | 聚焦布局缩略条宽度（右侧）或高度（底部） |
| `--srtc-font-family` / `--srtc-font-size` | 字体 |

组件状态通过根元素上的 `data-*` 属性暴露，写样式时直接用属性选择器：

| 组件 | 属性 |
| --- | --- |
| `SrtcParticipantTile` | `data-local`、`data-speaking`、`data-mic-off`、`data-camera-off`、`data-screen`、`data-video`、`data-loading`、`data-pip`、`data-popout` |
| `SrtcVideoView` | `data-fit`、`data-playing`、`data-mirror` |
| `SrtcMicLevel` | `data-muted`、`data-active` |
| `SrtcNetworkQuality` | `data-quality`、`data-bars` |
| `SrtcTrackToggle` | `data-source`、`data-on`、`data-pending` |
| `SrtcDeviceSelect` | `data-kind`、`data-pending`、`data-empty` |
| `SrtcGridLayout` | `data-page-count`、`data-count` |
| `SrtcFocusLayout` | `data-strip`、`data-pinned`、`data-empty` |
| `SrtcPreJoin`（预览区） | `data-camera-off` |
| `SrtcControlBar` | `data-audio-blocked` |

样式不使用 scoped，类名统一 `srtc-` 前缀（BEM，如 `srtc-tile__bar`），覆盖时选择器优先级不低于原规则即可。图标为内联 SVG（`currentColor`），要换图标用插槽。

---

### 多语言

文案内置中文（默认）和英文，在根组件或任意祖先组件的 `setup` 里调用，子树内的组件生效：

```typescript
import { provideSrtcLocale } from "@seastart/srtc-vue";

provideSrtcLocale("en");                                                    // 内置英文
provideSrtcLocale({ control: { mic: "话筒" } });                             // 在中文基础上覆盖部分条目
provideSrtcLocale("en", { participant: { localName: "{name} (Myself)" } }); // 在英文基础上覆盖
provideSrtcLocale(langRef);                                                 // 传 ref / getter，切换语言时组件自动更新
```

---

### 注意事项

+ **`RoomState` 是本地媒体与远端订阅的唯一操作入口**：接管后不要再直接调 SDK 的发布、订阅、采集接口（如 `publishLocalTrack`、`subscribeRemoteVideoTrack`），否则状态会对不上；IM、白板等无关能力照常用 SDK
+ **SDK 实例务必 `markRaw`**，不要放进 `reactive` / `ref` / Pinia state，否则 Vue 会把 SDK 内部对象包成代理
+ `provideRoom` 所在组件卸载时 destroy `RoomState`、停止本地采集，但不负责离会，离会请调 `srtc.leave()`
+ peer 依赖：`@seastart/srtc-web-sdk` `>=0.7.13 <0.8.0`、`vue` `^3.4.0`。切换设备不漏原画原声、快速启停暂停中切设备保持暂停等行为依赖 SDK `0.7.13`
