---
title: "媒体控制"
description: "SMeeting Swift SDK 媒体控制接口参考：摄像头、麦克风、屏幕共享、远端订阅与播放"
---

本页接口都挂在 `SMeetingEngine` 上。使用说明见 [媒体控制](/zh/meeting/swift/advanced/media-control) 与 [视频渲染](/zh/meeting/swift/advanced/video-rendering)。

`NativeVideoView` 是 SDK 为渲染视图定义的别名，实际类型是 SRTC 的 `SRTCVideoRenderer`。

---

### 摄像头

#### `requestOpenCamera(view:deviceId:preset:byAdmin:adminUid:publish:)`

打开摄像头：向会议申请 → 开始采集 → 发布。`publish: false` 时只采集预览，用于设备检测、设置页预览。

```swift
let track = try await meeting.requestOpenCamera()

// 只预览，不推给其他人（会前会中都可用）
let preview = try await meeting.requestOpenCamera(view: previewView, publish: false)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView?` | 否 | 本地预览视图。SwiftUI 传 `nil`，改用 `SRTCVideoView(track:)` |
| `deviceId` | `String?` | 否 | 指定摄像头，取自 `getDevices(kind: .videoInput)`；不传用默认设备 |
| `preset` | `CameraPreset` | 否 | 采集预设，默认 `.h720p` |
| `byAdmin` | `Bool` | 否 | 是否在响应主持人的开启邀请，默认 `false` |
| `adminUid` | `String?` | 否 | 发起邀请的主持人 ID，`byAdmin` 为 `true` 时必须一起传 |
| `publish` | `Bool` | 否 | 是否作为会议摄像头打开并发布，默认 `true`；`false` 只采集预览。自 1.9.0 起提供 |

**返回值：** `LocalCameraTrack`（可忽略，也可随时读 `meeting.cameraTrack`）

**可能抛出：**

+ `SMeetingError.unauthorized` —— 房间全体禁画且禁止自我解除，且你不是主持人 / 联席主持人（`publish: false` 不会抛）
+ `SMeetingError.apiError(code:message:)`
+ 采集或发布失败时的底层错误（此时 SDK 已自动回滚，无需你再调 `closeCamera()`）

已经打开时重复调用不会重复起流；如果传入了不同的 `deviceId`，会切到目标设备。

`publish: false` 的行为：

