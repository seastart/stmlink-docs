---
title: "通话质量与活跃说话人"
description: "读取网络质量数值与等级、做「网络不佳」提示与主动降级、渲染说话人高亮，以及大小流主动切层"
---

### 概述

SFU 会周期性下发一组控制面消息，SDK 把它们转成四个 `ChannelDelegate` 事件：

| 事件 | 内容 | 典型用途 |
| --- | --- | --- |
| `didReceiveQualityReport` | 上下行的原始数值（丢包、RTT、抖动、码率、MOS） | 信号塔图标、诊断面板 |
| `didChangeConnectionQuality` | 质量**等级跳档** | 「当前网络不佳」提示、主动降级 |
| `didChangeActiveSpeakers` | 活跃说话人全量快照 | 说话人高亮、语音激励布局 |
| `didSwitchLayer` | 大小流切层结果 | 排查画质突变 |

另有一个**两种引擎都有**的 `didUpdateLocalQuality`（1.9.0 起），由 SDK 在本端计算，见下方 [本地网络质量](#本地网络质量)。

<Note>
`didReceiveQualityReport` **仅 SeaStart（SFU）引擎有**：它走订阅 PeerConnection 上的信令 DataChannel，网宿（CDN）引擎没有这条通道。其余事件网宿频道也有，由 SDK 在本端产生：

+ `didChangeConnectionQuality` / `getConnectionQuality()`（1.25.0 起）：按本地质量采样换算，口径见 [网宿频道的连接质量](#网宿频道的连接质量)；
+ `didSwitchLayer`（1.25.0 起）：只在主动 `switchLayer` 完成时触发（网宿没有服务端自动降层），见 [大小流切层](#大小流主动切层)；
+ `didChangeActiveSpeakers`：SDK 本地计算远端说话人，只覆盖已订阅的音频。

用 `Channel.streamVendor` 判断当前引擎，见 [类型定义](/zh/rtc/swift/types#streamvendor)。
</Note>

所有回调都有默认空实现，只实现关心的即可。注册方式与其他频道事件一致：

```swift
channel.delegates.add(delegate: self)
```

---

### 网络质量：两条轨，别混用

质量走**双轨**设计，因为两类需求的触发频率差了一个量级：

+ `didReceiveQualityReport` —— **每次服务端上报都触发**，是原始数值流
+ `didChangeConnectionQuality` —— **只在等级跳档时触发**，是断言

```swift
extension CallController: ChannelDelegate {

    // 数值流：驱动信号塔、诊断面板
    func channel(_ channel: Channel, didReceiveQualityReport report: QualityReport) {
        signalBars.update(
            level: report.sub.level,          // 下行等级，用户"看/听得好不好"
            rtt: report.sub.rtt,
            loss: report.sub.loss
        )
    }

    // 跳档：驱动提示与降级
    func channel(_ channel: Channel, didChangeConnectionQuality change: ConnectionQualityChange) {
        switch change.evaluation.overall {
        case .poor, .lost:
            showToast("当前网络不佳")
            // 主动降级：切到小流（见下方「大小流」），或退订不在视野内的远端视频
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
**不要用 `didReceiveQualityReport` 去驱动 Toast 或降级决策。** 它每个上报周期都触发，等级在两档之间抖动时会造成提示反复闪烁、降级来回抽风。「网络变差了」这个语义请用 `didChangeConnectionQuality`，SDK 已经在里面做了跳档判断。
</Warning>

`QualityReport` 分 `pub`（上行，客户端到 SFU）与 `sub`（下行，SFU 到客户端）两个 `QualitySample`，字段含义见 [类型定义](/zh/rtc/swift/types#qualitysample)。要点：

+ `level` 是服务端给出的等级，`score`（0~100）与 `mos`（1.0~4.5）都是越大越好
+ `loss` 是 0~1 的比例，不是百分数
+ `rtt`、`jitter` 单位是毫秒，`bitrate` 单位是 kbps
+ 排查「谁的问题」时看两侧：`pub` 差是自己上行有问题，`sub` 差是下行或对端上行的问题

`ConnectionQualityChange` 里的 `evaluation.overall` 取上下行**较差**的那一档（`unknown` < `excellent` < `good` < `poor` < `lost`），`evaluation.mos` 取上下行较小值 —— 都是按「用户感知最弱的一侧」来的。`previous` 是跳档前的等级，首次跳档时为 `.unknown`。

#### 冷启动：进页面就要显示等级

事件只在变化时来，UI 刚创建时手上没有值。用 `getConnectionQuality()` 取一次当前快照补上：

```swift
if let evaluation = channel.getConnectionQuality() {
    signalBars.update(level: evaluation.overall)
}
```

未收到过任何报告时返回 `nil`（与「收到了但等级是 `unknown`」是两件事）。

<Note>
断线重连后 SDK 会清空质量缓存（最近评估、跳档基线、说话人快照），避免恢复后 UI 上残留旧的 `poor` 等级。所以重连后 `getConnectionQuality()` 会短暂返回 `nil`，直到新报告到达 —— 这是有意的，UI 上按「暂无数据」处理即可。
</Note>

---

### 网宿频道的连接质量

1.25.0 起，网宿（CDN）频道的 `getConnectionQuality()` 与 `didChangeConnectionQuality` 也有值。网宿没有 SFU 质量报告，SDK 用 [本地网络质量](#本地网络质量) 的同一轮采样（约每 2 秒）换算，结构仍是 `QualityEvaluation`，口径与 SeaStart 不同：

| 字段 | 网宿频道的含义 |
| --- | --- |
| `uplink` / `downlink` | 本地采样的方向档位：`excellent`（RTT < 100ms 且丢包 < 2%）、`good`（< 200ms / < 5%）、`poor`（其余，本地的 `bad` 也并入 `poor`）、`lost`（连接失败）、`unknown`（该方向没有连接） |
| `overall` | 上下行较差的一档，`unknown` 不盖过另一侧 |
| `mos` | 按 RTT、抖动、丢包估算（简化 E-model，1.0~4.5），取上下行较小值；两侧都没有数据时为 0 |
| `timestamp` | 本地采样时刻（SeaStart 是 SFU 报告时刻） |

入会后第一轮采样（约 2 秒）前返回 `nil`。`didReceiveQualityReport` 网宿频道仍然没有。

### 本地网络质量

`didUpdateLocalQuality`（1.9.0 起）由 SDK 在本端按 WebRTC 统计计算，约每 2 秒一次，**SeaStart 与网宿（CDN）两种引擎都触发**。网宿频道没有服务端质量报告，信号塔、网络详情面板只能用它。

```swift
func channel(_ channel: Channel, didUpdateLocalQuality snapshot: LocalQualitySnapshot) {
    // 后台线程回调，更新 UI 先切主线程
    DispatchQueue.main.async {
        signalBars.update(level: snapshot.overall)          // 上下行较差的一档
        latencyLabel.text = snapshot.rttMs.map { "\(Int($0.rounded()))ms" } ?? "--ms"
    }
}
```

进页面时先用 `channel.getLocalQuality()` 读一次最近的采样，入会后第一轮采样（约 2 秒）完成前或离开频道后返回 `nil`。

几点说明：

+ 测的是**本端到接入点**这一段（往返时延来自 ICE 连接检测），不含对端那一侧，表达的是「我这边网络怎么样」。
+ 档位按往返时延与丢包各自定档后取较差的，阈值见 [`LocalQualityLevel`](/zh/rtc/swift/types#localqualitylevel)。
+ **没有发布、也没有订阅任何轨道时，两个方向都是 `unknown`**：此时没有媒体连接可测，不是故障。例如独自在频道里且关着麦克风和摄像头。
+ 它与 SFU 下发的 `didReceiveQualityReport` 相互独立，SeaStart 频道两者都有，数值口径不同，不要混着比。

---

### 活跃说话人

```swift
func channel(_ channel: Channel, didChangeActiveSpeakers snapshot: ActiveSpeakersSnapshot) {
    // 全量快照，已按音量降序 —— 直接覆盖，不要自己累加
    highlightedUids = Set(snapshot.speakers.map(\.uid))
    loudestUid = snapshot.speakers.first?.uid
}
```

`snapshot.speakers` 是**全量列表**，SDK 已经把服务端的增量协议（谁开始说、谁停止说）合并成完整快照并按 `level` 降序排好。所以：

+ 业务侧直接整体覆盖 UI 状态即可，**不需要**自己维护「谁还在说话」的集合
+ 无人说话时 `speakers` 是空数组，不是不发事件
+ `level` 是 0~1 的归一化线性音量，可以直接用来画音量条

每个 `ActiveSpeakerInfo` 带 `uid` 与 `trackId` —— 同一个用户可能有多条音频轨道，要精确定位到轨道时用后者。

#### 自己的音量（1.6.0 起）

快照里**也有自己**：`isLocal == true` 的那一条，`trackId` 是本端发布的音频轨。它只在已发布音频、没有静音且确实在说话时出现 —— 与对端听到的一致。服务端不会把你的音量回传给你，这一条由 SDK 在本地按服务端判定说话人的**同一算法**计算，所以与远端同一量纲（都按 1/8 分档），一个阈值即可：

```swift
let speakingLevel = 0.125   // 远端和自己共用

func channel(_ channel: Channel, didChangeActiveSpeakers snapshot: ActiveSpeakersSnapshot) {
    selfLevel = snapshot.speakers.first(where: \.isLocal)?.level ?? 0
    selfSpeaking = selfLevel >= speakingLevel
    remoteLevels = Dictionary(snapshot.speakers.filter { !$0.isLocal }.map { ($0.uid, $0.level) },
                              uniquingKeysWith: max)
}
```

本端这一条的参数用 `srtc.activeSpeakerOptions` 调：

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `includeLocal` | `true` | 是否把自己并进快照；`false` 即只含远端 |
| `interval` | `0.5` | 本端采样间隔（秒），加入频道时读取 |
| `silenceThreshold` | `0.01` | 本端静默门限（约 -40dBFS），低于它不进快照 |

<Note>
1.5.5 及以前「我」的音量要自己实现 `AudioProcessor`、挂到 `audioCaptureProcessor` 上从采集数据算。升级后删掉那套即可；不删也不冲突（SDK 的计量与你的处理器串在同一条链上，互不顶替），但自己算的那份与远端不是一个量纲。
</Note>

---

### 逐路收发统计

`didUpdateMediaStats`（1.20.0 起）与本地网络质量同一轮采样、紧随其后，约每 2 秒一次，两种引擎都有。用于视频统计浮层、弱网判定：

```swift
func channel(_ channel: Channel, didUpdateMediaStats snapshot: MediaStatsSnapshot) {
    for video in snapshot.localVideo {
        for layer in video.layers {
            // layer.layer: 0 大流 / 1 小流；qualityLimitationReason == .bandwidth 表示带宽不够
            print(video.desc, layer.layer, layer.width ?? 0, layer.framesPerSecond ?? 0,
                  layer.bitrateKbps ?? 0, layer.qualityLimitationReason?.rawValue ?? "-")
        }
    }
    for remote in snapshot.remoteVideo {
        // hitTrackId 是当前实际收到的层（SeaStart）
        print(remote.uid, remote.width ?? 0, remote.bitrateKbps ?? 0, remote.lossRate ?? 0)
    }
}
```

进页面时可先用 `channel.getMediaStats()` 读一次。上行可用带宽在 `LocalQualitySnapshot.uplink.availableBitrateKbps`，可以和各层 `bitrateKbps` 之和比较，判断「带宽是否够发当前的码率」。

---

### 发布后调整编码参数

`Channel.updateVideoEncoding(_:layers:degradationPreference:)`（1.20.0 起）在发布后按层修改编码参数，不重新协商，对端无感知。适合业务按上面的统计自己分档降级：

```swift
// 大流 720P → 540P，码率降到 800kbps
try await channel.updateVideoEncoding(cameraTrack, layers: [
    VideoLayerEncoding(layer: 0, maxBitrate: 800_000, width: 960)
])
// 网络更差：停发大流，只保留小流
try await channel.updateVideoEncoding(cameraTrack, layers: [VideoLayerEncoding(layer: 0, active: false)])
// 屏幕共享改为流畅优先（降分辨率保帧率），并设码率下限
try await channel.updateVideoEncoding(screenTrack, layers: [
    VideoLayerEncoding(layer: 0, minBitrate: 800_000, maxFramerate: 15)
], degradationPreference: .maintainFramerate)
```

+ 只改传入层里不为 `nil` 的字段；`width` 按轨道的实际采集宽度换算，采集尚未开始时抛 `invalidState`。
+ 码率、帧率、分辨率、降级策略会被记住，重连后重新发布时沿用；`active` 与直接给的 `scaleResolutionDownBy` 不会被记住，重连后该层恢复发送，需要的话在重连成功后再调一次。
+ 层号越界或参数不合法抛 `invalidArgument`，轨道没发布抛 `trackNotPublished`，连接未就绪抛 `transportNotReady`。

发布时就确定的降级策略、码率下限写在 `VideoPublishOptions` 的 `degradationPreference`、`minBitrate` 里。

---

### 大小流：主动切层

发布端开了联播（simulcast）时，同一路视频会有多个层。默认由 SFU 按带宽自动选层，切完通过 `didSwitchLayer` 通知（`reason` 是 `bwe_down` / `bwe_up` 这类服务端原因）：

```swift
func channel(_ channel: Channel, didSwitchLayer info: LayerSwitchedInfo) {
    // info.reason 服务端原因，info.latencyMs 切层耗时
    logger.debug("切层 \(info.fromTrackId ?? "-") → \(info.toTrackId)，原因 \(info.reason)")
}
```

业务 UI 自己知道「这一路现在只显示成小窗」时，可以主动要低层，省带宽和解码开销：

```swift
try channel.switchLayer(
    pubUid: uid,
    trackId: trackId,            // 订阅时使用的稳定句柄
    targetTrackId: lowLayerId    // 想切到的目标层
)
```

主动切层完成后同样触发 `didSwitchLayer`，此时 `reason` 为 `client`。

<Warning>
SeaStart 频道：`targetTrackId` 必须在订阅时声明的候选层范围内，**SDK 不做二次校验**（避免维护一份重复状态）。传了范围外的值不会立即报错，只是服务端不会切过去。当前实际命中的是哪一层，用 `channel.getSubscribeHit(uid:trackId:)` 查。
</Warning>

**网宿（CDN）频道（1.25.0 起）**：网宿每层是一条独立的 CDN 流，没有服务端选层，切层由 SDK 完成，对业务的用法完全一样：

+ 订阅句柄 `trackId` 不变，SDK 改拉目标层那条流，**目标层出第一帧后**才换到句柄上、再退掉原层，中间不黑屏，已绑定的渲染视图不用重绑；
+ 调用立即返回，约 150ms 内连续调用只按最后一次执行；切换完成触发 `didSwitchLayer`（`reason` 为 `client`），之后 `getSubscribeHit` 返回目标层；
+ 目标层建连失败、连接断开或 10 秒内不出帧时先留在原层，退避（2、4、8…秒）重试，最多 5 次；
+ 对方取消发布了正在收的那一层时自动切回句柄本层；退订、离会时自动清理；
+ 切换期间会短暂同时拉两层，切换完成后只剩一层。

**可能抛出：**

+ `SRTCError.transportNotReady` —— SeaStart 信令通道尚未就绪（刚入会、或正在重连）
+ `SRTCError.webrtcError(_:)` —— SeaStart 信令通道发送失败（通常是缓冲区拥塞）
+ `SRTCError.invalidState(_:)` —— 网宿：这一路还没订阅
+ `SRTCError.trackNotFound(_:)` —— 网宿：`targetTrackId` 既不是句柄本身，也不在它的副层（`fallbackIds`）里
+ `SRTCError.engineNotSupported(_:)` —— 当前引擎不支持切层（1.25.0 起 SeaStart 与网宿都支持）

典型用法是「大小窗切换、分页、进后台降级」这三类场景：布局变化时主动切一次，剩下的交给 SFU 的自动策略。

---

### 相关页面

+ [事件参考](/zh/rtc/swift/events)
+ [类型定义](/zh/rtc/swift/types)
+ [静音与停止发布](/zh/rtc/swift/advanced/mute-vs-unpublish)
+ [多频道](/zh/rtc/swift/advanced/multi-channel)
