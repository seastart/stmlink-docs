---
title: "事件参考"
description: "SRTC HarmonyOS SDK 的全部事件回调：ChannelDelegate、TrackDelegate、DeviceManagerDelegate、AudioRouteSessionDelegate、ImDelegate"
---

事件都以**可选方法的接口**形式提供，只实现关心的那几个即可：

```typescript
import { ChannelDelegate, UserInfo, TrackInfo } from 'srtc';

const delegate: ChannelDelegate = {
  onUserJoin: (channel, user: UserInfo) => { /* ... */ },
  onTrackAdded: (channel, user: UserInfo, track: TrackInfo) => { /* ... */ }
};

channel.delegates.add(delegate);
```

<Warning>
**`delegates` 是强引用，必须成对 `add` / `remove`。**

ArkTS 既没有弱引用、也没有 `deinit`。注册后不摘除会导致监听者永不回收，
而且离开页面后仍然收到回调。通常在 `aboutToAppear` / `aboutToDisappear` 里配对：

```typescript
aboutToAppear(): void {
  this.channel.delegates.add(this.delegate);
}
aboutToDisappear(): void {
  this.channel.delegates.remove(this.delegate);
}
```
</Warning>

---

### ChannelDelegate

频道级事件。第一个参数恒为 `channel`，下表省略。

#### 连接状态

| 事件 | 其余参数 | 触发时机 |
| --- | --- | --- |
| `onJoinSucceed` | `info: ChannelInfo` | 加入频道成功，信令与媒体均已就绪 |
| `onReconnecting` | — | 连接中断，SDK 正在自动重连 |
| `onReconnected` | `info: ChannelInfo` | 重连成功，频道信息可能已变化 |
| `onDisconnected` | `reason: DisconnectReason`, `error?: Error` | 连接断开且不再自动恢复 |
| `onMediaStateChange` | `state: MediaConnectionState`, `reason?: string` | **媒体面**（PeerConnection）连通性变化 |

<Note>
`onReconnecting` / `onReconnected` 之间 SDK 会自行恢复发布与订阅，业务侧一般只需要
更新 UI 上的连接指示。收到 `onDisconnected` 才需要走「退出会议」的业务流程。
</Note>

<Note>
**心跳失败何时触发 `onDisconnected`（1.1.0 起）：** 只有后端返回业务错误（Token 失效、被踢等，`SRTCError.isServerError(error)` 为 `true`）才退出频道，`reason` 为 `error`、`error` 带后端码；网络抖动或响应解码失败（`108006` / `108011`）不再退会，等下一次心跳重试。1.0.1 及以前一次心跳网络失败就会触发 `onDisconnected`。IM 心跳与 `onImDisconnected` 同理。
</Note>

<Warning>
**`onMediaStateChange` 与上面几个不是同一条线。**

`onReconnecting` / `onReconnected` 说的是**信令面**（MQTT），`onMediaStateChange` 说的是**画面和声音还在不在**。两者各自独立地断开与恢复。

UI 上的「网络异常」提示应当同时接这两条线：只接信令那条会出现"提示已经消失、画面还是黑的"；只接媒体这条会漏掉成员列表已经不再更新。

参数 `reason` **只用于日志，不要拿它做分支判断**。收到 `disconnected` 表示 SDK 已放弃重连、不会再自行恢复。

