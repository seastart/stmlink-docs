---
title: "Voice changer"
description: "Change the speaker's voice in real time in a meeting to hide the original voice: add the cn.seastart.rtc:voicechanger plugin, attach it with MeetingEngine.setAudioCaptureProcessor, chain it with AI noise suppression, and don't open the microphone if it can't be created."
---

The meeting layer attaches a microphone capture processor through `MeetingEngine.setAudioCaptureProcessor`. For the voice changer, use the SRTC plugin `cn.seastart.rtc:voicechanger`. For its presets, parameters, API, and error handling, see [Voice changer](/en/rtc/android/advanced/voice-changer) in the SRTC docs; this page only covers how to connect it to the meeting layer.

The voice changer is a paid feature and needs a license code; see [Feature license](/en/rtc/feature-license).

## 1. Add the dependency

```groovy
dependencies {
    implementation 'cn.seastart.meeting:meeting:2.1.3'
    implementation 'cn.seastart.rtc:voicechanger:0.1.0'
}
```

You don't need to upgrade the meeting SDK: the plugin requires RTC `2.1.2` or later, and Gradle automatically raises the RTC version that the meeting SDK brings in. If your project pins the RTC version with `force` or `strictly`, change it to `2.1.2`.

## 2. Enable and disable

```kotlin
import cn.seastart.rtc.voicechanger.VoiceChangerNotSupportedException
import cn.seastart.rtc.voicechanger.VoiceChangerProcessor
import cn.seastart.rtc.voicechanger.VoiceParams

private var voiceChanger: VoiceChangerProcessor? = null

/** If this returns false, the voice changer isn't in effect: don't open the microphone */
fun enableVoiceChanger(meetingEngine: MeetingEngine): Boolean {
    return try {
        val vc = VoiceChangerProcessor(VoiceParams.DEEP, license = "SKL1.xxxx")
        meetingEngine.setAudioCaptureProcessor(vc)
        voiceChanger = vc
        true
    } catch (e: VoiceChangerNotSupportedException) {
        false                                          // device not supported: e.code == 102032
    }
}

fun disableVoiceChanger(meetingEngine: MeetingEngine) {
    meetingEngine.setAudioCaptureProcessor(null)       // detach; back to the original voice
    voiceChanger = null
}
```

<Warning>
When the voice changer isn't attached, the microphone sends the **original voice**. If you need to hide it, attach the voice changer before you open the microphone; on failure, tell the user and don't open it.
</Warning>

## 3. Use with AI noise suppression

Only one processor can be attached at a time. Chain them with `AudioCaptureProcessorChain`, noise suppression first and the voice changer last:

```kotlin
import cn.seastart.rtc.audio.AudioCaptureProcessorChain

meetingEngine.setAudioCaptureProcessor(AudioCaptureProcessorChain(denoiser, voiceChanger))
```

## 4. Meeting-layer behavior

- **The setting is kept**: once attached, it applies to all later meetings, and you don't need to set it again when the microphone turns on or off or the connection is restored. Pass `null` when you no longer need it.
- **The old processor is released when it's replaced or cleared**, along with every processor in a chain. Create a new one to turn the feature back on.
- Other members, cloud recording, and transcription all get the changed voice.
