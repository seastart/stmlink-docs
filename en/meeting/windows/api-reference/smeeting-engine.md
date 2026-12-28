---
title: "ISMeetingEngine engine API"
description: "Engine-level C++ API of the SMeeting Windows SDK: global init and version functions, engine settings and event handler, login and logout, meeting management HTTP APIs, creating and leaving ISMeetingChannel objects, device enumeration, log upload, IM, and resource drive APIs."
---

`ISMeetingEngine` is the SDK engine object. It handles engine-level capabilities such as the login session, the meeting management HTTP APIs, the channel object lifecycle, local devices, device enumeration, the pre-call network check, IM, and cloud storage.

In-meeting operations and remote media objects are on [ISMeetingChannel](/en/meeting/windows/api-reference/smeeting-channel).

---

## Global functions

### Initialize the engine
```cpp
SMEETING_API StatusCode SMEETING_CALL SMeetingEngine_Init(ISMeetingEngine** meet);
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| meet | ISMeetingEngine** | Output pointer to the engine object |

**Returns**

`StatusCode` - Error code

### Get the SDK version
```cpp
SMEETING_API StatusCode SMEETING_CALL SMeetingEngine_Version(std::string& s);
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| s | std::string& | Output version string |

**Returns**

`StatusCode` - Error code

### Get an error code description
```cpp
SMEETING_API void SMEETING_CALL SMeetingEngine_GetStatusMsg(StatusCode code, char* msg);
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| code | StatusCode | Error code |
| msg | char* | Output buffer for the error description, at least 256 bytes |

The output is UTF-8, ends with `\0`, is in English by default, and follows `SMeetingEngine_SetLanguage`. `1.0.0-alpha.9` and earlier output GB2312.

### Get the last error description
```cpp
SMEETING_API void SMEETING_CALL SMeetingEngine_GetLastErrorMessage(char* msg);
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| msg | char* | Output buffer for the error description, at least 256 bytes, UTF-8 |

Available since `1.0.0-alpha.10`. When a synchronous API returns a server error code in `1000`–`99999`, call this right away to get the description provided by the server; it's empty when there is no error. For asynchronous APIs, use the second parameter of the callback.

### Set the language
```cpp
SMEETING_API void SMEETING_CALL SMeetingEngine_SetLanguage(const char* lang);
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| lang | const char* | Language code (BCP 47, e.g. `"zh-CN"`, `"en"`) |

A process-wide setting that affects the SDK's error texts and the language of backend requests. It can be called at any time. If it's never called, SDK error texts are in English and backend requests use the Windows regional language.

---

## Engine settings and callbacks

### Get the engine settings object
```cpp
virtual StatusCode getSetting(ISMeetingSetting** sett) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| sett | ISMeetingSetting** | Output pointer to the settings object |

**Returns**

`StatusCode` - Error code

