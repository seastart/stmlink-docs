---
title: "媒体控制接口"
description: "SMeetingEngine 的开麦、摄像头、屏幕共享、订阅与远端音频控制接口"
---

会议 SDK 把「后端授权 → 建轨道 → 采集 → 发布」收成一个调用，
所以这里的接口比直接用 SRTC 少很多步。

所有方法都要求**在会中**，否则抛 `notInMeeting`（`208003`）。

---

## 本地轨道

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `micTrack` | `LocalMicTrack \| undefined` | 当前麦克风轨道 |
| `cameraTrack` | `LocalCameraTrack \| undefined` | 当前摄像头轨道 |
| `screenTrack` | `LocalScreenTrack \| undefined` | 当前屏幕共享轨道 |
| `mcuTrack` | `RemoteVideoTrack \| undefined` | 当前订阅的 MCU 合流轨道 |

本地预览就是把 `cameraTrack` 交给 `SRTCVideoView`：

```typescript
if (this.meeting.cameraTrack !== undefined) {
  SRTCVideoView({ track: this.meeting.cameraTrack, trackKey: this.meeting.cameraTrack.id })
    .width('100%').height(240)
}
```

---

## 麦克风

```typescript
requestOpenMic(preset?: MicPreset, byAdmin?: boolean, adminUid?: string): Promise<LocalMicTrack>
closeMic(): Promise<void>
setMicMuted(muted: boolean): void
getLocalAudioLevel(): Promise<number | undefined>
```

| 方法 | 说明 |
| --- | --- |
| `requestOpenMic` | 申请开麦。**会被后端拒绝**（全体静音时）。没有只采集不发布的模式：`getLocalAudioLevel()` 读的是发送统计，不发布读不到 |
| `closeMic` | 关麦，销毁轨道 |
| `setMicMuted` | 通话中临时静音，**不重建轨道** |

<Note>
**`setMicMuted` 与 `closeMic` 的区别很重要：**

+ `setMicMuted(true)` —— 静音但轨道还在，对端仍看到你在会中，切回是瞬时的。
  日常的"静音/取消静音"按钮用这个。
+ `closeMic()` —— 真正关掉，轨道消失。

高频操作用 `setMicMuted`，不要每次都 `closeMic` + `requestOpenMic`。

`getLocalAudioLevel()`（1.4.0 起）读一次本端麦克风的采集电平（0~1，线性），用来画「我」的音量条 ——
1.13.0 起 `onActiveSpeakersChange` 的快照已含本端条目（`isLocal: true`，与远端同为 1/8 档口径），只做「谁在说话」不必再轮询它；1.12.x 及以前只含远端。未开麦 / 不在会中时返回 `undefined`；`setMicMuted(true)` 后归零。
每次调用是一次统计采集，**轮询别超过 10Hz**，平滑与分档由业务层做。
</Note>

`byAdmin` / `adminUid` 是给「响应主持人请求」用的：收到
`onAdminRequestOpenMic` 后询问用户，同意则带上这两个参数调用，
后端据此知道这是响应请求而非自主开麦。

---

## 摄像头

```typescript
requestOpenCamera(preset?: CameraPreset, byAdmin?: boolean, adminUid?: string, publish?: boolean): Promise<LocalCameraTrack>
closeCamera(): Promise<void>
switchCamera(cameraId?: string): void
readonly isCameraOpened: boolean
```

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `preset` | `CameraPreset` | 否 | 摄像头预设，默认 `cameraPreset720p()` |
| `byAdmin` | `boolean` | 否 | 是否响应主持人请求，默认 `false` |
| `adminUid` | `string` | 否 | 发起请求的主持人 ID（`byAdmin` 为 `true` 时必传） |
| `publish` | `boolean` | 否 | 是否作为会议摄像头打开并发布，默认 `true`；`false` 只采集预览（1.6.0 起） |

`publish = false` 时只采集、只预览（设备检测、设置页预览）：**不请求会控、不发布、不发摄像头状态事件**，会前会中都能用，
`meeting.cameraTrack` 照常有值。之后再以 `publish = true` 调用会把这条轨「转正」—— 请求会控并发布**同一条轨**，不重新采集；
摄像头已作为会议摄像头打开时以 `publish = false` 调用直接返回正在用的轨。主持人关摄像头 / 全员禁用不影响只预览的轨。
会前打开的摄像头入会后再调用 `requestOpenCamera()` 会补发布。

`isCameraOpened`（1.6.0 起）表示摄像头是否作为**会议摄像头**打开：只预览时 `cameraTrack` 有值、它为 `false`。
关预览时据此判断要不要 `closeCamera()`，避免把会中正开着的摄像头一起关掉。

`switchCamera()` 不传参数就是前后置切换，传 `deviceId` 切到指定摄像头。

预设可用 SRTC 的 `cameraPreset1080p()` / `cameraPreset720p()` /
`cameraPreset360p()` / `cameraPreset180p()`。

