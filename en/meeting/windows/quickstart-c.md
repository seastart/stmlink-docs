---
title: "C Quickstart"
sidebarTitle: "C"
description: "Windows SMeeting C SDK quick integration: get the basic flow running in 10 minutes."
---

> Note: since `1.0.0-alpha.7`, `SMeeting_C.h` / `SMeetingEngineGlobal` have been ported to the split engine-level / meeting-level interfaces, matching the new `ISMeetingEngine` / `ISMeetingChannel` structure, so they can be used normally. Since `1.0.0-alpha.8`, the release package (`meeting_dll/include/`) **already ships** `SMeeting_C.h`, so `#include "SMeeting_C.h"` just works.

This page shows how to integrate the SMeeting SDK with C on Windows.

## Basic concepts

+ **SMeetingEngine**: the SDK core engine. Bind your callbacks with `SMeetingEngine_setEventHandler`.
+ Basic settings are made through the `SMeetingEngine_setXxx` family of functions.
+ Some APIs can only be called after you have entered the meeting.

---

## Initialize the SDK

```c
#include "SMeeting_C.h"

// Initialize the engine
StatusCodeC ret = SMeetingEngine_Init_C();
if (ret != 0) {
    return ret;
}

// Set the event callback
SMeetingEngine_setEventHandler(RoomEvent, NULL);
```

### Implement the event callback function

```c
// Event callback
int RoomEvent(int iEvent, const char* pEventData, int iDataSize, void* pContext)
{
    switch(iEvent) {
        case SMeeting_Func_CallBack:
            // A function result came back; see "callback key: xx"
            break;
        case SMeeting_Event_Disconnected:
            // The connection dropped
            break;
            
        case SMeeting_Event_Reconnected:
            // Reconnected successfully
            break;
            
        case SMeeting_Event_UserEnter:
            // A user entered
            break;
            
        case SMeeting_Event_UserExit:
            // A user left
            break;
            
        // ... handle the other events you need
    }
    return 0;
}
```

Event data is a UTF-8 JSON string of length `iDataSize`. Function results are all returned through `SMeeting_Func_CallBack` with the data `{"key":100,"code":0,"data":""}`: `key` is the callback key, `code` is the error code and `data` is the result, or the error description on failure.

<Note>
The "callback key" noted below is the number of each function in `SMeeting_C.h`. It matches `key` in the callback data; use it to tell which function a result belongs to (since `1.0.0-alpha.10`).
</Note>

---

## Set the language

```c
// BCP 47 language code, e.g. "zh-CN", "en"; affects the SDK error texts and the
// language of backend requests. Process-wide, callable at any time.
// If never called, SDK error texts are in English and backend requests use the Windows regional language
StatusCodeC ret = SMeetingEngine_SetLanguage_C("zh-CN");
```

---

## Log in and log out

### Log in

```c
const char* token = "your_token_here";
StatusCodeC ret = SMeetingEngine_login(token);
// The result arrives asynchronously in the callback (callback key: 100)
```

### Log out

```c
StatusCodeC ret = SMeetingEngine_logout();
// The result arrives asynchronously in the callback (callback key: 101)
```

---

## Create a meeting

```c
const char* json = "{\"title\":\"My meeting\",\"content\":\"Meeting description\",\"meeting_type\":1,\"meeting_mode\":1}";
int json_len = strlen(json);

StatusCodeC ret = SMeetingEngine_createRoom(json, json_len);
// The result arrives asynchronously in the callback (callback key: 110)
// On success, data is {"meeting_id":"","room_no":""}; use room_no to enter the meeting
```

---

## Enter a meeting

### Configure SDK settings

```c
SMeetingEngine_setStream_model(1);          // Stream media mode
SMeetingEngine_setSpeaker_interval(500);    // Audio-level callback period (ms)
SMeetingEngine_setStat_interval(10000);     // Network-stat callback period (ms)
SMeetingEngine_setEnable_audio_record(1);   // Enable audio recording
```

