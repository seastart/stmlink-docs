---
title: "类型定义"
description: "SRTC Swift SDK 常用结构体、枚举、预设与设备类型说明"
---

本文不逐字段复刻源码中的所有内部实现，而是整理接入最常用、最需要理解的公开类型。

---

### JoinOptions

加入频道的可选参数。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `autoSubscribeAudio` | `Bool` | 是否自动订阅已有远端音频，默认 `false` |
| `autoSubscribeVideo` | `Bool` | 是否自动订阅已有远端视频，默认 `false` |
| `preferVideoCodec` | `Codec?` | 优先视频编码 |
| `preferAudioCodec` | `Codec?` | 优先音频编码 |
| `userName` | `String?` | 用户名 |
| `props` | `[String: String]?` | 自定义业务属性 |

示例：

```swift
let options = JoinOptions(
    autoSubscribeAudio: true,
    autoSubscribeVideo: false,
    userName: "alice"
)
```

---

### ChannelInfo

频道信息。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `appId` | `String` | 应用 ID |
| `channel` | `String` | 频道名 |
| `streamVendor` | `String?` | 当前流媒体引擎 |
| `props` | `[String: AnyCodable]?` | 频道自定义属性 |
| `whiteBoard` | `String?` | 白板页面地址，已拼好授权码，用 `WKWebView` 加载即可，见[电子白板](/zh/rtc/whiteboard) |
| `createdAt` | `TimeInterval?` | 创建时间 |
| `updatedAt` | `TimeInterval?` | 更新时间 |

---

### UserInfo

用户信息。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `uid` | `String` | 用户 ID |
| `sid` | `String?` | 会话 ID |
| `name` | `String?` | 用户名 |
| `deviceType` | `DeviceType?` | 设备类型 |
| `deviceId` | `String?` | 设备 ID |
| `version` | `String?` | SDK 版本 |
| `network` | `String?` | 网络类型 |
| `streamTracks` | `[TrackInfo]?` | 当前用户已发布轨道 |
| `props` | `[String: AnyCodable]?` | 用户自定义属性 |

---

### TrackInfo

轨道描述信息。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 轨道 ID |
| `desc` | `String` | 轨道描述，如 `mic`、`screen`、`camera_big` |
| `kind` | `TrackKind` | `audio` 或 `video` |
| `codec` | `Codec?` | 编解码器 |
| `width` / `height` | `Int?` | 视频宽高 |
| `fps` | `Int?` | 帧率 |
| `angle` | `Int?` | 视频角度 |
| `maxBitrate` | `Int?` | 最大码率 |
| `sampleRate` | `Int?` | 音频采样率 |
| `channels` | `Int?` | 声道数 |
| `props` | `[String: String]?` | 自定义属性 |
| `simulcasts` | `[SimulcastInfo]?` | 联播编码层信息 |

---

### Codec

编解码器枚举。

| 枚举值 | 说明 |
| --- | --- |
| `h264` | H.264 视频编码 |
| `h265` | H.265 视频编码 |
| `vp8` | VP8 视频编码 |
| `vp9` | VP9 视频编码 |
| `av1` | AV1 视频编码 |
| `aac` | AAC 音频编码 |
| `opus` | Opus 音频编码 |

---

### VideoRotation

视频帧旋转方向，用于 `pushFrame(_:rotation:timestampNs:)` 与 `VideoFrame`。

| 枚举值 | 原始值 | 说明 |
| --- | --- | --- |
| `_0` | `0` | 不旋转（默认） |
| `_90` | `90` | 顺时针 90 度 |
| `_180` | `180` | 180 度 |
| `_270` | `270` | 顺时针 270 度 |

原始值就是角度，与 Android 端 `inputData` 的 `rotation` 参数同一口径。

---

### StreamVendor

流媒体引擎供应商。

| 枚举值 | 原始值 | 说明 |
| --- | --- | --- |
| `seastart` | `"seastart"` | SeaStart 自研 SFU 引擎 |
| `wangsuCDN` | `"wangsucdn"` | 网宿 CDN 引擎 |

SDK 会根据 Token / Join 响应中的 `stream_vendor` 自动选择对应引擎。

---

### ConnectionState

