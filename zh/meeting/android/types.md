---
title: "模型类型"
description: "SMeeting Android 公开接口直接使用的配置、结果、会议、成员、点名、签到、IM 与录制布局模型"
---

本页只列出 `MeetingEngine`、公开 manager、事件和结果回调直接暴露的 Meeting 模型。`TrackInfo`、`RemoteVideoTrack`、设备能力和媒体统计等来自传递依赖 SRTC，详见 [SRTC Android 模型类型](/zh/rtc/android/types)。

## 配置模型

### CreateImmediateMeetingOption

创建即时会议的可选参数。所有字段都有默认 `null`，服务端按缺省规则处理未设置项。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `roomNo` | `String?` | 自定义房间号 |
| `content` | `String?` | 会议说明 |
| `attendType` | `AttendType?` | 入会方式 |
| `conferees` | `MutableList<String>?` | 受邀成员 UID 列表 |
| `password` | `String?` | 入会密码 |
| `mode` | `MeetingMode?` | 会议模式 |
| `planTime` | `Long?` | 可选计划开始时间，秒级时间戳 |
| `planDur` | `Int?` | 可选计划时长，单位分钟 |
| `autoRecord` | `Boolean?` | 是否自动录制 |
| `entryMutePolicy` | `MuteState?` | 入会静音策略 |
| `watermarkDisabled` | `Boolean?` | 是否禁用水印 |
| `screenshotDisabled` | `Boolean?` | 是否禁用截屏 |
| `chatDisabled` | `Boolean?` | 是否禁用聊天 |
| `waitingRoomDisabled` | `Boolean?` | 是否禁用等候室 |
| `enterBeforeHostDisabled` | `Boolean?` | 是否禁止主持人前入会 |
| `extendInfo` | `String?` | 应用自定义扩展字符串 |

### CreateScheduleMeetingOption

创建预约会议的可选参数。`planTime` 与 `planDur` 由 `createScheduleMeeting()` 的独立参数传入，因此本类型不重复定义。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `roomNo` | `String?` | 自定义房间号 |
| `content` | `String?` | 会议说明 |
| `attendType` | `AttendType?` | 入会方式 |
| `conferees` | `MutableList<String>?` | 受邀成员 UID 列表 |
| `password` | `String?` | 入会密码 |
| `mode` | `MeetingMode?` | 会议模式 |
| `autoRecord` | `Boolean?` | 是否自动录制 |
| `entryMutePolicy` | `MuteState?` | 入会静音策略 |
| `watermarkDisabled` | `Boolean?` | 是否禁用水印 |
| `screenshotDisabled` | `Boolean?` | 是否禁用截屏 |
| `chatDisabled` | `Boolean?` | 是否禁用聊天 |
| `waitingRoomDisabled` | `Boolean?` | 是否禁用等候室 |
| `enterBeforeHostDisabled` | `Boolean?` | 是否禁止主持人前入会 |
| `extendInfo` | `String?` | 应用自定义扩展字符串 |

### UpdateMeetingOption

会前更新会议的可选字段。保持 `null` 的字段不参与更新。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `title` | `String?` | 新会议标题 |
| `content` | `String?` | 新会议说明 |
| `attendType` | `AttendType?` | 入会方式 |
| `conferees` | `MutableList<String>?` | 受邀成员 UID 列表 |
| `password` | `String?` | 入会密码 |
| `mode` | `MeetingMode?` | 会议模式 |
| `planTime` | `Long?` | 计划开始时间，秒级时间戳 |
| `planDur` | `Int?` | 计划时长，单位分钟 |
| `autoRecord` | `Boolean?` | 是否自动录制 |
| `entryMutePolicy` | `MuteState?` | 入会静音策略 |
| `watermarkDisabled` | `Boolean?` | 是否禁用水印 |
| `screenshotDisabled` | `Boolean?` | 是否禁用截屏 |
| `chatDisabled` | `Boolean?` | 是否禁用聊天 |
| `waitingRoomDisabled` | `Boolean?` | 是否禁用等候室 |
| `enterBeforeHostDisabled` | `Boolean?` | 是否禁止主持人前入会 |
| `extendInfo` | `String?` | 应用自定义扩展字符串 |

