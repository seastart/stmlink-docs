---
title: "错误码"
description: "Windows SRTC 音视频 SDK 错误码枚举与处理说明"
---

下表自 0.2.1-alpha.15 起生效。更早版本的数值不同，升级见[旧码对照](#旧码对照)。

| **枚举名** | **枚举值** | **说明** |
| --- | :---: | --- |
| OK | 0 | 无错误 |
| NotFound / NotFindStreamTrack | 101003 | 流轨道不存在 |
| SdkTokenInvalid | 101004 | Token 不合法或已失效 |
| Conflict / StreamJoinConflict | 101005 | 已加入或重复操作 |
| NetError | 101006 | 连接失败 |
| Timeout / ChannelJoinTimeOut | 101007 | 连接超时 |
| ProtocolParsingError | 101011 | 消息解析失败 |
| MediaNetError / StreamJoinError | 101012 | 媒体网络错误 |
| DeviceFail / VideoCapturerError | 101018 | 设备采集失败 |
| ExceedingSpecifiedQuantity | 101020 | 超过发布上限 |
| DeviceNoFind | 101021 | 设备不存在 |
| NotInitialized / MediaNotInitialized / InvalidOperation / BeforeSetting | 101024 | 当前状态不允许该操作，如未初始化、未加入频道 |
| SystemError / SDKFail / ChannelJoinError | 101025 | 内部错误 |
| SyncDeal / UserCancelled | 101026 | 操作被取消 |
| InvalidArgs | 101031 | 参数错误 |
| NotSupport / MoudelNotSupport | 101032 | 不支持该功能 |
| DealBeQuick | 101041 | 操作过于频繁 |
| NotDevPrivate | 101042 | 设备权限被拒绝 |
| UserNotFound | 101204 | 未找到对应用户 |

+ 同一行的多个枚举名数值相同，`switch` 里只能写其中一个，否则编译报错
+ 服务端返回的业务错误码（1000 ~ 99999）原样返回，不在枚举里。例如 1026、1033 表示并发已达上限
+ 错误描述用 [RTCEngine_GetStatusMsg](./api-reference/IRTCEngine.md#获取错误码描述) 获取，默认英文

### 旧码对照

0.2.1-alpha.15 重新编排了错误码，枚举名不变、数值改变。用枚举名判断的代码重新编译即可；按数字判断的代码按下表修改。

| 枚举名 | 旧值（alpha.14 及以前） | 新值（alpha.15 起） |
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
| SyncDeal | 100012 | 101026 |
| UserCancelled | 100013 | 101026 |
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

<Warning>
101003 ~ 101007 和 101204 新旧版本都有，但含义不同。例如 101003 原来是「未找到对应用户」，现在是「流轨道不存在」。
</Warning>
