---
title: "事件参考"
description: "Web SRTC 音视频 SDK 事件列表与触发时机说明"
---

### 频道内事件（onNotifyChannelEvent）

通过 `srtc.onNotifyChannelEvent` 注册回调，建议在 `join` 前设置（多个模块都要监听时用 `srtc.on`，见[多处监听](#多处监听)）：

```typescript
srtc.onNotifyChannelEvent = (evt: ChannelEvent) => {
  switch (evt.type) {
    case ChannelEventType.USER_JOIN:
      // evt.data
      break;
    case ChannelEventType.TRACK_PIP_ENTER:
      // evt.data
      break;
  }
};
```

`ChannelEvent` 与 `ImEvent` 在类型层面均为判别联合：当你按 `switch (evt.type)` 分支处理时，`evt.data` 会跟随事件类型自动收窄到对应的数据结构。若只在 TypeScript 中用它们做类型标注，建议使用 `import type` 导入。

---

#### 频道与连接

| 事件常量 | 字符串值 | 触发时机 | data 类型 |
| --- | --- | --- | --- |
| `JOIN_SUCCEED` | `'join_succeed'` | 首次加入频道成功 | `ChannelInfo` |
| `CHANNEL_UPDATE` | `'channel_update'` | 频道自定义属性 `props` 被更新 | `ChannelInfo` |
| `ME_UPDATE` | `'me_update'` | 自己的用户信息被服务端更新 | `UserInfo` |
| `RECONNECTING` | `'reconnecting'` | 网络波动，开始自动重连 | 无 |
| `RECONNECTED` | `'reconnected'` | 自动重连成功 | 无 |
| `DISCONNECTED` | `'disconnected'` | 被强制踢出或发生不可恢复错误 | `DisconnectEventData` |
| `CUSTOM_MSG` | `'custom_msg'` | 收到频道内自定义消息 | `CustomMsgData` |

---

#### 远端用户与流

| 事件常量 | 字符串值 | 触发时机 | data 类型 |
| --- | --- | --- | --- |
| `USER_JOIN` | `'user_join'` | 远端用户加入频道 | `UserInfo` |
| `USER_UPDATE` | `'user_update'` | 远端用户信息更新 | `UserInfo` |
| `USER_LEAVE` | `'user_leave'` | 远端用户离开频道 | `UserLeaveEventData` |
| `USER_TRACK_ADD` | `'user_track_add'` | 远端用户发布了新轨道 | `{ user: UserInfo, track: TrackInfo }` |
| `USER_TRACK_UPDATE` | `'user_track_update'` | 远端用户更新了轨道信息 | `{ user: UserInfo, track: TrackInfo }` |
| `USER_TRACK_REMOVE` | `'user_track_remove'` | 远端用户停止发布某轨道 | `{ user: UserInfo, track: TrackInfo }` |

> SDK 内部会在远端用户离开时自动取消订阅该用户的所有轨道；在 `USER_TRACK_REMOVE` 时自动取消订阅对应轨道。

---

#### 轨道与外设

| 事件常量 | 字符串值 | 触发时机 | data 类型 |
| --- | --- | --- | --- |
| `TRACK_MUTED` | `'track_muted'` | 某轨道暂停发送数据 | `BaseTrack` |
| `TRACK_UNMUTED` | `'track_unmuted'` | 某轨道恢复发送数据 | `BaseTrack` |
| `TRACK_ENDED` | `'track_ended'` | 轨道停止，例如设备拔出、用户点击浏览器“停止共享” | `BaseTrack` |
| `TRACK_AUTOPLAY_FAIL` | `'track_autoplay_fail'` | 浏览器阻止自动播放，需要在用户手势后重新调用 `startPlay` | `BaseTrack` |
| `TRACK_PIP_ENTER` | `'track_pip_enter'` | 某视频轨道进入画中画模式 | `BaseTrack` |
| `TRACK_PIP_EXIT` | `'track_pip_exit'` | 某视频轨道退出画中画模式 | `BaseTrack` |
| `TRACK_POPOUT_OPEN` | `'track_popout_open'` | 某视频轨道弹出到独立窗口 | `BaseTrack` |
| `TRACK_POPOUT_CLOSE` | `'track_popout_close'` | 某视频轨道关闭独立窗口 | `BaseTrack` |
| `TRACK_PROCESSOR_ERROR` | `'track_processor_error'` | 轨道的处理器异步失败：本地轨为切换设备 / 前后置、设备拔出后自动换回默认设备等换源后重建失败（v0.7.13 起）；远端轨为重新订阅、断线重连后重建失败，或运行中出错（v0.7.12 起）。此时该轨道只输出（本地轨即只发送）黑帧 / 静音，不会退回原画原声；可重新 `setProcessor` 再试，或 `removeProcessor` 恢复原始输出。主动调用 `setProcessor` 时的初始化失败由其返回的 Promise reject 告知，不抛本事件 | `ProcessorErrorEventData`（`{ track, error }`） |
| `DEVICE_ADD` | `'device_add'` | 外设插入 | `MediaDeviceInfo` |
| `DEVICE_REMOVE` | `'device_remove'` | 外设拔出 | `MediaDeviceInfo` |

---

#### 网络质量与活跃说话人

| 事件常量 | 字符串值 | 触发时机 | data 类型 |
| --- | --- | --- | --- |
| `CONNECTION_QUALITY_CHANGED` | `'connection_quality_changed'` | 连接质量等级发生变化 | `ConnectionQualityEventData` |
| `CPU_CONSTRAINED` | `'cpu_constrained'` | 发送端持续受到 CPU 限制 | `QualityEvaluation` |
| `BANDWIDTH_CONSTRAINED` | `'bandwidth_constrained'` | 发送端持续受到带宽限制 | `QualityEvaluation` |
| `ACTIVE_SPEAKERS_CHANGED` | `'active_speakers_changed'` | 当前活跃说话人列表发生变化，仅 SeaStart SFU 支持 | `ActiveSpeakersEventData` |

`ACTIVE_SPEAKERS_CHANGED` 的 `data.speakers` 为当前正在说话用户的全量快照，按 `level` 从高到低排序；无人说话时返回空数组，业务层可直接覆盖 UI 状态，无需自行合并增量。

---

#### 轨道事件

部分事件只在轨道对象上抛出，用 `track.on(type, listener)` 监听，`listener` 的参数就是事件 data：

| 事件 | 触发时机 | data 类型 |
| --- | --- | --- |
| `'mirror_changed'` | 本地视频轨调用 `setMirror` 实际改变了镜像状态（v0.7.13 起）。当前状态用 `isMirrored()` 读取，渲染层可据此刷新镜像相关的界面 | `BaseTrack` |
| `'processor_error'` | 处理器异步失败，时机同频道事件 `TRACK_PROCESSOR_ERROR`；经 `srtc` 创建或订阅的轨道两者都会抛 | `ProcessorErrorEventData`（`{ track, error }`） |

```typescript
camera.on('mirror_changed', (track) => {
  mirrorSwitch.checked = camera.isMirrored();
});
```

---

### 频道外消息事件（onNotifyImEvent）

通过 `srtc.onNotifyImEvent` 注册回调，需先调用 `srtc.enableIm(token)`：

```typescript
srtc.onNotifyImEvent = (evt: ImEvent) => {
  switch (evt.type) {
    case ImEventType.IM_MSG:
      // evt.data
      break;
  }
};
```

| 事件常量 | 字符串值 | 触发时机 | data 类型 |
| --- | --- | --- | --- |
| `ENABLE_SUCCEED` | `'enable_succeed'` | IM 首次连接成功 | 无 |
| `IM_MSG` | `'im_msg'` | 收到 IM 消息 | `ImMsgData` |
| `RECONNECTING` | `'reconnecting'` | IM 连接断开，开始重连 | 无 |
| `RECONNECTED` | `'reconnected'` | IM 重连成功 | 无 |
| `DISCONNECTED` | `'disconnected'` | IM 被强制断开 | `ImDisconnectEventData` |

---

### 多处监听

`onNotifyChannelEvent` / `onNotifyImEvent` 是单个回调属性，后赋值的会覆盖先赋值的。业务里多个模块（如各个组件）都要监听时，用 `on` / `once` / `off`（v0.7.13 起）：

```typescript
// 频道事件：收到的事件与 onNotifyChannelEvent 相同
const offJoin = srtc.on(ChannelEventType.USER_JOIN, (evt) => {
  // evt.data 自动收窄为 UserInfo
});
srtc.once(ChannelEventType.JOIN_SUCCEED, (evt) => { /* 只触发一次 */ });
const offAll = srtc.on('*', (evt) => { /* 全部频道事件 */ });

// 频道外 IM 事件，需先 enableIm
const offIm = srtc.onIm(ImEventType.IM_MSG, (evt) => { /* evt.data 为 ImMsgData */ });

// 取消监听：调用返回的函数，或 off / offIm
offJoin();
srtc.off('*', handler);
```

| 方法 | 说明 |
| --- | --- |
| `on(type, listener)` | 监听频道事件，返回取消监听的函数。`type` 传 `ChannelEventType.XXX`，传 `'*'` 监听全部 |
| `once(type, listener)` | 只监听一次，触发后自动移除；返回的函数可在触发前提前取消 |
| `off(type, listener)` | 移除该类型下这个函数的全部登记；`'*'` 只移除通配登记 |
| `onIm` / `onceIm` / `offIm` | 同上，监听频道外 IM 事件（`ImEventType.XXX`）。IM 事件与频道事件有同名类型（`reconnecting` / `disconnected` 等），所以单独一组方法 |

+ `srtc.on` 收到的是**默认频道**的频道事件，外加设备插拔、本地轨道 muted / ended 等与频道无关的事件；多频道时其它频道的事件用 `channel.on()`，见[多频道](/zh/rtc/web/advanced/multi-channel#事件按频道隔离)
+ 与回调属性可以同时使用。派发顺序：先调 `onNotifyChannelEvent` / `onNotifyImEvent`，再按注册顺序调监听器（同类型的在前，`'*'` 在后）
+ 单个监听器（或回调）抛错只记日志，不影响其它监听器，也不会打断 SDK 内部流程（如离会清理）
