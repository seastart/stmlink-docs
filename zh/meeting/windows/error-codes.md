---
title: "错误码"
description: "Windows SMeeting 会议 SDK 错误码枚举与处理说明"
---

| **枚举名** | **枚举值** | **说明** |
| --- | :---: | --- |
| OK | 0 | 无错误 |
| **通用错误码** | | |
| SystemError | 101025 | 系统内部错误 |
| NotInitialized | 101024 | 未初始化，或当前状态不允许 |
| MediaNotInitialized | 101024 | 媒体模块尚未初始化 |
| ProtocolParsingError | 101011 | 协议或响应解析错误 |
| Timeout | 101007 | 超时 |
| InvalidArgs | 101031 | 参数错误 |
| Conflict | 101005 | 重复操作冲突 |
| SdkTokenInvalid | 101004 | SDK token 无效 |
| NetError | 101006 | 网络错误 |
| MediaNetError | 101012 | 媒体网络错误 |
| NotFound | 101003 | 流轨道不存在 |
| SyncDeal | 101026 | 操作被取消 |
| UserCancelled | 101026 | 操作被取消，如取消会前网络检测 |
| **windows错误码** | | |
| SDKFail | 101025 | SDK 内部错误 |
| DeviceFail | 101018 | 设备使用异常 |
| DeviceNoFind | 101021 | 设备未找到 |
| UserNotFound | 101204 | 未找到对应用户 |
| NotDevPrivate | 101042 | 无设备访问权限 |
| InvalidOperation | 101024 | 无效操作 |
| NotSupport | 101032 | 当前环境不支持，或缺少依赖文件 |
| DealBeQuick | 101041 | 执行操作过快 |
| MoudelNotSupport | 101032 | 当前流媒体模式不支持 |
| BeforeSetting | 101024 | 需在入会前设置 |
| ChannelJoinError | 101025 | 频道加入错误 |
| ChannelJoinTimeOut | 101007 | 频道加入超时 |
| StreamJoinError | 101012 | 流媒体加入异常 |
| StreamJoinConflict | 101005 | 流媒体加入重复 |
| VideoCapturerError | 101018 | 摄像头异常 |
| NotFindStreamTrack | 101003 | 没有指定的流 |
| ExceedingSpecifiedQuantity | 101020 | 超过规定数量 |
| **windows错误码（SMEET）** | | |
| MeetingNotLoggedIn | 201001 | 未登录，或 SDK 未初始化 |
| MeetingNotInMeeting | 201003 | 不在会议中 |
| MeetingStatusReject | 201004 | 房间权限拒绝，如不允许开麦、开摄像头或共享 |
| MeetingAlreadyInMeeting | 201006 | 已在会议中，或该会议的对象已创建 |
| MeetingNetworkError | 201007 | 请求会议服务失败 |
| SDKMeetingFail | 201009 | 会议 SDK 内部错误 |
| MeetingUserNotFound | 201010 | 会议中没有该成员 |
| MeetingInvalidArgument | 201012 | 参数错误 |
| MeetingHostFail | 201013 | host 异常或未设置（当前不返回） |
| MeetingLocalTrackUnavailable | 201208 | 本地轨道不可用 |
| MeetingRemoteTrackUnavailable | 201209 | 远端轨道不可用（成员在会，但没有这一路流） |
| MeetingCapabilityUnsupported | 201211 | 当前不支持该能力，如屏幕共享没有本地预览 |
| MeetingRequestTimeout | 201353 | 等待超时 |
| MeetingResponseParseFailed | 201356 | 会议服务的响应解析失败 |

+ `101xxx` 来自底层 SRTC，原样返回；`201xxx` 是会议 SDK 自己的错误码
+ `1000`～`99999` 是服务端的业务错误码，原样返回，见[服务端 API 错误码](/zh/meeting/server-api/error-codes)。
  其中不允许开麦、开摄像头、共享的几个错误码统一返回 `MeetingStatusReject`
+ 有些枚举名数值相同（如 `NotInitialized` 与 `InvalidOperation`），不能同时写进一个 `switch`
+ 错误描述用 `SMeetingEngine_GetStatusMsg` 获取，默认英文；需要中文时调用 `SMeetingEngine_SetLanguage("zh-CN")`

## 旧码对照

`1.0.0-alpha.10` 重新编排了错误码，枚举名不变、数值改变。用枚举名判断的代码重新编译即可；按数字判断的代码按下表修改。

| 枚举名 | 旧值（alpha.9 及以前） | 新值（alpha.10 起） |
| --- | :---: | :---: |
| SystemError | 100001 | 101025 |
| NotInitialized | 100002 | 101024 |
| MediaNotInitialized | 100003 | 101024 |
| ProtocolParsingError | 100004 | 101011 |
| Timeout | 100005 | 101007 |
| InvalidArgs | 100006 | 101031 |
| Conflict | 100007 | 101005 |
| SdkTokenInvalid | 100008 | 101004 |
| NetError | 100009 | 101006 |
| MediaNetError | 100010 | 101012 |
| NotFound | 100011 | 101003 |
| SDKFail | 101000 | 101025 |
| DeviceFail | 101001 | 101018 |
| DeviceNoFind | 101002 | 101021 |
| UserNotFound | 101003 | 101204 |
| NotDevPrivate | 101004 | 101042 |
| InvalidOperation | 101005 | 101024 |
| NotSupport | 101006 | 101032 |
| DealBeQuick | 101007 | 101041 |
| MoudelNotSupport | 101008 | 101032 |
| BeforeSetting | 101009 | 101024 |
| ChannelJoinError | 101100 | 101025 |
| ChannelJoinTimeOut | 101101 | 101007 |
| StreamJoinError | 101200 | 101012 |
| StreamJoinConflict | 101201 | 101005 |
| VideoCapturerError | 101202 | 101018 |
| NotFindStreamTrack | 101203 | 101003 |
| ExceedingSpecifiedQuantity | 101204 | 101020 |
| MeetingStatusReject | 201001 | 201004 |
| SDKMeetingFail | 201000 | 201009 |
| MeetingHostFail | 201002 | 201013 |

<Warning>
`101003`、`101004`、`101005`、`101007`、`101204` 和 `201001` 新旧版本都有，但含义不同。例如 `201001` 原来是「房间权限拒绝」，现在是「未登录」。不要让新旧数字同时出现在判断里。
</Warning>

会议 SDK 自己判断出的错误改用 `201xxx`。例如未登录时调用接口，原来返回 `NotInitialized`，现在返回 `MeetingNotLoggedIn`。用枚举名判断这类错误的代码也要补上新的枚举名。
