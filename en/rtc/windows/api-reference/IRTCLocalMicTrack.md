---
title: "IRTCLocalMicTrack"
description: "API reference for IRTCLocalMicTrack, the Windows SRTC local microphone track: update capture options (RTCMicCaptureOptions) and start or stop microphone capture. Read when publishing microphone audio."
---

## Description
The local audio publishing object, obtained with [IRTCEngine::getLocalMicTrack](/en/rtc/windows/api-reference/IRTCEngine#get-the-microphone-track-object).
You can open it before joining a channel. Leaving a channel doesn't stop capture automatically.



## Inheritance
[IRTCTrack](/en/rtc/windows/api-reference/IRTCTrack) -> [IRTCLocalAudioTrack](/en/rtc/windows/api-reference/IRTCLocalAudioTrack) ->IRTCLocalMicTrack







## Methods
### Update capture options
```cpp
virtual StatusCode updateOptions(RTCMicCaptureOptions* cap) = 0;
```

**Parameters**

| cap | Audio track capture options; see [RTCMicCaptureOptions](/en/rtc/windows/types#audio-track-capture-options-rtcmiccaptureoptions) |
| --- | --- |


Note:

1\. After updating, we recommend also updating the publishing options; otherwise the previous publishing parameters are used.

2\. If capture is already running, you don't need to start it again.



### Start capture
```cpp
virtual StatusCode startCapture(RTCMicCaptureOptions* cap = nullptr) = 0;
```

**Parameters**

| cap | Audio track capture options; see [RTCMicCaptureOptions](/en/rtc/windows/types#audio-track-capture-options-rtcmiccaptureoptions) |
| --- | --- |




### Stop capture
```cpp
virtual StatusCode stopCapture() = 0;
```




## AI noise suppression

Removes background noise with the DPDFNet model (since 0.2.1-alpha.16). It applies to all microphone audio in the process and requires Windows 10 or later.
It depends on `audiokit.dll` and `dpdfnet2_48khz_hr.akm` from the release package.

### Enable AI noise suppression
```cpp
virtual StatusCode enableAiDenoise(const char* modelPath, int level) = 0;
```

**Parameters**

| modelPath | Path of the model file (UTF-8). Pass nullptr to use `dpdfnet2_48khz_hr.akm` next to `srtc.dll` |
| --- | --- |
| level | Suppression strength, 0 to 100; 50 is recommended |


Note: loading the model takes about 1 second, so don't call this on the UI thread. Your local audio is delayed by about 80 ms when it's on.

+ Returns `NotSupport`: `audiokit.dll` is missing, its bitness doesn't match, or the CPU isn't fast enough
+ Returns `InvalidArgs`: the strength is out of range, or the model can't be read




### Adjust the suppression strength
```cpp
virtual StatusCode setAiDenoiseLevel(int level) = 0;
```

**Parameters**

| level | Suppression strength, 0 to 100 |
| --- | --- |


Note: takes effect immediately. Returns `InvalidOperation` if AI noise suppression isn't enabled.




### Resume AI noise suppression
```cpp
virtual StatusCode resumeAiDenoise() = 0;
```

Note: when the CPU is overloaded, the SDK pauses noise suppression and calls [onAiDenoiseOverload](/en/rtc/windows/api-reference/IRTCEngineEvent#ai-noise-suppression-overload-callback).
Call this method to resume. Returns `InvalidOperation` if AI noise suppression isn't enabled.




### Disable AI noise suppression
```cpp
virtual void disableAiDenoise() = 0;
```




## Voice changer

Changes the speaker's voice in real time. Remote users, cloud recording, and speech transcription all receive the changed voice.
It applies to all microphone audio in the process, requires Windows 10 or later, and depends on `akvoice.dll` from the release package.

The voice changer may require a purchased license; contact SeaStart.

<Warning>
If the voice changer fails, the microphone is silent and the original voice isn't sent. To restore the original voice, call `enableVoiceChanger(false)`.
</Warning>

### Turn the voice changer on or off
```cpp
virtual StatusCode enableVoiceChanger(bool enabled) = 0;
virtual bool isVoiceChangerEnabled() = 0;
```

**Parameters**

| enabled | true turns it on; false turns it off and restores the original voice |
| --- | --- |


Note: returns `NotSupport` if `akvoice.dll` is missing; in that case the switch stays on and the microphone is silent. Add the file and pass true again to retry.




### Set voice changer parameters
```cpp
virtual StatusCode setVoiceChangerParams(float pitch, float formant) = 0;
virtual StatusCode getVoiceChangerParams(float* pitch, float* formant) = 0;
```

**Parameters**

| pitch | Pitch in semitones, -12 to 12 |
| --- | --- |
| formant | Formant multiplier, 0.75 to 1.35 |


Note: values out of range are clamped to the limits.




### Use a voice changer preset
```cpp
virtual StatusCode setVoiceChangerPreset(VoiceChangerPreset preset) = 0;
```

**Parameters**

| preset | The preset, `Deep` by default, [VoiceChangerPreset](/en/rtc/windows/enums#voice-changer-preset-voicechangerpreset) |
| --- | --- |




### Random voice changer parameters
```cpp
virtual StatusCode setVoiceChangerRandomParams(float* pitch, float* formant) = 0;
```

**Parameters**

| pitch | Output parameter, the pitch chosen this time |
| --- | --- |
| formant | Output parameter, the formant multiplier chosen this time |


Note: the pitch is random within ±3 to 5 semitones, and the formant changes by 10% to 15% in the same direction. Useful for giving each person a different voice in each session.




### Get the voice changer latency
```cpp
virtual float getVoiceChangerLatencyMs() = 0;
```

Note: returns the latency added by the voice changer in milliseconds, about 21. Returns 0 before audio processing starts.




### Set the voice changer license
```cpp
virtual StatusCode setVoiceChangerLicense(const char* license) = 0;
virtual int getVoiceChangerLicenseStatus() = 0;
```

**Parameters**

| license | License code, obtained from SeaStart |
| --- | --- |


Note: without a valid license, the voice is still changed, but a notification tone is mixed in (from the 2nd second, once every 30 seconds).
For the license status values, see [VoiceLicenseStatus](/en/rtc/windows/enums#voice-changer-license-status-voicelicensestatus); `0` means valid. Returns `1` before audio processing starts.
