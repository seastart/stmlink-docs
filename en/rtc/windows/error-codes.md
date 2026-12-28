---
title: "Error codes"
description: "StatusCode values returned by the Windows SRTC C++ SDK: the 101xxx codes with enum names and meanings, and the mapping from the values used in 0.2.1-alpha.14 and earlier. Read when a Windows SDK call returns a non-OK status."
---

The table below applies to 0.2.1-alpha.15 and later. Earlier versions use different values; when upgrading, see [Old code mapping](#old-code-mapping).

| **Enum name** | **Value** | **Description** |
| --- | :---: | --- |
| OK | 0 | No error |
| NotFound / NotFindStreamTrack | 101003 | Track not found |
| SdkTokenInvalid | 101004 | The token is invalid or has expired |
| Conflict / StreamJoinConflict | 101005 | Already joined, or a duplicate operation |
| NetError | 101006 | Connection failed |
| Timeout / ChannelJoinTimeOut | 101007 | Connection timed out |
| ProtocolParsingError | 101011 | Failed to parse a message |
| MediaNetError / StreamJoinError | 101012 | Media network error |
| DeviceFail / VideoCapturerError | 101018 | Device capture failed |
| ExceedingSpecifiedQuantity | 101020 | Publish limit reached |
| DeviceNoFind | 101021 | Device not found |
| NotInitialized / MediaNotInitialized / InvalidOperation / BeforeSetting | 101024 | Not allowed in the current state, for example not initialized or not in a channel |
| SystemError / SDKFail / ChannelJoinError | 101025 | Internal error |
| SyncDeal / UserCancelled | 101026 | Operation canceled |
| InvalidArgs | 101031 | Invalid argument |
| NotSupport / MoudelNotSupport | 101032 | Feature not supported |
| DealBeQuick | 101041 | Operations are too frequent |
| NotDevPrivate | 101042 | Device permission denied |
| UserNotFound | 101204 | User not found |

+ Enum names on the same row share one value, so a `switch` can contain only one of them; otherwise it doesn't compile
+ Business error codes from the server (1000 to 99999) are returned as is and aren't in the enum. For example, 1026 and 1033 mean the concurrency limit has been reached
+ Get the error description with [RTCEngine_GetStatusMsg](/en/rtc/windows/api-reference/IRTCEngine#get-the-error-code-description); it's in English by default

### Old code mapping

0.2.1-alpha.15 renumbers the error codes: enum names stay the same, values change. Code that checks enum names only needs a recompile; code that checks numbers must be updated using this table.

| Enum name | Old value (alpha.14 and earlier) | New value (alpha.15 and later) |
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
101003 to 101007 and 101204 exist in both old and new versions but mean different things. For example, 101003 used to mean "user not found" and now means "track not found".
</Warning>
