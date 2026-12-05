---
title: "Virtual background"
description: "Turn on virtual background (background blur / replacement) for the camera with the optional cn.seastart.rtc:visionkit plugin, no license key: adding the dependency, attaching it with RTCEngine.setVideoCaptureProcessor, frame-rate settings for low-end devices, migrating from the 2.0.x RTCEngine APIs, and implementing your own VideoCaptureProcessor."
---

`cn.seastart.rtc:visionkit` is the SRTC vision plugin. It currently provides virtual background: person segmentation in the camera capture pipeline that replaces everything outside the person with a blur or a specified image. It's an in-house component, **doesn't require a license key**, and uses the same algorithm and model as the Web and iOS SDKs.

The plugin implements the SDK's [`VideoCaptureProcessor`](/en/rtc/android/types#videocaptureprocessor) interface and takes effect once attached with `RTCEngine.setVideoCaptureProcessor`. It's a separate optional dependency, available since RTC `2.1.0`; apps that don't use virtual background don't need to add it, so the inference runtime isn't bundled into their package.

<Warning>
**Upgrading from 2.0.x**: the 8 virtual background APIs on `RTCEngine`, such as `installVirtualBackground`, were removed in `2.1.0`, so your code no longer compiles after the upgrade. See [Migrating from 2.0.x](#migrating-from-2-0-x) below.
</Warning>

## 1. Add the dependency

```groovy
dependencies {
    implementation 'cn.seastart.rtc:rtc:2.1.0'
    implementation 'cn.seastart.rtc:visionkit:0.1.0'
}
```

- The plugin transitively depends on `cn.seastart.rtc:rtc` and requires RTC `2.1.0` or later.
- The person segmentation model (`selfie_segmenter_fixed.onnx`) is **not included in the plugin**. Ship it with your app (for example, in `assets`) and pass its bytes when installing. Contact SeaStart technical support to get the model file.

## 2. Enable and disable

```kotlin
import cn.seastart.rtc.visionkit.VirtualBackgroundProcessor

private val vb = VirtualBackgroundProcessor()

fun enableVirtualBackground(context: Context, rtcEngine: RTCEngine) {
    // 1. Install the model: returns 0 on success, 102029 if the model is empty
    val model = context.assets.open("selfie_segmenter_fixed.onnx").readBytes()
    if (vb.install(model) != 0) return
    // 2. Set the effect: background blur and background replacement are mutually exclusive; the last call wins
    vb.setBlur(5)                     // or vb.setImage(bitmap)
    // 3. Turn on the master switch: returns 102028 if not installed
    vb.setEnabled(true)
    // 4. Attach it to the engine, before or after joining; Engine-level, set it once
    rtcEngine.setVideoCaptureProcessor(vb)
}

fun disableVirtualBackground(rtcEngine: RTCEngine) {
    rtcEngine.setVideoCaptureProcessor(null)   // detach the processor; the picture goes back to the raw camera picture
}
```

To switch effects or turn it off temporarily at runtime, call the plugin directly; no need to reattach:

```kotlin
vb.setImage(bitmap)    // switch to a background image (cropped to cover, not stretched)
vb.setBlur(8)          // back to blur, strength 1–10
vb.setEnabled(false)   // temporarily off: zero-overhead passthrough, the processor stays attached
```

Once the processor is attached, **it stays in effect automatically when the camera turns on and off, the front and back cameras switch, the track is republished after a reconnect, or you call `initSDK()` again after `releaseSDK()`**; you don't need to reapply the configuration.

## 3. API

| API | Description |
| --- | --- |
| `VirtualBackgroundProcessor()` | Creates the plugin; package `cn.seastart.rtc.visionkit` |
| `install(modelData: ByteArray?): Int` | Installs the person segmentation model. `0` means success; an empty model returns `102029` (`RtcErrorCode.VIRTUAL_BACKGROUND_MODEL_NOT_FOUND`). Calling it again with the same model array doesn't rebuild the inference session |
| `uninstall()` | Uninstalls, which also turns off the master switch and clears the model and background settings; GPU resources are reclaimed automatically on the capture frame thread |
| `setEnabled(enabled: Boolean): Int` | Master switch. When off, it's a zero-overhead passthrough with no inference or compositing. Enabling before installing returns `102028` (`RtcErrorCode.VIRTUAL_BACKGROUND_NOT_INSTALLED`) |
| `isEnabled(): Boolean` | Current switch state |
| `setBlur(level: Int)` | Background blur, strength `1–10`, default `5`; out-of-range values are clamped. Mutually exclusive with `setImage`; the last call wins |
| `setImage(image: Bitmap?)` | Background replacement, cropped to cover without stretching; pass `null` to cancel replacement and go back to the original picture (not to blur). Mutually exclusive with `setBlur`; the last call wins |
| `setInferenceInterval(interval: Int)` | Run person segmentation every N frames, default `1`; values below 1 are treated as 1 |
| `setMaskSync(on: Boolean)` | Mask sync, default `false` |

All `set` / `install` methods can be called on any thread; they only change configuration, which takes effect on the next frame.

## 4. Keep the frame rate up on low-end devices

By default, person segmentation runs on every frame. On low-end devices you can raise the inference interval to trade mask reuse for frame rate; then turn on mask sync as needed to remove misaligned trails when you wave quickly (at the cost of the picture update rate dropping to the mask rate):

```kotlin
vb.setInferenceInterval(2)
vb.setMaskSync(true)
```

When the inference interval is `1`, mask sync makes no difference either way. We recommend having your app set these two parameters per device model rather than exposing them to end users.

## 5. Notes

- Only the camera picture is processed, not screen sharing or custom video tracks. The local preview and the remote side see the same processed picture.
- `setVideoCaptureProcessor` holds a single global processor that applies to all channels; `releaseSDK()` doesn't clear it, so pass `null` when you no longer need it.
- The plugin keeps using the background `Bitmap`; don't call `recycle()` on it while it's in use.

## Migrating from 2.0.x

1. Add the dependency `cn.seastart.rtc:visionkit:0.1.0`
2. Move your calls from `RTCEngine` to the plugin object according to the table below; the methods map one-to-one
3. Call `rtcEngine.setVideoCaptureProcessor(vb)` to attach it (previously not needed)

| 2.0.x (on `RTCEngine`) | 2.1.0 and later (on `VirtualBackgroundProcessor`) |
| --- | --- |
| `installVirtualBackground(model)` | `install(model)`, then attach it with `setVideoCaptureProcessor(vb)` |
| `uninstallVirtualBackground()` | `uninstall()`, or just `setVideoCaptureProcessor(null)` |
| `enabledVirtualBackground(enabled)` | `setEnabled(enabled)` |
| `setVirtualBackgroundBlur(level)` | `setBlur(level)` |
| `setVirtualBackgroundImage(bitmap)` | `setImage(bitmap)` |
| `setVirtualBackgroundInferenceInterval(n)` | `setInferenceInterval(n)` |
| `setVirtualBackgroundMaskSync(on)` | `setMaskSync(on)` |
| `isVirtualBackgroundEnabled()` | `isEnabled()` |

Error codes are unchanged: `102028` (not installed) and `102029` (model empty or invalid); see [Error codes](/en/rtc/android/error-codes).

## 6. Implement your own processor

You can also use the `VideoCaptureProcessor` interface to plug in your own visual effects (beauty filters, watermarks, and so on). The processor handles I420 frames one by one on the SDK capture frame thread, at a point before the local preview and the encoding/publishing paths split.

```kotlin
class MyProcessor : VideoCaptureProcessor {
    override fun process(frame: VideoCaptureFrame): VideoCaptureFrame {
        // frame.data is I420 in the unrotated original orientation; return a frame with the same width, height, and orientation, or return it as is if you don't process it
        // Called synchronously on the capture frame thread, so its duration directly determines the frame rate; the buffer is reused after return, so don't keep frame.data
        return frame
    }

    override fun releaseOnProcessThread() {
        // Called on the capture frame thread after the processor is replaced or cleared, and on releaseSDK; release EGL and other thread-bound resources
        // If process is called again afterward (for example, after initSDK again), recreate them as needed
    }
}

rtcEngine.setVideoCaptureProcessor(MyProcessor())
```

- Exceptions thrown by `process` are caught and logged by the SDK, and that frame is sent unchanged.
- Only one processor can be attached at a time; to stack several effects, chain them yourself inside one processor.
- For interface details, see [RTCEngine.setVideoCaptureProcessor](/en/rtc/android/api-reference/RTCEngine#setvideocaptureprocessor-processor) and [Types](/en/rtc/android/types#videocaptureprocessor).
