---
title: "iOS UI SDK integration"
description: "No longer maintained: meeting-iOS-demo, the iOS meeting sample source built on the Objective-C MeetingKit, has not been updated since 2026-12-19. This page only gives the minimum run instructions for existing projects; for new integrations use the SMeeting Swift SDK or server-side low-code integration."
---

<Warning>
**The iOS sample with UI is no longer maintained.** It is built on the Objective-C `MeetingKit`, which, as of 2026-12-19, gets no new features and no bug fixes. This page is for reference by existing projects only.
</Warning>

### What to use now

The only maintained meeting SDK for Apple platforms is the [SMeeting Swift SDK](/en/meeting/swift/integration) (Swift Package, supports both iOS and macOS). There is currently **no** public source with a ready-made UI for it, so you build the UI yourself:

| What you want | Where to look |
| --- | --- |
| Meeting features in an iOS / macOS app | [SMeeting Swift SDK quick start](/en/meeting/swift/quickstart) |
| Migrate from the Objective-C SDK | [Swift SDK integration](/en/meeting/swift/integration) (the two APIs differ; don't mix them or add both to the same project) |
| No UI work; your business system only opens the meeting page we've deployed | [Server-side low-code integration](/en/meeting/ui-sdk/server-integration) |

---

### Running it in existing projects

[meeting-iOS-demo](https://github.com/seastart/meeting-iOS-demo) is a meeting app written in Objective-C: login and sign-up, the home meeting list, join / instant / scheduled meetings, the waiting room, and the in-meeting UI (member management, chat, screen sharing, cloud recording, virtual background, and so on). The UI is available in Simplified Chinese, Traditional Chinese, and English.

| Login | Home | In-meeting |
| --- | --- | --- |
| ![Login](/zh/meeting/ui-sdk/images/575796_1736992186065-cd369eb8-8399-4824-8d33-a6a07704a6f1.png) | ![Home](/zh/meeting/ui-sdk/images/449513_1736934945587-e3c0abcb-b5b0-4368-b192-e920a572ee36.png) | ![In-meeting](/zh/meeting/ui-sdk/images/171180_1736993893112-9a82acbf-c8ce-4b46-86f6-622701c3f815.png) |

#### Requirements

+ Xcode, CocoaPods
+ iOS 16.0 or later (the minimum for `RTCEngineKit` 3.1.0 and later)
+ A deployed SMeeting service

#### Add the SDK

The sample's `MeetingExample.xcworkspace` references the `MeetingKit` source project in a sibling directory by default, and that source isn't public. For external use, install from the distribution repositories instead:

1. In the `meetingPods` section of the `Podfile`, enable `MeetingKit` with a version, and bump `RTCEngineKit` to the version it requires:

```ruby
def meetingPods
  pod 'RTCEngineKit', :git => "https://github.com/seastart/rtc-ios-cocoapods.git", :tag => '3.4.0'
  pod 'MeetingKit', :git => "https://github.com/seastart/meeting-ios-cocoapods.git", :tag => '2.8.0'
end
```

2. Run `pod install`
3. Open `MeetingExample.xcworkspace`, remove the missing `MeetingKit.xcodeproj` reference, and remove the direct references to `MeetingKit.framework` under "Frameworks" in both the `MeetingExample` and `MeetingBroadcastUpload` targets (CocoaPods links it instead)
4. In "Signing & Capabilities" of both targets, switch to your own Team and Bundle ID. The screen sharing extension requires both targets to use the same App Group; see [Screen recording](/en/meeting/ios/advanced/screen-recording)

For changes between versions, see the [iOS changelog](/en/meeting/ios/changelog).

#### Server address and accounts

By default the app connects to our demo environment. Enter `https://domain` or `https://IP:port` (without a path) under "Settings → Server" in the app, or change `FWSERVICEURI` in `MeetingExample/Common/Constants/FWConstants.m`.

Log in with a meeting service account: users in the contacts of the operations admin console, or users pushed by your backend through [batch user sync](/en/meeting/ui-sdk/server-integration#batch-sync-users) (to allow password login, also pass `password_hash` / `salt`).