| 枚举值 | 说明 |
| --- | --- |
| `disconnected` | 初始状态或未连接 |
| `connected` | 已连接 |
| `reconnecting` | 重连中 |
| `left` | 已离开 |

### DisconnectReason

| 枚举值 | 原始值 | 说明 |
| --- | --- | --- |
| `error` | `-1` | 错误导致断开 |
| `self` | `1` | 自己主动离开 |
| `kicked` | `2` | 被踢出 |
| `replaced` | `3` | 同 UID 其他端替换登录 |
| `timeout` | `4` | 超时断开 |
| `destroyed` | `5` | 频道被销毁 |

---

### 预设类型

#### MicPreset

常用预设：

+ `.speech`
+ `.music`
+ `.musicStereo`
+ `.musicHighQuality`
+ `.musicHighQualityStereo`

#### CameraPreset

常用预设：

+ `.h180p`
+ `.h360p`
+ `.h720p`
+ `.h1080p`

#### ScreenPreset

常用预设：

+ `.h720p`
+ `.h1080p`

#### ScreenAudioPreset

常用预设：

+ `.default`

这些预设本质上都是“采集参数 + 发布参数”的组合体。也就是说，预设不是语法糖，而是把一组合理默认值打包成一个对象，减少业务层重复配置。

---

### ScreenCaptureMode

iOS 屏幕采集方式，传给 `createLocalScreenTrack(mode:)`。macOS 忽略此项（始终走 `ScreenCaptureKit`）。

| 取值 | 说明 |
| --- | --- |
| `.inApp` | 默认值。应用内采集，零额外集成，但**只能采到本 App 的画面** |
| `.broadcast(appGroup: String)` | 全屏采集，能采整个系统屏幕；需要集成 Broadcast Upload Extension 与 App Group |

```swift
let track = srtc.createLocalScreenTrack(
    preset: .h720p,
    mode: .broadcast(appGroup: "group.your.app.group")
)
```

集成步骤见[屏幕共享](/zh/rtc/swift/advanced/screen-sharing)。

---

### DeviceInfo

设备管理器返回的统一设备结构。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `deviceId` | `String` | 设备唯一标识 |
| `name` | `String` | 设备名称 |
| `kind` | `DeviceInfo.DeviceKind` | 设备类型 |
| `isDefault` | `Bool` | 是否为默认设备 |

`DeviceKind` 可选值：

+ `audioInput`
+ `audioOutput`
+ `videoInput`

<Note>
iOS 上 `getDevices(kind: .audioOutput)` 返回空数组——系统不暴露输出设备枚举。
控制输出走向请用下面的音频路由类型，见[音频路由](/zh/rtc/swift/advanced/audio-routing)。
</Note>

---

### AudioRoute

**iOS 专有。** 当前音频输出路由，**只读上报用**，五态。

| 取值 | 说明 |
| --- | --- |
| `speaker` | 内置扬声器（免提） |
| `receiver` | 内置听筒 |
| `bluetooth` | 蓝牙耳机 |
| `headset` | 有线耳机（3.5mm / Lightning / USB） |
| `unknown` | 其他输出（AirPlay、CarPlay、HDMI 等） |

辅助属性：

| 成员 | 类型 | 说明 |
| --- | --- | --- |
| `displayName` | `String` | 路由名称，可直接用于 UI；跟随系统语言，中文系统返回中文，其余返回英文（1.5.1 起，此前恒为中文） |
| `isBuiltIn` | `Bool` | 是否内置路由（扬声器 / 听筒） |
| `isExternal` | `Bool` | 是否外接路由（蓝牙 / 有线） |

---

### AudioRouteTarget

**iOS 专有。** 可**主动切换**的路由目标，只有两态。

| 取值 | 说明 |
| --- | --- |
| `speaker` | 扬声器（免提） |
| `earpiece` | 听筒 |

与 `AudioRoute` 刻意分开：iOS 不提供切换到指定蓝牙 / 有线设备的能力，外设由系统接管，
SDK 只能控制「内置扬声器还是听筒」。`asRoute` 可映射回 `AudioRoute`（`.earpiece` → `.receiver`）。

---

### AudioRouteInfo