<Note>
摄像头没有 `setMuted` 这种"假关"—— 用户预期关摄像头就该真的关（指示灯熄灭），
所以只有 `closeCamera()`。
</Note>

### 变焦

```typescript
cameraZoomRange(): ZoomRange
setCameraZoom(ratio: number): Promise<void>
currentCameraZoom(): number
```

`currentCameraZoom()` 在摄像头未开或没设过时返回 `1`。`setCameraZoom()` 对超范围的值做夹取而不抛错；摄像头未开或设备不支持时记 warning 后返回。

<Warning>
**`cameraZoomRange()` 反映的是"现在这一刻能不能变焦"，不是设备能力。**

变焦挂在系统的 CaptureSession 上，该 session 只有在**真的有人消费视频帧**时才 active。所以摄像头刚打开、画面还没真正跑起来的那个中间态里，它返回的是 `{ min: 1, max: 1, supported: false }`。

**不要用 `supported` 决定变焦控件的显示与否**，否则控件会在这个常见中间态里莫名消失。详细实测数据见 [SRTC 轨道接口 · 变焦](/zh/rtc/harmony/api-reference/media-tracks#变焦)。
</Warning>

---

## 屏幕共享

```typescript
requestShare(shareType?: ShareType, preset?: ScreenPreset, byAdmin?: boolean, adminUid?: string, audioPreset?: ScreenAudioPreset): Promise<void>
stopShare(): Promise<void>
```

`audioPreset`（1.6.0 起）：同时共享系统声音，不传只共享画面。声音挂在同一条共享轨上，随共享一起发布、一起停止，
用 SRTC 的 `screenAudioPresetDefault()` 即可。

`ShareType` 有 `screen`（屏幕）与 `whiteBoard`（白板）两种。`stopShare()` 两种都能停（白板自 1.4.0 起，之前的版本停不掉白板）。

<Warning>
`requestShare()` 会弹**系统授权窗**，用户点同意之后才真正出帧。
方法返回只代表已发起。UI 上不要在 `await` 返回后立刻显示"正在共享"。

另外鸿蒙的屏幕采集**每次重启都要重新授权**，没有"沿用上次授权"这种待遇。
</Warning>

主持人可以强制停止别人的共享：`adminStopRoomShare()`，见
[会控接口](/zh/meeting/harmony/api-reference/admin-actions)。

---

## 视图录制

1.15.0 起（需 SRTC 1.8.0）。把 App 自己的界面（白板、课堂画面等）作为一路共享画面推出去，常用于云录制录下「学生实际看到的画面」。SDK 只负责创建和发布视频轨道，截图与推帧由调用方完成。

```typescript
startViewCaptureShare(): Promise<LocalVideoTrack>
stopViewCaptureShare(): Promise<void>
publishCustomTrack(track: LocalVideoTrack): Promise<void>
get viewCaptureTrack(): LocalVideoTrack | undefined
```

`startViewCaptureShare()` 创建并发布一条自定义视频轨道（描述为 `screen`，保清晰度），会议与云录制把它识别为共享画面；重复调用返回已有轨道。拿到轨道后持续推帧：

```typescript
const track = await meeting.startViewCaptureShare();
track.setOutputFormat(1280, 720, 5);          // 可选：输出上限
const timer = setInterval(async () => {
  const pm = await this.getUIContext().getComponentSnapshot().get('classroom');
  track.pushPixelMap(pm);
  pm.release();
}, 200);
// ……
clearInterval(timer);
await meeting.stopViewCaptureShare();         // 撤发布并释放轨道，不影响麦克风
```

**可能抛出：** 未入会 `SMeetingError.notInMeeting`；屏幕共享正在进行 `SMeetingError.invalidState`；底层不支持注入视频源 `SRTCError` `108032`。

<Note>
+ 视图录制直接发布媒体轨道，不走 `requestShare()` 的后端申请与共享状态通知；与屏幕共享由调用方保证互斥，切到屏幕共享前先 `stopViewCaptureShare()`。
+ 云录制要求调录制接口**之前**通道已经建好：先 `startViewCaptureShare()`，再开录。
+ 网宿 CDN 频道里同一房间内多次开视图录制沿用同一个轨道 ID（流名由轨道 ID 决定，云录制只拉开录时那一路流）。鸿蒙屏幕共享轨的 ID 不能指定，「屏幕共享接管视图录制」时 ID 会变，网宿上云录制会判推流中断；两者互斥使用不受影响。
+ 视图录制只能用 `stopViewCaptureShare()` 结束，不能用 `stopShare()` 代替。离会时 SDK 自动释放。
</Note>

`publishCustomTrack(track)` 发布业务自建的视频轨道（`desc` 在建轨时指定，保清晰度），不在会议中时什么都不做。推帧接口与帧格式见 SRTC 的[自定义视频轨道](/zh/rtc/harmony/advanced/custom-track)。

---

## 订阅远端视频

```typescript
subscribeRemoteVideoTrack(uid: string, trackDesc?: TrackDesc): Promise<RemoteVideoTrack>
unsubscribeRemoteVideoTrack(uid: string, trackDesc?: TrackDesc, debounceMs?: number): Promise<void>
unsubscribeRemoteVideoTrackIfNoRenderers(uid: string, trackDesc?: TrackDesc, debounceMs?: number): Promise<boolean>
getRemoteVideoTrack(uid: string, trackDesc?: TrackDesc): Track | undefined
```

`trackDesc` 选订哪一路：

| 值 | 用途 |
| --- | --- |
| `cameraBig` | 摄像头大流，**默认** |
| `cameraSmall` | 摄像头小流，宫格视图用 |
| `screen` | 屏幕共享 |

<Note>
**宫格视图用 `cameraSmall`、大窗用 `cameraBig`**，这是控制带宽最直接的手段。
20 个人的宫格全订大流会把下行打满。
</Note>

`unsubscribeRemoteVideoTrack` 的 `debounceMs` 用来抑制列表滚动导致的反复订阅/退订 ——
防抖窗口内重新订阅会取消待执行的退订，所以快速滑动是无感的。

`unsubscribeRemoteVideoTrackIfNoRenderers` 是**守卫版**：只在该轨道已经没有渲染器时
才退订，返回是否真的退了。适合"同一路画面渲染在多处"的场景。

<Warning>
守卫版在 ArkUI 的 `aboutToDisappear` 里**不可靠** —— 父组件的
`aboutToDisappear` 先于子组件执行，此时子 `SRTCVideoView` 还没摘除渲染器，
会永远判成"还有渲染器"而永不退订。详见
[视频渲染](/zh/meeting/harmony/advanced/video-rendering)。
</Warning>

---

## 订阅远端音频

```typescript
subscribeRemoteAudioTrack(uid: string, trackDesc?: TrackDesc): Promise<void>
unsubscribeRemoteAudioTrack(uid: string, trackDesc?: TrackDesc): Promise<void>
```

---

## 远端音频播放控制

```typescript
toggleRemoteAudioMute(mute: boolean): void
toggleUserAudioMute(uid: string, mute: boolean): void
isUserAudioMuted(uid: string): boolean
getMutedAudioUids(): string[]
```

<Note>
这几个只影响**本地播放**，不改变订阅关系 —— 也就是"关扬声器"而不是"退订"。
带宽照旧消耗，但切回来是瞬时的。
设置在本次会议内一直有效，之后入会的成员同样按它播放或静音（1.13.1 起；更早版本对之后订阅的音频不生效）。关自己的麦克风请用 `closeMic()`。

| 场景 | 用哪个 |
| --- | --- |
| 用户点了"扬声器关闭" | `toggleRemoteAudioMute(true)` |
| 把某人"本地静音" | `toggleUserAudioMute(uid, true)` |
| 真要省带宽 | `unsubscribeRemoteAudioTrack(uid)` |
</Note>

---

## MCU 合流

```typescript
subscribeRemoteVideoMcu(): Promise<RemoteVideoTrack>
unsubscribeRemoteVideoMcu(): Promise<void>
```

订阅服务端合成的一路画面，替代 N 路各自订阅。大型会议下这是主要方案 ——
客户端解码开销不随人数线性上升。

合成流由服务端以保留身份 `__mcu__` 发布，**不在会议成员里**，所以不传 uid（1.4.0 起）。
合成任务没开时订阅不到画面；任务比订阅晚起来的话，在 `onRoomMcuTask` 报 `running` 后再调一次。
重复调用返回同一个轨道，收流状态经 `onReceiveStreamStatusChange` 上报（`uid` 为 `__mcu__`）。

<Note>
≤1.3.0 的签名是 `subscribeRemoteVideoMcu(uid: string)`，按成员 uid 去找画面，合成流永远订阅不到。
1.4.0 保留了这个可选参数以兼容旧调用（传了被忽略），新代码不要再传。
</Note>

布局由 `adminUpdateLayout(layoutData)` 控制。

---

## 音频路由

```typescript
get defaultAudioRoute(): AudioRouteTarget
set defaultAudioRoute(target: AudioRouteTarget)
setAudioRoute(target: AudioRouteTarget): void
```

+ `defaultAudioRoute` —— **持久设置**，长期有效，外设拔出后按它回落
+ `setAudioRoute` —— **临时设置**，优先级更高

详见[音频路由](/zh/meeting/harmony/advanced/audio-routing)。

---

### 相关阅读

+ [SMeetingEngine](/zh/meeting/harmony/api-reference/SMeetingEngine)
+ [会控接口](/zh/meeting/harmony/api-reference/admin-actions)
+ [视频渲染](/zh/meeting/harmony/advanced/video-rendering)
+ [SRTC 轨道接口](/zh/rtc/harmony/api-reference/media-tracks)
