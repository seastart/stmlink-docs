---
title: "Integration"
description: "Add the SRTC Swift SDK to an iOS or macOS app: system requirements (iOS 16 / macOS 12.3 since 1.7.0), Swift Package Manager setup in Package.swift or Xcode, when to use SRTCBroadcastKit, SRTCDeepFilterNet, and SRTCVisionKit, camera and microphone permissions, and a minimal integration checklist. Read before the Swift quickstart."
---

The SRTC Swift SDK is a native audio and video SDK distributed as a `Swift Package`, with the public module name `SRTC`. It currently supports:

+ iOS 16.0 and later
+ macOS 12.3 and later (since `1.7.0`)
+ Xcode 15 and later
+ Swift 5.9 and later

<Warning>
**Starting with `1.11.0`, virtual background is split out into the optional `SRTCVisionKit` plugin, and the virtual background APIs on `SRTCEngine` have been removed.** Projects that use virtual background need to migrate after upgrading; see [Virtual background](/en/rtc/swift/advanced/virtual-background#migrating-from-1-10-x). The plugin is available on both iOS and macOS (`1.7.0` – `1.10.x` had no virtual background on macOS).

macOS 12.3 is where ScreenCaptureKit, used for screen sharing, begins. Projects below these minimums get a dependency resolution failure, not a compile error. Versions `1.4.0` – `1.6.0` require iOS 16 / macOS 14; projects that still need to support iOS 13 / macOS 10.15 should stay on `1.3.3`.
</Warning>

<Note>
**Use the Swift SDK in this section for Apple platforms.** This section covers the native Swift SDK (`import SRTC`, distributed as a Swift Package, supporting both iOS and macOS). The other SDK, the Objective-C `RTCEngineKit` (distributed via CocoaPods, iOS only), has been no longer maintained since 2026-12-19; its docs at [iOS SDK](/en/rtc/ios/integration) are kept for existing projects only.

**For new projects, we recommend the Swift SDK described here.** The two APIs can't be mixed, and don't include both in the same project.
</Note>

---

### Integrate with Swift Package Manager

The SDK is distributed as a prebuilt XCFramework containing slices for three platforms: iOS devices, the iOS Simulator, and macOS.

#### Declare it in Package.swift

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/seastart/srtc-swift-sdk.git", from: "1.19.0")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "SRTC", package: "srtc-swift-sdk")
        ]
    )
]
```

#### Add it in Xcode

If you use an Xcode project instead of a pure SPM project:

+ Open `File > Add Package Dependencies...`
+ Enter `https://github.com/seastart/srtc-swift-sdk.git`
+ Select `SRTC` for your target

#### SRTCBroadcastKit (only for full-screen screen sharing on iOS)

The same package also contains an `SRTCBroadcastKit` product. It is used only by the Broadcast Upload Extension for iOS screen sharing;
regular integrations don't need it. For integration steps, see [Screen sharing](/en/rtc/swift/advanced/screen-sharing).

#### SRTCDeepFilterNet (only for AI noise suppression)

Starting with `1.8.0`, the package also contains an optional `SRTCDeepFilterNet` product that provides AI noise suppression; add it to your app target. For usage, see [AI noise suppression](/en/rtc/swift/advanced/deepfilternet).

#### SRTCVoiceChanger (only for the voice changer)

Starting with `1.15.0`, the package also contains an optional `SRTCVoiceChanger` product that provides the voice changer, available on both iOS and macOS; add it to your app target. For usage, see [Voice changer](/en/rtc/swift/advanced/voice-changer). It may require a purchased license; contact SeaStart.

#### SRTCVisionKit (only for virtual background and person masking)

Starting with `1.11.0`, the package also contains an optional `SRTCVisionKit` product that provides virtual background (person segmentation + background blur / replacement) and person masking (since `1.15.0`), available on both iOS and macOS; add it to your app target. For usage, see [Virtual background and person masking](/en/rtc/swift/advanced/virtual-background). Since `1.15.0` it may require a purchased license; contact SeaStart.

<Warning>
Add `SRTCBroadcastKit` only to the extension target—**don't** add it to the app target; the extension target also must **not**
depend on `SRTC`. The extension process has a 50 MB memory limit, and linking WebRTC gets it killed by the system; meanwhile, `SRTC` on the app side already
contains the same code, and linking it twice puts two copies of the same types in one process.
</Warning>

---

### Import the SDK

```swift
import SRTC
```

The underlying WebRTC and signaling components are resolved automatically by Swift Package Manager; you don't need to add another layer manually.

---

### Configure permissions

#### iOS

Add the following to `Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required for video calls</string>
<key>NSMicrophoneUsageDescription</key>
<string>Microphone access is required for voice calls</string>
```

#### macOS

The app's `Info.plist` also needs:

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required for video calls</string>
<key>NSMicrophoneUsageDescription</key>
<string>Microphone access is required for voice calls</string>
```

If you use screen sharing, also note:

+ macOS screen sharing is based on `ScreenCaptureKit`
+ Sharing a window or display requires the user to grant permission in a system prompt
+ Capturing system audio requires newer system capabilities—see [Screen sharing](/en/rtc/swift/advanced/screen-sharing)

---

### Minimal integration checklist

+ `SRTC` has been added to your target's dependencies
+ Camera / microphone permission strings are configured
+ Your backend can already issue the token needed to join a channel
+ Your UI has a local preview area and a remote video area ready

After completing the steps above, continue with [Quickstart](/en/rtc/swift/quickstart).