**iOS 专有。** 系统音频端口快照，**诊断 / 展示用**，不是可选择的列表。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 端口 UID；扬声器为固定值 `"speaker"` |
| `route` | `AudioRoute` | 该端口对应的语义路由 |
| `name` | `String` | 端口名称，如 "AirPods Pro" |
| `isActive` | `Bool` | 是否为当前生效路由 |

---

### AudioCallState

**iOS 专有。** 系统通话状态，来自 CallKit。SDK 用它决定音频中断后何时可以恢复。

| 取值 | 说明 |
| --- | --- |
| `dialing` | 去电拨号中 |
| `incoming` | 来电响铃中 |
| `connected` | 通话已接通 |
| `disconnected` | 无通话 / 通话已结束 |
| `unknown` | 未知 |

---

### ConnectionQuality

连接质量等级，从服务端下发的报告里解出。

| 取值 | 说明 |
| --- | --- |
| `unknown` | 初始占位，尚无报告 |
| `excellent` | 优秀 |
| `good` | 良好 |
| `poor` | 较差 |
| `lost` | 已丢失 |

「较差」比较的顺序是 `unknown` < `excellent` < `good` < `poor` < `lost`。

---

### QualitySample

单方向的质量数值快照，信号塔 / 网络面板可以直接读这些字段渲染。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `level` | `ConnectionQuality` | 服务端给出的等级 |
| `score` | `Int` | 0~100，越大越好 |
| `mos` | `Double` | 1.0~4.5，越大越好 |
| `loss` | `Double` | 丢包率，0~1 的**比例**（不是百分数） |
| `rtt` | `Double` | 往返时延，毫秒 |
| `jitter` | `Double` | 抖动，毫秒 |
| `packets` | `Int` | 本轮统计参与计算的包数 |
| `bitrate` | `Int` | 平均码率，kbps |
| `bytes` | `Int` | 本窗口字节数 |

---

### QualityReport

一次完整的质量报告，服务端每次下发都会抛一份。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `ts` | `Int64` | 服务端生成报告时的 Unix 毫秒时间戳 |
| `pub` | `QualitySample` | 上行（客户端到 SFU） |
| `sub` | `QualitySample` | 下行（SFU 到客户端） |

---

### QualityEvaluation

简化的等级评估快照，`getConnectionQuality()` 与跳档事件用它。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `uplink` | `ConnectionQuality` | 上行等级 |
| `downlink` | `ConnectionQuality` | 下行等级 |
| `overall` | `ConnectionQuality` | 取上下行**较差**的一档 |
| `mos` | `Double` | 取上下行较小值，反映用户感知最弱的一侧 |
| `timestamp` | `Int64` | 对应报告的 `ts`（网宿频道为本地采样时刻） |

