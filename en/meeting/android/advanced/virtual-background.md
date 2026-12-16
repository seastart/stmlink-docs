---
title: "Virtual background and person masking"
description: "Turn on virtual background (blur / replacement) or person masking for the camera in a meeting: add the cn.seastart.rtc:visionkit plugin, attach it with MeetingEngine.setVideoCaptureProcessor, set the license code, confirm masking before opening the camera, and migrate from 2.0.x."
---

The meeting layer attaches a camera capture processor through `MeetingEngine.setVideoCaptureProcessor`, available since `2.1.0`. The most common use is virtual background and person masking from the SRTC vision plugin `cn.seastart.rtc:visionkit`: background blur, background replacement, or a mosaic over the person, based on person segmentation, using the same algorithm and model as the Web and iOS SDKs.

The plugin is a separate optional dependency; apps that don't use these features don't need to add it. For the plugin's own API, error codes, and tuning settings, see [Virtual background and person masking](/en/rtc/android/advanced/virtual-background) in the SRTC docs; this page only covers how to connect it to the meeting layer.

<Warning>
**Upgrading from 2.0.x**: the 8 virtual background APIs on `MeetingEngine`, such as `installVirtualBackground`, were removed in `2.1.0`, so your code no longer compiles after the upgrade. See [Migrating from 2.0.x](#migrating-from-2-0-x) below.
</Warning>

<Warning>
**Upgrading to visionkit `0.2.0`**: virtual background and person masking need a license code. Without one, the watermark "SeaStart 未授权" (*SeaStart unlicensed*) appears in the lower-right corner of the video; see [Feature license](/en/rtc/feature-license). If you can't get a code yet, you can stay on `0.1.0`.
</Warning>

## 1. Add the dependency

```groovy
dependencies {
    implementation 'cn.seastart.meeting:meeting:2.1.3'
    implementation 'cn.seastart.rtc:visionkit:0.2.0'
}
```

- Requires Meeting `2.1.0` or later. visionkit `0.2.0` requires RTC `2.1.2` or later, and Gradle automatically raises the RTC version that the meeting SDK brings in, so you don't need to upgrade the meeting SDK. If your project pins the RTC version with `force` or `strictly`, change it to `2.1.2`.
- Ship the person segmentation model (`selfie_segmenter_fixed.onnx`) with your app (for example, in `assets`) and pass its bytes when installing. Contact SeaStart technical support to get the model file.

## 2. Enable and disable

```kotlin
import cn.seastart.rtc.visionkit.VirtualBackgroundProcessor

private val vb = VirtualBackgroundProcessor(license = "SKL1.xxxx")

fun enableVirtualBackground(context: Context, meetingEngine: MeetingEngine) {
    // 1. Install the model: returns 0 on success, 102029 if the model is empty
    val model = context.assets.open("selfie_segmenter_fixed.onnx").readBytes()
    if (vb.install(model) != 0) return
    // 2. Set the effect: blur, replacement, and masking are mutually exclusive; the last call wins
    vb.setBlur(5)                     // or vb.setImage(bitmap), vb.setAnonymize()
    // 3. Turn on the master switch: returns 102028 if not installed
    vb.setEnabled(true)
    // 4. Attach it to the meeting layer: before or after init, before or after entering a meeting; set it once
    meetingEngine.setVideoCaptureProcessor(vb)
}

fun disableVirtualBackground(meetingEngine: MeetingEngine) {
    meetingEngine.setVideoCaptureProcessor(null)   // detach the processor; the picture goes back to the raw camera picture
}
```

To switch effects or turn it off temporarily at runtime, call the plugin directly; no need to reattach:

```kotlin
vb.setImage(bitmap)    // switch to a background image (cropped to cover, not stretched)
vb.setAnonymize()      // switch to person masking
vb.setEnabled(false)   // temporarily off: zero-overhead passthrough, the processor stays attached
```

## 3. Meeting-layer behavior

- **Set it once and it stays in effect**: once attached, it applies automatically every time the camera turns on (pre-meeting preview or in-meeting publishing), the camera switches, or the connection is restored, and your app doesn't need to reapply it. The effect settings live in the plugin object, so they aren't lost when the camera track is rebuilt.
- **The setting is kept**: it's kept after `release()` and reattached automatically on the next initialization; pass `null` when you no longer need it.
- **The SDK holds a strong reference**: when you replace it or clear it with `null`, the old processor receives `releaseOnProcessThread()` on the capture frame thread to release GPU resources; the plugin object itself stays usable, and you can attach it again.
- Virtual background is local preprocessing and has nothing to do with meeting state: you can set it before or after entering a meeting, and it isn't affected by host controls such as turning off your camera.
- Only the camera picture is processed, not screen sharing. The local preview and other members see the same processed picture.

## Person masking and license

For masking styles, strength, and how the person stays hidden, see [Person masking](/en/rtc/android/advanced/virtual-background#person-masking) in the SRTC docs. For how to get a license code and the status codes, see [Feature license](/en/rtc/feature-license).

<Warning>
If masking wasn't turned on successfully, the video is the original video. If the person must not be exposed, complete `install`, `setAnonymize`, `setEnabled(true)`, and `setVideoCaptureProcessor` **before you open the camera**, and check that both `install` and `setEnabled` return `0`; otherwise, don't open the camera.
</Warning>

## Migrating from 2.0.x

1. Add the dependency `cn.seastart.rtc:visionkit:0.2.0`
2. Move your calls from `MeetingEngine` to the plugin object according to the table below; the methods map one-to-one
3. Call `meetingEngine.setVideoCaptureProcessor(vb)` to attach it

| 2.0.x (on `MeetingEngine`) | 2.1.0 and later (on `VirtualBackgroundProcessor`) |
| --- | --- |
| `installVirtualBackground(model)` | `install(model)`, then attach it with `setVideoCaptureProcessor(vb)` |
| `uninstallVirtualBackground()` | `uninstall()`, or just `setVideoCaptureProcessor(null)` |
| `enabledVirtualBackground(enabled)` | `setEnabled(enabled)` |
| `setVirtualBackgroundBlur(level)` | `setBlur(level)` |
| `setVirtualBackgroundImage(bitmap)` | `setImage(bitmap)` |
| `setVirtualBackgroundInferenceInterval(n)` | `setInferenceInterval(n)` |
| `setVirtualBackgroundMaskSync(on)` | `setMaskSync(on)` |
| `isVirtualBackgroundEnabled()` | `isEnabled()` |

The plugin methods return the same error codes as the old APIs (`102028`, `102029`); `MeetingErrorCode.INVALID_STATE`, which the old APIs returned when the SDK wasn't ready, no longer occurs, because the plugin doesn't depend on whether the SDK is initialized. The meeting layer's old logic of reapplying the configuration after camera switches and reconnects is no longer needed: the configuration lives in the plugin object and isn't lost.

## 4. Custom processors

`setVideoCaptureProcessor` accepts any processor that implements the RTC `VideoCaptureProcessor` interface, so you can attach beauty filters, watermarks, and so on. For the interface contract, see [Implement your own processor](/en/rtc/android/advanced/virtual-background#6-implement-your-own-processor) in the SRTC docs. Only one processor can be attached at a time.