+ 不请求会控、不发布、不发摄像头状态事件，会前会中都可用；主持人关闭摄像头、全员禁画不影响只预览的轨
+ 之后再以 `publish: true` 调用会把这条轨「转正」：请求会控并发布同一条轨，不重新采集
+ 摄像头已作为会议摄像头打开时以 `publish: false` 调用，直接返回正在用的轨
+ 用 [`isCameraOpened`](/zh/meeting/swift/api-reference/SMeetingEngine#iscameraopened) 区分两种状态；关闭统一用 `closeCamera()`（只预览时不发「关闭」事件）

会前用默认 `publish: true` 打开的摄像头，入会后再调用一次会补发布。

---

#### `closeCamera()`

```swift
await meeting.closeCamera()
```

**返回值：** 无，不抛错。会取消发布、移除渲染视图、停止采集，并上报 `userCameraStateDidChange`。

---

#### `switchCamera(deviceId:)`

```swift
try await meeting.switchCamera()                     // iOS 前后摄互切
try await meeting.switchCamera(deviceId: deviceId)   // 切到指定设备
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `deviceId` | `String?` | 否 | 目标摄像头；不传时在 iOS 上做前后摄互切 |

**返回值：** 无

**可能抛出：** `SMeetingError.invalidState(_:)` —— 摄像头尚未开启（1.3.10 及以前为 `deviceError`）

---

### 麦克风

#### `requestOpenMic(deviceId:preset:byAdmin:adminUid:)`

```swift
let micTrack = try await meeting.requestOpenMic()
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `deviceId` | `String?` | 否 | 指定麦克风，取自 `getDevices(kind: .audioInput)` |
| `preset` | `MicPreset` | 否 | 采集预设，默认 `.music` |
| `byAdmin` | `Bool` | 否 | 是否在响应主持人的开启邀请，默认 `false` |
| `adminUid` | `String?` | 否 | 发起邀请的主持人 ID |

**返回值：** `LocalMicTrack`（自 1.9.0 起返回，可忽略）

**可能抛出：**

+ `SMeetingError.unauthorized` —— 房间全体静音且禁止自我解除，且你不是主持人 / 联席主持人
+ `SMeetingError.apiError(code:message:)`
+ 采集或发布失败时的底层错误（SDK 会自动回滚）

麦克风**没有** `publish: false`：苹果平台上麦克风在发布前一直处于静音、会外的录音链路要入会后才启动，所以暂不支持会外 / 只采集测麦，见 [设备检测](/zh/meeting/swift/advanced/device-check)。

---

#### `closeMic()`

```swift
await meeting.closeMic()
```

**返回值：** 无，不抛错。会取消发布、停止采集，并上报 `userMicStateDidChange`。

---

### 屏幕共享

> **1.3.5 变更**：`requestShare` 已移除 `messageOnly` 参数及对应模式。需要仅广播共享状态时，请使用 `requestShare(shareType: .whiteBoard)`；屏幕共享仍会执行正常的媒体采集与发布。旧代码中的 `messageOnly: true` 需要删除或改用白板共享。

#### `requestShare(shareType:preset:audioPreset:view:byAdmin:adminUid:)`

```swift
try await meeting.requestShare()
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `shareType` | `ShareType` | 否 | `.screen`（默认）或 `.whiteBoard` |
| `preset` | `ScreenPreset` | 否 | 采集预设，默认 `.h1080p` |
| `audioPreset` | `ScreenAudioPreset?` | 否 | 同时共享电脑声音，传 `.default` 开启，默认 `nil` 不共享声音。**仅 macOS 生效**，自 1.9.0 起提供 |
| `view` | `NativeVideoView?` | 否 | 本地预览视图 |
| `byAdmin` | `Bool` | 否 | 是否在响应主持人的开启邀请，默认 `false` |
| `adminUid` | `String?` | 否 | 发起邀请的主持人 ID |

**返回值：** 无

**可能抛出：**

+ `SMeetingError.unauthorized` —— 房间禁共享且你不是主持人 / 联席主持人
+ `SMeetingError.invalidState(_:)` —— 本端已在共享
+ `SMeetingError.apiError(code:message:)`
+ 采集失败（例如用户拒绝屏幕录制授权）时的底层错误

`shareType` 为 `.whiteBoard` 时不创建媒体流，只广播共享状态并触发 `roomShareDidStart`。

---

#### `requestShare(source:preset:audioPreset:view:byAdmin:adminUid:excludedWindowIds:excludesCurrentApplication:additionalWindowIds:)`

指定采集源的重载，**仅 macOS 12.3 及以上**。

```swift
let displays = try await ScreenCaptureSources.availableDisplays()
try await meeting.requestShare(source: displays[0])

// 整屏共享，同时挖掉会中窗口（否则同机自测时形成无限镜像）
let ids = NSApplication.shared.windows
    .filter { $0.isVisible && $0.windowNumber > 0 }
    .map { UInt32($0.windowNumber) }
try await meeting.requestShare(source: displays[0], excludedWindowIds: ids)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `source` | `ScreenCaptureSource` | 是 | `DisplaySource`（显示器）或 `WindowSource`（应用窗口） |
| `preset` | `ScreenPreset` | 否 | 采集预设，默认 `.h1080p` |
| `audioPreset` | `ScreenAudioPreset?` | 否 | 同时共享电脑声音，传 `.default` 开启，默认 `nil`。自 1.9.0 起提供 |
| `view` | `NativeVideoView?` | 否 | 本地预览视图 |
| `byAdmin` | `Bool` | 否 | 是否在响应主持人的开启邀请 |
| `adminUid` | `String?` | 否 | 发起邀请的主持人 ID |
| `excludedWindowIds` | `[UInt32]` | 否 | 整屏共享时要挖掉的自家窗口，取值 `UInt32(NSWindow.windowNumber)`；采集单个窗口时无意义。默认 `[]` |
| `excludesCurrentApplication` | `Bool` | 否 | 置 `true` 回到「整个 App 都不共享」的旧行为，此时 `excludedWindowIds` 被忽略。默认 `false` |
| `additionalWindowIds` | `[UInt32]` | 否 | 共享单个窗口时一并采集的自家窗口（如批注覆盖层），共享中用 `screenTrack?.updateAdditionalWindowIds(_:)` 增删；共享整屏时无意义。默认 `[]`，自 1.28.0 起提供 |

**返回值：** 无

**可能抛出：** 同上一个重载。

电脑声音与画面是同一条采集，随共享一起发布、随 `stopShare()` 一起停止；声音发布失败时只降级成没声音的共享，不影响画面。

<Warning>
自 1.3.2（SRTC 1.4.2）起，整屏共享**默认包含本 App 自己的窗口**。会中主窗口通常正在渲染远端画面，界面上若有共享预览、或同机双开自测，务必把这些窗口放进 `excludedWindowIds`，否则形成无限镜像。
</Warning>

---

#### `stopShare()`

```swift
await meeting.stopShare()
```

**返回值：** 无，不抛错。

---

### 视图录制

以下接口自 **1.3.4** 起可用。调用方负责将视图渲染为 `CVPixelBuffer` 并持续推帧，SDK 只负责创建和发布视频轨道，不负责截取视图或保存本地录制文件。

#### `startViewCaptureShare()`

```swift
public func startViewCaptureShare() async throws -> LocalVideoTrack
```

**参数：** 无。

**返回值：** 已发布的 `LocalVideoTrack`，轨道描述为 `screen`，降级策略为保持分辨率。重复调用返回已有轨道。

**可能抛出：**

+ `SMeetingError.notInMeeting` —— 尚未加入会议。
+ `SMeetingError.invalidState(_:)` —— 屏幕共享正在进行（已发布）。只调用过 `prepareBroadcastShare` 挂着广播监听、用户还没开播时不算，自 1.5.2 起可以正常开启视图录制（1.5.1 及以前这种情况也会抛错）。
+ 底层轨道发布错误。

该接口直接发布媒体轨道，不执行 `requestShare()` 的会议后端申请及共享状态通知流程。调用方应按自己的业务管理共享状态，并保证视图录制与屏幕共享互斥；需要切换到屏幕共享时，先停止视图录制。

#### `stopViewCaptureShare()`

```swift
public func stopViewCaptureShare() async
```

**参数：** 无。

**返回值：** 无，不抛错。尝试取消发布并清除轨道及其渲染器，不关闭或取消发布麦克风轨道。调用方同时停止推帧。

视图录制应通过此接口结束，不能用 `stopShare()` 代替。

---

### iOS 全屏共享

以下接口仅 iOS 可用，用于共享整个系统屏幕（`requestShare()` 在 iOS 上只能采到本 App 画面）。需要先集成 Broadcast Upload Extension，完整步骤见 [屏幕共享](/zh/meeting/swift/advanced/screen-sharing)。

#### `prepareBroadcastShare(appGroup:preset:)`

```swift
try await meeting.prepareBroadcastShare(appGroup: "group.your.app")
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `appGroup` | `String` | 是 | 宿主与扩展共用的 App Group ID |
| `preset` | `ScreenPreset` | 否 | 采集预设，默认 `.h1080p` |

挂起全屏采集的监听，等用户从系统 UI 发起广播。**不通知会议后端、不发布轨道** —— 此刻共享还没开始。入会后调用即可，已在监听或已在共享时幂等返回。

**返回值：** 无

**可能抛出：** 采集监听建立失败时的底层错误（如 App Group 配置不正确）。

---

#### `publishBroadcastShare(view:byAdmin:adminUid:)`

```swift
try await meeting.publishBroadcastShare()
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView?` | 否 | 本地预览视图，通常不需要 |
| `byAdmin` | `Bool` | 否 | 是否在响应主持人的开启邀请，默认 `false` |
| `adminUid` | `String?` | 否 | 发起邀请的主持人 ID |

把已经在出帧的全屏采集发布到会议（后端 + 频道）。**在收到 `shareBroadcastDidStart` 之后调用** —— 那才是用户真的开始共享的时刻。已发布时幂等返回。

**返回值：** 无

**可能抛出：**

+ `SMeetingError.invalidState(_:)` —— 尚未调用 `prepareBroadcastShare`
+ `SMeetingError.unauthorized` —— 房间禁共享且你不是主持人 / 联席主持人
+ `SMeetingError.apiError(code:message:)`

发布失败时 SDK 会自动回滚共享状态。

---

#### `stopBroadcastListening()`

```swift
await meeting.stopBroadcastListening()
```

停止监听全屏采集。正在共享中调用等同于 `stopShare()`，并且之后不会再自动重新挂上监听。`exitRoom()` 会自动调用它。

**返回值：** 无，不抛错。

---

#### `requestShare(broadcastAppGroup:preset:view:byAdmin:adminUid:)`

```swift
try await meeting.requestShare(broadcastAppGroup: "group.your.app")
```

一步到位版：建立监听的同时就对会议宣布共享。

<Warning>
用户可能根本不点系统胶囊，那时会议里会挂着一个没有画面的共享标记，需要你自己超时撤回。**会议类场景请用 `prepareBroadcastShare` + `publishBroadcastShare`**，本重载只为「不关心中间态」的简单集成保留。
</Warning>

---

#### `isShareBroadcastActive`

```swift
if meeting.isShareBroadcastActive { /* 屏幕正在出帧 */ }
```

**类型：** `Bool`（只读）

iOS 全屏共享当前是否真的在出帧。`prepareBroadcastShare` 之后本属性仍为 `false`，直到用户在系统胶囊里点了「开始直播」。应用内采集模式恒为 `false`。

---

### 远端视频

#### `subscribeRemoteVideoTrack(uid:trackDesc:)`

订阅远端视频轨道，不绑定渲染视图。

```swift
let track = try await meeting.subscribeRemoteVideoTrack(uid: uid, trackDesc: .cameraBig)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `String` | 是 | 远端成员 ID |
| `trackDesc` | `TrackDesc` | 是 | 轨道描述，例如 `.cameraBig`、`.screen` |

**返回值：** `RemoteVideoTrack`

**可能抛出：**

+ `SMeetingError.notInMeeting`
+ `SMeetingError.remoteTrackUnavailable(uid:desc:)` —— 该成员没有这一路轨道

---

#### `unsubscribeRemoteVideoTrack(uid:trackDesc:delayMs:)`

无条件取消订阅，不考虑是否还有渲染视图在用。退订会延迟 `delayMs` 后才真正执行，期间再次订阅同一路会取消这次退订、画面不断。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `String` | 是 | 远端成员 ID |
| `trackDesc` | `TrackDesc` | 是 | 轨道描述 |
| `delayMs` | `Int` | 否 | 延迟释放毫秒数，默认 2000（1.24.0 起可指定）；传 0 立即退订。视频墙翻页时旧页可传 3000 |

**返回值：** 无

**可能抛出：** `SMeetingError.notInMeeting`。轨道不存在时静默返回。

---

#### `startPlayRemoteVideo(view:uid:trackDesc:)`

订阅并把画面绑定到传入的渲染视图，适合 UIKit / AppKit。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView` | 是 | 已挂在视图层级上的渲染视图 |
| `uid` | `String` | 是 | 远端成员 ID |
| `trackDesc` | `TrackDesc` | 是 | 轨道描述 |

**返回值：** `RemoteVideoTrack`

**可能抛出：** 同 `subscribeRemoteVideoTrack(uid:trackDesc:)`

---

#### `stopPlayRemoteVideo(view:uid:trackDesc:)`

解绑渲染视图。**只有当这路轨道上已经没有任何渲染视图时**才会真正取消订阅。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView` | 是 | 要解绑的渲染视图 |
| `uid` | `String` | 是 | 远端成员 ID |
| `trackDesc` | `TrackDesc` | 是 | 轨道描述 |

**返回值：** 无

**可能抛出：** `SMeetingError.notInMeeting`

---

### 大小流与编码参数

1.24.0 起。

#### `switchRemoteVideoLayer(uid:trackDesc:to:)`

主动切换某路远端视频的接收层，不重新订阅，返回的 `RemoteVideoTrack` 不变、渲染不用重绑。订阅 `.cameraBig` 时 SDK 已把小流声明为候选层，SFU 会按带宽自动降层；业务想按界面主动决定时用它（如放大某格切大流、缩回宫格切小流）。切换完成后触发 `meeting(_:didSwitchLayer:)`，`reason` 为 `client`。调用立即返回，不等切换完成。

网宿 CDN 会议 1.30.0 起也支持：SDK 改拉目标层那条流，**目标层出第一帧后**才换上、再退掉原层，中间不黑屏；约 150ms 内连续调用只按最后一次执行；目标层建连失败或 10 秒不出帧时先留在原层、退避重试（最多 5 次）；对方取消发布了正在收的那一层时自动切回。细节见 [SRTC · 大小流切层](/zh/rtc/swift/advanced/call-quality#大小流主动切层)。

```swift
try await meeting.subscribeRemoteVideoTrack(uid: uid, trackDesc: .cameraBig)
try meeting.switchRemoteVideoLayer(uid: uid, trackDesc: .cameraBig, to: .cameraSmall)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `String` | 是 | 远端成员 ID |
| `trackDesc` | `TrackDesc` | 是 | 订阅时用的轨道描述，通常是 `.cameraBig` |
| `target` | `TrackDesc` | 是 | 要切到的层：`.cameraBig` / `.cameraSmall` |

**可能抛出：** `SMeetingError.notInMeeting`、`SMeetingError.remoteTrackUnavailable`；SeaStart 信令通道未就绪抛 `SRTCError.transportNotReady`；网宿 CDN 会议里这一路还没订阅抛 `SRTCError.invalidState`。1.29.0 及以前网宿 CDN 会议抛 `SRTCError.engineNotSupported`。

#### `getRemoteVideoSubscribeHit(uid:trackDesc:)`

返回某路已订阅远端视频当前实际收到的层（如订阅 `.cameraBig` 被降到小流时返回 `.cameraSmall`）。未订阅、SeaStart 尚未收到结果、网宿还没连上时返回 `nil`（网宿 CDN 会议 1.30.0 起支持，此前恒为 `nil`）。

#### `updateCameraEncoding(layers:degradationPreference:)`

发布后按层修改本地摄像头的编码参数，不重新协商。层号 0 = 大流、1 = 小流。参数 `VideoLayerEncoding` 与行为见 [SRTC · 发布后调整编码参数](/zh/rtc/swift/advanced/call-quality#发布后调整编码参数)。

```swift
// 弱网：大流 720P → 540P
try await meeting.updateCameraEncoding(layers: [VideoLayerEncoding(layer: 0, maxBitrate: 800_000, width: 960)])
// 再差：停发大流只保小流
try await meeting.updateCameraEncoding(layers: [VideoLayerEncoding(layer: 0, active: false)])
```

**可能抛出：** 摄像头未发布时 `SMeetingError.invalidState`，其余同 SRTC。

#### `updateScreenEncoding(layers:degradationPreference:)`

同上，作用于正在发布的共享画面（屏幕共享或视图录制共享），只有一层，层号传 0。没有在共享时抛 `SMeetingError.invalidState`。

#### `updateVideoEncoding(track:layers:degradationPreference:)`

同上，作用于任意已发布的本地视频轨，如 `publishCustomTrack(track:degradationPreference:)` 发布的轨。

#### 降级策略

打开摄像头、屏幕共享时，降级策略以预设为准：`CameraPreset` / `ScreenPreset` 的 `publishOptions.degradationPreference` 显式指定了就按它发布，没指定为 `.maintainResolution`（1.23.0 及以前一律为 `.maintainResolution`）。例如摄像头弱网时希望保帧率、降分辨率：

```swift
let preset = CameraPreset(
    captureOptions: CameraCaptureOptions(width: 1280, height: 720, frameRate: 15),
    publishOptions: VideoPublishOptions(
        desc: "camera_big", maxBitrate: 1_500_000, maxFramerate: 15,
        degradationPreference: .maintainFramerate,
        simulcasts: [CameraSimulcastPreset.smallStream]
    )
)
try await meeting.requestOpenCamera(preset: preset)
```

---

### 远端音频

进入会议时远端音频已自动订阅，以下接口用于需要精细控制的场景。

#### `subscribeRemoteAudioTrack(uid:trackDesc:)`

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `String` | 是 | 远端成员 ID |
| `trackDesc` | `TrackDesc` | 否 | 默认 `.mic` |

**返回值：** 无

**可能抛出：** `SMeetingError.notInMeeting`、`SMeetingError.remoteTrackUnavailable(uid:desc:)`（该成员没有这一路轨道）

#### `unsubscribeRemoteAudioTrack(uid:trackDesc:)`

参数同上。轨道不存在时静默返回。

#### `toggleRemoteAudioMute(_:)`

远端音频播放总开关（**扬声器开关**，决定听不听得到别人；关自己的麦克风请用 `closeMic()`），只切播放不改订阅关系。在本次会议内一直有效，之后入会的成员同样不出声（1.18.0 起；更早版本对之后订阅的远端音频不生效）。

```swift
meeting.toggleRemoteAudioMute(true)   // 静音
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `mute` | `Bool` | 是 | `true` 静音，`false` 恢复播放 |

**返回值：** 无，不抛错。

---

### 合屏画面（MCU）

合成画面由服务端合成任务（`mcuStart` 的 `McuTaskType.mix`）产出，以保留身份 `__mcu__` 发布，**不属于任何会中成员**，所以这组接口都不需要 uid。合成任务要先跑起来：任务比订阅晚开始时，在 `roomMcuTask` 报合成任务 `running` 后再订阅一次（幂等）。

#### `subscribeRemoteVideoMcu()`

订阅服务端合成画面（1.5.1 起）。SwiftUI 把返回的轨道交给 `SRTCVideoView(track:)`。

**返回值：** `RemoteVideoTrack`，重复调用返回同一轨道，也可通过 `meeting.mcuTrack` 取到。收流状态经 `didChangeReceiveStreamStatus` 上报，`uid` 为 `"__mcu__"`。

**可能抛出：** `SMeetingError.notInMeeting`

#### `unsubscribeRemoteVideoMcu()`

取消订阅服务端合成画面，没订阅过时直接返回（1.5.1 起）。

#### `startPlayRemoteVideoMcu(view:)`

订阅并播放服务端合成画面（UIKit / AppKit 便利方法，1.5.1 起），`view` 须已挂在视图层级上。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView` | 是 | 渲染视图 |

**返回值：** `RemoteVideoTrack`

**可能抛出：** `SMeetingError.notInMeeting`

#### `startPlayRemoteVideoMcu(view:uid:)`（已废弃）

1.5.1 起废弃，`uid` 不再使用，等同 `startPlayRemoteVideoMcu(view:)`。此前它按「合成画面是某个成员的摄像头轨道」去找，在当前链路下找不到，必抛 `remoteTrackUnavailable`。

#### `stopPlayRemoteVideoMcu(view:)`

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `view` | `NativeVideoView` | 是 | 之前传入的渲染视图 |

**返回值：** 无

---

### 相关页面

+ [媒体控制](/zh/meeting/swift/advanced/media-control)
+ [视频渲染](/zh/meeting/swift/advanced/video-rendering)
+ [屏幕共享](/zh/meeting/swift/advanced/screen-sharing)