Set the log options before logging in:

```c
SMeetingEngine_setSdk_log_path("D:\\log\\");   // Log directory
SMeetingEngine_setEnable_stream_log(1);        // Enable stream logs
```

### Enter the room

```c
const char* roomno = "123456789";
const char* pass = "";  // Meeting password; empty when there is none

// The display name comes from the token used by SMeetingEngine_login; it is no
// longer an enter parameter
StatusCodeC ret = SMeetingEngine_enterRoom(roomno, pass);
// The result arrives asynchronously in the callback (callback key: 112)
```

The following two results aren't errors. Show a waiting page, and use `SMeetingEngine_detailRoomByRoomNo(roomno)` (callback key: 116) to get the meeting title and start time:

+ `2120`: the host hasn't entered yet. After `SMeeting_Event_HostEnteredMessage`, call `SMeetingEngine_enterRoom` again with the original password
+ `2118`: the meeting has the waiting room on; wait for the host to admit you

After being disconnected, for example because you were removed or the meeting ended, you can call `SMeetingEngine_enterRoom` again directly without calling `SMeetingEngine_exitRoom` first.

---

## Exit the meeting

```c
StatusCodeC ret = SMeetingEngine_exitRoom();
// The result arrives asynchronously in the callback (callback key: 114)
```

---

## End the meeting (host)

```c
// The host dissolves the meeting
StatusCodeC ret = SMeetingEngine_adminDestroyRoom();
// The result arrives asynchronously in the callback (callback key: 200)
```

---

## Cancel a meeting (outside the meeting)

```c
const char* meeting_id = "sw46gz";
StatusCodeC ret = SMeetingEngine_cancelRoom(meeting_id);
// The result arrives asynchronously in the callback (callback key: 108)
```

---

## Get room and member info

```c
char* out = NULL;
int len = 0;

// Local member
SMeetingEngine_getMe(&out, &len);

// Room
SMeetingEngine_getRoom(&out, &len);

// Every member
SMeetingEngine_getMembers(&out, &len);

// One member
const char* uid = "user_123";
SMeetingEngine_getMember(uid, &out, &len);
```

---

## Update your nickname

```c
const char* new_name = "New name";
StatusCodeC ret = SMeetingEngine_updateName(new_name);
// The result arrives asynchronously in the callback (callback key: 401)
```

---

## Get the device list

```c
// type: 2 SIP, 3 H323, 4 GB28181, 5 RTSP pull
char types[] = "2|3|5";  // pipe separated
int page = 1;
const char* find_key = "";

StatusCodeC ret = SMeetingEngine_listAgent(types, page, find_key);
// The result arrives asynchronously in the callback (callback key: 103)
```

---

## Pre-call network check

Available since `1.0.0-alpha.10`, without entering a meeting.

```c
// When logged in, the first three parameters can all be empty strings; when not, pass the service address and app ID, or only the token
StatusCodeC ret = SMeetingEngine_networkCheck("", "", "", 3000);
// SMeeting_Event_NetworkCheckItem fires for each finished item, SMeeting_Event_NetworkCheckResult at the end

// Cancel the check
SMeetingEngine_cancelNetworkCheck();
```

