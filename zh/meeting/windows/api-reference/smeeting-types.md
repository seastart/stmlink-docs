---
title: "枚举类型与数据结构"
description: "Windows SMeeting SDK C++ 枚举类型与数据结构参考"
---

## 枚举类型

### StatusCode

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 0 | OK | 成功 |
| 101025 | SystemError | 系统内部错误 |
| 101024 | NotInitialized | 未初始化，或当前状态不允许 |
| 101024 | MediaNotInitialized | 媒体模块尚未初始化 |
| 101011 | ProtocolParsingError | 协议或响应解析错误 |
| 101007 | Timeout | 超时 |
| 101031 | InvalidArgs | 参数错误 |
| 101005 | Conflict | 重复操作冲突 |
| 101004 | SdkTokenInvalid | SDK token 无效 |
| 101006 | NetError | 网络错误 |
| 101012 | MediaNetError | 媒体网络错误 |
| 101003 | NotFound | 流轨道不存在 |
| 101026 | SyncDeal | 操作被取消 |
| 101026 | UserCancelled | 操作被取消，如取消会前网络检测 |
| 101025 | SDKFail | SDK 内部错误 |
| 101018 | DeviceFail | 设备使用异常 |
| 101021 | DeviceNoFind | 设备未找到 |
| 101204 | UserNotFound | 未找到对应用户 |
| 101042 | NotDevPrivate | 无设备访问权限 |
| 101024 | InvalidOperation | 无效操作 |
| 101032 | NotSupport | 当前环境不支持，或缺少依赖文件 |
| 101041 | DealBeQuick | 执行操作过快 |
| 101032 | MoudelNotSupport | 当前流媒体模式不支持 |
| 101024 | BeforeSetting | 需在入会前设置 |
| 101025 | ChannelJoinError | 频道加入错误 |
| 101007 | ChannelJoinTimeOut | 频道加入超时 |
| 101012 | StreamJoinError | 流媒体加入异常 |
| 101005 | StreamJoinConflict | 流媒体加入重复 |
| 101018 | VideoCapturerError | 摄像头异常 |
| 101003 | NotFindStreamTrack | 没有指定的流 |
| 101020 | ExceedingSpecifiedQuantity | 超过规定数量 |
| 201001 | MeetingNotLoggedIn | 未登录，或 SDK 未初始化 |
| 201003 | MeetingNotInMeeting | 不在会议中 |
| 201004 | MeetingStatusReject | 房间权限拒绝，如不允许开麦、开摄像头或共享 |
| 201006 | MeetingAlreadyInMeeting | 已在会议中，或该会议的对象已创建 |
| 201007 | MeetingNetworkError | 请求会议服务失败 |
| 201009 | SDKMeetingFail | 会议 SDK 内部错误 |
| 201010 | MeetingUserNotFound | 会议中没有该成员 |
| 201012 | MeetingInvalidArgument | 参数错误 |
| 201013 | MeetingHostFail | host 异常或未设置（当前不返回） |
| 201208 | MeetingLocalTrackUnavailable | 本地轨道不可用 |
| 201209 | MeetingRemoteTrackUnavailable | 远端轨道不可用（成员在会，但没有这一路流） |
| 201211 | MeetingCapabilityUnsupported | 当前不支持该能力，如屏幕共享没有本地预览 |
| 201353 | MeetingRequestTimeout | 等待超时 |
| 201356 | MeetingResponseParseFailed | 会议服务的响应解析失败 |

