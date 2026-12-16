---
title: "Virtual background and person masking"
description: "Virtual background and person masking in the SMeeting Swift SDK: add the optional SRTC plugin SRTCVisionKit and attach it via meeting.defaultVideoProcessors, on iOS and macOS. Covers the dependency, license codes, confirming masking before opening the camera, and migrating from 1.15.x."
---

Virtual background runs person segmentation in the camera capture pipeline and replaces everything outside the person with a blur or a specified image. Person masking does the opposite: it covers the person with a mosaic or Gaussian blur. Both are paid features and need a license code; see [Feature license](/en/rtc/feature-license).

Starting with `1.16.0`, the meeting layer **no longer provides dedicated virtual background APIs**: virtual background is `SRTCVisionKit`, an optional plugin of the SRTC audio and video layer. Add it yourself and attach it to the meeting layer's `meeting.defaultVideoProcessors`. It's **available on both iOS and macOS** (`1.7.0` through `1.15.x` were iOS only). Apps that don't use virtual background don't need to add the plugin.

<Note>
There's **a single process-wide state** (use `SRTCVirtualBackground.shared`), and the settings apply to all meetings and channels at once. When you're in several rooms at the same time, there's no way to "enable virtual background for only one room".

Once it's in `meeting.defaultVideoProcessors`, every camera track that `requestOpenCamera()` creates picks it up automatically, so **you don't need to reapply anything after turning the camera off and on** during a meeting. When the camera switches, the SDK tells the plugin to clear its inter-frame state, so nothing to handle there either.
</Note>

<Warning>
**Upgrading from 1.15.x**: the virtual background APIs on `SMeetingEngine`, such as `installVirtualBackground`, have been removed, so your code no longer compiles after the upgrade. See [Migrating from 1.15.x](#migrating-from-1-15-x) at the end of this page.
</Warning>

<Warning>
**Upgrading to `1.20.0`**: virtual background and person masking need a license code. Without one, the watermark "SeaStart 未授权" (*SeaStart unlicensed*) appears in the lower-right corner of the video; see [Feature license](/en/rtc/feature-license). If you don't want to upgrade yet, pin SMeeting to `1.19.0` and SRTC to `1.14.0` with `exact`.
</Warning>

---

### Step 1: **Declare the dependency**

`SRTCVisionKit` is a product of the audio and video layer package `srtc-swift-sdk`, and SwiftPM doesn't allow using products of transitive dependencies, so in addition to SMeeting you need to **declare `srtc-swift-sdk` again**, pinned to the SRTC version that SMeeting locks internally:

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
            .product(name: "SRTCVisionKit", package: "srtc-swift-sdk"),
        ]
    ),
]
```

The inference runtime and the person segmentation model are bundled in the plugin, so you don't need to copy any resources. If you already declared `srtc-swift-sdk` for iOS full-screen screen sharing, reuse that declaration; don't declare it twice. The SRTC version locked by each SMeeting release is listed in the [Changelog](/en/meeting/swift/changelog).

---

### Step 2: **Install it and attach it to the meeting layer**

We recommend installing it before you need virtual background, for example when the meeting screen opens. Pass `nil` for `modelPath` to use the plugin's built-in person segmentation model.

```swift
import SMeeting
import SRTCVisionKit

let vb = SRTCVirtualBackground.shared
vb.setLicense("SKL1.xxxx")                        // can be set before or after installing

/// Installing loads the model and creates an inference session, taking hundreds of milliseconds — don't call it on the main thread or the capture thread
Task.detached(priority: .userInitiated) {
    do {
        try vb.install()                          // pass nil for modelPath to use the built-in model
    } catch {
        print("Failed to install virtual background:", error.localizedDescription)
    }
}

/// Add it to the meeting layer's default processor pipeline: it's attached whenever the camera opens; zero-overhead passthrough when not enabled, so you can leave it attached
meeting.defaultVideoProcessors = [vb]
```

`defaultVideoProcessors` only affects camera tracks **created afterward**. If the camera is already on when you attach it, also append it to the current track:

```swift
meeting.cameraTrack?.videoProcessors.append(vb)
```

Errors thrown (`SRTCError` from the audio and video layer):

| **Error** | **Description** |
| --- | --- |
| `virtualBackgroundAlreadyInstalled` | The component is already installed; this call is discarded |
| `virtualBackgroundModelNotFound(String)` | The model file doesn't exist; check `modelPath` |
| `virtualBackgroundSessionFailed(String)` | Failed to create the inference session; this is a runtime environment issue |

---

### Step 3: **Set the effect and enable it**

Background blur, background replacement, and person masking are **mutually exclusive; the last call wins**. Calls made before installation are remembered and take effect once installation completes. After installation it's **not enabled** by default; turn it on explicitly. When disabled, it's a zero-overhead passthrough.

```swift
/// Background blur; level ranges from 1 to 10, default 5 (out-of-range values are clamped to the bounds)
vb.setBlur(level: 5)