For the result fields, see [Pre-call network check](/en/meeting/windows/api-reference/smeeting-engine#pre-call-network-check).

---

## Camera operations

Since `1.0.0-alpha.10`, opening a device and publishing are two steps: `openXxx` only opens the device; others see or hear it only after `requestPushXxx`. For `openXxx`, `closeXxx`, and `unPushXxx`, check the return value; they no longer trigger a callback.

### Turn on the camera

```c
// Set the render key for the video; available once logged in, and must be set again after leaving a meeting
int camera_render_key = 1;
SMeetingEngine_setCameraRenderKey(camera_render_key);

// Start publishing; opens the device first if it isn't open
StatusCodeC ret = SMeetingEngine_requestPushCamera();
// The result arrives asynchronously in the callback (callback key: 814)
```

To only open the device without publishing, use `SMeetingEngine_openCamera`, which also works before entering a meeting:

```c
StatusCodeC ret = SMeetingEngine_openCamera("", 0, 0);  // An empty string and 0 mean the default device and resolution
```

### Switch cameras

```c
const char* camera_name = "Integrated Camera";
int width = 640;
int height = 480;

StatusCodeC ret = SMeetingEngine_switchCamera(camera_name, width, height);
```

### Turn off the camera

```c
SMeetingEngine_unPushCamera();   // Only stops publishing; the device keeps capturing
SMeetingEngine_closeCamera();    // Turns off the camera and stops publishing
```

### Respond to the host's request

```c
// Call after SMeeting_Event_AdminRequestOpenCamera; uid comes from the event data; pass false as the first parameter to decline
StatusCodeC ret = SMeetingEngine_confirmPushCamera(true, uid);
// The result arrives asynchronously in the callback (callback key: 811)
```

### Virtual background and person masking

```c
SMeetingEngine_setVirtualBackgroundLicense("SKL1.xxxx");          // License code from SeaStart
SMeetingEngine_enableVirtualBackground(true, 5, "");              // Background blur, strength 1–10; an empty string uses the default model path
SMeetingEngine_setVirtualBackgroundImage("D:/app/bg.jpg");        // Switch to a background image
SMeetingEngine_setVirtualBackgroundAnonymize(true, 0, 5, 0, "");  // Person masking: style, strength, target, model path
```

Parameters, required files, and notes are the same as for the C++ API, see [Virtual background](/en/meeting/windows/api-reference/smeeting-media#virtual-background). If the masking function doesn't return `0`, don't publish.

---

## Remote video playback

### Start playback

```c
const char* uid = "user_123";
const char* track_desc = "camera_big";  // or "camera_small"
int render_key = 2;  // render key

StatusCodeC ret = SMeetingEngine_loadRemoteVideo(uid, track_desc, render_key);
```

### Stop playback

```c
const char* uid = "user_123";
const char* track_desc = "camera_big";

StatusCodeC ret = SMeetingEngine_unloadRemoteVideo(uid, track_desc);
```

---

## Microphone operations

### Turn on the microphone

```c
// Start publishing; opens the device first if it isn't open
StatusCodeC ret = SMeetingEngine_requestPushMic();
// The result arrives asynchronously in the callback (callback key: 812)
```

### Switch microphones

```c
const char* mic_name = "Default Microphone";
StatusCodeC ret = SMeetingEngine_switchMic(mic_name);
```

### Turn off the microphone

```c
SMeetingEngine_unPushMic();   // Only stops publishing; the device keeps capturing
SMeetingEngine_closeMic();    // Turns off the microphone and stops publishing
```

To only open the microphone without publishing, use `SMeetingEngine_openMic("")`. After `SMeeting_Event_AdminRequestOpenMic`, respond to the host with `SMeetingEngine_confirmPushMic(approve, uid)` (callback key: 810).

### AI noise suppression and voice changer

```c
SMeetingEngine_enableAiDenoise("", 50);               // An empty string uses the default model path, strength 0–100; takes about 1 second, don't call it on the UI thread
SMeetingEngine_setVoiceChangerLicense("SKL1.xxxx");   // License code from SeaStart
SMeetingEngine_setVoiceChangerPreset(0);              // 0 deeper, 1 brighter
SMeetingEngine_enableVoiceChanger(true);
```

Parameters, required files, and failure handling are the same as for the C++ API, see [AI noise suppression](/en/meeting/windows/api-reference/smeeting-media#ai-noise-suppression) and [Voice changer](/en/meeting/windows/api-reference/smeeting-media#voice-changer).

---

## Speaker operations

### Turn on the speaker

```c
StatusCodeC ret = SMeetingEngine_openSpeaker();
```

### Switch speakers

```c
const char* speaker_name = "Default Speakers";
StatusCodeC ret = SMeetingEngine_switchSpeaker(speaker_name);
```

### Turn off the speaker

```c
StatusCodeC ret = SMeetingEngine_closeSpeaker();
```

---

## Screen sharing

### Start sharing

```c
// tp: pass 1 for both monitor and window sharing
// data: "x,y,width,height" for a monitor, "hwnd:handle" for a window
int tp = 1;
const char* data = "0,0,1920,1080";  // primary screen

StatusCodeC ret = SMeetingEngine_requestPushScreen(tp, data);
// The result arrives asynchronously in the callback (callback key: 806)
```

### Stop sharing

```c
SMeetingEngine_unPushScreen();   // Stops publishing and notifies other members that sharing ended
SMeetingEngine_stopShare();      // Stops local capture
```

---

## Chat messages

### Send a chat message

```c
// tp: 1 = text, 2 = file, 3 = image, 4 = sound
int msg_type = 1;
const char* msg = "Hello everyone!";

StatusCodeC ret = SMeetingEngine_sendRoomChatMessage(msg_type, msg);
// The result arrives asynchronously in the callback (callback key: 402)
```

### Private messages and chat history

Available since `1.0.0-alpha.10`.

```c
// The third parameter is the recipient's uid; an empty string sends to everyone (callback key: 406)
SMeetingEngine_sendRoomChatMessageTo(1, "Just between us", "user_123");

// Chat history: pages start from 1, up to 1000 items per page (callback key: 407)
SMeetingEngine_roomChatMsgList(1, 20);
```

### Send a custom message

```c
// The first parameter is the recipient's uid; an empty string sends to the whole room. Recipients receive SMeeting_Event_CustomMessage
SMeetingEngine_sendRoomCustomMessage("", "{\"cmd\":1}");
```

---

## Host management APIs

### Ask a member to turn on the camera

```c
const char* uid = "user_123";
StatusCodeC ret = SMeetingEngine_adminRequestUserOpenCamera(uid);
// The result arrives asynchronously in the callback (callback key: 220)
```

### Turn off a member's camera

```c
StatusCodeC ret = SMeetingEngine_adminCloseUserCamera(uid);
// The result arrives asynchronously in the callback (callback key: 218)
```

### Ask a member to turn on the microphone

```c
StatusCodeC ret = SMeetingEngine_adminRequestUserOpenMic(uid);
// The result arrives asynchronously in the callback (callback key: 221)
```

### Turn off a member's microphone

```c
StatusCodeC ret = SMeetingEngine_adminCloseUserMic(uid);
// The result arrives asynchronously in the callback (callback key: 219)
```

### Remove a member

```c
StatusCodeC ret = SMeetingEngine_adminKickUserOut(uid);
// The result arrives asynchronously in the callback (callback key: 222)
```

### Set the room's microphone permissions

```c
bool self_unmute_mic_disabled = true;   // whether members may unmute themselves
bool mic_disabled = true;               // whether room audio is disabled

StatusCodeC ret = SMeetingEngine_adminUpdateRoomMicState2(self_unmute_mic_disabled, mic_disabled);
// The result arrives asynchronously in the callback (callback key: 207)
```

### Turn the room watermark on or off

```c
// true turns the watermark off, false turns it on; available since 1.0.0-alpha.10
StatusCodeC ret = SMeetingEngine_adminUpdateWatermarkDisabled(true);
// The result arrives asynchronously in the callback (callback key: 231)
```

---

## MCU composite video

### Play the composite stream

```c
int mcu_render_key = 3;
StatusCodeC ret = SMeetingEngine_loadMcuVideo(mcu_render_key);
```

### Stop playback

```c
StatusCodeC ret = SMeetingEngine_unloadMcuVideo();
```

---

## Local recording

### Set the recording options

```c
const char* filepath = "C:\\record\\meeting.mp4";
int filepath_len = strlen(filepath);

SMeetingEngine_setRecordFileName(filepath, filepath_len);

// Watermark
const char* mask = "Meeting recording";
SMeetingEngine_setWaterMask(mask, strlen(mask));

// Recording window
void* hwnd = GetWindowHandle();
SMeetingEngine_setRecordHwnd(hwnd, 0, 0, 0, 0);
```

### Start recording

```c
StatusCodeC ret = SMeetingEngine_startRecord();
```

### Pause / resume recording

```c
SMeetingEngine_pauseRecord();
```

### Stop recording

```c
SMeetingEngine_stopRecord();
```

---

## Status code handling

### Get the text of a status code

```c
StatusCodeC code = 101025;
char msg[256];
int len = SMeetingEngine_GetStatusMsg_C(code, msg, sizeof(msg));
printf("Status: %s\n", msg);
```

The output is UTF-8; we recommend a 256-byte buffer. When a synchronous function returns a server error code in `1000`–`99999`, call `SMeetingEngine_GetLastErrorMessage_C(msg, sizeof(msg))` right away to get the description provided by the server (since `1.0.0-alpha.10`).

### Common status codes

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 101006 | Network error |
| 101025 | Internal error |
| 101031 | Invalid argument |
| 201001 | Not logged in |
| 201003 | Not in a meeting |
| 201004 | Rejected by room permissions |

`1.0.0-alpha.10` renumbered the error codes. For the full list and the old code mapping, see [Error codes](/en/meeting/windows/error-codes).

---

## Complete example

```c
#include "SMeeting_C.h"
#include <stdio.h>
#include <string.h>
#include <windows.h>


#define camera_render_key 1
#define remote_render_key 2
#define mcu_render_key 3

YUV420Player* camera_player = nullptr;
YUV420Player* remote_player = nullptr;
YUV420Player* mcu_player = nullptr;
// Event callback
int RoomEvent(int iEvent, const char* pEventData, int iDataSize, void* pContext)
{
    switch(iEvent) {
        case SMeeting_Func_CallBack:
            // A function result came back; see "callback key: xx"
            break;
        case SMeeting_Event_Disconnected:
            printf("Disconnected\n");
            break;
            
        case SMeeting_Event_Reconnected:
            printf("Reconnected\n");
            break;
            
        case SMeeting_Event_UserEnter:
            printf("User entered\n");
            break;
        //...
    }
    return 0;
}

void RenderEvent(int renderkey, const unsigned char* buf, int w, int h, int label, void* pContext)
{
    if(renderkey == camera_render_key){
        if(camera_player){
            camera_player->render(buf,w,h,label);
        }
    }
    //...
}

int main() {
    // Initialize
    StatusCodeC ret = SMeetingEngine_Init_C();
    if (ret != 0) {
        printf("Init failed: %d\n", ret);
        return -1;
    }

    // Set the event callbacks
    SMeetingEngine_setEventHandler(RoomEvent, NULL);
    SMeetingEngine_setRenderHandler(RenderEvent, NULL);


    // Log in
    const char* token = "your_token";
    ret = SMeetingEngine_login(token);
    if (ret != 0) {
        printf("Login failed: %d\n", ret);
        return -1;
    }

    // Wait for the login callback... SMeeting_Func_CallBack key:100
    Sleep(1000);

    // Create a meeting
    const char* json = "{\"title\":\"Test meeting\",\"meeting_type\":1}";
    ret = SMeetingEngine_createRoom(json, strlen(json));
    
    // Wait for the create result... SMeeting_Func_CallBack key:110
    Sleep(1000);

    // Configure
    SMeetingEngine_setStream_model(1);
    SMeetingEngine_setStat_interval(10000);

    // Enter the meeting; the room number comes from the result of creating it
    SMeetingEngine_enterRoom("111222333", "");

    // Meeting in progress (a real app would run an event loop)
    Sleep(30000);

    // Cleanup
    SMeetingEngine_exitRoom();
    SMeetingEngine_logout();
    return 0;
}
```

---

## Callback event reference

### Connection state events

| Event constant | Value | Meaning |
| --- | --- | --- |
| SMeeting_Event_Disconnected | 1 | Connection dropped |
| SMeeting_Event_Reconnected | 2 | Reconnected successfully |
| SMeeting_Event_Reconnecting | 3 | Reconnecting |

### User events

| Event constant | Value | Meaning |
| --- | --- | --- |
| SMeeting_Event_UserEnter | 100 | User entered |
| SMeeting_Event_UserExit | 101 | User left |
| SMeeting_Event_UserCameraStateChanged | 102 | Camera state changed |
| SMeeting_Event_UserAudioStateChanged | 103 | Audio state changed |
| SMeeting_Event_UserNameChanged | 104 | Name changed |

### Room events

| Event constant | Value | Meaning |
| --- | --- | --- |
| SMeeting_Event_RoomChatMessage | 208 | Chat message |
| SMeeting_Event_RoomShareStart | 206 | Sharing started |
| SMeeting_Event_RoomShareStop | 207 | Sharing stopped |
| SMeeting_Event_RoomMeetingAlarm | 214 | In-meeting alarm; the data is `{"roomno","alarm_id","source","kind","level","brief","detail","target_uid","target_name","alarm_at"}`. For the fields, see [SMeetingMeetingAlarm](/en/meeting/windows/api-reference/smeeting-types#smeetingmeetingalarm) |
| SMeeting_Event_CustomMessage | 215 | Custom message; the data is `{"roomno","action","msg","uid","pri"}`. For the fields, see [onCustomMessage](/en/meeting/windows/api-reference/smeeting-events#room-events) |

`SMeeting_Event_CustomMessage` is new in `1.0.0-alpha.10`. The same message still triggers the original `SMeeting_Event_RoomChatMessage` (208) or `SMeeting_Event_RoomCustomMessage` (209); handle only one of them.

### Network check and noise suppression events

| Event constant | Value | Meaning |
| --- | --- | --- |
| SMeeting_Event_NetworkCheckItem | 507 | One item of the pre-call network check finished |
| SMeeting_Event_NetworkCheckResult | 508 | The pre-call network check ended; the data is `{"code","result"}`, and `result` is null when the check couldn't run |
| SMeeting_Event_AiDenoiseOverload | 509 | The CPU can't keep up and AI noise suppression was paused automatically; resume it with `SMeetingEngine_resumeAiDenoise` |
| SMeeting_Event_LocalSpeakers | 510 | Local microphone level. Fires once the microphone is on, no meeting required. For the format, see [onLocalSpeakers](/en/meeting/windows/api-reference/smeeting-events) |

### Out-of-meeting message events

| Event constant | Value | Meaning |
| --- | --- | --- |
| SMeeting_Event_ImCallMessage | 604 | Call message; since `1.0.0-alpha.10` the data includes `force_join`, and when it's true we recommend entering directly |
| SMeeting_Event_ImCustomMessage | 606 | Out-of-meeting custom message; the data is `{"action","content","sid","uid","name"}` |
| SMeeting_Event_HostEnteredMessage | 607 | The host has entered; the data is `{"meeting_id","room_no","title"}` |
| SMeeting_Event_WaitingMeetingEndMessage | 608 | The meeting you're waiting for ended or was canceled; same data as above |

See `SMeeting_C.h` for the full list of event constants.

---

## Notes

1. **Callbacks are asynchronous**: most APIs return their result through a callback rather than the return value.
2. **Thread safety**: callbacks may be invoked on different threads—take care when touching shared state.
3. **Initialization order**: you must call `SMeetingEngine_Init_C()` before any other API.
4. **UTF-8 encoding**: all string parameters are UTF-8.
