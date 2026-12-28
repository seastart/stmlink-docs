---
title: "Media track APIs"
description: "C++ media object APIs of the SMeeting Windows SDK: local microphone, camera, and screen objects, remote audio and video, MCU video, custom tracks, and local recording, plus the IMEETLocalMic, IMEETLocalCamera, IMEETLocalScreen, IMEETRemoteVideo, IMEETRemoteAudio, IMEETRecord, and IMEETVideo methods."
---

The local microphone, camera, and screen sharing objects are obtained through [ISMeetingEngine](/en/meeting/windows/api-reference/smeeting-engine); remote, custom track, and local recording objects are obtained through [ISMeetingChannel](/en/meeting/windows/api-reference/smeeting-channel).

---

## Local media stream APIs

Since `1.0.0-alpha.10`, the following three APIs have moved from `ISMeetingChannel` to `ISMeetingEngine`, with one object each per process:

+ You can get and open them before logging in or entering a meeting, for device tests and preview
+ Set the engine settings, such as the log path, before getting them
+ When you exit a meeting, the SDK turns off the microphone, camera, and screen capture; it may also do so when entering fails. Open them again to continue the preview. The objects stay usable until the engine is released

### Get the local microphone object
```cpp
virtual StatusCode getLocalMic(IMEETLocalMic**) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| (output) | IMEETLocalMic** | Output pointer to the local microphone object |

**Returns**

`StatusCode` - Error code

### Get the local camera object
```cpp
virtual StatusCode getLocalCamera(IMEETLocalCamera**) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| (output) | IMEETLocalCamera** | Output pointer to the local camera object |

**Returns**

`StatusCode` - Error code

### Get the local screen sharing object
```cpp
virtual StatusCode getLocalScreen(IMEETLocalScreen**) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| (output) | IMEETLocalScreen** | Output pointer to the local screen sharing object |

**Returns**

`StatusCode` - Error code

---

## Remote media stream APIs

### Get a remote video object
```cpp
virtual StatusCode getRemoteVideo(std::string uid, std::string track_desc, IMEETRemoteVideo**) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| uid | std::string | User ID |
| track_desc | std::string | Track description |
| (output) | IMEETRemoteVideo** | Output pointer to the remote video object |

**Returns**

`StatusCode` - Error code

### Get a remote audio object
```cpp
virtual StatusCode getRemoteAudio(std::string uid, IMEETRemoteAudio**) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| uid | std::string | User ID |
| (output) | IMEETRemoteAudio** | Output pointer to the remote audio object |

**Returns**

`StatusCode` - Error code

### Get the MCU video object
```cpp
virtual StatusCode getMcuVideo(IMEETRemoteVideo**) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| (output) | IMEETRemoteVideo** | Output pointer to the MCU video object |

**Returns**

`StatusCode` - Error code

---

## Custom track APIs

### Get a custom video track
```cpp
virtual StatusCode getCustomVideo(CustomPublishTrack* push, IMeetCustomVideoTrack**) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| push | CustomPublishTrack* | Custom track configuration |
| (output) | IMeetCustomVideoTrack** | Output pointer to the custom video track object |

**Returns**

`StatusCode` - Error code

### Get a custom audio track
```cpp
virtual StatusCode getCustomAudio(CustomPublishTrack* push, IMeetCustomAudioTrack**) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| push | CustomPublishTrack* | Custom track configuration |
| (output) | IMeetCustomAudioTrack** | Output pointer to the custom audio track object |

**Returns**

`StatusCode` - Error code

### Set the custom receive callback
```cpp
virtual StatusCode setCustomRecvBack(RTC_Custom_FrameEvent e, void* ext) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| e | RTC_Custom_FrameEvent | Frame event callback function |
| ext | void* | Extension data |

**Returns**

`StatusCode` - Error code

---

## IMeetCustomVideoTrack methods

Returned by `getCustomVideo`.

### Get the custom track info
```cpp
virtual StatusCode getTrackInfo(CustomPublishTrack**) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| (output) | CustomPublishTrack** | Output custom track configuration |

**Returns**

`StatusCode` - Error code

### Push a video frame
```cpp
virtual StatusCode pushVideoFrame(int stmtype, unsigned char* buf, int buf_len, int frmtype, long ts) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| stmtype | int | Stream type |
| buf | unsigned char* | Video frame data |
| buf_len | int | Data length |
| frmtype | int | Frame type |
| ts | long | Timestamp |

**Returns**

`StatusCode` - Error code

### Unpublish
```cpp
virtual StatusCode unpublish() = 0;
```

**Returns**

`StatusCode` - Error code

---

## IMeetCustomAudioTrack methods

Returned by `getCustomAudio`.

### Get the custom track info
```cpp
virtual StatusCode getTrackInfo(CustomPublishTrack**) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| (output) | CustomPublishTrack** | Output custom track configuration |

