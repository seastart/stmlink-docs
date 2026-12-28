---
title: "Error codes"
description: "StatusCode error values of the SMeeting Windows SDK: common codes (100xxx), Windows SDK codes (101xxx, devices, channel and stream join), and meeting-layer codes (201xxx). Read this when a call or callback returns a non-OK StatusCode."
---

| **Enum name** | **Value** | **Description** |
| --- | :---: | --- |
| OK | 0 | No error |
| **Common error codes** | | |
| SystemError | 101025 | Internal system error |
| NotInitialized | 101024 | Not initialized, or not allowed in the current state |
| MediaNotInitialized | 101024 | The media module isn't initialized yet |
| ProtocolParsingError | 101011 | Protocol or response parsing error |
| Timeout | 101007 | Timed out |
| InvalidArgs | 101031 | Invalid arguments |
| Conflict | 101005 | Conflict from a repeated operation |
| SdkTokenInvalid | 101004 | The SDK token is invalid |
| NetError | 101006 | Network error |
| MediaNetError | 101012 | Media network error |
| NotFound | 101003 | The stream track doesn't exist |
| SyncDeal | 101026 | The operation was canceled |
| UserCancelled | 101026 | The operation was canceled, such as a canceled pre-call network check |
| **Windows error codes** | | |
| SDKFail | 101025 | Internal SDK error |
| DeviceFail | 101018 | Device error |
| DeviceNoFind | 101021 | Device not found |
| UserNotFound | 101204 | The user wasn't found |
| NotDevPrivate | 101042 | No permission to access the device |
| InvalidOperation | 101024 | Invalid operation |
| NotSupport | 101032 | Not supported in the current environment, or a required file is missing |
| DealBeQuick | 101041 | Operation performed too quickly |
| MoudelNotSupport | 101032 | Not supported by the current media streaming mode |
| BeforeSetting | 101024 | Must be set before entering the meeting |
| ChannelJoinError | 101025 | Error joining the channel |
| ChannelJoinTimeOut | 101007 | Joining the channel timed out |
| StreamJoinError | 101012 | Error joining the media stream |
| StreamJoinConflict | 101005 | Duplicate media stream join |
| VideoCapturerError | 101018 | Camera error |
| NotFindStreamTrack | 101003 | The specified stream doesn't exist |
| ExceedingSpecifiedQuantity | 101020 | Exceeds the allowed quantity |
| **Windows error codes (SMEET)** | | |
| MeetingNotLoggedIn | 201001 | Not logged in, or the SDK isn't initialized |
| MeetingNotInMeeting | 201003 | Not in a meeting |
| MeetingStatusReject | 201004 | Rejected by room permissions, such as turning on the microphone or camera or sharing not being allowed |
| MeetingAlreadyInMeeting | 201006 | Already in the meeting, or an object for this meeting already exists |
| MeetingNetworkError | 201007 | The request to the meeting service failed |
| SDKMeetingFail | 201009 | Internal meeting SDK error |
| MeetingUserNotFound | 201010 | The member isn't in the meeting |
| MeetingInvalidArgument | 201012 | Invalid arguments |
| MeetingHostFail | 201013 | Host error or no host set (not returned currently) |
| MeetingLocalTrackUnavailable | 201208 | The local track is unavailable |
| MeetingRemoteTrackUnavailable | 201209 | The remote track is unavailable (the member is in the meeting but has no such stream) |
| MeetingCapabilityUnsupported | 201211 | The capability isn't supported, such as local preview for screen sharing |
| MeetingRequestTimeout | 201353 | Timed out while waiting |
| MeetingResponseParseFailed | 201356 | Failed to parse the meeting service response |

+ `101xxx` comes from the underlying SRTC and is returned as is; `201xxx` codes belong to the meeting SDK itself
+ `1000`–`99999` are business error codes from the server, returned as is. See [Server API error codes](/en/meeting/server-api/error-codes).
  The codes for not being allowed to turn on the microphone, turn on the camera, or share are all returned as `MeetingStatusReject`
+ Some enum names share a value (such as `NotInitialized` and `InvalidOperation`) and can't appear in the same `switch`
+ Get the error description with `SMeetingEngine_GetStatusMsg`. It's in English by default; call `SMeetingEngine_SetLanguage("zh-CN")` if you need Chinese

## Old code mapping

`1.0.0-alpha.10` renumbered the error codes: enum names stay the same, values change. Code that checks enum names only needs a recompile; update code that checks numbers according to this table.

| Enum name | Old value (alpha.9 and earlier) | New value (alpha.10 and later) |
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
`101003`, `101004`, `101005`, `101007`, `101204`, and `201001` exist in both versions but mean different things. For example, `201001` used to mean "rejected by room permissions" and now means "not logged in". Don't check old and new numbers side by side.
</Warning>

Errors that the meeting SDK detects itself now use `201xxx`. For example, calling an API before logging in used to return `NotInitialized` and now returns `MeetingNotLoggedIn`. Code that checks these errors by enum name also needs the new enum names.