### ScreenNotificationOption

Android 屏幕采集前台服务通知配置。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `smallIcon` | `Int` | 通知栏小图标资源 ID |
| `title` | `String?` | 通知标题 |
| `desc` | `String?` | 通知描述 |
| `buttonText` | `String?` | 通知操作按钮文案 |

## 通用结果

### MeetingPage&lt;T&gt;

公共接口使用的稳定分页结果，不暴露服务端 `_meta` 包装。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `items` | `List<T>` | 当前页业务数据 |
| `totalCount` | `Int` | 全部条目数 |
| `pageCount` | `Int` | 全部页数 |
| `currentPage` | `Int` | 当前页码，从 1 开始 |
| `perPage` | `Int` | 每页最大条目数 |

### MeetingDownload

文件下载成功后返回的一次性数据流，实现 `Closeable`。

| 属性 / 方法 | 类型 | 说明 |
| --- | --- | --- |
| `fileName` | `String?` | 服务端文件名；响应未携带时为 `null` |
| `inputStream` | `InputStream` | 与当前响应绑定的一次性数据流 |
| `close()` | `Unit` | 关闭数据流与底层网络响应；可重复调用 |

```kotlin
download.use { result ->
    result.inputStream.copyTo(outputStream)
}
```

### MeetingEnterInfo

入会成功后返回的会议身份信息，只表示结果，不是会话控制对象。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `meetingId` | `String` | 当前加入的会议 ID |
| `uid` | `String` | 当前用户在会议中的 UID |

### MeetingImConnection

IM 建链成功后的连接标识。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `uid` | `String` | 当前用户 IM UID |
| `sid` | `String` | 当前 IM 会话标识 |

## 当前会议状态

### MeetingInfo

SRTC 频道属性转换得到的当前房间快照。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 会议 ID |
| `roomNo` | `String` | 房间号 |
| `title` | `String` | 会议标题 |
| `content` | `String?` | 会议说明 |
| `meetingType` | `MeetingType` | 即时或预约会议 |
| `meetingMode` | `MeetingMode` | 会议模式 |
| `planTime` | `Long` | 计划开始时间，秒级时间戳 |
| `planDur` | `Long` | 计划时长，单位分钟 |
| `entryMutePolicy` | `MuteState` | 入会静音策略 |
| `watermarkDisabled` | `Boolean` | 是否禁用水印 |
| `screenshotDisabled` | `Boolean` | 是否禁用截屏 |
| `chatDisabled` | `Boolean` | 是否禁用聊天 |
| `micDisabled` | `Boolean` | 是否全体禁音 |
| `cameraDisabled` | `Boolean` | 是否全体禁画 |
| `selfUnmuteMicDisabled` | `Boolean` | 是否禁止成员自行解除禁音 |
| `selfUnmuteCameraDisabled` | `Boolean` | 是否禁止成员自行解除禁画 |
| `shareDisabled` | `Boolean` | 是否禁止共享 |
| `locked` | `Boolean` | 房间是否锁定 |
| `waitingRoomDisabled` | `Boolean` | 是否禁用等候室 |
| `enterBeforeHostDisabled` | `Boolean` | 是否禁止主持人前入会 |
| `shareState` | `ShareType` | 当前共享类型 |
| `recordStatus` | `CloudRecordStatus` | 当前云录制状态 |
| `parent` | `String` | 主会议 ID；主会场通常为空字符串 |
| `shareUid` | `String?` | 当前共享者 UID |
| `creator` | `String` | 创建者 UID |
| `hostUid` | `String` | 主持人 UID |
| `coHosts` | `MutableList<String>` | 联席主持人 UID 列表 |
| `extendInfo` | `JsonElement?` | 解析后的业务扩展 JSON |

### MemberInfo

