---
title: "Virtual background and person masking"
description: "Virtual background and person masking in the Objective-C SRTC SDK on iOS: background blur, replacement, or a mosaic over the person. Covers license codes, confirming masking before opening the camera, use with beauty filters, and frame-rate settings for low-end devices."
---

<Warning>
**This SDK is no longer maintained.** As of 2026-12-19, the Objective-C `RTCEngineKit` receives no new features or fixes, and this page is kept for existing projects only. For new and existing projects, migrate to the [SRTC Swift SDK](/en/rtc/swift/integration) (supports both iOS and macOS).
</Warning>
Virtual background runs person segmentation in the camera capture pipeline and replaces everything outside the person with a blur or a specified image. Person masking does the opposite: it covers the person with a mosaic or Gaussian blur. Both may require a purchased license; contact SeaStart. For how to set it, see [License](#license). This isn't the same as the beauty filter's license key.

<Note>
Virtual background and beauty filters act on the same shared camera capture pipeline, so settings apply to all channel instances at once.

When both are on, the order is fixed: **beauty filter first, then virtual background**. Person segmentation takes the beautified image as input, so its edges match the final video.
</Note>

<Warning>
Virtual background depends on `onnxruntime`. The SDK keeps only its undefined symbols, which your app resolves at link time. With CocoaPods integration, the dependency is brought in by the podspec, and you need to specify its download source in your `Podfile`; the minimum system requirement is iOS 16.0; see [Integration](/en/rtc/ios/integration) for details.
</Warning>

<Warning>
**Upgrading to `3.4.0`**: virtual background and person masking need a license code. Without one, the watermark "SeaStart 未授权" (*SeaStart unlicensed*) appears in the lower-right corner of the video; see [License](#license). If you don't want to upgrade yet, pin the version to `3.3.0`.
</Warning>

### Step 1: **Install the virtual background component**

We recommend installing it before you need virtual background, for example when the call screen opens. Pass `nil` for `modelPath` to use the SDK's built-in person segmentation model.

```objectivec
/// Install the virtual background component
/// @param modelPath path to the person segmentation model file; pass nil to use the built-in model
RTCEngineError error = [[RTCEngineKit sharedEngine] installVirtualBackground:nil];
```

Return values:

| **Return value** | **Description** |
| --- | --- |
| RTCEngineErrorOK | Installed successfully |
| RTCEngineErrorVirtualBackgroundAlreadyInstalled (`103027`) | The component is already installed; this call is discarded |
| RTCEngineErrorVirtualBackgroundModelNotFound (`103029`) | The model file doesn't exist or is invalid; check `modelPath` |
| RTCEngineErrorVirtualBackgroundSessionFailed (`103030`) | Failed to create the inference session; this is a runtime environment issue |

<Note>
These dedicated error codes are returned since `3.2.0`. In `3.1.x`, the three cases returned `RTCEngineErrorConflict`, `RTCEngineErrorNotFound`, and `RTCEngineErrorSystemError` respectively; rewrite the corresponding branches when upgrading. See the [Changelog](/en/rtc/ios/changelog).
</Note>

### Step 2: **Set the background effect**

Background blur, background replacement, and [person masking](#person-masking) are **mutually exclusive; the later call wins**. Both APIs are also remembered if called before installing, and take effect automatically once installation completes, so you don't need to worry about their order relative to `installVirtualBackground:`.

```objectivec
/// Set background blur
/// @param level blur level, range 1–10, default 5 (out-of-range values are clamped to the bounds)
[[RTCEngineKit sharedEngine] setVirtualBackgroundBlur:5];

/// Set background replacement
/// @param image background image, scaled to cover (cropped, not stretched); pass nil to cancel replacement and go back to blur
[[RTCEngineKit sharedEngine] setVirtualBackgroundImage:[UIImage imageNamed:@"background"]];
```

### Step 3: **Turn virtual background on or off**

After installing, it's **off** by default and must be turned on explicitly. When off, it's a zero-overhead pass-through and runs no inference.

```objectivec
/// Virtual background switch
/// @param enabled YES: on; NO: off
[[RTCEngineKit sharedEngine] enabledVirtualBackground:YES];

/// Get whether virtual background is on
BOOL enabled = [[RTCEngineKit sharedEngine] isVirtualBackgroundEnabled];
```

Turning it on when the component isn't installed returns `RTCEngineErrorVirtualBackgroundNotInstalled` (`103028`; `RTCEngineErrorConflict` in `3.1.x`). Turning it off clears the inter-frame state, so the next time it's turned on it converges again from the first frame and doesn't flash a stale mask.

### Step 4: **Keep frame rate on low-end devices (optional)**

By default, person segmentation runs on every frame. On low-end devices you can increase the inference interval and reuse masks to gain frame rate; then turn on mask sync as needed to eliminate trailing artifacts.

```objectivec
/// Set the segmentation inference interval
/// @param interval run segmentation once every N frames (compositing still runs every frame), default 1
[[RTCEngineKit sharedEngine] setVirtualBackgroundInferenceInterval:2];

/// Set mask sync
/// @param enabled YES: on; NO: off; default NO
[[RTCEngineKit sharedEngine] setVirtualBackgroundMaskSync:YES];
```

| **Parameter** | **Default** | **Description** |
| --- | :---: | --- |
| inferenceInterval | `1` | Run segmentation once every N frames; values less than 1 are treated as 1. Increasing it lowers inference cost, at the price of the mask following more slowly during fast motion |
| maskSync | `NO` | When on, non-inference frames aren't recomposited, so the video and the mask are always from the same moment, eliminating the misaligned trail when waving; the price is that the video update rate drops to the mask rate |

<Note>
When `inferenceInterval` is `1`, turning `setVirtualBackgroundMaskSync:` on or off makes no difference—it only takes effect after you increase the inference interval.
</Note>

### Performance cost

Starting with `3.1.1`, person segmentation always runs CPU inference and no longer uses CoreML. The model is only 256×256, and its operators can't be fully handled by CoreML, so the cost of shuttling data between the CPU and CoreML on every frame exceeds the compute saved—in testing, it's a net slowdown.

Measured on iPhone XS Max / iOS 18.7.9 (720p@25fps capture, average over 300 frames, `inferenceInterval` at the default `1`):

| **Metric** | **3.1.0** | **3.1.1** |
| --- | :---: | :---: |
| Total per-frame time | 53.17 ms | 20.61 ms |
| Of which person segmentation inference | 41.66 ms | 6.06 ms |
| `installVirtualBackground:` time | 1271 ms | 130 ms |
| Process CPU usage | 172% | 63% |
| Memory usage | 83 MB | 58.6 MB |

On `3.1.0`, 53 ms per frame already exceeds the 40 ms budget for 25 fps and drags the encoder into dropping frames; on `3.1.1`, running segmentation on every frame by default is enough for 25 fps on this device, so you usually don't need to increase `inferenceInterval`. For lower-end devices, we still recommend testing as in the previous section before deciding.

### Step 5: **Uninstall the virtual background component**

Uninstall it when no longer in use to release the inference session and related buffers.

```objectivec
/// Uninstall the virtual background component
[[RTCEngineKit sharedEngine] uninstallVirtualBackground];
```

It's uninstalled automatically when the engine is destroyed, so you don't need to call this again.

### Person masking

Covers the person in the video with a mosaic or Gaussian blur and keeps the background clear, for example in anonymous reviews or to protect the identity of the person on camera. Available since `3.4.0`. It also needs to be installed and turned on:

```objectivec
/// Set person masking
/// @param style masking style
/// @param level masking strength, range 1–10; 5 is recommended
/// @param target masking area
[[RTCEngineKit sharedEngine] setVirtualBackgroundAnonymize:RTCAnonymizeStyleMosaic level:5 target:RTCAnonymizeTargetPerson];
```

| **Parameter** | **Values** | **Description** |
| --- | --- | --- |
| style | `RTCAnonymizeStyleMosaic` / `RTCAnonymizeStyleBlur` | Mosaic or Gaussian blur |
| level | 1–10 | Masking strength; higher means larger blocks or stronger blur. Below 3, the person may still be recognizable |
| target | `RTCAnonymizeTargetPerson` / `RTCAnonymizeTargetFrame` | Only the person (with a margin around the outline), or the whole frame |

To avoid exposing the person, masking mode follows these rules:

+ **The whole frame is masked until a person is recognized**: right after masking turns on, or when recognition stalls for about 1 second or more, the whole frame is masked. It goes back to masking only the person once recognition recovers.
+ **Frames that can't be processed are dropped**; the original video is never sent instead.
+ **If installation fails, the output is a black picture** until it's installed successfully, you switch to blur or a background image, or you turn the switch off.

<Warning>
**While it isn't installed or isn't turned on, the video is the original video.** When masking, wait until all the steps below succeed before you open the camera and publish:

```objectivec
/// If this returns NO, masking isn't in effect: don't open the camera
- (BOOL)enableAnonymize {
    RTCEngineError error = [[RTCEngineKit sharedEngine] installVirtualBackground:nil];
    if (error != RTCEngineErrorOK && error != RTCEngineErrorVirtualBackgroundAlreadyInstalled) {
        return NO;
    }
    [[RTCEngineKit sharedEngine] setVirtualBackgroundAnonymize:RTCAnonymizeStyleMosaic level:5 target:RTCAnonymizeTargetPerson];
    return [[RTCEngineKit sharedEngine] enabledVirtualBackground:YES] == RTCEngineErrorOK;
}
```

Turning the switch off or uninstalling goes back to the original video; `setVirtualBackgroundBlur:` and `setVirtualBackgroundImage:` turn masking off.
</Warning>

### License

Virtual background and person masking may require a purchased license. Contact SeaStart to get a license code, then pass it in as follows:

```objectivec
/// Set the license code, before or after installing; pass nil to clear it
[[RTCEngineKit sharedEngine] setVirtualBackgroundLicense:@"SKL1.xxxx"];

/// Query the license status; 0 means valid, 1 when not installed
NSInteger status = [[RTCEngineKit sharedEngine] virtualBackgroundLicenseStatus:@"vb"];   // or @"anon"
```

The SDK checks the code against the SRTC server address it's connected to. If you set it before joining, it's checked again automatically after you join.

### Use with beauty filters

The two are installed and switched on or off independently, and you can turn on just one of them. When both are on, the processing order is fixed: beauty filter first, then virtual background.

```objectivec
/// Beauty filter: requires a license key
[[RTCEngineKit sharedEngine] installRenderModule:g_auth_package authDataSize:sizeof(g_auth_package) logLevel:RTCEngineLogLevelError];
/// Virtual background: uses a license code that starts with SKL1.
[[RTCEngineKit sharedEngine] setVirtualBackgroundLicense:@"SKL1.xxxx"];
[[RTCEngineKit sharedEngine] installVirtualBackground:nil];
[[RTCEngineKit sharedEngine] enabledVirtualBackground:YES];
```

When either beauty filter or virtual background is on, the local preview shows the processed video; when both are off, the local preview goes back to the raw camera video. For beauty filter APIs, see [Beauty filter](/en/rtc/ios/advanced/beauty).
