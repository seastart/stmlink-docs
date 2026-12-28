---
title: "SRTCEngine"
description: "Swift 音视频 SDK 的主入口：加入频道、创建本地轨道、配置日志与音频处理器"
---

`SRTCEngine` 是 Swift SDK 的主入口，负责加入频道、离开频道、创建本地轨道以及配置日志和音频处理器。

---

### 初始化

#### `init()`

创建一个 SDK 实例，并完成底层 WebRTC 初始化。

```swift
let srtc = SRTCEngine()
```

---

### 属性

#### `logLevel`

设置 SDK 日志级别。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `logLevel` | `LogLevel` | 否 | 可选值包括 `debug`、`info`、`warning`、`error` |

示例：

```swift
srtc.logLevel = .debug
```

`logLevel` 只控制本地输出（Xcode 控制台 / 系统日志）。自 1.13.0 起，入会后 SDK 还会把 debug 及以上的日志上传到服务端日志中心（地址随入会 token 下发，私有化环境同样生效），运营后台可按 uid 查看，**上传不受 `logLevel` 影响**。网络不通时日志先缓存在本地，下次进入同一频道时补传。不需要上传时可关闭：

```swift
SRTCLogger.shared.uploadToLogCenter = false   // 默认 true
```

#### `language`

SDK 语言，类型 `String?`（BCP 47 语言标签，如 `"en"`、`"zh-CN"`），默认 `nil` = 跟随系统语言。自 1.5.0 起提供。

只影响请求后端时的 `Accept-Language` 头，即**后端业务错误（码 1000–99999）文案的语言**；SDK 自身的报错（`SRTCError.message`）一律英文，不随它变化。与 `logLevel` 一样是进程级全局设置，建议在 `joinChannel` / `enableIm` 之前设置。

```swift
srtc.language = "en"
```

#### `currentLanguage`

当前实际生效的语言，类型 `String`，只读：`language` 已设置则为它，否则为系统首选语言，取不到时为 `"zh"`。自 1.5.0 起提供。

错误码与处理方式见 [错误码](/zh/rtc/swift/error-codes)。

#### `trustDeployCa`

是否额外信任公司私有化部署根证书（seastart development CA）签发的服务端证书，类型 `Bool`，**静态属性**，默认 `true`。自 1.12.0 起提供。

SDK 内置这张根证书的公钥证书，开启时在系统信任的证书之外多信任它，私有化环境以 IP + 该证书部署时无需在设备上安装证书。证书链、有效期与主机名照常校验，不是忽略证书校验；使用公网正规证书的服务器不受影响。作用于入会、媒体服务器连接 / 发布 / 订阅等请求；进程级全局设置，SMeeting 也读它。不想信任时，在 `joinChannel` / `enableIm` 之前设为 `false`：

```swift
SRTCEngine.trustDeployCa = false
```

<Note>
**iOS 宿主 App 还要在 Info.plist 里加 ATS 例外。** App 默认开着 ATS（App Transport Security），系统不认识的证书会在交给 SDK 之前就被拒绝（错误 `-1200`）。为 SDK 会访问的每个私有化服务器地址加一项例外（证书仍由 SDK 校验）：

```xml
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSExceptionDomains</key>
    <dict>
        <!-- 每个服务器地址各写一项，IP 或域名都可以 -->
        <key>192.168.1.100</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
    </dict>
</dict>
```
</Note>


#### `serverUrl`

SDK 当前连接的 SRTC 服务器地址，类型 `String`，**静态属性**，只读。取最近一次加入频道所用 token 里的 `client_api`，未加入过频道时为空串。自 1.15.0 起提供。供授权插件自动取用，业务一般不需要读；需要监听变化时用 `SRTCEngine.addServerUrlObserver(_:)`，它返回取消监听的函数。

#### `audioCaptureProcessor`

