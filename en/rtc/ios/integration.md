---
title: "Integration"
description: "Add the Objective-C SRTC SDK (RTCEngineKit) to an iOS app: system requirements (iOS 16.0 since 3.1.0, no simulator, Bitcode off), manual framework integration with required system libraries and onnxruntime, or CocoaPods. Read before the iOS quickstart."
---

<Warning>
**This SDK is no longer maintained.** As of 2026-12-19, the Objective-C `RTCEngineKit` receives no new features or fixes, and this page is kept for existing projects only. For new and existing projects, migrate to the [SRTC Swift SDK](/en/rtc/swift/integration) (supports both iOS and macOS).
</Warning>
[RTCEngineKit](https://github.com/seastart/RTCEngineKit) offers two integration methods: you can integrate the SDK automatically with CocoaPods, or download the SDK manually and add it to your project.

+ Language: Objective-C
+ Build environment: Xcode 14.0 or later
+ Supported OS: iOS 16.0 or later (since `3.1.0`; previously iOS 10.0)
+ The SDK doesn't support building for the simulator
+ Set Enable Bitcode to NO

<Warning>
Starting with `3.1.0`, the SDK includes virtual background, and the minimum system requirement was raised from iOS 10.0 to **iOS 16.0**. Both `IPHONEOS_DEPLOYMENT_TARGET` in your project and `platform :ios` in your `Podfile` must be 16.0 or later; otherwise the dependency can't be resolved.
</Warning>

<Note>
**There are two SRTC SDKs for Apple platforms—confirm which one you need first.** This page covers the Objective-C `RTCEngineKit`; there is also a native Swift SDK (`import SRTC`, distributed as a Swift Package, supporting both iOS and macOS)—see [Swift SDK](/en/rtc/swift/integration).

**For new projects, we recommend the Swift SDK.** The two APIs can't be mixed, and don't include both in the same project.
</Note>

## Manual integration (not recommended)


+ Get the version of [RTCEngineKit](https://github.com/seastart/RTCEngineKit) you need, then import the resulting `RTCEngineKit.framework` into your project.
+ Add the system libraries that `RTCEngineKit` depends on

```objectivec
VideoToolbox.framework
AudioToolbox.framework
AVFoundation.framework
CoreFoundation.framework
CoreMedia.framework
CoreVideo.framework
Foundation.framework
QuartzCore.framework
Metal.framework
CoreML.framework
MetalPerformanceShaders.framework
Security.framework
OpenGLES.framework
Accelerate.framework
CoreGraphics.framework
SystemConfiguration.framework
ReplayKit.framework
libc++.tbd
libiconv.tbd
libz.tbd
```

+ Also add `onnxruntime.xcframework` (`1.24.x`). The inference engine for virtual background isn't bundled in `RTCEngineKit.framework`; the SDK keeps only its undefined symbols, which your app resolves at link time. Without this library, linking fails with undefined symbols such as `_OrtGetApiBase`. You can download [onnxruntime-c 1.24.3](https://repo.open.seastart.cn/repository/vcs-releases/onnxruntime-c-1.24.3.zip) and extract `onnxruntime.xcframework` from it, or use the CocoaPods integration below, which brings it in automatically.

+ Add `#import <RTCEngineKit/RTCEngineKit.h>` wherever you use `RTCEngineKit`

## Automatic integration (recommended)


Add `RTCEngineKit` to your `Podfile`

```objectivec
pod 'RTCEngineKit', :git => "https://github.com/seastart/rtc-ios-cocoapods.git", :tag => '3.4.0'
pod 'onnxruntime-c', :podspec => "https://repo.open.seastart.cn/repository/vcs-releases/onnxruntime-c-1.24.3.podspec.json"
pod 'AFNetworking', :git => "https://github.com/seastart/afnetworking-ios-cocoapods.git"
```

> `onnxruntime-c` is a dependency of `RTCEngineKit`. Its official download address is currently unreachable, so the example downloads it from the SeaStart artifact repository instead; the content is the same as the official 1.24.3. Without this line, `pod install` fails when it downloads this dependency.

> The SDK depends on AFNetworking, whose official version 4.0.1 doesn't compile with recent Xcode versions (such as 26.6), so the example also specifies an AFNetworking source that does.

> The official CocoaPods repository (Trunk) became read-only on 2026-12-02. RTCEngineKit 3.4.0 and later are published only to the distribution repository above, and `pod 'RTCEngineKit'` installs at most 3.3.0.

Install

```objectivec
pod install
```

If the library can't be found, try updating the local spec repo at the same time

```objectivec
pod install --repo-update
```

If you can't install the latest SDK version, run the following command to update your local CocoaPods repo list

```objectivec
pod repo update
```

