---
title: "SMeetingEngine"
description: "SMeeting Swift SDK 主入口类接口参考：初始化、登录、会议管理、进出会议、状态查询与会中用户操作"
---

`SMeetingEngine` 是 SDK 的唯一对外入口。同一个 App 内只应创建一个实例并全局持有。

本页覆盖初始化、认证、会议管理、进出会议、状态查询、会中用户操作与会议外消息。媒体相关接口见 [媒体控制](/zh/meeting/swift/api-reference/media-control)，外设见 [外设](/zh/meeting/swift/api-reference/devices)，主持人与管理接口见 [会议管理](/zh/meeting/swift/api-reference/admin-actions)。

---

### 初始化

#### `init(logLevel:)`

创建 SDK 实例。

```swift
let meeting = SMeetingEngine(logLevel: .info)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `logLevel` | `LogLevel` | 否 | 日志级别，默认 `.warning`。可选 `.verbose`、`.debug`、`.info`、`.warning`、`.error`、`.off` |

---

### 属性

#### `version`

```swift
let v = SMeetingEngine.version
```

SDK 版本号，类型 `String`，静态属性。

#### `language`

SDK 语言，类型 `String?`（如 `"en"`、`"zh-CN"`），默认 `nil` = 跟随系统语言。自 1.4.0 起提供。

与 SRTC 层的语言是同一个进程级设置：会议层和 RTC 层请求后端都带 `Accept-Language`，**后端业务错误（码 ≥ 1000）的文案**随之返回中文或英文；SDK 自身的报错（`SMeetingError.message` / `SRTCError.message`）一律英文，不受影响。建议在 `login` 之前设置，之后修改对后续请求即时生效。

```swift
meeting.language = "en"
```

#### `currentLanguage`

当前实际生效的语言，类型 `String`，只读：`language` 已设置则为它，否则为系统首选语言，取不到时为 `"zh"`。自 1.4.0 起提供。

错误码与处理方式见 [错误处理](/zh/meeting/swift/error-codes)。

#### `trustDeployCa`

是否额外信任公司私有化部署根证书（seastart development CA）签发的服务端证书，类型 `Bool`，**静态属性**，默认 `true`。自 1.17.0 起提供。

SDK 内置这张根证书的公钥证书，开启时在系统信任的证书之外多信任它，私有化环境以 IP + 该证书部署时无需在设备上安装证书。证书链、有效期与主机名照常校验，不是忽略证书校验；使用公网正规证书的服务器不受影响。与 SRTC 层的 `SRTCEngine.trustDeployCa` 是同一个进程级开关，作用于会议接口（登录、入会、文件上传下载等）与音视频请求。不想信任时，在 `login` 之前设为 `false`：

```swift
SMeetingEngine.trustDeployCa = false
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


#### `softwareAutoGainControl`

