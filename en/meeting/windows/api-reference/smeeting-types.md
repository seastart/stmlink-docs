---
title: "Enums and data structures"
description: "Enums and structs of the SMeeting Windows SDK C++ API: StatusCode values, DisconnectReason, chat, raise-hand, camera, microphone, sharing, role, device, and network-level enums, plus SMeetingCreateMeetingModel fields with defaults, attachments, resources, and CustomPublishTrack."
---

## Enums

### StatusCode

| Value | Name | Description |
| --- | --- | --- |
| 0 | OK | Success |
| 101025 | SystemError | Internal system error |
| 101024 | NotInitialized | Not initialized, or not allowed in the current state |
| 101024 | MediaNotInitialized | The media module isn't initialized yet |
| 101011 | ProtocolParsingError | Protocol or response parsing error |
| 101007 | Timeout | Timed out |
| 101031 | InvalidArgs | Invalid arguments |
| 101005 | Conflict | Conflict from a repeated operation |
| 101004 | SdkTokenInvalid | The SDK token is invalid |
| 101006 | NetError | Network error |
| 101012 | MediaNetError | Media network error |
| 101003 | NotFound | The stream track doesn't exist |
| 101026 | SyncDeal | The operation was canceled |
| 101026 | UserCancelled | The operation was canceled, such as a canceled pre-call network check |
| 101025 | SDKFail | Internal SDK error |
| 101018 | DeviceFail | Device error |
| 101021 | DeviceNoFind | Device not found |
| 101204 | UserNotFound | The user wasn't found |
| 101042 | NotDevPrivate | No permission to access the device |
| 101024 | InvalidOperation | Invalid operation |
| 101032 | NotSupport | Not supported in the current environment, or a required file is missing |
| 101041 | DealBeQuick | Operation performed too quickly |
| 101032 | MoudelNotSupport | Not supported by the current media streaming mode |
| 101024 | BeforeSetting | Must be set before entering the meeting |
| 101025 | ChannelJoinError | Error joining the channel |
| 101007 | ChannelJoinTimeOut | Joining the channel timed out |
| 101012 | StreamJoinError | Error joining the media stream |
| 101005 | StreamJoinConflict | Duplicate media stream join |
| 101018 | VideoCapturerError | Camera error |
| 101003 | NotFindStreamTrack | The specified stream doesn't exist |
| 101020 | ExceedingSpecifiedQuantity | Exceeds the allowed quantity |
| 201001 | MeetingNotLoggedIn | Not logged in, or the SDK isn't initialized |
| 201003 | MeetingNotInMeeting | Not in a meeting |
| 201004 | MeetingStatusReject | Rejected by room permissions, such as turning on the microphone or camera or sharing not being allowed |
| 201006 | MeetingAlreadyInMeeting | Already in the meeting, or an object for this meeting already exists |
| 201007 | MeetingNetworkError | The request to the meeting service failed |
| 201009 | SDKMeetingFail | Internal meeting SDK error |
| 201010 | MeetingUserNotFound | The member isn't in the meeting |
| 201012 | MeetingInvalidArgument | Invalid arguments |
| 201013 | MeetingHostFail | Host error or no host set (not returned currently) |
| 201208 | MeetingLocalTrackUnavailable | The local track is unavailable |
| 201209 | MeetingRemoteTrackUnavailable | The remote track is unavailable (the member is in the meeting but has no such stream) |
| 201211 | MeetingCapabilityUnsupported | The capability isn't supported, such as local preview for screen sharing |
| 201353 | MeetingRequestTimeout | Timed out while waiting |
| 201356 | MeetingResponseParseFailed | Failed to parse the meeting service response |

