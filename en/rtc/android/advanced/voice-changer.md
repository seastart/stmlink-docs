---
title: "Voice changer"
description: "Hide the speaker's original voice in real time with the optional cn.seastart.rtc:voicechanger plugin: the dependency, presets, pitch and formant ranges, random parameters, chaining with AI noise suppression, silence on errors, and why not to open the microphone on failure."
---

`cn.seastart.rtc:voicechanger` changes the speaker's pitch and formants on the device, in real time. Use it to **hide the original voice while keeping speech clear**, for example in anonymous reviews or to protect a speaker's identity. It implements the SDK's [`AudioCaptureProcessor`](/en/rtc/android/types#audiocaptureprocessor) interface and takes effect once attached with `RTCEngine.setAudioCaptureProcessor`. Its parameters have the same names and meanings as on Web and Swift.

The voice changer is a paid feature and needs a license code. Without one it still changes the voice, but adds a tone every 30 seconds; see [Feature license](/en/rtc/feature-license).

## 1. Add the dependency

```groovy
dependencies {
    implementation 'cn.seastart.rtc:rtc:2.1.2'
    implementation 'cn.seastart.rtc:voicechanger:0.1.0'
}
```

- The plugin requires RTC `2.1.2` or later and supports `arm64-v8a` and `armeabi-v7a` on Android 7.0 (API 24) or later.
- No extra model or resource files are needed.

## 2. Enable and disable

```kotlin
import cn.seastart.rtc.voicechanger.VoiceChangerNotSupportedException
import cn.seastart.rtc.voicechanger.VoiceChangerProcessor
import cn.seastart.rtc.voicechanger.VoiceParams

private var voiceChanger: VoiceChangerProcessor? = null

/** If this returns false, the voice changer isn't in effect: don't open the microphone */
fun enableVoiceChanger(rtcEngine: RTCEngine): Boolean {
    return try {
        val vc = VoiceChangerProcessor(VoiceParams.DEEP, license = "SKL1.xxxx")
        rtcEngine.setAudioCaptureProcessor(vc)   // before or after joining; Engine-level, applies to all channels
        voiceChanger = vc
        true
    } catch (e: VoiceChangerNotSupportedException) {
        false                                    // device not supported: e.code == 102032
    }
}

fun disableVoiceChanger(rtcEngine: RTCEngine) {
    rtcEngine.setAudioCaptureProcessor(null)     // detach; back to the original voice
    voiceChanger = null
}
```

<Warning>
When the voice changer isn't attached, the microphone sends the **original voice**. If you need to hide it, attach the voice changer before you start capturing and publishing. If `enableVoiceChanger` fails, tell the user and don't open the microphone.
</Warning>

Adjust it at runtime without reattaching:

```kotlin
voiceChanger?.setParams(VoiceParams.BRIGHT)     // switch to bright
voiceChanger?.setParams(-5f, 0.85f)             // custom pitch and formants
voiceChanger?.setParams(VoiceParams.random())   // a random set
voiceChanger?.setEnabled(false)                 // pass the original voice through; the processor stays attached
```

## 3. Parameters

| Parameter | Range | Default | Description |
| --- | --- | --- | --- |
| `pitch` | -12 to 12 | `-4` | Pitch, in semitones. Negative is deeper, positive is higher |
| `formant` | 0.75 to 1.35 | `0.88` | Formant ratio. Below 1 is deeper, above 1 is brighter |

Out-of-range values are clamped. Presets:

| Preset | `pitch` | `formant` |
| --- | --- | --- |
| `VoiceParams.DEEP` | `-4` | `0.88` |
| `VoiceParams.BRIGHT` | `3` | `1.12` |

`VoiceParams.random()` generates a random set: pitch shifted by 3 to 5 semitones, and formants shifted 10% to 15% in the same direction. Fixed parameters are easier to reverse, so when anonymity matters, we recommend **a new random set for each call**. Changing pitch without formants still leaves the speaker easy to recognize; change both.

## 4. API

| API | Description |
| --- | --- |
| `VoiceChangerProcessor.isSupported(): Boolean` | Static method: whether the current device is supported. Call it first to decide whether to show the voice changer switch |
| `VoiceChangerProcessor(params = VoiceParams.DEEP, enabled = true, license = null)` | Creates the plugin. Throws `VoiceChangerNotSupportedException` (`code` is `102032`) if the device isn't supported. The license code can only be passed here |
| `setParams(params)` / `setParams(pitch, formant)` | Adjusts the parameters at runtime |
| `getParams(): VoiceParams` | Current parameters |
| `setEnabled(value: Boolean)` / `isEnabled` | Turns the voice changer on or off. `false` passes the **original voice** through |
| `latencyMs: Float` | Latency added by the voice changer (milliseconds), available after capture starts; about 21 ms at 48 kHz |
| `licenseStatus: Int` | License status, available after capture starts; for values, see [Status codes](/en/rtc/feature-license#status-codes) |

## 5. Chain with AI noise suppression

`setAudioCaptureProcessor` holds only one processor at a time. To use noise suppression and the voice changer together, chain them with the SDK's [`AudioCaptureProcessorChain`](/en/rtc/android/types#audiocaptureprocessorchain). **Suppress noise first, then change the voice.** In the opposite order, noise is shifted along with the voice and noise suppression has trouble recognizing speech:

```kotlin
import cn.seastart.rtc.audio.AudioCaptureProcessorChain

rtcEngine.setAudioCaptureProcessor(AudioCaptureProcessorChain(denoiser, voiceChanger))
```

- To turn one of them off temporarily, call its own `setEnabled(false)`.
- When the chain is replaced or cleared, **all its processors are released** and can't be used again. To change the combination, create new processors and build a new chain.

## 6. Silence on errors

If the voice changer fails, it outputs **silence**, never the original voice:

| Situation | Output |
| --- | --- |
| Internal processing error | Silence |
| Unsupported capture format (not mono, or a sample rate outside 8000–96000 Hz) | Silence |
| `setEnabled(false)`, or the processor is detached | Original voice (turned off by your app) |

If the remote side reports no sound, first filter logcat by `VoiceChanger` to check for errors.

## 7. Notes

- Processing happens on the device. The remote side, cloud recording, and transcription all get the **changed voice**. Transcription may be less accurate, so test it in your scenario.
- It only changes the timbre, not the tone, wording, or accent.
- It only processes the microphone, not screen sharing audio or custom audio.
- A processor is released once it's replaced or cleared with `null`; create a new one to turn the feature back on.
- Attaching and detaching don't rebuild microphone capture, so there's no gap in the audio.
- For use in the meeting layer (SMeeting Android SDK), see [Voice changer in meetings](/en/meeting/android/advanced/voice-changer).
