---
title: "Virtual background and person masking"
description: "Virtual background and person masking in the SMeeting iOS (Objective-C) SDK: background blur, replacement, or a mosaic over the person. Covers license codes, confirming masking before opening the camera, frame-rate settings for low-end devices, and preview consistency."
---

<Warning>
**This SDK is no longer maintained.** As of 2026-12-19, the Objective-C `MeetingKit` receives no new features or fixes, and this page is kept for existing projects only. For new and existing projects, migrate to the [SMeeting Swift SDK](/en/meeting/swift/integration) (supports both iOS and macOS).
</Warning>
Virtual background performs person segmentation in the camera capture pipeline and replaces everything outside the person with blur or a specified image. Person masking does the opposite: it covers the person with a mosaic or Gaussian blur. Both may require a purchased license; contact SeaStart. For how to set it, see [License](#license).

<Note>
The APIs are on the global singleton `MeetingKit`, not on `MeetingKitRoom`—virtual background applies to the single shared camera capture pipeline in the process, so it's **a device-level setting that applies to all rooms at once**. When you're in multiple rooms at the same time, there's no way to "turn on virtual background for just one room."

Switching cameras during the meeting (`switchCamera`) and reconnecting after a disconnect both rebuild the capture pipeline, and the SDK automatically replays the whole current configuration, so **you don't need to re-apply anything at these points**.
</Note>

<Warning>
Starting with `2.1.0`, the minimum system requirement is **iOS 16.0**. Virtual background depends on `onnxruntime`; with CocoaPods, it's pulled in transitively by the `RTCEngineKit` podspec, and you need to specify its download source in your `Podfile`. For details, see [Quickstart](/en/meeting/ios/quickstart).
</Warning>

<Warning>
**Upgrading to `2.8.0`**: virtual background and person masking need a license code. Without one, the watermark "SeaStart 未授权" (*SeaStart unlicensed*) appears in the lower-right corner of the video; see [License](#license). If you don't want to upgrade yet, pin MeetingKit to `2.7.0` and RTCEngineKit to `3.3.0`.
</Warning>

### Step 1: **Install the virtual background component**

We recommend installing it before you need virtual background, for example when entering the meeting page. Pass `nil` for `modelPath` to use the SDK's built-in person segmentation model.

```objectivec
/// Install the virtual background component
/// @param modelPath Path to the person segmentation model file; pass nil to use the built-in model
SEAError error = [[MeetingKit sharedInstance] installVirtualBackground:nil];
```

Return values:

| **Return value** | **Description** |
| --- | --- |
| SEAErrorOK | Installed successfully |
| SEAErrorVirtualBackgroundAlreadyInstalled | The component is already installed; this call is discarded (`103027`; `SEAErrorConflict` before `2.2.0`) |
| SEAErrorVirtualBackgroundModelNotFound | The model file doesn't exist or is invalid; check `modelPath` (`103029`; `SEAErrorNotFound` before `2.2.0`) |
| SEAErrorVirtualBackgroundSessionFailed | Failed to create the inference session; this is a runtime environment problem (`103030`; `SEAErrorSystemError` before `2.2.0`) |

### Step 2: **Set the background effect**

Background blur, background replacement, and [person masking](#person-masking) are **mutually exclusive; the later call wins**. Both APIs are remembered even if called before installation and take effect automatically once installation completes, so you don't need to care about their order relative to `installVirtualBackground:`.

```objectivec
/// Set background blur
/// @param level Blur level, range 1–10, default 5 (out-of-range values are clamped to the boundary)
[[MeetingKit sharedInstance] setVirtualBackgroundBlur:5];

/// Set background replacement
/// @param image Background image, cropped to cover without stretching; pass nil to cancel replacement and go back to blur
[[MeetingKit sharedInstance] setVirtualBackgroundImage:[UIImage imageNamed:@"background"]];
```

### Step 3: **Turn virtual background on or off**

After installation, it's **off** by default and must be turned on explicitly. When off, frames pass straight through with zero overhead, and no inference runs.

```objectivec
/// Virtual background switch
/// @param enabled YES: on, NO: off
[[MeetingKit sharedInstance] enabledVirtualBackground:YES];

/// Get whether virtual background is on
BOOL enabled = [[MeetingKit sharedInstance] isVirtualBackgroundEnabled];
```

Turning it on before the component is installed returns `SEAErrorVirtualBackgroundNotInstalled` (`103028`; `SEAErrorConflict` before `2.2.0`). Turning it off clears the inter-frame state, so the next time it's turned on it converges again from the first frame and doesn't flash a stale mask.

### Step 4: **Keep the frame rate up on low-end devices (optional)**

By default, person segmentation runs on every frame. On low-end devices, you can increase the inference interval, trading mask reuse for frame rate; then turn on mask sync as needed to eliminate trailing artifacts.

```objectivec
/// Set the segmentation inference interval
/// @param interval Run segmentation every N frames (compositing still runs every frame); default 1
[[MeetingKit sharedInstance] setVirtualBackgroundInferenceInterval:2];

/// Set mask sync
/// @param enabled YES: on, NO: off; default NO
[[MeetingKit sharedInstance] setVirtualBackgroundMaskSync:YES];
```

| **Parameter** | **Default** | **Description** |
| --- | :---: | --- |
| inferenceInterval | `1` | Run segmentation every N frames; values below 1 are treated as 1. Increasing it lowers inference overhead, at the cost of the mask following more slowly during fast motion |
| maskSync | `NO` | When on, non-inference frames aren't recomposited, so the video and the mask always come from the same moment, eliminating misaligned trails when waving; the cost is that the video update rate drops to the mask rate |

<Note>
When `inferenceInterval` is `1`, turning `setVirtualBackgroundMaskSync:` on or off makes no difference at all—it only takes effect after you increase the inference interval.
</Note>

### Step 5: **Uninstall the virtual background component**

Uninstall it when no longer needed to release the inference session and related buffers.

```objectivec
/// Uninstall the virtual background component
[[MeetingKit sharedInstance] uninstallVirtualBackground];
```

### Person masking

Covers the person in the video with a mosaic or Gaussian blur and keeps the background clear, for example in anonymous reviews or to protect the identity of the person on camera. Available since `2.8.0`. It also needs to be installed and turned on:

```objectivec
/// Set person masking
/// @param style masking style
/// @param level masking strength, range 1–10; 5 is recommended
/// @param target masking area
[[MeetingKit sharedInstance] setVirtualBackgroundAnonymize:SEAAnonymizeStyleMosaic level:5 target:SEAAnonymizeTargetPerson];
```

| **Parameter** | **Values** | **Description** |
| --- | --- | --- |
| style | `SEAAnonymizeStyleMosaic` / `SEAAnonymizeStyleBlur` | Mosaic or Gaussian blur |
| level | 1–10 | Masking strength; higher means larger blocks or stronger blur. Below 3, the person may still be recognizable |
| target | `SEAAnonymizeTargetPerson` / `SEAAnonymizeTargetFrame` | Only the person (with a margin around the outline), or the whole frame |

To avoid exposing the person, masking mode follows these rules:

+ **The whole frame is masked until a person is recognized**: right after masking turns on, or when recognition stalls for about 1 second or more, the whole frame is masked. It goes back to masking only the person once recognition recovers.
+ **Frames that can't be processed are dropped**; the original video is never sent instead.
+ **If installation fails, the output is a black picture** until it's installed successfully, you switch to blur or a background image, or you turn the switch off.

<Warning>
**While it isn't installed or isn't turned on, the video is the original video.** When masking, wait until all the steps below succeed before you open the camera and publish:

```objectivec
/// If this returns NO, masking isn't in effect: don't open the camera
- (BOOL)enableAnonymize {
    SEAError error = [[MeetingKit sharedInstance] installVirtualBackground:nil];
    if (error != SEAErrorOK && error != SEAErrorVirtualBackgroundAlreadyInstalled) {
        return NO;
    }
    [[MeetingKit sharedInstance] setVirtualBackgroundAnonymize:SEAAnonymizeStyleMosaic level:5 target:SEAAnonymizeTargetPerson];
    return [[MeetingKit sharedInstance] enabledVirtualBackground:YES] == SEAErrorOK;
}
```

Turning the switch off or uninstalling goes back to the original video; `setVirtualBackgroundBlur:` and `setVirtualBackgroundImage:` turn masking off.
</Warning>

### License

Virtual background and person masking may require a purchased license. Contact SeaStart to get a license code, then pass it in as follows:

```objectivec
/// Set the license code, before or after installing; pass nil to clear it
[[MeetingKit sharedInstance] setVirtualBackgroundLicense:@"SKL1.xxxx"];

/// Query the license status; 0 means valid, 1 when not installed
NSInteger status = [[MeetingKit sharedInstance] virtualBackgroundLicenseStatus:@"vb"];   // or @"anon"
```

The SDK checks the code against the SRTC server address it's connected to. If you set it before joining, it's checked again automatically after you join.

### Consistency between local preview and the published stream

When virtual background is on, the local preview shows the processed video, which is the same data other members see; when it's off, the local preview goes back to the raw camera video. For full signatures and parameters, see [MeetingKit](/en/meeting/ios/api-reference/MeetingKit#virtual-background-apis).