麦克风采集后的音频处理器（`AudioProcessor?`），可用于变声、降噪等处理。全局只有一个，SDK 自身的本端电平计量串在它之后，两者互不影响。自 1.6.0 起不需要再用它算自己的音量，见 `activeSpeakerOptions`。

SDK 对处理器是**弱引用**，业务要自己持有实例，否则设置后会被立即释放。处理器若同时遵循 `AudioProcessingDeclaring`（1.8.0 起），设置时 SDK 按它声明的 [`AudioProcessingConstraints`](/zh/rtc/swift/types#audioprocessingconstraints) 调整 WebRTC 自带的 3A，换掉或清空时恢复。官方插件见 [AI 降噪](/zh/rtc/swift/advanced/deepfilternet)、[变声](/zh/rtc/swift/advanced/voice-changer)；要同时挂多个，用 [`AudioProcessorChain`](/zh/rtc/swift/types#audioprocessorchain) 串联（1.15.0 起）。

#### `softwareAutoGainControl`

软件自动增益开关，类型 `Bool`，默认 `false`。自 1.14.0 起提供。

苹果平台的采集默认由系统语音处理（Voice-Processing I/O）做回声消除、降噪和自动增益。打开后，SDK 在此之上再叠加 WebRTC 的软件自动增益，用于麦克风原始音量偏低（如部分耳机麦克风）导致对方听着声音小的场景。进程级全局设置，入会前后都可以设置，设置后立即作用于正在采集的麦克风；挂上或摘掉 `audioCaptureProcessor` 不会改变它。处理器声明了 `autoGainControl: false` 时以处理器为准。

```swift
srtc.softwareAutoGainControl = true
```

<Warning>
两层自动增益叠加时，说话停顿期间的环境底噪可能被一起放大。建议先在实际设备上对比开、关两种情况的听感，再决定是否默认开启。
</Warning>

#### `voiceProcessing`

回声消除、降噪、自动增益的处理方式，**静态属性**，仅 macOS，自 1.17.0 起提供。必须在创建第一个 `SRTCEngine` 之前设置，之后再改不生效。

+ `.system`（默认）：由系统语音处理完成，切换或插拔音频设备时收发声音会中断 3～6 秒
+ `.software`：由 SDK 软件处理，切换设备只中断约 0.1 秒。自带自动增益，`softwareAutoGainControl` 在此方式下不起作用

用法与注意事项见 [设备管理](/zh/rtc/swift/advanced/device-management#macos：切换设备时不中断通话)。

#### `activeSpeakerOptions`

`ActiveSpeakerOptions`，`didChangeActiveSpeakers` 快照里「自己」那一条的参数，自 1.6.0 起提供：`includeLocal`（默认 `true`）、`interval`（本端采样间隔，默认 0.5 秒，加入频道时读取）、`silenceThreshold`（默认 0.01）。详见 [通话质量与活跃说话人](/zh/rtc/swift/advanced/call-quality)。

#### `audioRenderProcessor`

远端音频播放前处理器，可用于播放侧音频增强。

#### 本地播放声音

App 自己播放的声音（课件视频、录像等）想**和通话声音走同一条播放链路**时使用，自 1.21.0 起提供。直接用 `AVPlayer` 外放时，开麦的一方麦克风会把播放声收进去再发给对端（对端听到两遍）、本地录制录不到它、iOS 上还会被通话会话压低音量；交给 SDK 播放后：

- 它是回声消除的参考信号，开麦外放时不会被麦克风回传给对端；
- 不经过 AI 降噪、变声等采集处理；
- 自动录进 macOS 本地录制（`createLocalCompositeRecorder()`）的远端声音一路；
- iOS 上与远端说话声同一音量，不被压低。

对端**听不到**这路声音（它不进发送链路），需要大家都听到的内容请各端各自本地播放。需在频道内使用；频道里还没有远端音频时，SDK 会自动拉起播放。

```swift
let source = srtc.createLocalPlaybackSource()   // 业务方持有，用完 release()
source.push(pcmBuffer)      // AVAudioPCMBuffer，任意采样率 / 声道 / 格式，可在实时音频线程调用
source.volume = 0.8         // 只影响这一路
source.isMuted = false
source.flush()              // seek、暂停后继续、换片源时清掉积压
source.release()
```

`AVPlayer` 用 `PlayerItemPlaybackTap` 直接接上，它取出播放器解码后的声音推给 `source`，并把播放器本体的输出清零（声音只从 SDK 出来）：

```swift
let tap = PlayerItemPlaybackTap(source: source)
let item = AVPlayerItem(url: url)
try await tap.attach(to: item)   // 在 play() 之前
player.replaceCurrentItem(with: item)
player.play()
// 结束：tap.detach(from: item); source.release()
```

<Note>
`PlayerItemPlaybackTap` 只支持文件类资源（mp4 / mov / m4a 等，本地或 HTTP 渐进下载）；HLS（m3u8）拿不到音轨，`attach` 抛 `noAudioTrack`，这时请回退到播放器直接出声。声音比画面晚约 40~120 毫秒（缓冲 + 设备输出），对口型要求高的场景请在业务侧补偿。播放器的 `volume` 不影响推给 SDK 的声音，调音量用 `source.volume`。
</Note>

#### 网页里的媒体声音

`WKWebView` 里 `<video>` / `<audio>` 的声音（如网页白板里播放的课件）用 `WebMediaPlaybackCapture` 接到本地播放声音，效果同上，自 1.22.0 起提供。网页媒体在 WebKit 自己的进程里播放，`PlayerItemPlaybackTap` 挂不上；`WebMediaPlaybackCapture` 往页面注入一段脚本，用 Web Audio 接管每个媒体元素的声音（元素本身不再直接出声），按 10 毫秒一块交给 SDK，每个媒体元素一路 `LocalPlaybackSource`，播放、暂停、跳转时自动清掉积压，网页里的静音也会同步过来。

```swift
let capture = WebMediaPlaybackCapture(engine: srtc)               // SMeeting：meeting.createWebMediaPlaybackCapture()
capture.onEvent = { event in print(event) }                         // 接管 / 未接管 / 移除等事件，可选
capture.install(into: webView.configuration.userContentController)  // 在 load 之前
webView.load(request)

capture.isEnabled = false                       // 不在频道内时：已接管的媒体改由网页自己出声
await capture.pauseAllMedia(in: webView)        // 暂停网页里全部媒体（如来电）
capture.uninstall()                             // 不再使用时
```

`Configuration` 可调：

| 属性 | 默认 | 说明 |
| --- | --- | --- |
| `forcesAnonymousCrossOrigin` | `true` | 给没写 `crossorigin` 的跨域媒体在加载前补上 `crossOrigin = "anonymous"` |
| `mainFrameOnly` | `true` | 只在主框架注入，iframe 里的媒体也要接管时设为 `false` |
| `sampleRate` | `48000` | 网页侧采集的采样率 |
| `batchMilliseconds` | `20` | 每攒多少毫秒的声音发一次给 App，越小 CPU 越高、越大声音越晚 |

`statistics` 返回每路媒体的收块数、断档数、传递耗时、积压时长与估算的「声音晚于画面」毫秒数，用于排查。

<Warning>
**跨域媒体要求服务器回 CORS 头。** Web Audio 只能拿到同源或经 CORS 放行的媒体声音。网页没写 `crossorigin` 的跨域媒体（如对象存储的签名地址），SDK 会补上 `crossOrigin = "anonymous"`，此时媒体服务器必须返回 `Access-Control-Allow-Origin`（并放行 `range` 请求头）。服务器没配 CORS 时这个媒体会加载失败，SDK 会去掉 `crossorigin` 重新加载、改由网页自己出声，并回调 `mediaSkipped(reason: .crossOrigin)`——播放不受影响，只是回到不接管时的效果。
</Warning>

<Note>
- iOS 上 WebKit 播放网页媒体时会用独占的播放会话，**中断不混音的通话会话、麦克风随之停采**（与是否接入本功能无关）。网页里会播放媒体的 App 请在入会前设置 `AudioRouteSession.shared.mixWithOthers = true`。
- 网页的 `AudioContext` 需要能自动启动：`WKWebViewConfiguration.mediaTypesRequiringUserActionForPlayback` 设为空，否则要等用户点过网页后才开始接管，在那之前由网页自己出声。
- 声音比画面晚约 50 毫秒（iPhone 13 / iPhone XS Max 实测）；首次起播的一两秒内回声消除仍在收敛，可能有短暂回声。
- 只接管媒体元素。网页用 Web Audio 自己合成的声音、`srcObject` 为 MediaStream 的元素不接管。iOS 上网页设置媒体元素的 `volume` 本来就不生效。
</Note>

#### 音频诊断

排查回声、断续、破音、声音小等问题时使用，自 1.18.0 起提供。开始后 SDK 把三路声音按同一条时间线写成 WAV 文件，并每 10 秒往日志（`info` 级别）记录一次电平、破音、断音与网络收发情况。

```swift
try srtc.startAudioDiagnostics(directory: directory)   // 入会前后都可以调用
srtc.stopAudioDiagnostics()                            // 返回时文件已写完，可以直接打包
srtc.isAudioDiagnosticsRunning                         // 是否正在录
```

| 声道 | 内容 |
| --- | --- |
| 1 | 即将播放的远端声音，已混合所有远端 |
| 2 | 麦克风声音，在 `audioCaptureProcessor`（AI 降噪、变声）之前 |
| 3 | 发出去的声音 |

文件为 16kHz 三声道，每分钟一个，只保留最近 10 分钟（约 58 MB）。全局生效，已在录时重复调用不做任何事。目录创建失败时抛出系统文件错误。

<Warning>
录音包含通话双方的说话声，默认不录。请在征得用户同意后再开启，并在用完后及时停止、删除文件，SDK 不会删除整个目录。
</Warning>

#### `createLocalCompositeRecorder()`

创建本地录制器，把本端与远端画面按自定义布局合成、混入通话声音，录成本机 MP4 文件。仅 macOS，自 1.19.0 起提供，用法见 [本地录制](/zh/rtc/swift/advanced/local-recording)。

```swift
let recorder = srtc.createLocalCompositeRecorder()
```

#### `channels`

已加入且仍存活的频道列表（`[Channel]`），按加入先后排序。空数组表示不在任何频道中。

#### `defaultChannel`

默认频道（`Channel?`）：最早加入且仍存活的那个，它离会后顺延到下一个。无参的
`leaveChannel()` 作用于它。详见[多频道](/zh/rtc/swift/advanced/multi-channel)。

---

### 方法

#### `joinChannel(token:options:)`

加入频道并返回 `Channel` 实例。可多次调用以同时加入多个频道，各频道的发布、订阅、成员与
事件互不干扰，仅当**同一频道名**已加入（或正在加入中）时抛 `alreadyJoined`。

```swift
let channel = try await srtc.joinChannel(
    token: token,
    options: JoinOptions(autoSubscribeAudio: true)
)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `token` | `String` | 是 | Base64 编码的频道 Token |
| `options` | `JoinOptions` | 否 | 加入选项，默认 `JoinOptions()` |

**返回值：** `Channel`

**可能抛出：**

+ `SRTCError.alreadyJoined`
+ `SRTCError.tokenExpired`
+ `SRTCError.tokenInvalid`
+ 其他网络、信令、流媒体连接错误

---

#### `leaveChannel()`

离开默认频道（最早加入且仍存活的那个）。

```swift
await srtc.leaveChannel()
```

如果当前没有已加入的频道，调用会被安全忽略。

#### `leaveChannel(_:)`

离开指定频道，等价于 `channel.leave()`，其它频道不受影响。多频道下建议用这个版本，
避免「默认频道顺延」带来的歧义。

```swift
await srtc.leaveChannel(groupChannel)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `channel` | `Channel` | 是 | 要离开的频道 |

---

#### `createLocalMicTrack(preset:)`

创建本地麦克风轨道。

```swift
let micTrack = srtc.createLocalMicTrack(preset: .music)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `preset` | `MicPreset` | 否 | 默认 `.music` |

**返回值：** `LocalMicTrack`

---

#### `createLocalCameraTrack(preset:)`

创建本地摄像头轨道。

```swift
let cameraTrack = srtc.createLocalCameraTrack(preset: .h720p)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `preset` | `CameraPreset` | 否 | 默认 `.h720p` |

**返回值：** `LocalCameraTrack`

---

#### `createLocalScreenTrack(preset:audioPreset:mode:)`

创建本地屏幕共享轨道。

```swift
let screenTrack = srtc.createLocalScreenTrack(
    preset: .h1080p,
    audioPreset: .default
)

// iOS 全屏采集（需先集成 Broadcast Upload Extension）
let fullScreen = srtc.createLocalScreenTrack(
    preset: .h720p,
    mode: .broadcast(appGroup: "group.your.app.group")
)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `preset` | `ScreenPreset` | 否 | 屏幕共享视频预设，默认 `.h1080p` |
| `audioPreset` | `ScreenAudioPreset?` | 否 | macOS 下可用于开启屏幕音频 |
| `mode` | `ScreenCaptureMode` | 否 | 仅 iOS 有效，默认 `.inApp`（应用内采集）；`.broadcast(appGroup:)` 为全屏采集，见[屏幕共享](/zh/rtc/swift/advanced/screen-sharing) |

**返回值：** `LocalScreenTrack`

<Note>
iOS 全屏采集下 `startCapture()` 成功只代表 SDK 开始监听，画面要等用户从系统 UI 发起广播后
才会传输，真正的开始 / 结束通过 `TrackDelegate.screenBroadcastDidStart` /
`screenBroadcastDidFinish(_:reason:)` 通知。
</Note>

#### `createLocalScreenTrack(source:preset:audioPreset:excludedWindowIds:excludesCurrentApplication:additionalWindowIds:)`

macOS 12.3+ 专用重载，用于指定显示器或窗口源。

```swift
let track = srtc.createLocalScreenTrack(
    source: selectedSource,
    preset: .h1080p,
    audioPreset: .default
)

// 共享整屏，同时挖掉自家正在渲染这路画面的窗口
let previewWindowIds = NSApplication.shared.windows
    .filter { $0.isVisible && $0.identifier?.rawValue == "meeting-room" }
    .map { UInt32($0.windowNumber) }
let shared = srtc.createLocalScreenTrack(
    source: display,
    excludedWindowIds: previewWindowIds
)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `source` | `ScreenCaptureSource?` | 否 | `DisplaySource` 或 `WindowSource`，为空时默认主显示器 |
| `preset` | `ScreenPreset` | 否 | 默认 `.h1080p` |
| `audioPreset` | `ScreenAudioPreset?` | 否 | 是否采集系统音频 |
| `excludedWindowIds` | `[UInt32]` | 否 | 整屏共享时要挖掉的自家窗口，取值 `UInt32(NSWindow.windowNumber)`；采集单个窗口时无意义。默认 `[]` |
| `excludesCurrentApplication` | `Bool` | 否 | 置 `true` 回到「整个 App 都不共享」的旧行为，此时 `excludedWindowIds` 被忽略。默认 `false` |
| `additionalWindowIds` | `[UInt32]` | 否 | 采集单个窗口时一并采集的自家窗口（如批注覆盖层），共享中用 `LocalScreenTrack.updateAdditionalWindowIds(_:)` 增删；共享整屏时无意义。默认 `[]`，自 1.24.0 起提供 |

**返回值：** `LocalScreenTrack`

采集单个窗口时，画面按窗口实际像素等比缩放，长边不超过 `preset` 宽高中较大值（1.24.0 起）；带 `audioPreset` 时采集整机声音（排除本 App 自己的声音）。

<Warning>
自 1.4.2 起，整屏共享**默认包含本 App 自己的窗口**。凡是会渲染这路共享画面的窗口都要放进 `excludedWindowIds`，否则形成无限镜像。窗口列表在 `startCapture()` 时快照一次，之后新开的窗口一律进画面。
</Warning>

---

#### `createLocalCustomVideoTrack(desc:)`

创建自定义视频轨道，适合外部推帧场景。

```swift
let customVideoTrack = srtc.createLocalCustomVideoTrack(desc: "canvas")
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `desc` | `String` | 否 | 轨道描述，默认 `"custom"` |

**返回值：** `LocalVideoTrack`

调用后可通过 `pushFrame(...)` 注入 `CVPixelBuffer`。

---

#### 指定轨道 ID 建轨（1.5.5 起）

`createLocalCustomVideoTrack(desc:trackId:)`、`createLocalScreenTrack(preset:audioPreset:mode:trackId:)`，以及 macOS 的 `createLocalScreenTrack(source:preset:audioPreset:excludedWindowIds:excludesCurrentApplication:additionalWindowIds:trackId:)`，与同名的原接口相同，只是多一个 `trackId: String` 参数，用它作为轨道 ID，不再随机生成。

适用于「同一路画面先后换采集源」：几条轨道对象各自采集、**先后互斥**发布，但对外始终是同一个轨道 ID。网宿 CDN 的流名由轨道 ID 决定，云端录制只拉开录时的那一路流，换了 ID，录制会判定推流中断；同 ID 先取消发布再发布则不受影响。

```swift
let id = UUID().uuidString
let viewTrack = srtc.createLocalCustomVideoTrack(desc: "screen", trackId: id)
let screenTrack = srtc.createLocalScreenTrack(preset: .h1080p, trackId: id)
// viewTrack 取消发布之后再发布 screenTrack，二者不能同时发布
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `trackId` | `String` | 是 | 轨道 ID |

同一时刻只能发布同一 ID 的其中一个对象：另一个还在发布时调用 `publishLocalTrack` 会抛 `invalidState`。取消发布只对当前正在发布的那个对象生效，对已被替换的旧对象调用 `unpublishLocalTrack` 直接返回，不影响新轨道。

---

#### `createLocalCustomAudioTrack(desc:)`

创建自定义音频轨道，适合外部 PCM 输入场景。

```swift
let customAudioTrack = srtc.createLocalCustomAudioTrack(desc: "bgm")
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `desc` | `String` | 否 | 轨道描述，默认 `"custom"` |

**返回值：** `LocalAudioTrack`

调用后可通过 `pushAudioBuffer(...)` 注入 `AVAudioPCMBuffer`。

---

### 视频前处理

#### `defaultVideoProcessors`

默认视频处理器管线。在这里配一次，**此后每条新建的摄像头轨道自动带上**。

```swift
srtc.defaultVideoProcessors = [myProcessor]
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `defaultVideoProcessors` | `[VideoProcessor]` | 否 | 默认为空 |

摄像头轨道每次开摄像头都是新建的（关摄像头即销毁），只在轨道上设一次，下次开摄像头效果就没了 —— 这个属性就是为此存在。只影响**此后**新建的轨道，不追溯已存在的轨道；自定义视频轨道不受影响（那条路的帧由业务方 `pushFrame`，要不要过处理器自己决定）。

切换摄像头（`switchCamera()` / `changeDeviceId(_:)`）时，SDK 会调用管线里各处理器的 `videoSourceDidChange()`（`1.11.0` 起，协议提供默认空实现），有帧间状态的处理器可在其中清理。

---

### 虚拟背景

`1.11.0` 起 `SRTCEngine` 上**不再有虚拟背景接口**（`installVirtualBackground`、`enableVirtualBackground`、`setVirtualBackgroundBlur`、`virtualBackground` 等已删除）。虚拟背景改为可选插件 `SRTCVisionKit`，iOS 与 macOS 都可用：引入后把 `SRTCVirtualBackground.shared` 挂进上面的 `defaultVideoProcessors` 即可。

```swift
import SRTCVisionKit

let vb = SRTCVirtualBackground.shared
try vb.install()                     // 耗时百毫秒级，不要在主线程 / 采集线程调
srtc.defaultVideoProcessors = [vb]   // 未开启时零开销直通，可以一直挂着
vb.setBlur(level: 5)
try vb.setEnabled(true)
```

插件还提供人像打码 `setAnonymize(style:level:target:)` 和授权码接口 `setLicense(_:)`、`licenseStatus(_:)`（1.15.0 起）。两项可能需要购买授权，请联系 SeaStart。完整接口、调优参数与从 1.10.x 迁移的对照表见 [虚拟背景与人像打码](/zh/rtc/swift/advanced/virtual-background)。

---

### 会前网络检测

#### `networkCheck(appId:serverUrl:timeoutMs:onItem:)`

会前网络检测，1.10.0 起提供。按 `permission`（网络权限）→ `connectivity`（网络连接）→ `mtu` → `dns`（域名解析）→ `server`（接口 / 信令 / 媒体服务器）固定顺序逐项检测，每完成一项回调 `onItem`（主线程），全部完成后返回结果。**入会前调用**，不需要入会，也不需要 token 鉴权。全部正常时约 1~5 秒。

```swift
let result = try await srtc.networkCheck(appId: appId, serverUrl: clientApi) { item in
    print(item.id, item.status, item.message)
}
print(result.status)   // .ok / .warning / .fail
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `appId` | `String` | 是 | 应用 ID（与 token 里的 `app_id` 相同） |
| `serverUrl` | `String` | 是 | RTC 服务地址，即 token 里的 `client_api`（如 `https://host/client/`） |
| `timeoutMs` | `Int` | 否 | 单项超时，毫秒，默认 `3000` |
| `onItem` | `(@Sendable (NetworkCheckItem) -> Void)?` | 否 | 每完成一项回调一次，在主线程执行 |

**返回值：** [`NetworkCheckResult`](/zh/rtc/swift/types#networkcheckresult)（`async throws`）

**可能抛出：** `SRTCError.invalidArgument`（参数为空）、`.alreadyJoined`（已有检测在进行，同一时刻只允许一个）、`.cancelled`（被 `cancelNetworkCheck()` 或调用方任务取消）

<Note>
`server` 中的接口检测需要服务端支持会前网络检测；服务端未升级时该项为 `fail`（`api_unreachable`），`mtu` 与信令、媒体检测记 `skipped`，不影响其它项。
</Note>

---

#### `networkCheck(token:timeoutMs:onItem:)`

已有入会 / IM token 时的便捷写法：从 token 里取 `app_id` 与 `client_api`，其余同上。只读取地址、不用它鉴权，**过期的 token 也可以**。token 解不开时抛 `SRTCError.invalidArgument`。1.10.0 起提供。

```swift
let result = try await srtc.networkCheck(token: token)
```

---

#### `cancelNetworkCheck()`

取消正在进行的网络检测，进行中的 `networkCheck` 随即抛 `SRTCError.cancelled`；没有检测在进行时无操作。1.10.0 起提供。

---

### 相关页面

+ [核心概念](/zh/rtc/swift/key-concepts)
+ [虚拟背景](/zh/rtc/swift/advanced/virtual-background)
+ [Channel 与 Track](/zh/rtc/swift/api-reference/media-tracks)
+ [事件参考](/zh/rtc/swift/events)