### Set the engine event handler
```cpp
virtual StatusCode setEventHandler(ISMeetingEngineEvent* e) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| e | ISMeetingEngineEvent* | Event handler object |

**Returns**

`StatusCode` - Error code

---

## Login and logout APIs

### Log in
```cpp
virtual StatusCode login(std::string token, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| token | std::string | Login token |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Log out
```cpp
virtual StatusCode logout(Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Get your own info
```cpp
virtual StatusCode getSelf(Callback back) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Get the device list
```cpp
virtual StatusCode listAgent(std::vector<int> type, int page, std::string find_key = "", Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| type | `std::vector<int>` | List of device types |
| page | int | Page number |
| find_key | std::string | Search keyword |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

---

## Meeting management APIs

### Create a meeting
```cpp
virtual StatusCode createRoom(SMeetingCreateMeetingModel model, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| model | SMeetingCreateMeetingModel | Room configuration model |
| back | Callback | Asynchronous callback |

On success, the callback data is `{"meeting_id":"","room_no":""}`; use `room_no` to enter the meeting.

**Returns**

`StatusCode` - Error code

### Update room info
```cpp
virtual StatusCode updateRoom(SMeetingCreateMeetingModel model, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| model | SMeetingCreateMeetingModel | Room configuration model |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Update the background and attachments
```cpp
virtual StatusCode updateBgAndAttach(std::string meeting_id, std::string background, std::vector<SMeetingMeetingAttachments>, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| meeting_id | std::string | Meeting ID |
| background | std::string | Background URL |
| attachments | `std::vector<SMeetingMeetingAttachments>` | List of attachments |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Get ongoing meetings
```cpp
virtual StatusCode attendeeRoom(int page, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| page | int | Page number |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Get past meetings
```cpp
virtual StatusCode attendedRoom(int page, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| page | int | Page number |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Get meeting details
```cpp
virtual StatusCode detailRoom(std::string meeting_id, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| meeting_id | std::string | Meeting ID |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Get meeting details by room number
```cpp
virtual StatusCode detailRoomByRoomNo(std::string room_no, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| room_no | std::string | Room number |
| back | Callback | Asynchronous callback |

Available since `1.0.0-alpha.10`; returns the same data as `detailRoom`. Use it to show the meeting title and start time on the waiting page when entering returns `2120` (waiting for the host) or `2118` (waiting room).

**Returns**

`StatusCode` - Error code

### Cancel a meeting
```cpp
virtual StatusCode cancelRoom(std::string meeting_id, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| meeting_id | std::string | Meeting ID |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Get the meeting member list
```cpp
virtual StatusCode participantRoom(std::string meeting_id, int page, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| meeting_id | std::string | Meeting ID |
| page | int | Page number |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

---

## Meeting channel APIs

### Create a channel object
```cpp
virtual StatusCode createChannel(std::string roomno, ISMeetingChannel** ch) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| roomno | std::string | Room number |
| ch | ISMeetingChannel** | Output pointer to the channel object |

`createChannel` only creates the channel object and does **not** enter the meeting right away. After it returns, call `ISMeetingChannel::enter()` to actually enter the meeting.

**Returns**

`StatusCode` - Error code

### Create a channel object by meeting ID
```cpp
virtual StatusCode createChannelByMeetingId(std::string meetingid, ISMeetingChannel** ch) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| meetingid | std::string | Meeting ID |
| ch | ISMeetingChannel** | Output pointer to the channel object |

**Returns**

`StatusCode` - Error code

### Leave a channel
```cpp
virtual StatusCode leaveChannel(std::string channelId, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| channelId | std::string | Channel ID, that is, the room number you passed to `createChannel` |
| back | Callback | Asynchronous callback |

After you exit, the channel object is destroyed; don't use the original `ISMeetingChannel*` pointer again.

**Returns**

`StatusCode` - Error code

### Leave all channels
```cpp
virtual StatusCode leaveAllChannel(Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Get the current channel ID list
```cpp
virtual StatusCode getChannelIds(std::string& s) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| s | std::string& | Output list of channel IDs as a JSON array |

**Returns**

`StatusCode` - Error code

---

## Local device APIs

Since `1.0.0-alpha.10`, the microphone, camera, and screen sharing objects come from the engine, without creating a channel object first:

```cpp
virtual StatusCode getLocalMic(IMEETLocalMic**) = 0;
virtual StatusCode getLocalCamera(IMEETLocalCamera**) = 0;
virtual StatusCode getLocalScreen(IMEETLocalScreen**) = 0;
```

For parameters and usage, see [Local media stream APIs](/en/meeting/windows/api-reference/smeeting-media#local-media-stream-apis).

---

## Device enumeration APIs

### Get the video device list
```cpp
virtual StatusCode getEnumVideo(std::string& dev) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| dev | std::string& | Output video devices as a JSON string |

**Returns**

`StatusCode` - Error code

### Get the screen list
```cpp
virtual StatusCode getEnumScreen(std::string& dev) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| dev | std::string& | Output screens as a JSON string |

**Returns**

`StatusCode` - Error code

### Get the audio device list
```cpp
virtual StatusCode getEnumAudio(std::string& dev) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| dev | std::string& | Output audio devices as a JSON string |

**Returns**

`StatusCode` - Error code

### Get the speaker list
```cpp
virtual StatusCode getEnumSpeaker(std::string& dev) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| dev | std::string& | Output speakers as a JSON string |

**Returns**

`StatusCode` - Error code

---

## Log and IM APIs

### Upload a log
```cpp
virtual StatusCode addUploadLog(const char* type, const char* msg) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| type | const char* | Log type |
| msg | const char* | Log content |

**Returns**

`StatusCode` - Error code

### Enable IM
```cpp
virtual StatusCode enableIm(Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

### Disable IM
```cpp
virtual void disableIm(Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| back | Callback | Asynchronous callback |

---

## Pre-call network check

Available since `1.0.0-alpha.10`. Before entering a meeting, checks five items: network permission, network connection, MTU, DNS resolution, and server connectivity. You don't need to enter a meeting.

### Start the check
```cpp
virtual StatusCode networkCheck(SMeetingNetworkCheckOptions opt) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| opt | [SMeetingNetworkCheckOptions](/en/meeting/windows/api-reference/smeeting-types#smeetingnetworkcheckoptions) | Check options; pass the defaults when logged in |

Set the engine callbacks with `setEventHandler` first. The check runs asynchronously: `onNetworkCheckItem` fires for each finished item, and `onNetworkCheckResult` fires once at the end. Callbacks fire on SDK internal threads; don't do time-consuming work in them.

```cpp
engine->networkCheck(SMeeting::SMeetingNetworkCheckOptions());
```

`resultJson` in `onNetworkCheckResult`:

```json
{
  "status": "ok",
  "items": [
    { "id": "connectivity", "status": "pass", "reason": "", "message": "", "costMs": 12, "data": {} }
  ],
  "costMs": 4800
}
```

| Field | Description |
| --- | --- |
| status | Overall result: `ok` normal, `warning` usable but at risk, `fail` at least one item failed |
| items | Always 5 items, in the order `permission` (network permission), `connectivity` (network connection), `mtu`, `dns` (DNS resolution), `server` (server connectivity). `onNetworkCheckItem` gives one of them each time |
| items[].status | `pass` passed, `warning` at risk, `fail` failed, `skipped` not checked, `unsupported` not supported |
| items[].reason | Reason code; an empty string when passed |
| items[].message | Description |
| costMs | Time taken (milliseconds) |

`data.meeting_api` of the `server` item tells whether the meeting service is reachable. If it isn't, the item is `fail` and `reason` is `meeting_api_unreachable`. When not logged in, the meeting service isn't checked and `meeting_api` is `skipped`.

**Returns**

`StatusCode` - Error code. Returns `MeetingNotLoggedIn` when not logged in and no service address or token is given, `MeetingInvalidArgument` when no callback is set, and `Conflict` when a check is already in progress.

### Cancel the check
```cpp
virtual StatusCode cancelNetworkCheck() = 0;
```

After canceling, you receive `onNetworkCheckResult` with `code` set to `UserCancelled`. Does nothing when no check is in progress.

**Returns**

`StatusCode` - Error code

---

## Cloud storage APIs

### Presigned upload
```cpp
virtual StatusCode presignedPutObject(std::string type, std::string meeting_id, std::string ext, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| type | std::string | Purpose: `chat` chat file, `attach` meeting attachment, `background` meeting background image |
| meeting_id | std::string | Meeting ID |
| ext | std::string | File extension without the dot, e.g. `pdf`; required, pass `bin` when there is none |
| back | Callback | Asynchronous callback |

On success, the callback data is `{"url":"","key":"","ext":""}`. Your app sends the file to `url` with PUT and the header `Content-Type: application/octet-stream`, then uses `key` according to the purpose:

+ Chat file: send it with `sendRoomChatMessage` or `sendRoomChatMessageTo`; for the message format, see [file messages](/en/meeting/windows/api-reference/smeeting-channel#send-a-chat-message-private-or-public)
+ Meeting attachment or background image: save it with `updateBgAndAttach`

**Returns**

`StatusCode` - Error code

### Presigned download
```cpp
virtual StatusCode presignedGetObject(std::string id, std::string res_key, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| id | std::string | Resource ID (not supported by the server yet; pass an empty string) |
| res_key | std::string | Resource key (for chat files, the key in the message) |
| back | Callback | Asynchronous callback |

The download URL expires; get a new one before each download.

**Returns**

`StatusCode` - Error code

### Get the meeting background URL
```cpp
virtual StatusCode resourcesMeetingBg(std::string id, Callback back = NULL) = 0;
```

Gets a signed download URL for a meeting's background image. On success, the callback data is `{"url": "..."}`.

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| id | std::string | Meeting ID |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

---

## Release API

### Release the engine
```cpp
virtual void del() = 0;
```