**Returns**

`StatusCode` - Error code

### Push an audio frame
```cpp
virtual StatusCode pushAudioFrame(int stmtype, unsigned char* buf, int buf_len, long ts) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| stmtype | int | Stream type |
| buf | unsigned char* | Audio frame data |
| buf_len | int | Data length |
| ts | long | Timestamp |

**Returns**

`StatusCode` - Error code

### Unpublish
```cpp
virtual StatusCode unpublish() = 0;
```

**Returns**

`StatusCode` - Error code

---

## Local recording APIs

### Get the local recording object
```cpp
virtual StatusCode getLocalRecord(IMEETRecord** e) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| e | IMEETRecord** | Pointer to the recording object |

**Returns**

`StatusCode` - Error code

> Starting with `1.0.0-alpha.5`, you no longer pass in a meeting ID; the current channel object's own meeting ID is used.

---

## Opening devices and publishing

Since `1.0.0-alpha.10`, opening a device and publishing are two separate steps, with the same rules for the microphone, camera, and screen sharing:

| Method | Purpose | Callable outside a meeting | Result |
| --- | --- | --- | --- |
| `openMic` / `openCamera` / `openScreen` | Opens the device for capture and preview only; others can't see or hear it | Yes | Return value |
| `requestPushMic` / `requestPushCamera` / `requestPushScreen` | Starts publishing; opens the device first if it isn't open | No | Asynchronous callback |
| `confirmPushMic` / `confirmPushCamera` / `confirmPushScreen` | Responds to the host's request; starts publishing if approved | No | Asynchronous callback |
| `unPushMic` / `unPushCamera` / `unPushScreen` | Stops publishing; the device keeps capturing | No | Return value |
| `closeMic` / `closeCamera` / `stopShare` | Closes the device and stops publishing | Yes | Return value |

---

## IMEETLocalMic methods

### Turn the microphone on and off
```cpp
virtual StatusCode openMic(std::string name = "") = 0;
virtual StatusCode closeMic() = 0;
```

`name` is the microphone name; an empty string uses the default device. Once it's on, the engine callback `onLocalSpeakers` fires, so you can show the level.

### Switch microphones
```cpp
virtual StatusCode switchMic(std::string name) = 0;
```

### Start and stop publishing
```cpp
virtual StatusCode requestPushMic(Callback back = NULL) = 0;
virtual StatusCode unPushMic() = 0;
```

When the meeting doesn't allow members to unmute themselves, the callback of `requestPushMic` returns `MeetingStatusReject`.

### Respond to the host's request to turn on the microphone
```cpp
virtual StatusCode confirmPushMic(bool approve, std::string uid, Callback function = NULL) = 0;
```

Call it after `onAdminRequestOpenMic`. For `uid`, pass the host UID from the callback; when `approve` is `true`, you agree and start publishing; when `false`, you decline.

### AI noise suppression
```cpp
virtual StatusCode enableAiDenoise(std::string modelPath = "", int level = 50) = 0;
virtual StatusCode setAiDenoiseLevel(int level) = 0;
virtual StatusCode resumeAiDenoise() = 0;
virtual StatusCode disableAiDenoise() = 0;
```

| Parameter | Description |
| --- | --- |
| modelPath | Path of the model file; an empty string uses `dpdfnet2_48khz_hr.akm` next to `srtc.dll` |
| level | Suppression strength 0–100, 50 by default |

Available since `1.0.0-alpha.10`; requires Windows 10 or later and `audiokit.dll`. You can set it before or after entering a meeting, and it stays in effect after switching microphones or reconnecting.

+ Loading the model takes about 1 second; don't call it on the UI thread. Your local audio is delayed by about 80 ms when it's on
+ Returns `NotSupport` when `audiokit.dll` is missing or the CPU isn't powerful enough, and `InvalidArgs` when the model can't be read
+ When the CPU can't keep up, the SDK pauses noise suppression automatically and calls `onAiDenoiseOverload`; resume it with `resumeAiDenoise`

### Voice changer
```cpp
virtual StatusCode enableVoiceChanger(bool enabled) = 0;
virtual bool isVoiceChangerEnabled() = 0;
virtual StatusCode setVoiceChangerPreset(VoiceChangerPreset preset) = 0;
virtual StatusCode setVoiceChangerParams(float pitch, float formant) = 0;
virtual StatusCode getVoiceChangerParams(float* pitch, float* formant) = 0;
virtual StatusCode setVoiceChangerRandomParams(float* pitch, float* formant) = 0;
virtual float getVoiceChangerLatencyMs() = 0;
virtual StatusCode setVoiceChangerLicense(const char* license) = 0;
virtual int getVoiceChangerLicenseStatus() = 0;
```