状态取值见 [`MediaConnectionState`](/zh/rtc/harmony/types#mediaconnectionstate)。
</Warning>

#### 成员

| 事件 | 其余参数 | 触发时机 |
| --- | --- | --- |
| `onUserJoin` | `user: UserInfo` | 有成员加入 |
| `onUserUpdate` | `user: UserInfo` | 成员信息变化（昵称、自定义属性等） |
| `onMeUpdate` | `user: UserInfo` | **自己**的信息变化 |
| `onUserLeave` | `uid: string`, `reason: DisconnectReason` | 成员离开 |

#### 媒体轨道

| 事件 | 其余参数 | 触发时机 |
| --- | --- | --- |
| `onTrackAdded` | `user: UserInfo`, `track: TrackInfo` | 远端有新流可订阅 |
| `onTrackUpdated` | `user: UserInfo`, `track: TrackInfo` | 远端流信息变化（分辨率、静音态等） |
| `onTrackRemoved` | `user: UserInfo`, `track: TrackInfo` | 远端流已移除 |
| `onReceiveStreamStatusChange` | `status: ReceiveStreamStatus` | 某一路已订阅的远端视频收流超时 / 恢复（1.2.0 起） |

<Note>
`onTrackAdded` 只表示「可以订阅了」，**不会自动订阅**（除非入会时开了
`autoSubscribeAudio` / `autoSubscribeVideo`）。要看到画面还需要显式调用
`channel.subscribeRemoteVideoTrack(uid, trackId)`。
</Note>

**`onReceiveStreamStatusChange`（1.2.0 起）**：订阅后约 3 秒收不到该路视频帧报一次 `timedOut = true`，帧恢复后报一次 `false`；首帧到达时会先收到一次 `false`，可据此关掉初始 loading。按**轨道**判定，用来开关某一格画面上的「加载中 / 对方网络异常」指示，覆盖所有已订阅的远端视频（含 MCU 合成轨，`uid` 为 `__mcu__`）。判定纯在本端，两条引擎都触发。

<Warning>
**只报跳变**：已出过帧的轨道退订后再订阅，不会再报一次恢复。初始状态请按 `RemoteVideoTrack.isReceiveTimedOut` 现判。不要用 `onConnectionQualityChange` 代替——那是整条链路的档位，单路画面停了档位也可能是 excellent。
</Warning>

#### 频道与消息

| 事件 | 其余参数 | 触发时机 |
| --- | --- | --- |
| `onChannelInfoUpdate` | `info: ChannelInfo` | 频道属性变化 |
| `onCustomMessage` | `msg: CustomMessage` | 收到频道内自定义消息 |

#### 质量与 Simulcast

| 事件 | 其余参数 | 触发时机 |
| --- | --- | --- |
| `onQualityReport` | `report: QualityReport` | 周期性上报的原始质量采样 |
| `onConnectionQualityChange` | `change: ConnectionQualityChange` | 连接质量**等级**发生变化 |
| `onActiveSpeakersChange` | `snapshot: ActiveSpeakersSnapshot` | 活跃说话人集合变化（1.2.0 起网宿引擎也触发；1.6.0 起含本端条目，见下文） |
| `onLocalQualityUpdate` | `snapshot: LocalQualitySnapshot` | 本端网络质量采样，约每 2 秒一次，两条引擎都触发（1.6.0 起） |
| `onLayerSwitched` | `info: LayerSwitchedInfo` | Simulcast 大小流发生切换 |

<Note>
做 UI 指示器请用 `onConnectionQualityChange`（已经做过等级判定与抖动抑制），
`onQualityReport` 是原始采样，适合上报到自己的监控系统。
细节见[通话质量](/zh/rtc/harmony/advanced/call-quality)。

`onQualityReport` / `onConnectionQualityChange` 由 SFU 下发，**只有 SeaStart 引擎**触发；网宿 CDN 频道要做信号塔、网络详情面板，用 `onLocalQualityUpdate`（本端按 WebRTC 统计计算，上下行分档、`overall` 取较差一档），进界面时可先读 `channel.getLocalQuality()`。
</Note>

<Note>
**`onActiveSpeakersChange` 1.6.0 起含本端。** 本频道在发布麦克风、未静音且确实在说话时，快照里会有自己的一条（`ActiveSpeakerInfo.isLocal` 为 `true`，`trackId` 是本端麦克风轨），SFU 回传的自己那一路已被滤掉。所有条目的 `level` 都是 SFU 的 RMS 1/8 档口径（0.125、0.25 …），网宿远端与本端由 SDK 近似换算到同一口径，业务侧一个阈值即可。1.5.x 及以前网宿远端的 `level` 是统计峰值（约大两三倍），升级时需调整阈值；按 uid 去成员列表查人的代码请先用 `isLocal` 区分。
</Note>

---

### TrackDelegate

轨道级事件。第一个参数恒为 `track`。

| 事件 | 其余参数 | 触发时机 |
| --- | --- | --- |
| `onTrackInfoUpdate` | `info: TrackInfo` | 轨道信息变化 |
| `onTrackMute` | — | 轨道被静音 |
| `onTrackUnmute` | — | 轨道取消静音 |
| `onTrackEnd` | — | 采集结束 / 轨道失效。1.2.0 起屏幕共享被系统侧结束时也会触发 |
| `onTrackBindRtcTrack` | — | 底层 WebRTC 轨道绑定完成 |
| `onTrackMirrorUpdate` | — | 镜像状态变化 |
| `onTrackCameraSwitching` | `switching: boolean` | 摄像头切换开始（`true`）/ 完成（`false`），切换完成后再读 `isFrontCamera` |

<Note>
`onTrackBindRtcTrack` 是渲染的关键时机：远端轨道是信令先建对象、订阅协商完成后才绑定
底层轨道，所以**拿到 `Track` 对象不等于已经有帧**。`SRTCVideoView` 内部已经监听了它并
自动补挂，自己接渲染层时需要处理这一点。
</Note>

---

### DeviceManagerDelegate

设备热插拔。注册在 `DeviceManager.shared.delegates` 上。

| 事件 | 参数 | 触发时机 |
| --- | --- | --- |
| `onDeviceAdd` | `device: DeviceInfo` | 设备接入 |
| `onDeviceRemove` | `device: DeviceInfo` | 设备移除 |

---

### AudioRouteSessionDelegate

音频路由与通话状态。注册在 `AudioRouteSession.shared.delegates` 上。

| 事件 | 参数 | 触发时机 |
| --- | --- | --- |
| `onAudioRouteChange` | `route: AudioRoute`, `previousRoute: AudioRoute` | 输出路由变化（含蓝牙 / 有线耳机插拔） |
| `onCallStateChange` | `state: AudioCallState`, `previous: AudioCallState` | 系统通话状态变化 |

<Note>
外接设备由系统接管，SDK **只上报不主动切换** —— 收到 `onAudioRouteChange` 时更新 UI 即可，
不要试图在回调里再切回去，那会和系统抢。见[音频路由](/zh/rtc/harmony/advanced/audio-routing)。
</Note>

---

### ImDelegate

频道 IM。`srtc.enableIm(tokenString)` 之后注册在返回的 `Im` 对象上。

| 事件 | 其余参数 | 触发时机 |
| --- | --- | --- |
| `onImEnabled` | — | IM 通道就绪 |
| `onImReconnecting` | — | IM 连接中断，正在重连 |
| `onImReconnected` | — | IM 重连成功 |
| `onImDisconnected` | `reason: ImDisconnectReason`, `error?: Error` | IM 断开且不再自动恢复 |
| `onImMessage` | `msg: ImMessage` | 收到 IM 消息 |

第一个参数恒为 `im`。

---

### 相关阅读

+ [核心概念](/zh/rtc/harmony/key-concepts) —— 事件模型在整体架构里的位置
+ [类型定义](/zh/rtc/harmony/types) —— 上面各回调参数的字段说明
+ [SRTCEngine 接口](/zh/rtc/harmony/api-reference/SRTCEngine)