软件自动增益开关，类型 `Bool`，默认 `false`。自 1.19.0 起提供，直接读写 SRTC 层的 [`SRTCEngine.softwareAutoGainControl`](/zh/rtc/swift/api-reference/SRTCEngine#softwareautogaincontrol)。

在系统语音处理之上再叠加 WebRTC 的软件自动增益，用于麦克风原始音量偏低（如部分耳机麦克风）导致对方听着声音小的场景。入会前后都可以设置，设置后立即生效；两层自动增益叠加时停顿期间的底噪可能被放大，建议先实测对比再决定是否开启。

```swift
meeting.softwareAutoGainControl = true
```

#### `delegates`

事件委托集合，类型 `MulticastDelegate<SMeetingDelegate>`。弱引用多播，支持多个观察者。

```swift
meeting.delegates.add(delegate: self)
meeting.delegates.remove(delegate: self)
```

#### `currentUserId`

当前登录用户的 ID，类型 `String?`，未登录时为 `nil`。

#### `isInRoom`

当前是否在会议中，类型 `Bool`。

#### `cameraTrack` / `screenTrack` / `mcuTrack`

本地摄像头轨道（`LocalCameraTrack?`）、本地屏幕共享轨道（`LocalScreenTrack?`）、远端合屏轨道（`RemoteVideoTrack?`）。未开启对应能力时为 `nil`。

#### `isCameraOpened`

摄像头是否作为**会议摄像头**打开，类型 `Bool`，只读。自 1.9.0 起提供。

`requestOpenCamera(publish: false)` 只预览时 `cameraTrack` 不为 `nil`、本属性为 `false`。用它区分「预览打开的」和「会中真开着的」，决定关预览时要不要调 `closeCamera()`：

```swift
// 关闭设置页预览：只预览的才关，会议摄像头开着时不动
if !meeting.isCameraOpened {
    await meeting.closeCamera()
}
```

---

### 认证

#### `login(token:)`

登录会议 SDK。登录后才能调用其余接口。

```swift
try await meeting.login(token: token)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `token` | `String` | 是 | 业务后端签发的 meeting token |

**返回值：** 无

**可能抛出：**

+ `SMeetingError.tokenInvalid` —— token 格式无法解析
+ `SMeetingError.tokenExpired` —— token 已过期
+ `SMeetingError.apiError(code:message:)` —— 服务端拒绝登录
+ `SMeetingError.networkError(_:)`

---

#### `logout()`

退出登录。若仍在会议中会先自动退出会议，并停用会议外消息通道。

```swift
await meeting.logout()
```

**返回值：** 无，不抛错。

---

### 会议管理（会前）

以下接口只要求已登录，不要求在会议中。

#### `createRoom(_:)`

创建会议。

```swift
var req = MeetingCreateReq(title: "项目周会", meetingMode: .normal)
req.meetingType = .instant
let (roomNo, meetingId) = try await meeting.createRoom(req)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `req` | `MeetingCreateReq` | 是 | 创建参数，字段见 [类型定义](/zh/meeting/swift/types#meetingcreatereq) |

**返回值：** `(roomNo: String, meetingId: String)`

**可能抛出：** `SMeetingError.notLoggedIn`、`SMeetingError.apiError(code:message:)`

> 不显式设置 `meetingType` 时按即时会议创建。

---

#### `updateRoom(meetingId:req:)`

修改会议（会前）。

```swift
try await meeting.updateRoom(meetingId: meetingId, req: req)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `meetingId` | `String` | 是 | 要修改的会议 ID |
| `req` | `MeetingCreateReq` | 是 | 新的会议参数 |

**返回值：** 无

**可能抛出：** `SMeetingError.notLoggedIn`、`SMeetingError.apiError(code:message:)`

---

#### `cancelRoom(meetingId:)`

取消会议。

```swift
try await meeting.cancelRoom(meetingId: meetingId)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `meetingId` | `String` | 是 | 会议 ID |

**返回值：** 无

**可能抛出：** `SMeetingError.notLoggedIn`、`SMeetingError.apiError(code:message:)`

---

#### `detailRoom(meetingId:roomNo:)`

获取会议详情，两个参数二选一。

```swift
let info = try await meeting.detailRoom(roomNo: "10000001")
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `meetingId` | `String?` | 否 | 会议 ID |
| `roomNo` | `String?` | 否 | 房间号 |

**返回值：** `MeetingInfo`。详情回包不带创建时间，`createdAt` 为 `0`；1.5.0 起另带 `entryMutePolicy`、`content`（后端没给时为 `nil`），字段见 [类型定义](/zh/meeting/swift/types#meetinginfo)

**可能抛出：** `SMeetingError.notLoggedIn`、`SMeetingError.apiError(code:message:)`

---

#### `attendeeRoom(page:)`

我需要参加的会议（未开始或进行中）。

```swift
let result = try await meeting.attendeeRoom()
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `page` | `PageParam` | 否 | 分页参数，默认第 1 页每页 20 条 |

**返回值：** `PageResult<MeetingInfo>`

**可能抛出：** `SMeetingError.notLoggedIn`、`SMeetingError.apiError(code:message:)`

---

#### `attendedRoom(page:)`

历史会议。参数与返回值同 `attendeeRoom(page:)`。

---

#### `roomParticipant(meetingId:page:perPage:)`

某场会议的参会人员记录。

```swift
let result = try await meeting.roomParticipant(meetingId: meetingId)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `meetingId` | `String` | 是 | 会议 ID |
| `page` | `Int` | 否 | 页码，默认 `1` |
| `perPage` | `Int` | 否 | 每页条数，默认 `20` |

**返回值：** `PageResult<ParticipantInfo>`

**可能抛出：** `SMeetingError.notLoggedIn`、`SMeetingError.apiError(code:message:)`

---

### 进入 / 退出会议

#### `enterRoom(_:)`

进入会议。

```swift
var req = MeetingEnterReq(nickname: "张三", roomNo: "10000001")
req.password = "123456"
try await meeting.enterRoom(req)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `req` | `MeetingEnterReq` | 是 | 入会参数，`meetingId` 与 `roomNo` 二选一 |

**返回值：** 无

**可能抛出：**

+ `SMeetingError.notLoggedIn`
+ `SMeetingError.alreadyInMeeting` —— 已经在会议中，需要先 `exitRoom()`
+ `SMeetingError.apiError(code:message:)` —— 密码错误、会议不存在、被限制入会等
  + `code == SMeetingError.waitingRoomCode`（`2118`）：被转入等候室；`code == SMeetingError.enterBeforeHostCode`（`2120`）：需等待主持人入会。这两种都不是失败，应进入等待页，见 [等候室](/zh/meeting/swift/advanced/waiting-room)（常量 1.14.0 起）
+ 底层连接建立失败时抛出的错误

成功后 SDK 会自动订阅远端音频，视频按需订阅。

---

#### `exitRoom()`

退出当前会议，登录状态保留。

```swift
await meeting.exitRoom()
```

**返回值：** 无，不抛错。不在会议中时调用会被安全忽略。

---

### 状态查询

#### `getRoomInfo()`

**返回值：** `RoomInfo?`，未在会议中时为 `nil`。

#### `getWhiteBoard()`

**返回值：** `String?`，当前会议的白板地址，没有时为 `nil`。

#### `getUserInfo(_:)`

```swift
let user = try meeting.getUserInfo(uid)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `String` | 是 | 成员 ID |

**返回值：** `MeetingUserInfo`

**可能抛出：** `SMeetingError.notInMeeting`、`SMeetingError.userNotFound(_:)`（会议中没有这个成员）

#### `getUsersInfo()`

**返回值：** `[String: MeetingUserInfo]`，uid 到成员的映射，未在会议中时为空字典。

#### `getUsersInfoList()`

**返回值：** `[MeetingUserInfo]`，未在会议中时为空数组。

#### `getRemoteVideoTrack(uid:desc:)`

查询某位成员的某路视频轨道对象，**不发起订阅**。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `uid` | `String` | 是 | 成员 ID |
| `desc` | `TrackDesc` | 否 | 轨道描述，默认 `.cameraBig` |

**返回值：** `Track?`，成员不存在或未发布该轨道时为 `nil`。

---

### 会中用户操作

以下接口都要求在会议中，否则抛出 `SMeetingError.notInMeeting`；服务端拒绝时抛出 `SMeetingError.apiError(code:message:)`。

#### `updateName(_:)`

修改自己的会中昵称。

```swift
try await meeting.updateName("新昵称")
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `name` | `String` | 是 | 新昵称 |

---

#### `sendRoomChatMessage(_:type:targetId:)`

发送会中聊天消息。

```swift
try await meeting.sendRoomChatMessage("大家好")
try await meeting.sendRoomChatMessage(url, type: .pic, targetId: uid)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `msg` | `String` | 是 | 消息内容 |
| `type` | `ChatMsgType` | 否 | 消息类型，默认 `.text` |
| `targetId` | `String?` | 否 | 私聊目标成员；不传为群发 |

---

#### `sendRoomCustomMessage(_:targetId:)`

发送业务自定义消息。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `content` | `String` | 是 | 消息内容，通常放业务 JSON |
| `targetId` | `String?` | 否 | 私聊目标成员；不传为群发 |

---

#### `requestHandup(_:)` / `cancelHandup(_:)`

举手申请与取消。

```swift
try await meeting.requestHandup(.mic)
try await meeting.cancelHandup(.mic)
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `code` | `HandupType` | 是 | `.mic` / `.camera` / `.chat` / `.share` |

---

#### `rejectOpenMic(adminUid:)` / `rejectOpenCamera(adminUid:)`

拒绝主持人的开麦 / 开摄像头邀请。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `adminUid` | `String?` | 否 | 发起邀请的主持人 ID，取自对应事件的 `opUid` |

---

#### `rollCallAnswer(rollCallUserId:)`

点名应答。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `rollCallUserId` | `String` | 是 | 直接传 `RollCallNamedEventData.id`。注意不是 `.sid`（那是发起点名的主持人 uid） |

**可能抛出：** `SMeetingError.notLoggedIn`、`SMeetingError.apiError(code:message:)`

---

### 会议外消息

#### `enableIm()`

启用会议外消息通道。

```swift
try await meeting.enableIm()
```

成功后触发一次 `meeting(_:imDidConnect:)`，此后收到的会议外消息按 action 派发到 `imCallCalling` / `imMeetingRemind` / `imAdminMoveOutWaitingRoom` / `imUserHelpSubMeeting`，每条消息另外原样触发 `imDidReceiveMessage`，见 [会议外消息](/zh/meeting/swift/advanced/im)。1.4.1 及以前这些事件实际不会派发，1.5.0 起修正。

**返回值：** 无

**可能抛出：** `SMeetingError.notLoggedIn`、`SMeetingError.apiError(code:message:)`、连接建立失败时的底层错误

#### `disableIm()`

停用会议外消息通道。

```swift
await meeting.disableIm()
```

**返回值：** 无，不抛错。`logout()` 内部会自动调用。主动停用不会触发 `meeting(_:imDidDisconnect:)`。

---

### 会前网络检测

1.11.0 起提供，需搭配 SRTC 1.10.0。**入会前调用**，不需要入会，也不需要连 RTC。与 SRTC 的
[`networkCheck`](/zh/rtc/swift/api-reference/SRTCEngine#会前网络检测) 同名同参：
`permission` → `connectivity` → `mtu` → `dns` → `server` 五项检测由 SRTC 完成、结果原样转成会议层类型，
会议层只在 `server` 项的 `data` 里多一个子检查 `meetingApi`（JSON 键 `meeting_api`，会议接口是否可达），整体状态随之重算。
全部正常时约 1~5 秒。

#### `networkCheck(timeoutMs:onItem:)`

已登录时用：RTC 的 `app_id` 与服务地址从登录信息里取（已 `enableIm()` 用 IM token 里的，否则由会议接口地址推出），不用传参。

```swift
let result = try await meeting.networkCheck { item in
    // 主线程，按 permission → connectivity → mtu → dns → server 逐项回调
    print(item.id, item.status, item.message)
}
if result.status == .fail {
    // 各项的 message 是可直接展示给用户的中文说明
}
```

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `timeoutMs` | `Int` | 否 | 单项超时，毫秒，默认 `3000`；同时用作 `meeting_api` 的请求超时 |
| `onItem` | `(@Sendable (MeetingNetworkCheckItem) -> Void)?` | 否 | 每完成一项回调一次，在主线程执行；`server` 项等 `meeting_api` 合入后才回调 |

**返回值：** [`MeetingNetworkCheckResult`](/zh/meeting/swift/types#meetingnetworkcheckresult)（`async throws`）

**可能抛出：** `SMeetingError.notLoggedIn`（未登录）、`SRTCError.invalidArgument`（推不出 RTC 地址，请改用下面显式传参的重载）、`.alreadyJoined`（已有检测在进行）、`.cancelled`（被取消）

#### `networkCheck(appId:serverUrl:timeoutMs:onItem:)`

未登录时用：显式传 RTC 的应用 ID 与服务地址，其余同上。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | :---: | --- |
| `appId` | `String` | 是 | 应用 ID |
| `serverUrl` | `String` | 是 | **RTC** 服务地址，即 RTC / IM token 里的 `client_api`（如 `https://host/client/`），不是会议接口地址 |
| `timeoutMs` | `Int` | 否 | 同上 |
| `onItem` | `(@Sendable (MeetingNetworkCheckItem) -> Void)?` | 否 | 同上 |

已登录时 `meeting_api` 探测登录用的会议接口；未登录时由 `serverUrl` 推出会议接口地址，推不出则 `meeting_api` 记 `skipped`（`server_info_unavailable`）。

#### `networkCheck(token:timeoutMs:onItem:)`

手上有 RTC 频道 token 或 IM token 时的便捷写法：只取其中的 `app_id` 与 `client_api`，不用它鉴权，**过期的 token 也可以**。token 解不开时抛 `SRTCError.invalidArgument`。

#### `cancelNetworkCheck()`

取消本实例进行中的检测，进行中的 `networkCheck` 随即抛 `SRTCError.cancelled`；没有检测在进行时无操作。

#### 判定与错误

+ **`meeting_api` 的判定**：签名调一次只读的会议接口，**收到任何 HTTP 响应都算可达**；网络错误或超时算不通，此时 `server` 记 `fail`、`reason` 为 `meeting_api_unreachable`。`server` 已因 SRTC 子检查失败时保留 SRTC 的 `reason`。
+ **耗时**：`meeting_api` 与 SRTC 检测并行，不额外拉长总耗时。
+ 其余各项的检测内容、原因码与平台限制同 SRTC，见 [SRTC 类型定义](/zh/rtc/swift/types#networkcheckitemid)。

| 错误 | 低位码 | 场景 |
| --- | :---: | --- |
| `SRTCError.alreadyJoined` | `005` | 已有检测在进行（同一时刻只允许一个） |
| `SRTCError.cancelled` | `026` | 被 `cancelNetworkCheck()` 或调用方任务取消 |
| `SRTCError.invalidArgument` | `031` | 参数为空、token 解不开，或已登录但推不出 RTC 地址 |
| `SMeetingError.notLoggedIn` | `001` | 未登录，且用的是不传参的重载 |

前三个是透传的 SRTC 层错误，与直接调 SRTC 时同码；只有未登录用会议层的 `SMeetingError`。

---

### 虚拟背景

`1.16.0` 起会议层**不再有虚拟背景接口**（`installVirtualBackground`、`enableVirtualBackground`、`setVirtualBackgroundBlur`、`virtualBackground` 等已删除）。虚拟背景是音视频层的可选插件 `SRTCVisionKit`（iOS 与 macOS 都可用），引入后把 `SRTCVirtualBackground.shared` 挂进下面的 [`defaultVideoProcessors`](#defaultvideoprocessors)。1.20.0 起插件还支持人像打码。两项可能需要购买授权，请联系 SeaStart。依赖声明、用法与迁移对照见 [虚拟背景与人像打码](/zh/meeting/swift/advanced/virtual-background)。

---

### 音视频处理

以下接口自 1.9.0 起提供，是对 SRTC 同名接口的转发，会议层不另存一份状态。

#### `audioCaptureProcessor`

麦克风采集处理器，类型 `AudioProcessor?`，`nil` 表示清除。可挂 SRTC 的 AI 降噪插件（见 [AI 降噪（DeepFilterNet）](/zh/meeting/swift/advanced/deepfilternet)）或变声插件（1.20.0 起，见 [变声](/zh/meeting/swift/advanced/voice-changer)）；同时用两个时以 `AudioProcessorChain` 串联。

```swift
let processor = try DeepFilterNetProcessor()
self.denoiser = processor                    // 业务持有
meeting.audioCaptureProcessor = processor
```

+ **SDK 对处理器是弱引用**，业务方要自己持有处理器对象，否则它会被立即释放、处理静默失效。
+ 全局生效，同一时刻只能挂一个；入会前后任意时刻都可以设置。
+ 处理器遵循 `AudioProcessingDeclaring` 时（如降噪插件声明关闭自带降噪），SDK 按声明关掉 WebRTC 对应的软件处理，清空时恢复。

#### `audioRenderProcessor`

远端音频播放前处理器，类型 `AudioProcessor?`，`nil` 表示清除，自 1.29.0 起提供，直接读写 SRTC 层的 [`SRTCEngine.audioRenderProcessor`](/zh/rtc/swift/api-reference/SRTCEngine#audiorenderprocessor)。典型用法是做「只调本 App 通话声音、不改系统音量」的音量滑杆：在 `audioProcessingProcess(audioBuffer:)` 里把每个声道的采样乘上增益。

```swift
let gain = MyGainProcessor()                 // 自己实现 AudioProcessor
self.speakerGain = gain                      // 业务持有
meeting.audioRenderProcessor = gain          // 入会前后都可以设置
```

+ **SDK 对处理器是弱引用**，业务方要自己持有处理器对象，否则它会被立即释放、处理静默失效。
+ 作用在**远端混音进扬声器之前**，全局生效，同一时刻只能挂一个；与 SDK 的音频诊断录音并存、互不影响。
+ **不影响**本地播放声音（`createLocalPlaybackSource`、`createWebMediaPlaybackCapture`），它们在这个处理器之后叠加，音量用各自的 `volume`。
+ 回声消除参考与 macOS 本地录制的远端声音取的是处理后的声音：调小后本地录制里的远端声音也随之变小。
+ 回调在音频线程上，处理要快、不要加会阻塞的锁；改增益时建议在一个缓冲内平滑过渡，避免咔哒声。

#### 音频诊断

`startAudioDiagnostics(directory:)`、`stopAudioDiagnostics()`、`isAudioDiagnosticsRunning`，自 1.22.0 起提供，用于排查回声、断续、破音、声音小等问题。文件格式、声道含义与日志内容见 [SRTC 音频诊断](/zh/rtc/swift/api-reference/SRTCEngine#音频诊断)。

```swift
try meeting.startAudioDiagnostics(directory: directory)   // 入会前后都可以调用
meeting.stopAudioDiagnostics()                            // 返回时文件已写完
```

<Warning>
录音包含会议双方的说话声，默认不录。请在征得用户同意后再开启，并在用完后及时停止、删除文件。
</Warning>

#### 本地录制

`createLocalCompositeRecorder()`，仅 macOS，自 1.23.0 起提供。把会中画面按自定义布局合成、混入会议声音，录成本机 MP4 文件，与服务端录制无关。录制参数、事件与错误码见 [SRTC 本地录制](/zh/rtc/swift/advanced/local-recording)。

```swift
import SRTC

let recorder = meeting.createLocalCompositeRecorder()   // 业务自己持有
try await recorder.start(LocalRecordOptions(fileURL: url, videoItems: [
    LocalRecordVideoItem(id: "me", track: meeting.cameraTrack,
                         rect: CGRect(x: 0, y: 0, width: 640, height: 720)),
    LocalRecordVideoItem(id: uid, track: meeting.getRemoteVideoTrack(uid: uid),
                         rect: CGRect(x: 640, y: 0, width: 640, height: 720))
]))

let result = try await recorder.stop()                  // 返回时文件已写完
```

+ 每格的轨道取 `cameraTrack`、`screenTrack`、`mcuTrack` 或 `getRemoteVideoTrack(uid:desc:)`，远端画面要先订阅。
+ 成员进出、开关摄像头、共享变化后，用最新的轨道调用 `updateVideoItems(_:)`。
+ 退出会议不会自动停止录制，请自行调用 `stop()`。
+ 录制错误为 `SRTCError`，原样抛出，会议层不重新包装。

#### `defaultVideoProcessors`

引擎级默认视频处理器（虚拟背景、美颜等），类型 `[VideoProcessor]`，对**此后新建**的摄像头轨道自动生效。

```swift
import SRTCVisionKit

let vb = SRTCVirtualBackground.shared       // 虚拟背景插件，见「虚拟背景」进阶页
try vb.install()
meeting.defaultVideoProcessors = [vb]       // 未开启时零开销直通，可以一直挂着
try vb.setEnabled(true)
```

摄像头轨道每次开摄像头都是新建的，只挂在 `cameraTrack?.videoProcessors` 上的话下次开摄像头就没了，「配一次」的处理器放这里。设置时摄像头已经开着的，要再追加到 `meeting.cameraTrack?.videoProcessors` 上。

---

### 相关页面

+ [虚拟背景](/zh/meeting/swift/advanced/virtual-background)
+ [媒体控制接口](/zh/meeting/swift/api-reference/media-control)
+ [外设接口](/zh/meeting/swift/api-reference/devices)
+ [会议管理接口](/zh/meeting/swift/api-reference/admin-actions)
+ [事件参考](/zh/meeting/swift/events)
+ [类型定义](/zh/meeting/swift/types)
