---
title: "Audio and video AI processing"
sidebarTitle: "Noise suppression, virtual background, and voice changer"
description: "On-device AI processing: AI noise suppression (RNNoise, DeepFilterNet), virtual background, person masking, voice changer, and beauty filter, with a capability × platform table and the web meeting client's noise suppression switch. Check when asked what a platform supports."
---

Noise suppression, virtual background, person masking, the voice changer, and the beauty filter all run **locally on the device**: processing happens after capture and before sending, without going through the server,
and no server-side AI services need configuring. What the other side sees and hears is the processed result, and so is the recording.

---

## What it does

| Capability | Effect | Notes |
| --- | --- | --- |
| **AI noise suppression · RNNoise** | Removes keyboard sounds, fan noise, and ambient noise | Lightweight; suppresses non-stationary noise better than the browser's built-in noise suppression |
| **AI noise suppression · DeepFilterNet** | Same as above, with higher quality | Suppression strength adjustable at runtime; more computation and larger assets than RNNoise, and the SDK warns when the device lacks compute |
| **Virtual background** | Person segmentation, then background blur or replacement with a specified image | May require a purchased license; contact SeaStart; provides parameters to keep frame rate up on low-end devices |
| **Person masking** | Puts a mosaic or Gaussian blur over the person, or over the whole frame | May require a purchased license; contact SeaStart; masks the whole frame when no person is recognized |
| **Voice changer** | Changes pitch and timbre to hide the original voice while keeping speech clear | May require a purchased license; contact SeaStart; deep and bright presets, or custom or random parameters |
| **Beauty filter** | Skin smoothing, whitening, rosiness, sharpening, filters | Video rendering component; requires a component key |

---

## Platform support

In the tables, ✅ links to the corresponding integration guide; platforms not listed and blank cells mean the docs don't currently cover that capability.

### SRTC Audio & Video SDK

| Capability | Web | Android | iOS (Objective-C, no longer maintained) | Swift | Windows | WeChat Mini Program |
| --- | --- | --- | --- | --- | --- | --- |
| AI noise suppression · RNNoise | [✅](/en/rtc/web/advanced/rnnoise) | | | | | |
| AI noise suppression · DeepFilterNet | [✅](/en/rtc/web/advanced/deepfilternet) | [✅](/en/rtc/android/advanced/deepfilternet) | | [✅](/en/rtc/swift/advanced/deepfilternet) | | |
| AI noise suppression (built-in SDK mode) | | | | | [✅](/en/rtc/windows/api-reference/IRTCChannelSetting) noise suppression mode can be AI / AI + acoustic | |
| Virtual background, person masking | [✅](/en/rtc/web/advanced/virtual-background) | [✅](/en/rtc/android/advanced/virtual-background) | [✅](/en/rtc/ios/advanced/virtual-background) | [✅](/en/rtc/swift/advanced/virtual-background) | | |
| Voice changer | [✅](/en/rtc/web/advanced/voice-changer) | [✅](/en/rtc/android/advanced/voice-changer) | | [✅](/en/rtc/swift/advanced/voice-changer) | | |
| Beauty filter | | | [✅](/en/rtc/ios/advanced/beauty) | | | [✅](/zh/rtc/wechat-miniprogram/api-reference/streaming) (Chinese) built into the WeChat live-pusher component |

### SMeeting Conferencing SDK

| Capability | Web | Android | iOS (Objective-C, no longer maintained) | Swift | Windows |
| --- | --- | --- | --- | --- | --- |
| AI noise suppression · DeepFilterNet | [✅](/en/meeting/web/advanced/deepfilternet) | [✅](/en/meeting/android/advanced/deepfilternet) | | [✅](/en/meeting/swift/advanced/deepfilternet) | |
| AI noise suppression (built-in SDK mode) | | | | | [✅](/en/meeting/windows/api-reference/smeeting-settings) noise suppression mode |
| Virtual background, person masking | [✅](/en/meeting/web/advanced/virtual-background) | [✅](/en/meeting/android/advanced/virtual-background) | [✅](/en/meeting/ios/advanced/virtual-background) | [✅](/en/meeting/swift/advanced/virtual-background) | |
| Voice changer | [✅](/en/meeting/web/advanced/voice-changer) | [✅](/en/meeting/android/advanced/voice-changer) | | [✅](/en/meeting/swift/advanced/voice-changer) | |

<Note>
On Web, noise suppression, virtual background and person masking, and the voice changer come as standalone npm plugins (`@seastart/srtc-plugin-rnnoise`, `@seastart/srtc-plugin-deepfilternet`, `@seastart/srtc-plugin-visionkit`, `@seastart/srtc-plugin-voicechanger`). Except for the voice changer, the model and wasm files must be hosted with your website; see each page. On Android and Swift, these capabilities are optional plugins as well, so apps that don't use them don't need to add them.
For the general mechanism of attaching processors, see [Audio processors](/en/rtc/web/advanced/audio-processor).
</Note>

---

## Web meeting client AI noise suppression

The web meeting client (1.9.0+) has AI noise suppression built in, with no development needed: turn on "AI noise suppression" under **Settings → Audio** before a meeting, or from the **microphone menu** during a meeting, then choose a strength:

| Strength | Model | Best for |
| --- | --- | --- |
| **Standard** | RNNoise | Lightweight; filters common noise such as keyboards, fans, and air conditioners |
| **Enhanced** | DeepFilterNet | Better results; the first use downloads a model of about 17 MB and it uses more CPU, so it suits higher-spec computers |

+ Off by default, in which case the browser's built-in noise suppression is used
+ If the model fails to load, the client falls back to the browser's built-in noise suppression and shows a one-time notice; the meeting isn't affected
+ It doesn't help against voice interference such as people talking nearby; in noisy open offices, we still recommend headsets

**Deployment default**: the meeting service (1.10.0+) setting `app.ai_denoise_default` sets the default for users who haven't chosen yet: `off` (default), `standard`, or `enhanced`. It's sent to the client at login. It's only a default—a user's own choice always wins. For environments with a high noise floor, such as virtual microphones on cloud desktops, we recommend `standard`.

<Note>
At deployment, nginx must serve `.wasm` files with the `application/wasm` type; otherwise the noise suppression model fails to load and the client falls back to the browser's built-in noise suppression.
</Note>

---

## Selection advice

+ **Noise suppression only**: on Web, start with RNNoise (small assets); if you need better suppression and the device has enough performance, use DeepFilterNet
+ **Don't stack two layers of noise suppression**: when a plugin does noise suppression, the SDK turns off the browser's built-in noise suppression to avoid muffled voices
+ **Virtual background**: watch the frame rate on low-end phones; you can increase the person segmentation inference interval to gain frame rate—see each platform's page for the parameters
+ **Anonymous reviews and other cases where identity must be hidden**: use person masking and the voice changer together. For both, confirm they're in effect before publishing; see each platform's page. With the voice changer on, recordings and transcription also use the changed voice