For the values used by earlier versions, see [Old code mapping](/en/meeting/windows/error-codes#old-code-mapping).

### DisconnectReason

| Value | Name | Description |
| --- | --- | --- |
| -1 | Error | Error |
| 1 | Self | Exited voluntarily |
| 2 | Kicked | Removed |
| 3 | Replace | Replaced by another session with the same uid |
| 4 | Timeout | Exited due to timeout |
| 5 | Destroy | Destroyed |

### ChatMsgType

| Value | Name | Description |
| --- | --- | --- |
| 1 | Text | Text |
| 2 | File | File |
| 3 | Pic | Image |
| 4 | Sound | Audio |

### HandupType

| Value | Name | Description |
| --- | --- | --- |
| 1 | Mic | Raise hand for the microphone |
| 2 | Camera | Raise hand for the camera |
| 3 | Chat | Raise hand for chat |

### UserHandupStep

| Value | Name | Description |
| --- | --- | --- |
| 1 | Request | Request |
| 2 | Cancel | Cancel |
| 3 | ConfirmOpen | Approve turning on |
| 4 | RejectOpen | Decline turning on |

### CameraState

| Value | Name | Description |
| --- | --- | --- |
| 1 | On | On |
| 2 | Off | Off |

### MicState

| Value | Name | Description |
| --- | --- | --- |
| 1 | On | On |
| 2 | Off | Off |

### ShareType

| Value | Name | Description |
| --- | --- | --- |
| 0 | Normal | Normal |
| 1 | Screen | Screen |
| 2 | WhiteBoard | Whiteboard |

### Role

| Value | Name | Description |
| --- | --- | --- |
| 0 | Member | Regular member |
| 1 | Host | Host |
| 2 | CoHost | Co-host |

### DeviceType

| Value | Name | Description |
| --- | --- | --- |
| 1 | Mic | Microphone |
| 2 | Speaker | Speaker |
| 3 | Camera | Camera |

### DeviceStatus

| Value | Name | Description |
| --- | --- | --- |
| 2 | NoFail | Normal |
| 1 | Fail | Abnormal |

### StreamNetLevel

| Value | Name | Description |
| --- | --- | --- |
| 0 | Good | Good |
| -1 | NotGood | Fair |
| -2 | Terrible | Poor |
| -3 | Catastrophic | Catastrophic |

### VoiceChangerPreset

Voice changer presets, available since `1.0.0-alpha.10`:

| Value | Name | Description |
| --- | --- | --- |
| 0 | Deep | Deeper (default): pitch -4, formant 0.88 |
| 1 | Bright | Brighter: pitch +3, formant 1.12 |

### VirtualBackgroundAnonymizeStyle

Person masking styles, available since `1.0.0-alpha.10`:

| Value | Name | Description |
| --- | --- | --- |
| 0 | Mosaic | Mosaic (default) |
| 1 | Blur | Gaussian blur |

### VirtualBackgroundAnonymizeTarget

Person masking targets, available since `1.0.0-alpha.10`:

| Value | Name | Description |
| --- | --- | --- |
| 0 | Person | Mask only the person and keep the background (default) |
| 1 | Frame | Mask the whole frame |

### VirtualBackgroundLicenseStatus

License status of virtual background and person masking, available since `1.0.0-alpha.10`:

| Value | Name | Description |
| --- | --- | --- |
| 0 | Valid | Valid |
| 1 | None | No license code set, or not verified yet |
| 2 | Invalid | The license code is invalid |
| 3 | BindingMismatch | The license code doesn't match the current server address or program |
| 4 | Expired | Expired |
| 5 | UpdateExpired | Past the free-upgrade cutoff date |
| 6 | FeatureNotLicensed | The license code doesn't include this feature |

### VoiceLicenseStatus

License status of the voice changer, available since `1.0.0-alpha.10`:

| Value | Name | Description |
| --- | --- | --- |
| 0 | Valid | Valid |
| 1 | None | No license code set, or not verified yet |
| 2 | Invalid | The license code is invalid |
| 3 | BindingMismatch | The license code doesn't match the current server address or program |
| 4 | Expired | Expired |
| 5 | UpdateExpired | Past the free-upgrade cutoff date |
| 6 | FeatureNotLicensed | The license code doesn't include this feature |

---

## Data structures

### SMeetingCreateMeetingModel

Meeting creation model:

| Field | Type | Description | Default |
| --- | --- | --- | --- |
| room_no | std::string | Room number | - |
| title | std::string | Meeting title | - |
| content | std::string | Meeting content | - |
| password | std::string | Password | - |
| meeting_type | int | Meeting type (1: instant, 2: scheduled) | 1 |
| meeting_mode | int | Meeting mode (1: normal, 2: composite, 3: voice, 4: training, 5: sub-meeting) | 1 |
| plan_time | long long | Scheduled time (Unix timestamp) | 0 |
| plan_dur | int | Scheduled duration | 0 |
| conferee | `std::vector<std::string>` | List of invitees | - |
| co_host | `std::vector<std::string>` | List of co-hosts | - |
| maximum | int | Maximum number of people | 0 |
| end_type | int | End type (0: extend, 1: force end) | 1 |
| entry_mute_policy | int | Mute-on-entry policy (1: forced, 2: off, 3: mute when more than 6 people) | 3 |
| watermark_disabled | bool | Whether the watermark is disabled | true |
| screenshot_disabled | bool | Whether screenshots are disabled | false |
| chat_disabled | bool | Whether chat is disabled | false |
| auto_record | bool | Whether to record automatically | true |
| attend_type | int | Entry restriction type (1: unrestricted, 3: invitees only) | 1 |
| waiting_room_disabled | bool | Whether the waiting room is disabled | true |
| enter_before_host_disabled | bool | Whether entering before the host is prevented | false |
| parent | std::string | Parent meeting ID | - |
| extend_info | std::string | Extended info | - |

### SMeetingMeetingAttachments

Meeting attachment:

| Field | Type | Description |
| --- | --- | --- |
| name | std::string | Name |
| key | std::string | Key |

### SMeetingNetworkCheckOptions

Options for the pre-call network check, used by [networkCheck](/en/meeting/windows/api-reference/smeeting-engine#pre-call-network-check). Available since `1.0.0-alpha.10`. Leave everything empty when logged in; when not logged in, set `api_base` and `app_id`, or only `token`.

| Field | Type | Description | Default |
| --- | --- | --- | --- |
| api_base | std::string | SRTC service address, the `client_api` in an SRTC token, e.g. `https://rtc.example.com/client/` | - |
| app_id | std::string | App ID | - |
| token | std::string | Any SRTC token, used only to get the service address and app ID | - |
| timeout_ms | int | Timeout per item (milliseconds) | 3000 |

### SMeetingMeetingAlarm

In-meeting alarm, see [onMeetingAlarm](/en/meeting/windows/api-reference/smeeting-events#room-events). Available since `1.0.0-alpha.10`:

| Field | Type | Description |
| --- | --- | --- |
| alarm_id | std::string | Alarm ID |
| source | std::string | Alarm source: `mcu` cloud recording / stream mixing task, `stream_push` live push, `agent` AI agent |
| kind | std::string | Alarm type, a subtype within the source; for alarms reported by an AI agent, its custom type |
| level | int | Alarm level: 2 warning, 3 critical |
| brief | std::string | One-line summary |
| detail | std::string | Details, only for alarms reported by AI agents |
| target_uid | std::string | UID of the member the alarm is about; empty if none. Use it to locate their video |
| target_name | std::string | Display name of the member the alarm is about |
| alarm_at | long long | Time the alarm was raised (Unix timestamp in seconds) |

### CustomPublishTrack

Custom publish track:

| Field | Type | Description |
| --- | --- | --- |
| desc | std::string | Description |
| width | int | Width |
| height | int | Height |
| fps | int | Frame rate |
| bitrate | int | Bitrate |
| encode | int | Encoding |
