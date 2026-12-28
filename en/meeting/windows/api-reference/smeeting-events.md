---
title: "Event callbacks"
description: "All callbacks of the SMeeting Windows SDK: engine-level ISMeetingEngineEvent (devices, network probe, IM) and meeting-level ISMeetingChannelEvent (connection, members, room state, host controls, media quality, sign-in, recording, sub-meetings), with parameters and when to bind them."
---

Callbacks are split into **engine-level** `ISMeetingEngineEvent` and **meeting-level** `ISMeetingChannelEvent`.

- Engine-level callbacks are bound through `ISMeetingEngine::setEventHandler()`.
- Meeting-level callbacks are bound through `ISMeetingChannel::setEventHandler()` and **must be set before `enter()`**; otherwise you miss events raised while entering the meeting.

Meeting-level callbacks no longer take `roomno` as the first parameter. If one handler serves multiple channel objects, use `channel->getChannelId()` or `channel->getRoom()` to tell them apart.

---

## ISMeetingEngineEvent (engine level)

### Device events

| Event | Parameters | Description |
| --- | --- | --- |
| onDeviceChange | DeviceType tp, bool isadd, std::string name | A device was plugged in or unplugged |
| onDefDeviceChange | DeviceType tp, std::string name | The default device changed |

### Network probe events

