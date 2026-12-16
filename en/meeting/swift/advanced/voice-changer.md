---
title: "Voice changer"
description: "Change the speaker's voice in real time in a meeting to hide the original voice: add the SRTCVoiceChanger product from srtc-swift-sdk, assign it to SMeetingEngine.audioCaptureProcessor, chain it with AI noise suppression, and keep a reference to the processor in your app."
---

### Overview

The meeting layer attaches a microphone capture processor through `SMeetingEngine.audioCaptureProcessor`. For the voice changer, use the optional SRTC plugin `SRTCVoiceChanger`. It requires SMeeting `1.20.0` or later and is available on both iOS and macOS. For its presets, parameters, API, and error handling, see [Voice changer](/en/rtc/swift/advanced/voice-changer) in the SRTC docs; this page only covers how to connect it to the meeting layer.

The voice changer is a paid feature and needs a license code; see [Feature license](/en/rtc/feature-license).

---

### Integration

The plugin is in the `srtc-swift-sdk` distribution repository, so you need to declare one more dependency. Use `exact:` to pin it to the SRTC version that matches SMeeting:

```swift
dependencies: [
    .package(url: "https://github.com/seastart/smeeting-swift-sdk.git", from: "1.20.0"),
    // Must match the SRTC version locked inside SMeeting
    .package(url: "https://github.com/seastart/srtc-swift-sdk.git", exact: "1.15.0"),
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "SMeeting", package: "smeeting-swift-sdk"),
            .product(name: "SRTCVoiceChanger", package: "srtc-swift-sdk"),
        ]
    ),
]
```

If you already declared `srtc-swift-sdk` for screen sharing, virtual background, or AI noise suppression, reuse that declaration. Don't add this product to the screen sharing extension target.

---

### Usage

```swift
import SMeeting
import SRTCVoiceChanger

final class MeetingService {
    let meeting = SMeetingEngine()
    /// The SDK holds the processor weakly, so your app must keep a reference
    private var voiceChanger: VoiceChangerProcessor?

    func enableVoiceChanger() {
        let vc = VoiceChangerProcessor(.deep, license: "SKL1.xxxx")
        voiceChanger = vc
        meeting.audioCaptureProcessor = vc    // before or after entering a meeting
    }

    func disableVoiceChanger() {
        meeting.audioCaptureProcessor = nil   // detach; back to the original voice
        voiceChanger = nil
    }
}
```

<Warning>
If the processor is released, no error is reported and the microphone sends the **original voice**. If you need to hide it, attach the voice changer before you open the microphone, and keep the instance alive.
</Warning>

---

### Use with AI noise suppression

Only one processor can be attached at a time. Chain them with `AudioProcessorChain` from the `SRTC` module, noise suppression first and the voice changer last:

```swift
import SRTC

let chain = AudioProcessorChain([denoiser, voiceChanger])
self.audioChain = chain                  // your app holds the chain
meeting.audioCaptureProcessor = chain
```

---

### Meeting-layer behavior

+ **It applies globally**: attach it once and it stays in effect for later meetings; you don't need to reattach it when the microphone turns on or off.
+ If the voice changer fails, it outputs silence, never the original voice.
+ Other members, cloud recording, and transcription all get the changed voice.