旧版本的数值见[旧码对照](/zh/meeting/windows/error-codes#旧码对照)。

### DisconnectReason

| 值 | 名称 | 说明 |
| --- | --- | --- |
| -1 | Error | 错误 |
| 1 | Self | 主动离开 |
| 2 | Kicked | 被踢出 |
| 3 | Replace | 被替换 |
| 4 | Timeout | 超时离开 |
| 5 | Destroy | 被销毁 |

### ChatMsgType

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 1 | Text | 文本 |
| 2 | File | 文件 |
| 3 | Pic | 图片 |
| 4 | Sound | 声音 |

### HandupType

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 1 | Mic | 举手麦克风 |
| 2 | Camera | 举手摄像头 |
| 3 | Chat | 举手聊天 |

### UserHandupStep

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 1 | Request | 请求 |
| 2 | Cancel | 取消 |
| 3 | ConfirmOpen | 确认打开 |
| 4 | RejectOpen | 拒绝打开 |

### CameraState

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 1 | On | 开启 |
| 2 | Off | 关闭 |

### MicState

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 1 | On | 开启 |
| 2 | Off | 关闭 |

### ShareType

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 0 | Normal | 普通 |
| 1 | Screen | 屏幕 |
| 2 | WhiteBoard | 白板 |

### Role

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 0 | Member | 普通成员 |
| 1 | Host | 主持人 |
| 2 | CoHost | 联合主持人 |

### DeviceType

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 1 | Mic | 麦克风 |
| 2 | Speaker | 扬声器 |
| 3 | Camera | 摄像头 |

### DeviceStatus

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 2 | NoFail | 正常 |
| 1 | Fail | 异常 |

### StreamNetLevel

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 0 | Good | 好 |
| -1 | NotGood | 一般 |
| -2 | Terrible | 差 |
| -3 | Catastrophic | 灾难性 |

### VoiceChangerPreset

变声预设，自 `1.0.0-alpha.10` 起提供：

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 0 | Deep | 低沉（默认）：音高 -4，共振峰 0.88 |
| 1 | Bright | 明亮：音高 +3，共振峰 1.12 |

### VirtualBackgroundAnonymizeStyle

人像打码样式，自 `1.0.0-alpha.10` 起提供：

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 0 | Mosaic | 马赛克（默认） |
| 1 | Blur | 高斯模糊 |

### VirtualBackgroundAnonymizeTarget

人像打码范围，自 `1.0.0-alpha.10` 起提供：

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 0 | Person | 只打码人像，保留背景（默认） |
| 1 | Frame | 整个画面打码 |

### VirtualBackgroundLicenseStatus

虚拟背景与人像打码的授权状态，自 `1.0.0-alpha.10` 起提供：

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 0 | Valid | 有效 |
| 1 | None | 未设置授权码，或尚未校验 |
| 2 | Invalid | 授权码无效 |
| 3 | BindingMismatch | 授权码与当前服务器地址或程序不匹配 |
| 4 | Expired | 已过期 |
| 5 | UpdateExpired | 已过免费升级截止日 |
| 6 | FeatureNotLicensed | 授权码不含该功能 |

### VoiceLicenseStatus

变声的授权状态，自 `1.0.0-alpha.10` 起提供：

| 值 | 名称 | 说明 |
| --- | --- | --- |
| 0 | Valid | 有效 |
| 1 | None | 未设置授权码，或尚未校验 |
| 2 | Invalid | 授权码无效 |
| 3 | BindingMismatch | 授权码与当前服务器地址或程序不匹配 |
| 4 | Expired | 已过期 |
| 5 | UpdateExpired | 已过免费升级截止日 |
| 6 | FeatureNotLicensed | 授权码不含该功能 |

---

## 数据结构

### SMeetingCreateMeetingModel

会议室创建模型：

| 字段 | 类型 | 说明 | 默认值 |
| --- | --- | --- | --- |
| room_no | std::string | 房间号 | - |
| title | std::string | 会议标题 | - |
| content | std::string | 会议内容 | - |
| password | std::string | 密码 | - |
| meeting_type | int | 会议类型 (1:临时 2:预约) | 1 |
| meeting_mode | int | 会议模式 (1:普通 2:合成 3:语音 4:培训 5:小组) | 1 |
| plan_time | long long | 计划时间 (Unix 时间戳) | 0 |
| plan_dur | int | 计划时长 | 0 |
| conferee | `std::vector<std::string>` | 与会者列表 | - |
| co_host | `std::vector<std::string>` | 联合主持人列表 | - |
| maximum | int | 最大人数 | 0 |
| end_type | int | 结束类型 (0:延长 1:强制结束) | 1 |
| entry_mute_policy | int | 入场静音策略 (1:强制 2:关闭 3:超 6 人静音) | 3 |
| watermark_disabled | bool | 是否禁用水印 | true |
| screenshot_disabled | bool | 是否禁用截屏 | false |
| chat_disabled | bool | 是否禁用聊天 | false |
| auto_record | bool | 是否自动录制 | true |
| attend_type | int | 参会限制 (1:不限制 3:仅受邀人员) | 1 |
| waiting_room_disabled | bool | 是否禁用等候室 | true |
| enter_before_host_disabled | bool | 是否禁止主持人前进入 | false |
| parent | std::string | 父会议 ID | - |
| extend_info | std::string | 扩展信息 | - |

### SMeetingMeetingAttachments

会议附件：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| name | std::string | 名称 |
| key | std::string | 键 |

### SMeetingNetworkCheckOptions

会前网络检测参数，用于 [networkCheck](/zh/meeting/windows/api-reference/smeeting-engine#会前网络检测)，自 `1.0.0-alpha.10` 起提供。已登录时可以全部留空；未登录时填 `api_base` 和 `app_id`，或只填 `token`。

| 字段 | 类型 | 说明 | 默认值 |
| --- | --- | --- | --- |
| api_base | std::string | SRTC 服务地址，即 SRTC token 里的 `client_api`，如 `https://rtc.example.com/client/` | - |
| app_id | std::string | 应用 ID | - |
| token | std::string | 任一 SRTC token，只用来取服务地址和应用 ID | - |
| timeout_ms | int | 单项超时（毫秒） | 3000 |

### SMeetingMeetingAlarm

会中告警，见 [onMeetingAlarm](/zh/meeting/windows/api-reference/smeeting-events#房间事件)，自 `1.0.0-alpha.10` 起提供：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| alarm_id | std::string | 告警 ID |
| source | std::string | 告警来源：`mcu` 云录制 / 合流任务、`stream_push` 直播推流、`agent` AI 智能体 |
| kind | std::string | 告警类型，同一来源下的细分；AI 智能体上报的为其自定义类型 |
| level | int | 告警级别：2 警告、3 严重 |
| brief | std::string | 一句话说明 |
| detail | std::string | 详细说明，仅 AI 智能体上报的告警有 |
| target_uid | std::string | 告警针对的成员 UID，无则为空，可据此定位到其画面 |
| target_name | std::string | 告警针对的成员昵称 |
| alarm_at | long long | 触发时间（Unix 时间戳，秒） |

### CustomPublishTrack

自定义发布轨道：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| desc | std::string | 描述 |
| width | int | 宽度 |
| height | int | 高度 |
| fps | int | 帧率 |
| bitrate | int | 比特率 |
| encode | int | 编码 |