| Event | Parameters | Description |
| --- | --- | --- |
| onStreamProbeResult | int step, std::string result | Network probe result. It doesn't fire currently; to check the network before a meeting, use `networkCheck` |
| onNetworkCheckItem | std::string itemJson | One item of the pre-call network check finished (since 1.0.0-alpha.10). For the JSON format, see [Pre-call network check](/en/meeting/windows/api-reference/smeeting-engine#pre-call-network-check) |
| onNetworkCheckResult | StatusCode code, std::string resultJson | The pre-call network check ended (since 1.0.0-alpha.10); fires once. When `code` is `OK`, check `status` in `resultJson`; `UserCancelled` means it was canceled; `resultJson` is empty when the check couldn't run |

### Local audio events

Available since `1.0.0-alpha.10`.

| Event | Parameters | Description |
| --- | --- | --- |
| onLocalSpeakers | std::string speakers | Local microphone level. Fires once `openMic()` turns on the microphone, without entering a meeting, so you can use it to test the microphone before the meeting. The format is `[{"uid":"","db":0,"pow":0}]`, every 200 ms by default |
| onAiDenoiseOverload | - | The CPU can't keep up and AI noise suppression was paused automatically. Tell the user, then call `resumeAiDenoise()` to resume |

### IM events

| Event | Parameters | Description |
| --- | --- | --- |
| onImEnabled | std::string uid, std::string sid | IM is enabled |
| onImDisconnected | int reason, StatusCode code, std::string message | IM disconnected |
| onImReconnected | - | IM reconnected |
| onImReconnecting | - | IM is reconnecting |
| onImCallMessage | std::string uid, std::string name, std::string content, bool forceJoin | Call message. `content` is JSON with `meeting_id`, `room_no`, `title`, and `force_join`. When `forceJoin` (since 1.0.0-alpha.10) is `true`, we recommend entering the meeting directly without showing the incoming call screen |
| onMeetingStartMessage | std::string content | Meeting start message |
| onImCustomMessage | std::string action, std::string content, std::string sid, std::string uid, std::string name | Out-of-meeting custom message (since 1.0.0-alpha.10), sent by your backend through the Server API. `action` and `content` are what the sender specified; `sid` / `uid` / `name` identify the sender |
| onHostEnteredMessage | std::string meetingId, std::string roomNo, std::string title | The host has entered (since 1.0.0-alpha.10). Sent to members who got `2120` when entering and are waiting for the host. Check `meetingId`, then call `enter()` again with the original password; the SDK doesn't enter automatically. If the meeting also has the waiting room on, you get `2118` next |
| onWaitingMeetingEndMessage | std::string meetingId, std::string roomNo, std::string title | The meeting ended or was canceled (since 1.0.0-alpha.10). Sent to members still in the waiting room or waiting for the host. Tell the user and leave the waiting page; you don't need to call `exitWaitRoom()` |

---

## ISMeetingChannelEvent (meeting level)

### Connection state events

| Event | Parameters | Description |
| --- | --- | --- |
| onDisconnected | DisconnectReason, StatusCode, std::string | Disconnected |
| onReconnected | - | Reconnected |
| onReconnecting | - | Reconnecting |

### Member events

| Event | Parameters | Description |
| --- | --- | --- |
| onUserEnter | std::string userdata | A member entered |
| onUserExit | std::string userdata, DisconnectReason reason | A member exited |
| onUserCameraStateChanged | std::string uid, CameraState newstate, bool by_admin, std::string op_uid | A member's camera state changed |
| onUserAudioStateChanged | std::string uid, MicState newstate, bool by_admin, std::string op_uid | A member's audio state changed |
| onUserNameChanged | std::string uid, std::string newname, bool by_admin, std::string op_uid | A member's name changed |
| onUserRoleChanged | std::string uid, Role newrole, bool by_admin, std::string op_uid | A member's role changed |
| onUserChatDisabledChanged | std::string uid, bool newstate, bool by_admin, std::string op_uid | A member's chat permission changed |
| onUserHandup | std::string uid, HandupType tp, UserHandupStep step | A member raised a hand |

### Room events

| Event | Parameters | Description |
| --- | --- | --- |
| onRoomCameraStateChanged | std::string uid, bool self_unmute_camera_disabled, bool camera_disabled | Room camera state |
| onRoomMicStateChanged | std::string uid, bool self_unmute_mic_disabled, bool mic_disabled | Room microphone state |
| onRoomChatDisabledChanged | std::string uid, bool newstatus | Room chat state |
| onRoomScreenshotDisabledChanged | std::string uid, bool newstatus | Room screenshot state |
| onRoomWaterMarkDisabledChanged | std::string uid, bool newstatus | Room watermark state |
| onRoomLockChanged | bool lock | Room lock state |
| onRoomShareStart | std::string uid, ShareType st | Sharing started |
| onRoomShareStop | std::string uid, ShareType st, bool by_admin, std::string op_uid | Sharing stopped |
| onRoomChatMessage | std::string uid, bool pri, ChatMsgType msg_type, std::string msg | Chat message. `pri` is `true` for private messages (since `1.0.0-alpha.10`; always `false` before that) |
| onCustomMessage | std::string action, std::string msg, std::string uid, bool pri | Custom message (since 1.0.0-alpha.10): sent by members or by the server, plus in-meeting messages the SDK does not recognize. `action` is the message name and `msg` the content, or the original JSON string for messages it does not recognize |
| onRoomCustomMessage | std::string uid, bool pri, std::string msg | Legacy callback; prefer `onCustomMessage`. Fires only for messages sent by the server or not recognized by the SDK, and `msg` is the whole original JSON; custom messages sent by members arrive in `onRoomChatMessage` with `msg_type` 5 |
| onRoomMcuTaskChange | int task_type, int task_status | MCU task changed |
| onMeetingAlarm | const SMeetingMeetingAlarm& alarm | In-meeting alarm (since 1.0.0-alpha.10): recording errors, stream push failures, problems found by an AI agent, and more. Received only by members allowed to see alarms, by default the host and co-hosts. For the fields, see [SMeetingMeetingAlarm](/en/meeting/windows/api-reference/smeeting-types#smeetingmeetingalarm) |
| onRoomShareStateChange | bool share_state | Sharing state changed |
| onRoomWaitRoomStateChange | bool new_st | Waiting room state changed |

### Host control events

| Event | Parameters | Description |
| --- | --- | --- |
| onAdminRequestOpenMic | std::string uid | The host asks you to turn on the microphone |
| onAdminRequestOpenCamera | std::string uid | The host asks you to turn on the camera |
| onAdminUpdateName | std::string uid, std::string name | The host changed your name |
| onAdminConfirmHandup | std::string uid, int code, bool approve | The host responded to your raised hand |
| onAdminMoveInWaitRoom | - | Moved into the waiting room |
| onAdminWaitRoomEnterRoomFinish | int code, std::string msg | Finished entering the room |

### Device events

| Event | Parameters | Description |
| --- | --- | --- |
| onDeviceStatusChange | DeviceType tp, DeviceStatus status | Device status changed |
| onShareTargetNotFind | - | Sharing target not found |

### Media stream events

| Event | Parameters | Description |
| --- | --- | --- |
| onStreamUpLevel | StreamNetLevel level | Uplink network quality |
| onStreamDownLevel | std::string uid, StreamNetLevel level | Downlink network quality |
| onStreamUpStat | std::string upstat | Uplink statistics |
| onStreamDownStat | std::string downstat | Downlink statistics |
| onStreamSpeakers | std::string Speakers | List of speakers |
| onFrameTimeOut | std::string uid, std::string track_id, std::string track_desc, int loading | Frame timeout |

### Sign-in events

| Event | Parameters | Description |
| --- | --- | --- |
| onSigninActivity | std::string name, std::string desc, long long enddt | Sign-in activity |
| onSigninFinish | std::string name | Sign-in finished |
| onWaitRoomMemberEnter | std::string uid, std::string name | A member entered the waiting room |
| onWaitRoomMemberLeave | std::string uid, std::string name | A member exited the waiting room |

### Recording events

| Event | Parameters | Description |
| --- | --- | --- |
| onRecordStatusChange | std::string k, int status, std::string msg | Recording status changed |

### Sub-meeting events

| Event | Parameters | Description |
| --- | --- | --- |
| onAdminStartSubMeeting | std::string meeting_id, std::string title, std::string users | Sub-meeting started |
| onAdminStopSubMeeting | std::string parent_meeting_id | Sub-meeting stopped |
| onAdminMoveSubMeetingUser | std::string to_meeting_title, std::string to_meeting_id | Member moved to another sub-meeting |
| onUserHelpSubMeeting | std::string meeting_id, std::string title, std::string parent | Help requested |