当前会议成员快照。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `uid` | `String?` | 成员 UID |
| `name` | `String?` | 会中昵称 |
| `deviceType` | `DeviceType` | SRTC 设备类型 |
| `deviceId` | `String?` | 终端唯一编号 |
| `version` | `String?` | 对端 SDK 版本 |
| `joinAt` | `Long` | 加入时间 |
| `role` | `MemberRoleType` | 会中角色 |
| `avatar` | `String?` | 头像 |
| `micState` | `DeviceState` | 麦克风状态 |
| `cameraState` | `DeviceState` | 摄像头状态 |
| `shareState` | `ShareType` | 共享状态 |
| `drawDisabled` | `Boolean` | 是否禁止白板涂鸦 |
| `chatDisabled` | `Boolean` | 是否禁止聊天 |
| `extendInfo` | `JsonElement?` | 解析后的业务扩展 JSON |

### MeetingAlarm

会中告警，见 [`onMeetingAlarm`](/zh/meeting/android/api-reference/MeetingRoomEvent#onmeetingalarm-alarm)。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `alarmId` | `String` | 告警 ID |
| `source` | `String` | 告警来源：`mcu` 云录制 / 合流任务、`stream_push` 直播推流、`agent` AI 智能体 |
| `kind` | `String` | 告警类型，同一来源下的细分；AI 智能体上报的为其自定义类型 |
| `level` | `Int` | 告警级别：`2` 警告、`3` 严重 |
| `brief` | `String` | 一句话说明 |
| `detail` | `String` | 详细说明，仅 AI 智能体上报的告警有 |
| `targetUid` | `String` | 告警针对的成员 UID，无则为空，可据此定位到其画面 |
| `targetName` | `String` | 告警针对的成员昵称 |
| `alarmAt` | `Long` | 触发时间（秒级时间戳） |

## 会前会议模型

### UserBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `deviceId` | `String` | 当前终端唯一 ID |
| `deviceType` | `DeviceType` | SRTC 设备类型 |
| `expAt` | `Long` | 用户授权过期时间 |
| `uid` | `String` | 参会用户 ID |

### MeetingCreatedBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `meetingId` | `String` | 新建会议 ID |
| `roomNo` | `String` | 新建会议房间号 |

### MeetInfo

会议列表项。Java 类型通过 getter 读取属性。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 会议 ID |
| `title` | `String` | 会议标题 |
| `roomNo` | `String` | 房间号 |
| `attendType` | `AttendType` | 入会方式 |
| `meetingStatus` | `MeetingStatus` | 会议状态 |
| `meetingType` | `MeetingType` | 会议类型 |
| `planTime` | `Long` | 计划开始时间，秒级时间戳 |
| `planDur` | `Int` | 计划时长，单位分钟 |
| `beginTime` | `Long` | 实际开始时间，秒级时间戳 |
| `endTime` | `Long` | 实际结束时间，秒级时间戳 |
| `creator` | `String` | 创建者 UID |
| `conferee` | `ArrayList<String>` | 受邀成员 UID 列表 |
| `createdAt` | `Long` | 创建时间，秒级时间戳 |

### MeetDetail

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 会议 ID |
| `roomNo` | `String` | 房间号 |
| `title` | `String` | 会议标题 |
| `content` | `String` | 会议说明 |
| `creator` | `String` | 创建者 UID |
| `attendType` | `AttendType` | 入会方式 |
| `password` | `String` | 入会密码 |
| `meetingStatus` | `MeetingStatus` | 会议状态 |
| `meetingType` | `MeetingType` | 会议类型 |
| `meetingMode` | `MeetingMode` | 会议模式 |
| `autoRecord` | `Boolean?` | 是否自动录制 |
| `planTime` | `Long?` | 计划开始时间，秒级时间戳 |
| `planDur` | `Int?` | 计划时长，单位分钟 |
| `beginTime` | `Long?` | 实际开始时间，秒级时间戳 |
| `endTime` | `Long?` | 实际结束时间，秒级时间戳 |
| `onlineNum` | `Int?` | 在线人数 |
| `entryMutePolicy` | `MuteState` | 入会静音策略 |
| `watermarkDisabled` | `Boolean?` | 是否禁用水印 |
| `screenshotDisabled` | `Boolean?` | 是否禁用截屏 |
| `chatDisabled` | `Boolean?` | 是否禁用聊天 |
| `locked` | `Boolean?` | 是否锁定 |
| `shareState` | `Int?` | 原始共享状态值 |
| `micDisabled` | `Boolean?` | 是否全体禁音 |
| `cameraDisabled` | `Boolean?` | 是否全体禁画 |
| `selfUnmuteMicDisabled` | `Boolean?` | 是否禁止自行解除禁音 |
| `selfUnmuteCameraDisabled` | `Boolean?` | 是否禁止自行解除禁画 |
| `waitingRoomDisabled` | `Boolean?` | 是否禁用等候室 |
| `enterBeforeHostDisabled` | `Boolean?` | 是否禁止主持人前入会 |
| `conferee` | `List<String>` | 受邀成员 UID 列表 |
| `extendInfo` | `String?` | 会议自定义扩展信息，即创建或修改会议时传入的 `extend_info`，为 JSON 字符串，未设置时为空。自 `2.0.47` 起提供 |

## 设备与邀请模型

### AgentRequestBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `type` | `AgentType` | 外部设备类型 |
| `contact` | `String` | 设备联系标识或拉流地址 |

### AgentBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 设备 ID |
| `name` | `String` | 设备名称 |
| `type` | `AgentType` | 设备类型 |
| `status` | `AgentStatus` | 在线状态 |
| `contact` | `String` | 设备联系标识 |
| `remark` | `String?` | 备注 |
| `connParams` | `AgentBean.ConnParams?` | 连接参数 |

### AgentBean.ConnParams

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `subjects` | `MutableMap<String, String>?` | 通道或主题映射 |

## 成员、等候室与讨论组

### MemberBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `uid` | `String` | 用户 UID |
| `nickname` | `String` | 用户昵称 |
| `deviceType` | `Int?` | 原始设备类型值 |
| `joinAt` | `Long?` | 加入时间 |

### MemberRequestBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `uid` | `String` | 用户 UID |
| `name` | `String` | 用户昵称 |

### WaitingRoomUserBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `uid` | `String` | 等候室用户 UID |
| `nickName` | `String` | 用户昵称 |
| `at` | `Long` | 进入等候室时间戳 |

### SubMeetingBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 讨论组记录 ID |
| `mainMeetingId` | `String` | 主会议 ID |
| `meetingId` | `String` | 子会议 ID |
| `status` | `SubMeetingStatus` | 子会议状态 |
| `title` | `String` | 讨论组标题 |
| `users` | `MutableList<MemberBean>?` | 分配成员列表 |

## 点名模型

### RollCallBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 点名活动 ID |
| `title` | `String` | 点名标题 |
| `method` | `Int` | `1` 自动，`2` 手动 |
| `meetingTitle` | `String` | 会议标题 |
| `total` | `Int` | 点名人数 |
| `status` | `Int` | `1` 进行中，`2` 已结束 |
| `createdAt` | `Long` | 创建时间，秒级时间戳 |

### RollCallDetailBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 点名活动 ID |
| `title` | `String` | 点名标题 |
| `method` | `Int` | `1` 自动，`2` 手动 |
| `meetingTitle` | `String` | 会议标题 |
| `total` | `Int` | 点名人数 |
| `status` | `Int` | `1` 进行中，`2` 已结束 |
| `users` | `List<RollCallUserBean>?` | 点名成员及应答状态 |
| `createdAt` | `Long` | 创建时间，秒级时间戳 |

### RollCallUserBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 点名用户记录 ID，呼叫和应答接口使用此值 |
| `userId` | `String` | 会议用户 UID |
| `userName` | `String` | 用户昵称 |
| `rollCallAt` | `Long` | 呼叫时间；`0` 表示未呼叫 |
| `answerAt` | `Long` | 应答时间；`0` 表示未应答 |
| `status` | `Int` | `0` 未点名，`1` 已点名未应答，`2` 已应答 |

## 签到模型

### SignInActivityBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `uid` | `String` | 发起者 UID |
| `beginAt` | `Long` | 开始时间，秒级时间戳 |
| `dur` | `Int` | 时长，单位分钟；`0` 不限时 |
| `endAt` | `Long` | 结束时间；不限时且未结束时为 `0` |
| `desc` | `String` | 活动说明 |
| `nums` | `Int` | 签到人数；活动未结束时可能为 `0` |

### SignInListBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `list` | `List<SignInActivityBean>?` | 签到活动列表 |
| `now` | `Long` | 当前服务端时间 |

### SignInCountBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `nums` | `Int` | 实际签到人数 |

### SignInRecordBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 签到记录 ID |
| `userId` | `String` | 用户 UID |
| `nickname` | `String` | 会中昵称 |
| `role` | `Int` | 原始会中角色值 |
| `epoch` | `Int` | 签到轮次，从 `0` 开始 |
| `createdAt` | `String` | 签到时间字符串 |

## 消息与 IM 模型

### ChatMsgBean

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `id` | `String` | 消息 ID |
| `meetingId` | `String` | 会议 ID |
| `senderId` | `String` | 发送者 UID |
| `senderName` | `String` | 发送者昵称 |
| `msgType` | `Int?` | 原始消息类型值 |
| `msg` | `String` | 消息内容 |
| `createdAt` | `Int?` | 创建时间，单位毫秒 |

### ImContent.CallingMsg

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `roomNo` | `String` | 房间号 |
| `meetingId` | `String` | 会议 ID |
| `title` | `String` | 会议标题 |
| `forceJoin` | `Boolean` | 默认 false；true 表示服务端要求大屏不经人工确认进入指定会议 |

### ImContent.MeetingRemind

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `meetingId` | `String` | 会议 ID |
| `title` | `String` | 会议标题 |
| `roomNo` | `String` | 房间号 |
| `creatorUid` | `String` | 创建者 UID |
| `creatorName` | `String` | 创建者昵称 |
| `planTime` | `Long` | 计划开始时间 |
| `planDur` | `Int` | 计划时长，单位分钟 |

### ImContent.MoveOutWaitingRoom

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `meetingId` | `String` | 目标会议 ID |
| `title` | `String` | 目标会议标题 |

### ImContent.WaitingMeetingNotice

自 `2.0.48` 起提供，用于 [`onHostEntered()`](/zh/meeting/android/api-reference/MeetingImEvent#onhostentered-uid-notice) 与 [`onWaitingMeetingEnd()`](/zh/meeting/android/api-reference/MeetingImEvent#onwaitingmeetingend-uid-notice)。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `meetingId` | `String` | 目标会议 ID |
| `roomNo` | `String?` | 会议号 |
| `title` | `String?` | 会议标题 |

### ImContent.UserHelpSubMeeting

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `parent` | `String` | 主会议 ID |
| `meetingId` | `String` | 子会议 ID |
| `title` | `String` | 讨论组标题 |

## 云录制布局

### LayoutData

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `layout` | `String` | 布局类型，默认 `auto` |
| `pollingDur` | `Int` | 轮询时长，单位秒 |
| `watermark` | `LayoutData.Watermark?` | 水印配置 |
| `tag` | `LayoutData.Tag?` | 默认标签配置 |
| `divList` | `List<LayoutData.Div>?` | 逻辑块列表 |
| `speakerBorder` | `Boolean` | 说话人边框高亮，默认 `false`：开启后正在说话的成员所在格子显示高亮边框，随说话人自动切换；所有布局（含 `auto`）都生效，可与语音激励格同时使用。自 `2.0.49` 起提供 |

### LayoutData.Watermark

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `type` | `Int` | `0` 默认，`1` 无，`2` 单排，`3` 多排 |
| `text` | `String` | 指定内容；空字符串表示自动使用会议标题 |
| `size` | `Int` | 字体大小；`0` 使用默认值 |
| `color` | `String` | 字体颜色；空字符串使用默认值 |
| `olColor` | `String` | 轮廓颜色；空字符串使用默认值 |
| `olWidth` | `Int` | 轮廓线宽；`0` 使用默认值 |

### LayoutData.Tag

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `type` | `String` | 标签位置，使用 `L` / `R` / `T` / `B` 或组合 |
| `text` | `String` | 指定内容；空字符串表示自动使用会中名称 |
| `size` | `Int` | 字体大小；`0` 使用默认值 |
| `color` | `String` | 字体颜色 |
| `bgColor` | `String` | 背景颜色 |

### LayoutData.Div

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `cell` | `List<LayoutData.Cell>` | 宫格列表 |
| `uids` | `List<String>` | 绑定用户 UID 列表 |

### LayoutData.Cell

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `idx` | `Int` | 格子序号 |
| `bindShare` | `Boolean` | 是否优先绑定频道内共享流 |
| `tag` | `LayoutData.Tag` | 标签配置 |
| `bindSpeaker` | `Boolean` | 是否为语音激励格，默认 `false`：该格自动显示当前正在说话的成员。只对固定布局生效（`auto` 下忽略）；一个布局最多一格；不能与 `bindShare` 标在同一格；该格无需指定 UID（所在逻辑块的 `uids` 可留空）。自 `2.0.49` 起提供 |


## 投屏模型

### CastCodeInfo

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| code | `String` | `""` | 当前六位投屏码；注销响应为空 |
| expireIn | `Int` | `0` | 剩余有效时间，秒 |

### CastStartInfo

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| meetingId | `String` | `""` | 目标会议唯一标识 |
| roomNo | `String` | `""` | 目标会议房间号 |
| canShare | `Boolean` | `false` | 是否允许本次投屏端继续发起共享 |

### CastStartOption

新建投屏会议时使用；大屏已在会中时全部字段被服务端忽略。null 使用服务端默认值。

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| selfRole | `MemberRoleType?` | `null` | 投屏发起者角色 |
| screenRole | `MemberRoleType?` | `null` | 注册投屏码的大屏角色 |
| owner | `CastMeetingOwner?` | `null` | 新建会议归属策略 |

## 资源预签名模型

### PresignedPutObjectInfo

[`presignedPutObject`](/zh/meeting/android/api-reference/MeetingEngine#presignedputobject-type-meetingid-ext-callback) 的成功结果，自 `2.0.46` 起提供。

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| url | `String` | `""` | 预签名上传地址，有效期有限，只用于本次 PUT，不要传递或持久化 |
| key | `String` | `""` | 资源 key，上传成功后对外传递，下载时用它调 `presignedGetObject` 换地址 |
| ext | `String` | `""` | 服务端确认的文件扩展名，不带点 |

## 网络检测模型

自 `2.0.45` 起提供，用于[会前网络检测](/zh/meeting/android/api-reference/MeetingEngine#会前网络检测)。字段与取值和 [SRTC Android 网络检测类型](/zh/rtc/android/types#networkcheckoptions) 一致，但都是会议层自己的类型。

### NetworkCheckOption

完整类名：`cn.seastart.meeting.options.NetworkCheckOption`。全部字段可空；已调用 `initSdk` 时直接传默认实例。未初始化时二选一提供服务器信息：`appId` + `serverUrl`，或一个可解出二者的 `token`。优先级为显式字段 > `token` > 初始化时的 Meeting token。检测本身不使用 token 鉴权。

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| appId | `String?` | `null` | 应用 ID |
| serverUrl | `String?` | `null` | 服务器接口前缀，填 RTC 的 `client_api`（如 `https://host/client/`）或 Meeting 的 `client_api`（如 `https://host/meeting/client`）均可 |
| token | `String?` | `null` | Meeting token 或 RTC token，仅用于解出 `appId` 与 `serverUrl` |
| timeoutMs | `Int` | `3000` | 单项检测超时（毫秒），不大于 0 时取默认值 |

### NetworkCheckItem

完整类名：`cn.seastart.meeting.info.NetworkCheckItem`。单项检测结果。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| id | `String` | 检测项，取值见 `NetworkCheckItemId` |
| status | `String` | 检测状态：`pass` / `warning` / `fail` / `skipped` / `unsupported`，见 `NetworkCheckStatus` |
| reason | `String` | 机器可读的原因码，`pass` 时为空串，取值见 `NetworkCheckReason` |
| message | `String` | 可直接展示给用户的中文说明 |
| costMs | `Long` | 本项耗时（毫秒） |
| data | `Map<String, Any?>` | 本项测量值，如 `connectivity` 的 `netType`、`mtu` 的 `maxSize`；`server` 含 `api`、`signal`、`media`、`meeting_api` 四个子检查，各含 `ok`、`status`、`reason`、`rttMs` |

### NetworkCheckResult

完整类名：`cn.seastart.meeting.info.NetworkCheckResult`。整体检测结果。

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| status | `String` | 汇总状态：有 `fail` 即 `fail`；无 `fail` 但有 `warning` 即 `warning`；否则 `ok` |
| items | `List<NetworkCheckItem>` | 固定 5 项，顺序为 `permission`、`connectivity`、`mtu`、`dns`、`server` |
| costMs | `Long` | 总耗时（毫秒） |

### 网络检测常量

均在 `cn.seastart.meeting.enumerate` 包下。

`NetworkCheckItemId`（检测项）：

| 常量 | 值 | 说明 |
| --- | --- | --- |
| `PERMISSION` | `permission` | 网络权限 |
| `CONNECTIVITY` | `connectivity` | 网络连接 |
| `MTU` | `mtu` | 最大传输单元 |
| `DNS` | `dns` | 域名解析 |
| `SERVER` | `server` | 服务器连接（接口 / 信令 / 媒体 / 会议服务） |

`NetworkCheckStatus`（检测状态）：

| 常量 | 值 | 说明 |
| --- | --- | --- |
| `OK` | `ok` | 汇总：全部正常 |
| `PASS` | `pass` | 单项：通过 |
| `WARNING` | `warning` | 有风险但可用 |
| `FAIL` | `fail` | 失败 |
| `SKIPPED` | `skipped` | 单项：无需检测 |
| `UNSUPPORTED` | `unsupported` | 单项：当前设备不支持 |

`NetworkCheckReason`（原因码）：

| 常量 | 值 | 说明 |
| --- | --- | --- |
| `NO_PERMISSION` | `no_permission` | 未授予网络权限 |
| `CELLULAR_RESTRICTED` | `cellular_restricted` | 系统限制了后台或蜂窝数据 |
| `OFFLINE` | `offline` | 当前没有网络连接 |
| `MTU_TOO_SMALL` | `mtu_too_small` | 1200 字节探测包不通，但媒体服务器可达 |
| `UDP_BLOCKED` | `udp_blocked` | 媒体 UDP 不通 |
| `DNS_FAILED` | `dns_failed` | 域名解析失败 |
| `API_UNREACHABLE` | `api_unreachable` | 检测信息接口不可达（含服务端未支持会前网络检测） |
| `SERVER_INFO_UNAVAILABLE` | `server_info_unavailable` | 拿不到服务端检测信息，依赖它的检测记 `skipped` |
| `SIGNAL_UNREACHABLE` | `signal_unreachable` | 信令服务器不可达 |
| `VENDOR_NOT_SUPPORTED` | `vendor_not_supported` | 当前流媒体引擎无需进行媒体检测 |
| `MEDIA_UNAVAILABLE` | `media_unavailable` | 服务端没有可用的媒体节点 |
| `DF_NOT_SUPPORTED` | `df_not_supported` | 系统不允许设置不分片，MTU 检测不可用 |
| `MEETING_API_UNREACHABLE` | `meeting_api_unreachable` | 会议服务不可达 |
