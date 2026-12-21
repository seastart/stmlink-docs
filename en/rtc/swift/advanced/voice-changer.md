---
title: "Voice changer"
description: "Hide the speaker's original voice in real time with the optional SRTCVoiceChanger plugin on iOS and macOS: integration, presets, pitch and formant ranges, random parameters, chaining with AI noise suppression, silence on errors, and why your app must keep a reference to the processor."
---

### Overview

`SRTCVoiceChanger` changes the speaker's pitch and formants on the device, in real time. Use it to **hide the original voice while keeping speech clear**, for example in anonymous reviews or to protect a speaker's identity. It implements the SDK's `AudioProcessor` interface and takes effect once assigned to `SRTCEngine.audioCaptureProcessor`. Its parameters have the same names and meanings as on Web and Android.

The plugin is an **optional product** in the `srtc-swift-sdk` package, available since `1.15.0` on both iOS and macOS.

The voice changer may require a purchased license; contact SeaStart.

---

### Integration

Add the `SRTCVoiceChanger` product to the same app target that depends on `SRTC`:

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/seastart/srtc-swift-sdk.git", from: "1.15.0")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "SRTC", package: "srtc-swift-sdk"),
            .product(name: "SRTCVoiceChanger", package: "srtc-swift-sdk")
        ]
    )
]
```

In an Xcode project, check `SRTCVoiceChanger` under `File > Add Package Dependencies...`. No extra resource files are needed. Don't add it to the Broadcast Upload Extension used for screen sharing.

---

### Usage

```swift
import SRTC
import SRTCVoiceChanger

final class CallService {
    let srtc = SRTCEngine()
    /// Your app must keep a reference: the SDK holds the processor weakly
    private var voiceChanger: VoiceChangerProcessor?

    func enableVoiceChanger() {
        let vc = VoiceChangerProcessor(.deep, license: "SKL1.xxxx")
        voiceChanger = vc
        srtc.audioCaptureProcessor = vc    // before or after joining; applies to all channels
    }

    func disableVoiceChanger() {
        srtc.audioCaptureProcessor = nil   // detach; back to the original voice
        voiceChanger = nil
    }
}
```

<Warning>
**Your app must hold the processor for as long as it's needed.** If the instance is released, no error is reported and the microphone sends the **original voice**. If you need to hide it, attach the voice changer before you open the microphone.
</Warning>

Adjust it at runtime without reattaching:

```swift
voiceChanger?.setParams(.bright)                                // switch to bright
voiceChanger?.setParams(pitch: -5, formant: 0.85)               // custom; you can pass just one
voiceChanger?.setParams(VoiceChangerProcessor.randomParams())   // a random set
voiceChanger?.setEnabled(false)                                 // pass the original voice through; the processor stays attached
```

---

### Parameters

| Parameter | Range | Default | Description |
| --- | --- | --- | --- |
| `pitch` | -12 to 12 | `-4` | Pitch, in semitones. Negative is deeper, positive is higher |
| `formant` | 0.75 to 1.35 | `0.88` | Formant ratio. Below 1 is deeper, above 1 is brighter |

Out-of-range values are clamped. Presets:

| Preset | `pitch` | `formant` |
| --- | --- | --- |
| `VoiceParams.deep` | `-4` | `0.88` |
| `VoiceParams.bright` | `3` | `1.12` |

`VoiceChangerProcessor.randomParams()` generates a random set: pitch shifted by 3 to 5 semitones, and formants shifted 10% to 15% in the same direction. Fixed parameters are easier to reverse, so when anonymity matters, we recommend **a new random set for each call**. Changing pitch without formants still leaves the speaker easy to recognize; change both.

---

### API

| API | Description |
| --- | --- |
| `init(_ params: VoiceParams = .deep, enabled: Bool = true, license: String? = nil)` | Creates the plugin. The license code can only be passed here |
| `setParams(_:)` / `setParams(pitch:formant:)` | Adjusts the parameters at runtime |
| `var params: VoiceParams` | Current parameters, read-only |
| `setEnabled(_:)` / `var isEnabled: Bool` | Turns the voice changer on or off. `false` passes the **original voice** through |
| `var latencyMs: Double` | Latency added by the voice changer (milliseconds), available after capture starts; about 21 ms at 48 kHz |
| `var licenseStatus: VoiceLicenseStatus` | License status, available after capture starts: `valid`, `none`, `invalid`, `bindingMismatch`, `expired`, `updateExpired`, `featureNotLicensed`; `valid` means valid; for any other value, contact SeaStart |

---

### Chain with AI noise suppression

`audioCaptureProcessor` holds only one processor at a time. To use noise suppression and the voice changer together, chain them with the SDK's [`AudioProcessorChain`](/en/rtc/swift/types#audioprocessorchain). **Suppress noise first, then change the voice.** In the opposite order, noise is shifted along with the voice and noise suppression has trouble recognizing speech:

```swift
let chain = AudioProcessorChain([denoiser, voiceChanger])
self.audioChain = chain              // your app holds the chain; the chain holds its processors
srtc.audioCaptureProcessor = chain
```

---

### Silence on errors

If the voice changer fails or gets an unsupported sample rate (8000–96000 Hz is supported), it outputs **silence**, never the original voice. It keeps working when a Bluetooth headset in call mode drops capture to 8 kHz / 16 kHz. `setEnabled(false)` and detaching the processor count as your app turning it off, and output the original voice.

---

### Notes

+ Processing happens on the device. The remote side, cloud recording, and transcription all get the **changed voice**. Transcription may be less accurate, so test it in your scenario.
+ It only changes the timbre, not the tone, wording, or accent.
+ It changes only the microphone's voice. Computer audio shared on macOS (screen audio) and custom audio (`pushAudioBuffer`) are mixed in after the voice changer and stay unchanged (since 1.16.3).
+ For use in the meeting layer (SMeeting Swift SDK), see [Voice changer in meetings](/en/meeting/swift/advanced/voice-changer).