网宿（CDN）频道 1.25.0 起也有这份评估，由本地采样换算，口径见 [通话质量 › 网宿频道的连接质量](/zh/rtc/swift/advanced/call-quality#网宿频道的连接质量)。

---

### LocalQualitySnapshot

本地网络质量的一轮采样（1.9.0 起），由 `didUpdateLocalQuality` 抛出、`Channel.getLocalQuality()` 读取。SDK 在本端按 WebRTC 统计计算，SeaStart / 网宿两种引擎都有。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `timestamp` | `Int64` | 采样完成时的 Unix 毫秒时间戳 |
| `uplink` | `LocalDirectionQuality` | 上行（本端发布） |
| `downlink` | `LocalDirectionQuality` | 下行（本端订阅） |
| `overall` | `LocalQualityLevel` | 上下行较差的一档；一侧为 `unknown` 时取另一侧，两侧都没有才是 `unknown` |
| `rttMs` | `Double?` | 上下行往返时延中可得的较大值，毫秒 |
| `lossRate` | `Double?` | 上下行丢包率中可得的较大值，0~1 的**比例** |

#### LocalDirectionQuality

单方向的本地质量。数值不可得时为 `nil`，不会用 0 冒充实测值。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `level` | `LocalQualityLevel` | 方向内各连接的最差档 |
| `rttMs` | `Double?` | 往返时延，毫秒，方向内取最大 |
| `lossRate` | `Double?` | 本轮采样窗口的丢包率，0~1，方向内取单轨最大 |
| `jitterMs` | `Double?` | 抖动，毫秒，方向内取最大 |
| `availableBitrateKbps` | `Double?` | 可用带宽估计，kbps（1.20.0 起）。上行可直接和当前要发的码率比较；下行一般拿不到，多为 `nil` |

#### LocalQualityLevel

| 值 | 含义 |
| --- | --- |
| `unknown` | 没有可靠判定：该方向没有已连通的连接（例如没发布任何轨道），或这一轮拿不到数值 |
| `excellent` | 往返时延 < 100ms 且丢包 < 2% |
| `good` | 往返时延 < 200ms 且丢包 < 5% |
| `poor` | 往返时延 < 400ms 且丢包 < 15% |
| `bad` | 往返时延 ≥ 400ms 或丢包 ≥ 15% |
| `lost` | 该方向有连接断开（ICE 失败）；主动关闭不算，记为 `unknown` |

---

### MediaStatsSnapshot

逐路收发统计（1.20.0 起），由 `didUpdateMediaStats` 抛出、`Channel.getMediaStats()` 读取，与本地网络质量同一轮采样，约每 2 秒一份。数值不可得时为 `nil`；码率按两轮之差计算，轨道刚发布 / 订阅后的第一份没有码率。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `timestamp` | `Int64` | 采样完成时的 Unix 毫秒时间戳 |
| `localVideo` | `[LocalVideoStats]` | 本端发布的视频轨 |
| `remoteVideo` | `[RemoteVideoStats]` | 已订阅的远端视频轨 |

#### LocalVideoStats / LocalVideoLayerStats

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `trackId` / `desc` | `String` | 轨道 ID 与描述 |
| `layers` | `[LocalVideoLayerStats]` | 各层统计，按层号升序 |
| `layers[].layer` | `Int` | 0 = 主层（大流），1、2… = 联播副层，与 `VideoLayerEncoding.layer` 一致 |
| `layers[].width` / `height` | `Int?` | 实际编码分辨率 |
| `layers[].framesPerSecond` | `Double?` | 实际发送帧率 |
| `layers[].bitrateKbps` | `Double?` | 实际发送码率，kbps |
| `layers[].targetBitrateKbps` | `Double?` | 带宽估计分给这一层的目标码率，kbps |
| `layers[].lossRate` | `Double?` | 接入点回报的丢包率，0~1 |
| `layers[].qualityLimitationReason` | `QualityLimitationReason?` | 编码受限原因：`none` / `cpu` / `bandwidth` / `other` |
| `layers[].isActive` | `Bool?` | 这一层是否在发送 |

#### RemoteVideoStats

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `uid` / `trackId` / `desc` | `String` | 发布者、订阅时的轨道 ID 与描述 |
| `hitTrackId` | `String?` | 当前实际命中的层（SeaStart；网宿 1.25.0 起也有）；等于 `trackId` 表示命中主层 |
| `width` / `height` | `Int?` | 解码分辨率 |
| `framesPerSecond` | `Double?` | 解码帧率 |
| `bitrateKbps` | `Double?` | 接收码率，kbps |
| `lossRate` | `Double?` | 本轮窗口丢包率，0~1 |
| `jitterMs` | `Double?` | 抖动，毫秒 |

---

### VideoLayerEncoding

`Channel.updateVideoEncoding(_:layers:degradationPreference:)` 的一层参数（1.20.0 起）。只改不为 `nil` 的字段。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `layer` | `Int` | 0 = 主层（大流），1、2… = 发布选项 `simulcasts` 的副层 |
| `maxBitrate` / `minBitrate` | `Int?` | 码率上限 / 下限，bps |
| `maxFramerate` | `Int?` | 最大帧率 |
| `width` | `Int?` | 目标宽度，按实际采集宽度等比换算，高度随之缩放；不会放大 |
| `scaleResolutionDownBy` | `Double?` | 相对采集分辨率的缩小倍数，≥ 1.0；与 `width` 同时给时以它为准 |
| `active` | `Bool?` | 是否发送这一层；`false` 停发 |

---

### ConnectionQualityChange

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `evaluation` | `QualityEvaluation` | 跳档后的评估 |
| `previous` | `ConnectionQuality` | 跳档前的等级，首次跳档时为 `unknown` |

---

### ActiveSpeakerInfo / ActiveSpeakersSnapshot

| 类型 | 字段 |
| --- | --- |
| `ActiveSpeakerInfo` | `uid`、`trackId`、`level`（0~1 线性音量，按 1/8 分档）、`isLocal`（是否为自己，1.6.0 起） |
| `ActiveSpeakersSnapshot` | `ts`、`speakers: [ActiveSpeakerInfo]` |
| `ActiveSpeakerOptions` | `includeLocal`（默认 `true`）、`interval`（秒，默认 0.5）、`silenceThreshold`（默认 0.01），1.6.0 起 |

`speakers` 是**全量列表**，SDK 已合并服务端的增量协议并按 `level` 降序排好，无人说话时为空数组。自 1.6.0 起自己也在其中（`isLocal == true`），与远端同一量纲。

---

### LayerSwitchedInfo

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `subKey` | `String` | 订阅键，形如 `发布者uid:trackId` |
| `fromTrackId` | `String?` | 切换前的层 |
| `toTrackId` | `String` | 切换后的层 |
| `reason` | `String` | 服务端给出的原因，如 `bwe_down`、`bwe_up`、`track_ended`；客户端主动切层为 `client` |
| `latencyMs` | `Int` | 从发起切层到真正切到目标层的耗时，毫秒 |

以上质量相关类型的用法见 [通话质量与活跃说话人](/zh/rtc/swift/advanced/call-quality)。

---

### ReceiveStreamStatus

某一路远端视频的收流状态变更载荷，由 `channel(_:didChangeReceiveStreamStatus:)` 回调带出。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `uid` | `String` | 发流成员标识 |
| `trackId` | `String` | 轨道标识 |
| `trackDesc` | `String` | 轨道描述（`camera` / `screen` 等，对应 `TrackInfo.desc`） |
| `timedOut` | `Bool` | `true` 接收已超时，`false` 接收已恢复 |

**按轨道判定**，只看这一路有没有在出帧，与整条链路的质量档位无关——不要用 `ConnectionQualityChange` 代替，详见[事件参考](/zh/rtc/swift/events)。

<Note>
对应老 `RTCEngineKit` 的 `engineChannel:onReceiveStreamStatusChange:trackId:status:`，`timedOut` 与老版 `status` 的真假值一致（`true` 为超时），迁移时不需要取反。
</Note>

---

### AudioProcessingConstraints

采集处理器对 WebRTC 自带 3A 的要求，1.8.0 起提供，与 Web SDK 的同名类型含义一致。处理器遵循 `AudioProcessingDeclaring` 协议（只有一个只读属性 `audioProcessing: AudioProcessingConstraints`）后，设为 `SRTCEngine.audioCaptureProcessor` 时生效。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `noiseSuppression` | `Bool?` | 降噪 |
| `echoCancellation` | `Bool?` | 回声消除 |
| `autoGainControl` | `Bool?` | 自动增益 |

取值 `false` 表示要求关闭；`true` 或 `nil` 表示不干预，沿用 SDK 默认配置。只作用于 WebRTC 的软件处理，iOS / macOS 系统自带的语音处理不受影响。用法见 [AI 降噪](/zh/rtc/swift/advanced/deepfilternet#自定义处理器声明-3a-要求)。

---

### AudioProcessorChain

把多个采集处理器按顺序串成一个，1.15.0 起提供，用于同时挂 AI 降噪与变声等。赋给 `SRTCEngine.audioCaptureProcessor` 使用。

| 成员 | 说明 |
| --- | --- |
| `init(_ processors: [AudioProcessor])` | 按处理顺序传入处理器，降噪放前、变声放最后 |
| `processors: [AudioProcessor]` | 链上的处理器，只读；要换组合就新建一条链重新挂 |

SDK 对链是弱引用，业务要持有链；链会持有里面的处理器。任一处理器声明关闭某项 3A，整条链就关闭该项。用法见 [变声](/zh/rtc/swift/advanced/voice-changer#与-ai-降噪串联)。

---

### NetworkCheckResult

会前网络检测的结果（1.10.0 起），由 [`networkCheck`](/zh/rtc/swift/api-reference/SRTCEngine#会前网络检测) 返回。本节各类型均 `Codable`，`JSONEncoder` 编码后的字段名与其它端一致，可直接上报或打日志。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `status` | `NetworkCheckStatus` | 总体结论：有一项 `fail` 即 `fail`；无 `fail` 但有 `warning` 即 `warning`；否则 `ok` |
| `items` | `[NetworkCheckItem]` | 固定 5 项，顺序固定为 `permission` / `connectivity` / `mtu` / `dns` / `server` |
| `costMs` | `Int` | 总耗时，毫秒 |

另有方法 `item(_ id: NetworkCheckItemId) -> NetworkCheckItem?` 按 id 取某一项。

#### NetworkCheckItem

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `NetworkCheckItemId` | 检测项 |
| `status` | `NetworkCheckItemStatus` | 本项结果 |
| `reason` | `String` | 机器可读的原因码，`pass` 时为空串，取值见下表 |
| `message` | `String` | 给人看的中文说明，App 可直接显示 |
| `costMs` | `Int` | 本项耗时，毫秒 |
| `data` | `NetworkCheckData` | 本项测量值 |

#### NetworkCheckItemId

| 值 | 检测内容 | 失败 / 告警时的 `reason` |
| --- | --- | --- |
| `permission` | iOS：蜂窝数据权限，仅当前走蜂窝网络时才判失败；macOS 无此概念，恒为 `pass` | `cellular_restricted` |
| `connectivity` | 系统网络连接状态 | `offline` |
| `mtu` | 向媒体服务器发不分片探测包（1200 / 1300 / 1400 / 1472 字节），取能回显的最大档 | `mtu_too_small`、`udp_blocked`；系统不支持设置不分片时为 `unsupported`（`df_not_supported`） |
| `dns` | 解析接口、信令、媒体服务器的域名（IP 地址跳过） | `dns_failed` |
| `server` | 接口（`api`）、信令（`signal`）、媒体（`media`）三个子检查 | `api_unreachable`、`signal_unreachable`、`udp_blocked`、`media_unavailable` |

流媒体供应商不是 SeaStart 时，`mtu` 与媒体检测记 `skipped`（`vendor_not_supported`）；拿不到服务端信息（服务端未升级）时，`mtu` 与信令、媒体检测记 `skipped`（`server_info_unavailable`）。

#### NetworkCheckStatus / NetworkCheckItemStatus

| 类型 | 取值 |
| --- | --- |
| `NetworkCheckStatus` | `ok`、`warning`、`fail` |
| `NetworkCheckItemStatus` | `pass`（通过）、`warning`（有隐患但不影响使用）、`fail`（失败）、`skipped`（无需检测）、`unsupported`（当前平台不支持） |

#### NetworkCheckData

各项只填自己的字段，其余为 `nil`，编码时省略。

| 字段 | 类型 | 所属项 | 说明 |
| --- | --- | --- | --- |
| `netType` | `String?` | `connectivity` | `"wifi"` / `"cellular"` / `"ethernet"` / `"unknown"` |
| `maxSize` | `Int?` | `mtu` | 能回显的最大档位，字节；一档都不通时为 `nil` |
| `hosts` | `[NetworkCheckHost]?` | `dns` | 各域名的解析结果：`host`（域名）、`ips`（解析到的 IP，失败为空）、`costMs`（耗时） |
| `api` | `NetworkCheckSubCheck?` | `server` | 接口服务是否可达 |
| `signal` | `NetworkCheckSubCheck?` | `server` | 信令服务是否连得上（TCP/TLS，不通再试 WebSocket） |
| `media` | `NetworkCheckSubCheck?` | `server` | 媒体服务器 UDP 是否有应答 |

#### NetworkCheckSubCheck

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `ok` | `Bool` | 是否连通（即 `status == .pass`） |
| `status` | `NetworkCheckItemStatus` | 子检查状态；`skipped` / `unsupported` 时 `ok` 为 `false`，但不算失败 |
| `reason` | `String` | 原因码，`pass` 时为空串 |
| `rttMs` | `Int` | 耗时，毫秒；未执行时为 0 |
| `via` | `String?` | 仅 `signal`：实际连通（或最后尝试）的方式，`"tcp"` 或 `"ws"` |
| `httpStatus` | `Int?` | 仅 `api` 失败时：HTTP 状态码 |
| `code` | `Int?` | 仅 `api` 失败时：服务端返回的业务错误码（如应用不存在 / 已停用） |
