---
title: "本地录制"
description: "在 macOS 上把本端与远端画面按自定义布局合成、混入通话声音，实时录成本机 MP4 文件"
---

### 概述

`LocalCompositeRecorder` 把若干路视频按业务给的坐标画到一张画布上，混入本端与远端声音，实时写成本机 MP4 文件（H.264 + AAC）。自 1.19.0 起提供，**仅支持 macOS**。

+ 布局由业务决定：传一格就是录单人，传多格就是录合成画面，SDK 不内置宫格
+ 录制在本机完成，与服务端录制无关
+ 录制中断网、没开麦、没有远端时，时间线照常推进，网络恢复后继续写进同一个文件
+ 每 2 秒写一个分片，应用异常退出时，文件能播放到最后一个完整分片

---

### 基本用法

```swift
let recorder = srtc.createLocalCompositeRecorder()   // 业务自己持有
recorder.delegates.add(delegate: self)

try await recorder.start(LocalRecordOptions(
    fileURL: url,                       // 必须是 .mp4，所在文件夹要已存在
    width: 1280, height: 720, fps: 15,
    videoItems: [
        LocalRecordVideoItem(id: "me", track: cameraTrack,
                             rect: CGRect(x: 0, y: 0, width: 640, height: 720), label: "我"),
        LocalRecordVideoItem(id: "u1001", track: remoteVideoTrack,
                             rect: CGRect(x: 640, y: 0, width: 640, height: 720), label: "张三")
    ]
))

recorder.updateVideoItems(nextItems)    // 翻页、换布局、成员进出时整体替换，下一帧生效
recorder.audioSources = [.remote]       // 录制中可改

recorder.pause()
recorder.resume()                       // 写进同一个文件，暂停的时间段不计入时长

let result = try await recorder.stop()  // 返回时文件已写完
print(result.fileURL, result.duration, result.fileSize)
```

`state` 为当前状态：`.idle`、`.recording`、`.paused`、`.stopping`；`duration` 为已录时长（秒），不含暂停的时间段。

---

### 录制参数

`LocalRecordOptions`：

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `fileURL` | `URL` | — | 输出文件，必须是 `.mp4` 的本地路径；**同名文件会被覆盖** |
| `width` / `height` | `Int` | `1280` / `720` | 输出尺寸（像素），范围 16～4096，奇数向下取偶 |
| `fps` | `Int` | `15` | 帧率，范围 1～60 |
| `videoBitrate` | `Int?` | `nil` | 视频码率（bps）；`nil` 按尺寸和帧率估算，720p 15 帧约 1.4 Mbps，1080p 15 帧约 3.1 Mbps |
| `audioBitrate` | `Int` | `128000` | 音频码率（bps），48kHz 单声道 |
| `audioSources` | `LocalRecordAudioSources` | `.all` | 录进文件的声音，见下文 |
| `videoItems` | `[LocalRecordVideoItem]` | `[]` | 初始画面，可以为空 |
| `background` | `CGColor?` | `nil` | 画布背景色，`nil` 为 `#101216` |
| `labelBackground` | `CGColor?` | `nil` | 名牌背景色，`nil` 为半透明黑 |
| `minimumFreeDiskSpace` | `Int64` | 200 MB | 磁盘剩余空间低于它（字节）时不允许开始，录制中低于它会自动停止并保存已录部分 |

`LocalRecordVideoItem`（一格画面）：

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `id` | `String` | — | 业务维护的稳定标识 |
| `track` | `Track?` | — | 摄像头、屏幕共享、自定义视频轨，或远端视频轨；`nil` 为空格 |
| `rect` | `CGRect` | — | 在画布上的位置，单位为输出像素，原点在左上角 |
| `fit` | `LocalRecordVideoFit` | `.contain` | `.contain` 保留完整画面，`.cover` 填满并裁剪 |
| `label` | `String?` | `nil` | 左下角的名牌 |
| `placeholder` | `CGImage?` | `nil` | 没有画面时居中显示的图，如头像 |
| `background` | `CGColor?` | `nil` | 这一格的背景色，`nil` 为 `#1A1C22` |

轨道重连、重新订阅后会自动恢复画面，不用重设。摄像头关闭、轨道被取消订阅、还没收到第一帧时画占位图。远端轨道要先订阅才有画面。

---

### 录哪些声音

| 取值 | 内容 |
| --- | --- |
| `.local` | 本端发出去的声音：麦克风，以及已发布的共享电脑声音、自定义音频。闭麦时录到的是静音 |
| `.remote` | 全部远端声音，已混合，不能按人选择 |
| `.all` | 以上两路，默认值 |

不经过 SDK 播放的声音录不到，例如应用内网页视频、应用自己的播放器。

---

### 事件

实现 `LocalCompositeRecorderDelegate`，回调在主线程：

```swift
// 状态变化
func localRecorder(_ recorder: LocalCompositeRecorder, didChangeState state: LocalRecordState) {}

// 正常结束，文件已写完
func localRecorder(_ recorder: LocalCompositeRecorder, didFinish result: LocalRecordResult) {}

// 录制中途出错而停止。已录部分有文件时 result 非空
func localRecorder(_ recorder: LocalCompositeRecorder, didFail error: SRTCError, result: LocalRecordResult?) {}
```

磁盘空间不足、写入失败时 SDK 会自动停止，只通过 `didFail` 通知，业务需要实现它来提示用户。

---

### 错误码

| 错误 | 错误码 | 场景 |
| --- | :---: | --- |
| `invalidState` | `105024` | 已在录制，或另一个录制器正在录；未在录时调用 `stop()` |
| `invalidArgument` | `105031` | 路径不是 `.mp4`、文件夹不存在、尺寸 / 帧率 / 码率不合法 |
| `recordFileCreateFailed` | `105400` | 建不出文件：没有写权限、同名文件无法替换、编码参数不被支持 |
| `recordWriteFailed` | `105401` | 录制中途或收尾时写入、编码失败 |
| `recordDiskFull` | `105402` | 磁盘空间不足 |

---

### 注意事项

+ 同一时刻只能有一个录制器在录；停止后可以再次 `start`，录到新文件
+ **离开频道不会自动停止录制**，请自行调用 `stop()`。`SRTCEngine` 释放时，还在录的会自动写完文件
+ 重新创建了轨道对象（如关闭后新建摄像头轨道）时，需要用新轨道调用 `updateVideoItems(_:)`

<Warning>
录制文件包含通话各方的画面与声音，请在征得参与者同意后再开始录制。
</Warning>
