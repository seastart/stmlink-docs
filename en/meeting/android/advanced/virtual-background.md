---
title: "Virtual background"
description: "Turn on virtual background (background blur / replacement) for the camera in a meeting: add the optional SRTC plugin cn.seastart.rtc:visionkit and attach it with MeetingEngine.setVideoCaptureProcessor; set it once and camera on/off, switches, and reconnects need no extra work. Also covers migrating from the 2.0.x meeting-layer virtual background APIs."
---

The meeting layer attaches a camera capture processor through `MeetingEngine.setVideoCaptureProcessor`, available since `2.1.0`. The most common use is virtual background from the SRTC vision plugin `cn.seastart.rtc:visionkit`: background blur or replacement after person segmentation, **no license key required**, using the same algorithm and model as the Web and iOS SDKs.

The plugin is a separate optional dependency; apps that don't use virtual background don't need to add it. For the plugin's own API, error codes, and tuning settings, see [Virtual background](/en/rtc/android/advanced/virtual-background) in the SRTC docs; this page only covers how to connect it to the meeting layer.

<Warning>
**Upgrading from 2.0.x**: the 8 virtual background APIs on `MeetingEngine`, such as `installVirtualBackground`, were removed in `2.1.0`, so your code no longer compiles after the upgrade. See [Migrating from 2.0.x](#migrating-from-2-0-x) below.
</Warning>

## 1. Add the dependency

```groovy
dependencies {
    implementation 'cn.seastart.meeting:meeting:2.1.0'
    implementation 'cn.seastart.rtc:visionkit:0.1.0'
}
```

- Meeting `2.1.0` transitively depends on RTC `2.1.0`, and the plugin requires RTC `2.1.0` or later, so the two versions match.
- Ship the person segmentation model (`selfie_segmenter_fixed.onnx`) with your app (for example, in `assets`) and pass its bytes when installing. Contact SeaStart technical support to get the model file.

## 2. Enable and disable

```kotlin
import cn.seastart.rtc.visionkit.VirtualBackgroundProcessor

private val vb = VirtualBackgroundProcessor()

fun enableVirtualBackground(context: Context, meetingEngine: MeetingEngine) {
    // 1. Install the model: returns 0 on success, 102029 if the model is empty
    val model = context.assets.open("selfie_segmenter_fixed.onnx").readBytes()
    if (vb.install(model) != 0) return
    // 2. Set the effect: background blur and background replacement are mutually exclusive; the last call wins
    vb.setBlur(5)                     // or vb.setImage(bitmap)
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
vb.setEnabled(false)   // temporarily off: zero-overhead passthrough, the processor stays attached
```

## 3. Meeting-layer behavior

- **Set it once and it stays in effect**: once attached, it applies automatically every time the camera turns on (pre-meeting preview or in-meeting publishing), the camera switches, or the connection is restored, and your app doesn't need to reapply it. The effect settings live in the plugin object, so they aren't lost when the camera track is rebuilt.
- **The setting is kept**: it's kept after `release()` and reattached automatically on the next initialization; pass `null` when you no longer need it.
- **The SDK holds a strong reference**: when you replace it or clear it with `null`, the old processor receives `releaseOnProcessThread()` on the capture frame thread to release GPU resources; the plugin object itself stays usable, and you can attach it again.
- Virtual background is local preprocessing and has nothing to do with meeting state: you can set it before or after entering a meeting, and it isn't affected by host controls such as turning off your camera.
- Only the camera picture is processed, not screen sharing. The local preview and other members see the same processed picture.

## Migrating from 2.0.x

1. Add the dependency `cn.seastart.rtc:visionkit:0.1.0`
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