| Parameter | Description |
| --- | --- |
| preset | Preset, see [VoiceChangerPreset](/en/meeting/windows/api-reference/smeeting-types#voicechangerpreset) |
| pitch | Pitch in semitones, -12 to 12; negative values sound deeper |
| formant | Formant ratio, 0.75 to 1.35; values below 1 sound deeper |
| license | License code; pass `nullptr` or an empty string to clear it |

Available since `1.0.0-alpha.10`; requires Windows 10 or later and `akvoice.dll`. Other members, cloud recording, and speech-to-text all get the changed voice. When AI noise suppression is also on, noise is suppressed first, then the voice is changed.

+ You can adjust the parameters at any time; out-of-range values are clamped. `setVoiceChangerRandomParams` picks a random set that takes effect immediately, and the two pointers return the chosen values
+ `getVoiceChangerLatencyMs` returns the latency added by the voice changer (milliseconds), or 0 before audio processing starts

The voice changer may require a purchased license; contact SeaStart. Without a valid license the voice is still changed, but a tone is added: once every 30 seconds, starting at second 2. For the license status, see [VoiceLicenseStatus](/en/meeting/windows/api-reference/smeeting-types#voicelicensestatus).

<Warning>
If the voice changer fails, the microphone is silent and your original voice isn't sent. When `akvoice.dll` is missing, `enableVoiceChanger(true)` returns `NotSupport` and the microphone is silent too; to restore the original voice, call `enableVoiceChanger(false)`.
</Warning>

---

## IMEETLocalCamera methods

Inherits from `IMEETVideo`.

### Turn the camera on and off
```cpp
virtual StatusCode openCamera(std::string name = "", int w = 0, int h = 0) = 0;
virtual StatusCode closeCamera() = 0;
```

`name` is the camera name; an empty string uses the default device. `w` and `h` are the capture resolution; pass 0 to choose automatically.

### Switch cameras
```cpp
virtual StatusCode switchCamera(std::string name, int w = 0, int h = 0) = 0;
```

### Start and stop publishing
```cpp
virtual StatusCode requestPushCamera(Callback back = NULL) = 0;
virtual StatusCode unPushCamera() = 0;
```

When the meeting doesn't allow members to turn on their cameras themselves, the callback of `requestPushCamera` returns `MeetingStatusReject`.

### Respond to the host's request to turn on the camera
```cpp
virtual StatusCode confirmPushCamera(bool approve, std::string uid, Callback function = nullptr) = 0;
```

Call it after `onAdminRequestOpenCamera`. For `uid`, pass the host UID from the callback; when `approve` is `true`, you agree and start publishing; when `false`, you decline.

### Virtual background
```cpp
virtual StatusCode enableVirtualBackground(bool enabled, int level = 5, std::string modelPath = "") = 0;
virtual bool isVirtualBackgroundEnabled() = 0;
virtual StatusCode setVirtualBackgroundBlur(int level) = 0;
virtual StatusCode setVirtualBackgroundImage(std::string imagePath) = 0;
virtual void uninstallVirtualBackground() = 0;
```

| Parameter | Description |
| --- | --- |
| level | Blur strength 1–10, 5 by default |
| modelPath | Path of the model file `selfie_segmenter_fixed.onnx`; an empty string uses the one next to the executable |
| imagePath | Path of the background image, jpg / png |

Available since `1.0.0-alpha.10` on both x86 and x64. The preview and other members show the same processed video, and it also works before entering a meeting.

+ `enableVirtualBackground(true)` turns on background blur; `setVirtualBackgroundImage` switches to a background image. They are mutually exclusive; the last call takes effect
+ `setVirtualBackgroundImage` turns on the virtual background automatically. If you only use a background image, put the model file next to the executable
+ `enableVirtualBackground(false)` restores the original video; `uninstallVirtualBackground` releases the model and also turns off person masking
+ When you turn it on for the first time with the camera already on, the video may flash once
+ Returns `NotSupport` when a required file or the model file is missing, see [Integration](/en/meeting/windows/integration)

### Person masking
```cpp
virtual StatusCode setVirtualBackgroundAnonymize(bool enabled,
    VirtualBackgroundAnonymizeStyle style = VirtualBackgroundAnonymizeStyle::Mosaic, int level = 5,
    VirtualBackgroundAnonymizeTarget target = VirtualBackgroundAnonymizeTarget::Person,
    std::string modelPath = "") = 0;
virtual bool isVirtualBackgroundAnonymizeEnabled() = 0;
```

| Parameter | Description |
| --- | --- |
| enabled | true turns it on; false turns it off and restores the previous background effect |
| style | Mosaic or Gaussian blur, see [VirtualBackgroundAnonymizeStyle](/en/meeting/windows/api-reference/smeeting-types#virtualbackgroundanonymizestyle) |
| level | Strength 1–10, 5 by default. Below 3, the person may be recognizable |
| target | Mask only the person or the whole frame, see [VirtualBackgroundAnonymizeTarget](/en/meeting/windows/api-reference/smeeting-types#virtualbackgroundanonymizetarget) |
| modelPath | Same as virtual background |

Available since `1.0.0-alpha.10`. Masking isn't affected by the virtual background switch and overrides blur and background images while it's on. Once it's on, if processing fails, the last masked frame or a gray frame is sent, never the original video.

<Warning>
If the return value isn't `OK`, masking isn't in effect and the video is the original video; **don't publish it**. If the person must not be shown, turn on masking before turning on the camera and check the return value.
</Warning>

### Virtual background and masking license
```cpp
virtual StatusCode setVirtualBackgroundLicense(const char* license) = 0;
virtual int getVirtualBackgroundLicenseStatus(const char* feature) = 0;
```

Virtual background and person masking may require a purchased license; contact SeaStart to get a license code. Without a valid license, the watermark "SeaStart 未授权" (*SeaStart unlicensed*) appears in the lower-right corner; the effect itself isn't affected.

For `feature`, pass `"vb"` (virtual background) or `"anon"` (person masking). For the return value, see [VirtualBackgroundLicenseStatus](/en/meeting/windows/api-reference/smeeting-types#virtualbackgroundlicensestatus).

---

## IMEETLocalScreen methods

Inherits from `IMEETVideo`, but screen sharing has no local preview, so `addPlayView` returns `MeetingCapabilityUnsupported`.

`tp` and `data` mean the same in all of the following APIs:

| Parameter | Description |
| --- | --- |
| tp | Pass `1` for both monitor and window sharing |
| data | For a monitor, pass `"x,y,width,height"`, e.g. `"0,0,1920,1080"`; for a window, pass `"hwnd:handle"`, e.g. `"hwnd:123321"` |

### Start and stop screen capture
```cpp
virtual StatusCode openScreen(int tp, std::string data) = 0;
virtual StatusCode stopShare() = 0;
```

### Start and stop publishing
```cpp
virtual StatusCode requestPushScreen(int tp, std::string data, Callback back = NULL) = 0;
virtual StatusCode unPushScreen() = 0;
```

<Warning>
`stopShare` only stops local capture and doesn't notify other members. To end sharing during a meeting, call `unPushScreen()` first, then `stopShare()`.
</Warning>

### Respond to a sharing request
```cpp
virtual StatusCode confirmPushScreen(int tp, std::string data, std::string uid, Callback back = NULL) = 0;
```

Agrees to the host's sharing request and starts publishing. `uid` is the UID of the host who made the request.

### Add screen audio
```cpp
virtual StatusCode addScreenAudio(bool) = 0;
```

### Update the stream output
```cpp
virtual StatusCode updateStreamOutput(int w, int h) = 0;
```

---

## IMEETRemoteVideo methods

Inherits from `IMEETVideo`.

### Load the remote video
```cpp
virtual StatusCode loadRemoteVideo() = 0;
```

### Unload the remote video
```cpp
virtual StatusCode unLoadRemoteVideo() = 0;
```

---

## IMEETRemoteAudio methods

### Turn on the speaker
```cpp
virtual StatusCode openSpeaker() = 0;
```

### Turn off the speaker
```cpp
virtual StatusCode closeSpeaker() = 0;
```

### Switch speakers
```cpp
virtual StatusCode switchSpeaker(std::string name) = 0;
```

---

## IMEETRecord methods

### Set the recording file name
```cpp
virtual StatusCode setRecordFileName(std::string filepath) = 0;
```

### Set the watermark
```cpp
virtual StatusCode setWaterMask(std::string mask) = 0;
```

### Start recording
```cpp
virtual StatusCode startRecord() = 0;
```

### Set the recording window
```cpp
virtual StatusCode setRecordHwnd(void*, int, int, int, int) = 0;
```

### Set the recording layout member views
```cpp
virtual StatusCode setRecordLayoutMemberView(std::string json) = 0;
```

### Pause recording
```cpp
virtual StatusCode pauseRecord() = 0;
```

### Stop recording
```cpp
virtual StatusCode stopRecord() = 0;
```

---

## IMEETVideo methods

### Add a playback view
```cpp
virtual StatusCode addPlayView(IRTCView* v) = 0;
```

### Remove a playback view
```cpp
virtual StatusCode removePlayView(IRTCView* v) = 0;
```

### Remove all playback views
```cpp
virtual StatusCode removeAllPlayView() = 0;
```