/// Or background replacement, cropped to cover without stretching; pass nil to cancel replacement and go back to blur
vb.setBackgroundImage(SRTCNativeImage(named: "background"))

/// Or person masking: mosaic, strength 5, person only by default
vb.setAnonymize()

/// Master switch; enabling throws virtualBackgroundNotInstalled if the component isn't installed
try vb.setEnabled(true)
```

`SRTCNativeImage` is an alias for the platform's native image type (`UIImage` on iOS, `NSImage` on macOS), from the `SRTC` module.

<Note>
Virtual background is local preprocessing and has nothing to do with meeting state: **you can set it before or after entering a meeting**, and it isn't affected by host actions such as muting or turning off your camera. Settings made while the camera is off are remembered too, and the effect shows up once the camera is on.
</Note>

<Warning>
**While it isn't installed, is still installing, or hasn't been enabled with `setEnabled(true)`, the video is the original video.** If the person must not be exposed, call `requestOpenCamera()` only after `install()`, `setAnonymize()`, and `setEnabled(true)` have all succeeded and the plugin is in `defaultVideoProcessors`. If any step throws, don't open the camera. For masking parameters and how the person stays hidden, see [Person masking](/en/rtc/swift/advanced/virtual-background#person-masking) in the audio and video layer.
</Warning>

---

### Step 4: **Keep the frame rate up on low-end devices (optional)**

By default, person segmentation runs on every frame. On low-end devices you can raise the inference interval to trade mask reuse for frame rate; then turn on mask sync as needed to remove trailing artifacts.

```swift
vb.inferenceInterval = 2      // run segmentation every N frames (compositing still runs every frame), default 1
vb.maskSync = true            // mask sync, default false; makes no difference when the inference interval is 1
```

For what these settings mean and for time-based throttling with `inferenceIntervalMs`, see step 5 of [Virtual background](/en/rtc/swift/advanced/virtual-background) in the audio and video layer.

---

### Step 5: **Uninstall**

Uninstall it when you no longer need it to release the inference session and related buffers. The effect settings you've made aren't cleared and still apply after the next install.

```swift
vb.uninstall()
meeting.defaultVideoProcessors = []   // remove it from the pipeline if needed
```

---

### Frames are dropped on errors, so the real background never flashes

When segmentation fails or the output buffer pool is exhausted, the plugin **drops that frame** instead of sending the unprocessed raw camera frame — that would flash your real background to other members. The trade-off is a brief freeze on the remote side.

The dropped frame count and read-only state are all on `SRTCVirtualBackground.shared` (`droppedFrameCount`, `isInstalled`, `isEnabled`, `effect`, `blurLevel`), which you can use to repopulate panel controls with the plugin's actual state.

---

### Local preview matches what's published

When virtual background is on, the local preview shows the processed picture, the same data other members see. When it's off, the local preview goes back to the raw camera picture.

For lower-level usage (attaching virtual background to a custom video track, clearing inter-frame state when you take over capture yourself), see [Virtual background](/en/rtc/swift/advanced/virtual-background) in the audio and video layer.

---

### Migrating from 1.15.x

1. Declare the `srtc-swift-sdk` dependency as in Step 1, add `SRTCVisionKit` to your app target, and `import SRTCVisionKit` in code
2. Move your calls to `SRTCVirtualBackground.shared` according to the table below
3. Add it to `meeting.defaultVideoProcessors` (previously it applied to the camera automatically once enabled, so this step wasn't needed)

| **1.15.x (on `SMeetingEngine`)** | **1.16.0 and later (on `SRTCVirtualBackground.shared`)** |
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

The error type and values are unchanged. Any `#if os(iOS)` you added for macOS can be removed.

---

### Related pages

+ [Integration](/en/meeting/swift/integration) — system requirements and integration steps
+ [SMeetingEngine](/en/meeting/swift/api-reference/SMeetingEngine#defaultvideoprocessors) — description of `defaultVideoProcessors`
+ [Virtual background in the audio and video layer](/en/rtc/swift/advanced/virtual-background) — full plugin API, diagnostics, and custom track usage
