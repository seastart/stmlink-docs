---
title: "Virtual background"
description: "Virtual background in the SRTC Swift SDK: since 1.11.0 it's the optional SRTCVisionKit plugin, available on iOS and macOS, no license key. How to add the plugin, attach it via defaultVideoProcessors, why camera switches need no extra work, frame-rate settings for low-end devices, and migrating from the 1.10.x SRTCEngine APIs."
---

Virtual background runs person segmentation in the camera capture pipeline and replaces everything outside the person with a blur or a specified image. It's an in-house component, and installing it **doesn't require a license key**.

Starting with `1.11.0`, virtual background is the **optional `SRTCVisionKit` plugin** (another product in the same package as the SDK), and it's **available on both iOS and macOS**. SRTC itself no longer includes it, so apps that don't use virtual background don't need to add it. The plugin uses the same algorithm and model as the Web and Android SDKs.

<Note>
The plugin provides a `VideoProcessor` implementation, `SRTCVirtualBackground`, with **a single process-wide state** (use `SRTCVirtualBackground.shared`): an inference session takes tens of MB and installing takes hundreds of milliseconds, so multiple engine instances and multiple tracks share the same configuration.

Once you add it to `srtc.defaultVideoProcessors`, **every camera track created afterward picks it up automatically**. When it's not enabled it's a zero-overhead passthrough, so you can leave it attached and just toggle it.

**You don't need to do anything after switching between the front and back cameras or switching camera devices**: the SDK tells the plugin to clear its inter-frame state and it stays in effect.
</Note>

