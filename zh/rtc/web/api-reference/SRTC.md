---
title: "SRTC"
description: "Web 音视频 SDK 的核心入口类：加入与离开频道、设备管理、网络质量查询、事件注册"
---

SRTC 是 Web SDK 的核心入口，通过 `new SRTC(initParams)` 创建实例。

本页中的频道级方法（发布、订阅、成员查询、`leave` 等）与 `join` 返回的 Channel 对象上的同名方法**等价**，作用于当前（默认）频道；同时加入多个频道时改用各 Channel 对象调用以区分操作目标，详见[多频道](/zh/rtc/web/advanced/multi-channel)。

---

### constructor

```typescript
constructor(initParams: SdkInitParams)
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `initParams` | `SdkInitParams` | 是 | 初始化参数，详见 [SdkInitParams](/zh/rtc/web/types#sdkinitparams) |

---

### SRTC.serverUrl

静态只读属性：SDK 当前连接的 SRTC 服务器地址，取最近一次成功加入频道所用 token 里的 `client_api`，未加入过频道时为空串。供授权插件自动取用，业务一般不需要读（v0.7.11 起）。

```typescript
static get serverUrl(): string
```

### SRTC.onServerUrlChange

静态方法：监听 `SRTC.serverUrl` 的变化，返回取消监听的函数（v0.7.11 起）。

```typescript
static onServerUrlChange(cb: (url: string) => void): () => void
```

---

### buildInfo

获取 SDK 编译信息。

```typescript
buildInfo(): BuildInfo
```

---

### getEnvInfo

获取当前浏览器的 WebRTC 能力检测结果，建议在初始化后尽早调用。

```typescript
getEnvInfo(): EnvWebInfo
```

**返回值：** `EnvWebInfo`，详见 [EnvWebInfo](/zh/rtc/web/types#envwebinfo)

---

### networkCheck

会前网络检测：**入会前**调用，不需要加入频道，也不使用 token 鉴权。依次检测 5 项（网络权限、网络连接、MTU、域名解析、服务器连接），每完成一项回调一次 `onItem`，最后返回汇总结果。单项超时默认 3 秒（`timeoutMs` 可调）；服务器连接项内部先测 SDK 接口、再并行测信令与媒体，整次检测最坏约 3 个单项超时（默认约 9 秒）。

```typescript
networkCheck(options: NetworkCheckOptions): Promise<NetworkCheckResult>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `options` | `NetworkCheckOptions` | 是 | 检测参数：`appId` + `serverUrl`（即 token 里的 `client_api`），或直接传 `token`，详见 [NetworkCheckOptions](/zh/rtc/web/types#networkcheckoptions) |

**返回值：** `Promise<NetworkCheckResult>`，固定 5 项、固定顺序，详见 [会前网络检测相关](/zh/rtc/web/types#会前网络检测相关)

```typescript
const srtc = new SRTC({});
const result = await srtc.networkCheck({
  appId: 'your_app_id',
  serverUrl: 'https://rtc.example.com/client/', // 即 token 里的 client_api
  onItem: (item) => console.log(item.id, item.status, item.message),
});
if (result.status === 'fail') {
  const bad = result.items.find((i) => i.status === 'fail');
  showTip(bad?.message); // message 是可直接展示给用户的中文说明
}
```

- Web 端的平台限制：浏览器没有可查询的网络权限、拿不到原始 UDP，也不能单独解析域名，所以 `permission`、`mtu`、`dns` 三项固定为 `unsupported`（域名解析失败会体现在服务器连接项上）；信令只测 WebSocket。
- 服务端流媒体不是 seastart 时，服务器连接项里的媒体子检查记 `skipped`（`vendor_not_supported`）。
- 需要服务端提供网络检测接口；服务端版本较老、没有该接口时，服务器连接项记 `fail`（`api_unreachable`，`data.api.httpStatus` 为 `404`），信令、媒体子检查记 `skipped`。
- 同一个实例同时只能跑一个检测，进行中再次调用抛 `106005`；被 [cancelNetworkCheck](#cancelnetworkcheck) 取消时抛 `106026`；缺 `appId` / `serverUrl` 且 `token` 解不出来时抛 `106031`。`destroy()` 会自动取消进行中的检测。

---

### cancelNetworkCheck

取消正在进行的网络检测，`networkCheck` 随即以 `106026`（`Cancelled`）结束；没有检测在跑时调用无任何效果。

```typescript
cancelNetworkCheck(): void
```

---

### onNotifyChannelEvent

频道内事件回调，建议在 `join` 前注册。

```typescript
onNotifyChannelEvent?: ((event: ChannelEvent) => void) | null
```

完整事件类型详见 [事件参考](/zh/rtc/web/events)。

---

### onNotifyImEvent

频道外 IM 事件回调。

```typescript
onNotifyImEvent?: ((event: ImEvent) => void) | null
```

---

### on / once / off

监听频道事件，可多处监听，与 `onNotifyChannelEvent` 互不影响（v0.7.13 起）。收到的事件与 `onNotifyChannelEvent` 相同：默认频道的频道事件，外加设备插拔、轨道 muted / ended 等与频道无关的事件。

```typescript
on<K extends keyof ChannelEventDataMap>(type: K, listener: (event: ChannelEventOf<K>) => void): () => void
on(type: '*', listener: (event: ChannelEvent) => void): () => void
once(type, listener): () => void
off(type, listener): void
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `type` | `string` | 是 | 事件类型（`ChannelEventType.XXX`），`'*'` 表示全部频道事件 |
| `listener` | `(event) => void` | 是 | 监听函数，`event.data` 随 `type` 自动收窄 |

**返回值**：`on` / `once` 返回取消监听的函数（只取消这一次登记）；`off` 移除该类型下这个函数的全部登记，`'*'` 只移除通配登记。

派发时先调 `onNotifyChannelEvent`，再按注册顺序调监听器（同类型的在前，`'*'` 在后）；单个监听器抛错只记日志，不影响其它监听器与 SDK 流程。用法见[事件参考 · 多处监听](/zh/rtc/web/events#多处监听)。

---

### onIm / onceIm / offIm

监听频道外 IM 事件，语义同 `on` / `once` / `off`（v0.7.13 起），`type` 传 `ImEventType.XXX` 或 `'*'`。IM 事件与频道事件有同名类型（`reconnecting` / `disconnected` 等），所以单独一组方法。

```typescript
onIm<K extends keyof ImEventDataMap>(type: K, listener: (event: ImEventOf<K>) => void): () => void
onIm(type: '*', listener: (event: ImEvent) => void): () => void
onceIm(type, listener): () => void
offIm(type, listener): void
```

---

### join

加入频道，返回该频道的 **Channel 对象**。频道信息通过 `channel.getInfo()` 获取。

```typescript
join(token: string, options?: JoinOptions): Promise<Channel>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `token` | `string` | 是 | 服务端签发的加入频道 Token |
| `options` | `JoinOptions` | 否 | 加入选项，详见 [JoinOptions](/zh/rtc/web/types#joinoptions) |

可多次调用同时加入多个频道；单频道应用可忽略返回值，继续使用 `srtc` 实例上的频道级方法（作用于当前频道）。Channel 对象的方法与多频道用法详见[多频道](/zh/rtc/web/advanced/multi-channel)。

> 从旧版本迁移：`join` 原先返回 `ChannelInfo`，现改为返回 Channel 对象，原返回值等价于 `(await srtc.join(token)).getInfo()`。

---

### leave

主动离开频道。对于本地轨道，SDK 会在离会后自动停止采集、停止播放或移除播放视图。

```typescript
leave(): Promise<void>
```

多频道时作用于最早加入的频道，等价于该频道的 `channel.leave()`；退某个特定频道请直接调用其 Channel 对象的 `leave()`。

---

### getChannelInfo

获取当前频道信息。未加入频道时返回 `null`。

```typescript
getChannelInfo(): ChannelInfo | null
```

---

### getUserInfo

获取频道内指定用户信息。

```typescript
getUserInfo(uid: string): UserInfo
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `string` | 是 | 用户 ID |

---

### getUsersInfo

获取频道内所有用户信息，支持数组和映射两种返回格式。

```typescript
getUsersInfo(map: true): Record<string, UserInfo>
getUsersInfo(map: false): UserInfo[]
```

---

### getStreamMetric

获取当前流媒体全量 metric 快照，包含网络总体统计以及每条本地/远端轨道的 `TrackMetric`。

```typescript
getStreamMetric(): StreamMetric | undefined
```

> 未加入频道时调用会抛出异常。详细字段含义见 [网络质量](../network-quality)。

---

### getNetworkStats

获取当前网络总体统计，只关心网络全景（码率、丢包、RTT、可用带宽）时用，比 `getStreamMetric` 更轻量。

```typescript
getNetworkStats(): NetworkStats | undefined
```

> 未加入频道时调用会抛出异常。

---

### getConnectionQuality

获取当前连接质量评估结果，返回上下行等级、总体等级、MOS 和触发原因。SDK 内部以 2 秒为周期滑动窗口评估。

```typescript
getConnectionQuality(): QualityEvaluation | undefined
```

> 未加入频道时调用会抛出异常。业务层更推荐订阅 `ChannelEventType.CONNECTION_QUALITY_CHANGED` 事件被动感知变化。

---

### getDevices

枚举媒体设备列表。

```typescript
getDevices(kind?: MediaDeviceKind, requestPermissions?: boolean): Promise<MediaDeviceInfo[]>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `kind` | `'audioinput' \| 'audiooutput' \| 'videoinput'` | 否 | 不传则返回所有类型设备 |
| `requestPermissions` | `boolean` | 否 | 是否主动请求媒体权限，默认 `true` |

---

### createLocalMicTrack

创建麦克风音频轨道。

```typescript
createLocalMicTrack(preset?: MicPreset): LocalMicTrack
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `preset` | `MicPreset` | 否 | 麦克风预设，默认 `MicPresets.music` |

---

### createLocalCustomAudioTrack

使用自定义 `MediaStreamTrack` 创建本地音频轨道。

```typescript
createLocalCustomAudioTrack(msTrack: MediaStreamTrack): LocalAudioTrack
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `msTrack` | `MediaStreamTrack` | 是 | 音频类型的 `MediaStreamTrack` |

---

### createLocalCameraTrack

创建摄像头视频轨道。

```typescript
createLocalCameraTrack(preset?: CameraPreset): LocalCameraTrack
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `preset` | `CameraPreset` | 否 | 摄像头预设，默认 `CameraPresets['720p']` |

---

### createLocalScreenTrack

创建屏幕共享视频轨道。

```typescript
createLocalScreenTrack(preset?: ScreenPreset, audioPreset?: ScreenAudioPreset): LocalScreenTrack
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `preset` | `ScreenPreset` | 否 | 视频预设，默认 `ScreenPresets['1080p']` |
| `audioPreset` | `ScreenAudioPreset` | 否 | 系统音频预设，默认 `ScreenAudioPresets.default` |

> 默认会同时创建系统音频轨道。真正能否采集到系统音频，还取决于浏览器能力和用户是否在系统分享弹窗中勾选“分享音频”。

---

### createLocalCustomVideoTrack

使用自定义 `MediaStreamTrack` 创建本地视频轨道。

```typescript
createLocalCustomVideoTrack(msTrack: MediaStreamTrack): LocalVideoTrack
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `msTrack` | `MediaStreamTrack` | 是 | 视频类型的 `MediaStreamTrack` |

---

### createLocalCompositeRecorder

创建本地合成录制器，用于在浏览器端把当前页面需要录制的视频宫格和音频轨道合成为本地录制文件。

```typescript
createLocalCompositeRecorder(): LocalCompositeRecorder
```

返回的 `LocalCompositeRecorder` 只负责媒体合成与 `MediaRecorder` 生命周期；会议宫格、分页、主讲人布局、共享屏幕优先级等业务视角由应用层计算后，通过 `videoItems` 和 `updateVideoItems(...)` 传入。

> 详细用法见 [本地合成录制](/zh/rtc/web/advanced/local-recording)。

---

### publishLocalTrack

将本地轨道发布到频道，发布后远端用户可以订阅。

```typescript
publishLocalTrack(
  track: LocalAudioTrack | LocalVideoTrack,
  opt?: Partial<AudioPublishOptions> | Partial<VideoPublishOptions>
): Promise<TrackInfo>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `track` | `LocalAudioTrack \| LocalVideoTrack` | 是 | 要发布的本地轨道 |
| `opt` | `Partial<AudioPublishOptions> \| Partial<VideoPublishOptions>` | 否 | 发布参数，会与创建轨道时的预设参数合并 |

**返回值：** `TrackInfo`，本次发布在频道内的轨道描述快照；后续要拿最新值请用 `channel.getPublishInfo(track)`。

<Warning>
同一个频道内，一个 `desc` 只能有一条轨道处于发布状态。用**另一条**轨道重复发布同一个 `desc`（例如已经发着一条 `mic`，又发布第二条 `mic`）会抛错；同一条轨道重复发布不受影响，仍是幂等的。

所以开麦、开摄像头这类入口要自行串行：上一次 `publishLocalTrack` 还没 await 完就再发一次，两条轨道会同时推流，而你手上通常只留得下后创建的那条引用，先发的那条就再也取消不掉了。
</Warning>

---

### unpublishLocalTrack

停止发布本地轨道，远端用户将收到 `USER_TRACK_REMOVE` 事件。

```typescript
unpublishLocalTrack(track: LocalAudioTrack | LocalVideoTrack): Promise<void>
```

---

### enableLocalTrack

恢复已暂停的本地轨道数据发送。

```typescript
enableLocalTrack(track: LocalAudioTrack | LocalVideoTrack): Promise<void>
```

> 远端会收到 `TRACK_UNMUTED` 事件。与 `publishLocalTrack` 的区别详见 [静音 vs 停止发布](/zh/rtc/web/advanced/mute-vs-unpublish)。

---

### disableLocalTrack

暂停本地轨道数据发送，但不取消发布。

```typescript
disableLocalTrack(track: LocalAudioTrack | LocalVideoTrack): void
```

> 远端会收到 `TRACK_MUTED` 事件。与 `unpublishLocalTrack` 的区别详见 [静音 vs 停止发布](/zh/rtc/web/advanced/mute-vs-unpublish)。

---

### subscribeRemoteAudioMixTrack

订阅全频道混音流。

```typescript
subscribeRemoteAudioMixTrack(
  filter?: string[] | ((track: BaseTrack) => boolean)
): Promise<RemoteAudioMixTrack>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `filter` | `string[] \| ((track: BaseTrack) => boolean)` | 否 | 传 `string[]` 时按 UID 排除；传函数时按轨道判断是否过滤 |

被过滤掉的声音不进混音；开启自动订阅音频（`autoSubscribeAudio`）时也不会被自动订阅（v0.7.12 起）。过滤函数之后不再排除某人时（如已给他挂好接收端处理器），调用 `subscribeRemoteAudioTrack` 订阅他的声音即进入混音。

---

### subscribeRemoteAudioTrack

订阅指定用户的单路音频流。

```typescript
subscribeRemoteAudioTrack(uid: string, id: string): Promise<RemoteAudioTrack>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `string` | 是 | 用户 ID |
| `id` | `string` | 是 | 轨道 ID，可从 `TrackInfo.id` 获取 |

---

### subscribeRemoteVideoTrack

订阅指定用户的视频流。

```typescript
subscribeRemoteVideoTrack(uid: string, id: string): Promise<RemoteVideoTrack>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `string` | 是 | 用户 ID |
| `id` | `string` | 是 | 轨道 ID，可从 `TrackInfo.id` 获取 |

---

### subscribeRemoteVideoMcuTrack

订阅远端视频合成流。

```typescript
subscribeRemoteVideoMcuTrack(): Promise<RemoteVideoMcuTrack>
```

> `RemoteVideoMcuTrack` 继承自 `RemoteVideoTrack`，可按普通远端视频轨道使用。

---

### unsubscribeRemoteTrack

取消订阅远端流。

```typescript
unsubscribeRemoteTrack(
  track: RemoteAudioMixTrack | RemoteAudioTrack | RemoteVideoTrack
): Promise<void>
```

---

### getRemoteTrack

通过用户 ID 与轨道 ID 或轨道描述获取远端轨道实例。对方已发布、本地还没订阅时也能取到，可以先给它挂处理器（`setProcessor`）再订阅。v0.7.12 起 Channel 对象上也有同名方法。

```typescript
getRemoteTrack(uid: string, id?: string, desc?: string): RemoteAudioTrack | RemoteVideoTrack
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `string` | 是 | 用户 ID |
| `id` | `string` | 否 | 轨道 ID，与 `desc` 二选一 |
| `desc` | `string` | 否 | 轨道描述，与 `id` 二选一 |

> `id` 和 `desc` 至少要传一个，否则会抛出异常。

---

### setRemoteUserVolume

设置某个远端用户的收听音量，只影响本端听到的大小，不影响其他成员。典型用法是同声传译：播放译音时把说话人原声压低，播完再恢复。

```typescript
setRemoteUserVolume(uid: string, volume: number, rampMs?: number): boolean
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `string` | 是 | 远端用户 ID |
| `volume` | `number` | 是 | 音量，范围 0 ~ 1，`0` 为静音、`1` 为原音量；超出范围按边界截断，非数字抛 `InvalidArgument` |
| `rampMs` | `number` | 否 | 音量渐变时长（ms），默认 `150`，传 `0` 立即生效 |

**返回值**：是否生效。频道使用服务端混音、或已离开频道时返回 `false`（打 warn 日志，不抛错）。

+ 对该用户的**所有音频轨**生效（麦克风 + 屏幕共享的系统声音），之后该用户新发布的音轨自动套用；该用户离开频道后设置清除，重新入会恢复原音量
+ 用 [`subscribeRemoteAudioMixTrack`](#subscriberemoteaudiomixtrack) 播放时按人调整，带渐变、不爆音，混音流重新订阅后设置不丢；用 `subscribeRemoteAudioTrack` 逐路播放时作用于该轨的播放音量（无渐变）
+ 服务端混音（混音流只有一路）与视频合成流无法按人调整，此时返回 `false`
+ 参数校验先于上述判断：参数非法一律抛错

> 未加入频道时在 `srtc` 实例上调用会抛出 `NotInChannel`。

---

### getRemoteUserVolume

获取某个远端用户的收听音量。

```typescript
getRemoteUserVolume(uid: string): number
```

**返回值**：0 ~ 1；未设置过（或该用户已离开）返回 `1`。

---

### playAudioClip

往本端的声音输出里插播一段音频（如同声传译的译音）。只有本端听得到，不会发布到频道。

```typescript
playAudioClip(data: AudioClipSource, opt?: AudioClipOptions): Promise<AudioClipHandle>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `data` | `ArrayBuffer \| Blob \| string` | 是 | 音频文件内容（wav / mp3 等浏览器能解码的格式），或音频 URL（需允许跨域读取） |
| `opt` | `AudioClipOptions` | 否 | 插播音量、输出设备、是否禁用自动播放弹窗，见 [类型定义 · 插播音频](/zh/rtc/web/types#插播音频相关) |

**返回值**：插播句柄 `AudioClipHandle`，含 `duration`（时长，秒）、`stop()`（立即停止，可重复调用）、`ended`（播完或被停止时 resolve，不会 reject）。

+ 用 [`subscribeRemoteAudioMixTrack`](#subscriberemoteaudiomixtrack) 得到的混音流正在播放时，插播并入混音，与远端人声从同一个扬声器输出（跟随混音的输出设备）
+ 其他情况（服务端混音、逐路播放、混音流尚未 `startPlay`）用独立的 `<audio>` 播放，输出设备取 `opt.deviceId`，未传则沿用混音流上次 `startPlay` 指定的设备
+ 浏览器拦截自动播放时弹出 SDK 自带的引导弹窗，用户点击后开始播放；`opt.disableAutoPlayDialog: true` 时不弹窗，直接以 `PlayFailed` 拒绝
+ **不排队**：多次调用会叠加同时播放，排队或打断由业务自行处理
+ 离开频道时，进行中的插播全部停止（`ended` 随之 resolve）

**异常**：

| 错误码 | 场景 |
| --- | --- |
| `NotInChannel` | 已离开频道后调用；或音频下载 / 解码期间离开频道（此时不会出声） |
| `PlayFailed` | 下载失败（跨域、断网、HTTP 非 200）、解码失败、播放失败，或禁用弹窗时被自动播放策略拦截 |
| `InvalidArgument` | `data` 不是 `ArrayBuffer` / `Blob` / `string`，或 `opt.volume` 不是数字 |

```typescript
const mix = await srtc.subscribeRemoteAudioMixTrack();
await mix.startPlay();

// 播放译音期间把说话人原声压到 20%，播完恢复
srtc.setRemoteUserVolume(speakerUid, 0.2);
const clip = await srtc.playAudioClip(audioUrl);
await clip.ended;
srtc.setRemoteUserVolume(speakerUid, 1);
```

---

### enableIm

启用频道外 IM 消息功能。

```typescript
enableIm(token: string): Promise<string>
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `token` | `string` | 是 | IM 启用 Token |

**返回值：** `Promise<string>`，返回 IM 会话 `sid`。

---

### disableIm

关闭频道外 IM 消息功能。

```typescript
disableIm(): Promise<void>
```

---

### destroy

彻底释放 SRTC 实例：依次离开所有频道、关闭 IM，并解除实例在浏览器全局对象上注册的监听（设备插拔、页面可见性）。幂等，重复调用直接返回；调用后再使用该实例的方法会抛错。

```typescript
destroy(): Promise<void>
```

不调用 `destroy()` 时，全局监听会一直持有实例引用、使其无法被回收。因此在 SPA 路由切走音视频页面、组件卸载、或重建新 SRTC 实例之前**必须调用**；实例与页面同生命周期的应用可以不调。

日常进出频道用 `leave()`（或 `channel.leave()`）即可，实例可复用继续 `join`。