<Warning>
**Upgrading from 1.10.x**: the virtual background APIs on `SRTCEngine`, such as `installVirtualBackground`, have been removed, so your code no longer compiles after the upgrade. Add `SRTCVisionKit` and attach it via `defaultVideoProcessors` instead; see [Migrating from 1.10.x](#migrating-from-1-10-x) at the end of this page for the API mapping.
</Warning>

---

### Step 1: **Add the plugin**

In `Package.swift`, add the `SRTCVisionKit` product to your app target (same package as `SRTC`, version `1.11.0` or later):

```swift
dependencies: [
    .package(url: "https://github.com/seastart/srtc-swift-sdk.git", from: "1.11.0")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "SRTC", package: "srtc-swift-sdk"),
            .product(name: "SRTCVisionKit", package: "srtc-swift-sdk")
        ]
    )
]
```

In an Xcode project, also check `SRTCVisionKit` under `File > Add Package Dependencies...`. The inference runtime and the person segmentation model are bundled in the plugin, so you don't need to declare extra dependencies or copy resources. The platform minimums match the SDK (iOS 16 / macOS 12.3).

---

### Step 2: **Install it and attach it to the engine**

We recommend installing it before you need virtual background, for example when the call screen opens. Pass `nil` for `modelPath` to use the plugin's built-in person segmentation model.

```swift
import SRTC
import SRTCVisionKit

let vb = SRTCVirtualBackground.shared

/// Installing loads the model and creates an inference session, taking hundreds of milliseconds — don't call it on the main thread or the capture thread
Task.detached(priority: .userInitiated) {
    do {
        try vb.install()                          // pass nil for modelPath to use the built-in model
    } catch {
        print("Failed to install virtual background:", error.localizedDescription)
    }
}

/// Add it to the default processor pipeline: camera tracks created afterward pick it up automatically
srtc.defaultVideoProcessors = [vb]
```

`defaultVideoProcessors` only affects tracks **created afterward**. If the camera is already on when you attach it, also append it to that track:

```swift
cameraTrack.videoProcessors.append(vb)
```

Errors thrown (`SRTCError`):

| **Error** | **Description** |
| --- | --- |
| `virtualBackgroundAlreadyInstalled` | The component is already installed; this call is discarded |
| `virtualBackgroundModelNotFound(String)` | The model file doesn't exist; check `modelPath` |
| `virtualBackgroundSessionFailed(String)` | Failed to create the inference session; this is a runtime environment issue |

---

### Step 3: **Set the background effect**

Background blur and background replacement are **mutually exclusive; the last call wins**. Both calls are remembered even if made before installation and take effect once installation completes, so you don't need to worry about their order relative to `install()`.

```swift
/// Set background blur; level ranges from 1 to 10, default 5 (out-of-range values are clamped to the bounds)
vb.setBlur(level: 5)

/// Set background replacement, cropped to cover without stretching; pass nil to cancel replacement and go back to blur
vb.setBackgroundImage(SRTCNativeImage(named: "background"))
```

`SRTCNativeImage` is an alias for the platform's native image type (`UIImage` on iOS, `NSImage` on macOS); there's also an overload that takes a `CGImage`.

---

### Step 4: **Enable or disable virtual background**

After installation it's **not enabled** by default; you have to turn it on explicitly. When disabled, it's a zero-overhead passthrough: the processor passes frames through as is, with no inference and no compositing.

```swift
try vb.setEnabled(true)

/// Query whether it's enabled
let enabled = vb.isEnabled
```

Calling the toggle before the component is installed throws `virtualBackgroundNotInstalled`. Disabling clears the inter-frame state, so the next time you enable it, it converges again from the first frame and no stale mask flashes on screen.

---

### Step 5: **Keep the frame rate up on low-end devices (optional)**

By default, person segmentation runs on every frame. On low-end devices you can raise the inference interval to trade mask reuse for frame rate; then turn on mask sync as needed to remove trailing artifacts.

```swift
/// Run segmentation every N frames (compositing still runs every frame), default 1
vb.inferenceInterval = 2

/// Mask sync, default false
vb.maskSync = true
```

| **Property** | **Default** | **Description** |
| --- | :---: | --- |
| `inferenceInterval` | `1` | Run segmentation every N frames; values below 1 are treated as 1. A higher value lowers inference cost, at the cost of the mask following fast motion more slowly |
| `inferenceIntervalMs` | `0` | Minimum interval between two inferences (milliseconds); `0` means no extra limit. Applies together with `inferenceInterval` (inference runs only when both are satisfied) |
| `maskSync` | `false` | When on, non-inference frames aren't recomposited, so the picture and the mask always come from the same moment, removing misaligned trails when you wave your hand; the cost is that the picture update rate drops to the mask rate |

<Note>
When `inferenceInterval` is `1` and `inferenceIntervalMs` is `0`, turning `maskSync` on or off makes no difference at all: every frame is inferred and composited on the spot, so it's already aligned. It only matters after you raise the inference interval.
</Note>

When the frame rate is unstable, throttling by frame count can't control the actual inference frequency; throttle by time instead:

```swift
vb.inferenceIntervalMs = 66   // at most ~15 inferences per second
```

---

### Step 6: **Uninstall the virtual background component**

Uninstall it when you no longer need it to release the inference session and related buffers. The effect settings you've made aren't cleared and still apply after the next install.

```swift
vb.uninstall()
```

After uninstalling, the processor stays in the pipeline and passes frames through as is; to remove it from the pipeline, take it out of `defaultVideoProcessors` (and the `videoProcessors` of existing tracks).

---

### Frames are dropped on errors, so the real background never flashes

When segmentation fails or the output buffer pool is exhausted, the plugin **drops that frame** instead of sending the unprocessed raw camera frame — that would flash your real background to the remote side, which for virtual background is a privacy incident. The trade-off is a brief freeze on the remote side.

You can read the dropped frame count directly. If it keeps growing, segmentation is failing continuously, or something downstream in your processor chain is holding output buffers across frames:

```swift
print(vb.droppedFrameCount)
```

`SRTCVirtualBackground` also provides read-only state such as `isInstalled`, `isEnabled`, `effect`, and `blurLevel`, so you can keep the UI in sync with the plugin's actual state (for example, to repopulate controls when a panel reopens).

---

### Screen sharing and custom video tracks

`defaultVideoProcessors` only applies to camera tracks. Screen sharing and custom video tracks **don't** go through virtual background by default. To add the effect to them, put this instance in that track's `videoProcessors`:

```swift
customTrack.videoProcessors = [vb]
```

If you take over capture yourself (`LocalVideoTrack` + a custom capturer), clear the inter-frame state manually after the capture pipeline is rebuilt; otherwise temporal smoothing still carries the old picture's mask:

```swift
vb.reset()      // clears only the inter-frame state; configuration is unaffected
```

Camera tracks don't need this step: when the camera switches, the SDK calls `videoSourceDidChange()` on every processor in the pipeline, and the plugin clears its state there automatically.

---

### Local preview matches what's published

When virtual background is on, the local preview shows the processed picture, the same data the remote side sees (the preview goes through `track.addRenderer()`, which renders frames after the processors). When it's off, the local preview goes back to the raw camera picture.

---

### Performance cost

The algorithm shares its source with the Objective-C SDK (the same person segmentation + mask post-processing), so for per-frame timing see the measured data in [Virtual background in the iOS SDK](/en/rtc/ios/advanced/virtual-background#performance-cost). Run a round on a real device with the default settings (segmentation every frame) first, and raise the inference interval as in Step 5 only if you exceed the frame budget.

---

### Migrating from 1.10.x

In `1.10.x` and earlier, virtual background was built into `SRTC`, its APIs lived on `SRTCEngine`, and once enabled it automatically applied to all camera tracks. Starting with `1.11.0` it's a plugin; migrate in three steps:

1. Add the `SRTCVisionKit` product to your app target and `import SRTCVisionKit` in code
2. Move your calls to `SRTCVirtualBackground.shared` according to the table below
3. Add it to `srtc.defaultVideoProcessors` (previously not needed)

| **1.10.x (on `SRTCEngine`)** | **1.11.0 and later (on `SRTCVirtualBackground.shared`)** |
| --- | --- |
| `installVirtualBackground(modelPath:)` | `install(modelPath:)` |
| `uninstallVirtualBackground()` | `uninstall()` |
| `enableVirtualBackground(_:)` | `setEnabled(_:)` |
| `isVirtualBackgroundEnabled` | `isEnabled` |
| `setVirtualBackgroundBlur(level:)` | `setBlur(level:)` |
| `setVirtualBackgroundImage(_:)` | `setBackgroundImage(_:)` |
| `setVirtualBackgroundInferenceInterval(_:)` | `inferenceInterval` property |
| `setVirtualBackgroundMaskSync(_:)` | `maskSync` property |
| `virtualBackground` | `SRTCVirtualBackground.shared` |
| Automatically applies to all camera tracks once enabled | Add to `srtc.defaultVideoProcessors` (or a track's `videoProcessors`) |

The error type and values are unchanged: still the four `virtualBackground*` cases of `SRTCError`. `1.7.0` through `1.10.x` had no virtual background on macOS; any `#if os(iOS)` you added for that can be removed.

---

### Related pages

+ [Integration](/en/rtc/swift/integration) — system requirements and integration steps
+ [Error codes](/en/rtc/swift/error-codes) — the virtual background values of `SRTCError`
+ [Custom tracks](/en/rtc/swift/advanced/custom-track) — the processor chain when you take over capture yourself
