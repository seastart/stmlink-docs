---
title: "Feature license (virtual background, person masking, voice changer)"
sidebarTitle: "Feature license"
description: "License codes (SKL1.) for the paid features virtual background, person masking, and voice changer: what a code binds to, how to set it, the watermark and tone when unlicensed, status codes 0-6, and the free-upgrade cutoff date. Read it when you see the watermark or before upgrading."
---

### Which features need a license

Virtual background, person masking, and voice changer are three separate paid features. Each is one capability in the license code, and you can buy any combination:

| Feature | Capability name | Platforms |
| --- | --- | --- |
| Virtual background (background blur / replacement) | `vb` | [Web](/en/rtc/web/advanced/virtual-background), [Android](/en/rtc/android/advanced/virtual-background), [Swift](/en/rtc/swift/advanced/virtual-background), [iOS (Objective-C)](/en/rtc/ios/advanced/virtual-background) |
| Person masking | `anon` | Same as above; it's in the same plugin as virtual background |
| Voice changer | `voice` | [Web](/en/rtc/web/advanced/voice-changer), [Android](/en/rtc/android/advanced/voice-changer), [Swift](/en/rtc/swift/advanced/voice-changer) |

AI noise suppression and other features **don't need** a license code. The SMeeting conferencing SDKs use the same plugins, and the same rules apply.

---

### Get a license code

A license code is a string that starts with `SKL1.`. Contact SeaStart to get one, and tell us what to bind it to:

| Binding | Applies to |
| --- | --- |
| SRTC server address | All platforms; matches every client that uses the same deployment |
| Web domain | Web |
| App package name, optionally limited to a signing certificate | Android |
| Bundle ID | iOS, macOS |
| Program file name (exe) | Windows desktop programs |

One code can carry several bindings, and **matching any one of them is enough**. Binding to the SRTC server address is usually the simplest: one code works on every platform.

---

### Set the license code

Pass it when you create the plugin:

<CodeGroup>

```typescript Web
const vk = new VisionKitProcessor({ /* other options */ license: "SKL1.xxxx" });  // virtual background, person masking
const vc = new VoiceChangerProcessor({ license: "SKL1.xxxx" });                   // voice changer
```

```kotlin Android
val vb = VirtualBackgroundProcessor(license = "SKL1.xxxx")   // virtual background, person masking
val vc = VoiceChangerProcessor(license = "SKL1.xxxx")        // voice changer
```

```swift Swift
SRTCVirtualBackground.shared.setLicense("SKL1.xxxx")         // virtual background, person masking
let vc = VoiceChangerProcessor(license: "SKL1.xxxx")         // voice changer
```

```objectivec Objective-C
// Virtual background, person masking; in the meeting layer, use the same method on [MeetingKit sharedInstance]
[[RTCEngineKit sharedEngine] setVirtualBackgroundLicense:@"SKL1.xxxx"];
```

</CodeGroup>

+ **Codes are checked offline, with no network request**, so they work on intranets and in private deployments.
+ The plugin gets the SRTC server address from the SDK automatically; you don't pass it. Before you join, there's no server address yet, so a code bound only to a server address shows as "binding mismatch". **It's checked again automatically after you join**; you don't need to reattach anything.
+ When you debug a web page on `localhost` / `127.0.0.1`, bindings aren't checked, as long as the code itself is valid.

---

### What happens without a license

If no license code is set or the code isn't valid, **the feature still works**. It doesn't report an error or interrupt the call; it only adds a notice:

| Feature | What you see or hear |
| --- | --- |
| Virtual background, person masking | The watermark "SeaStart 未授权" (*SeaStart unlicensed*) in the lower-right corner of the video, in the preview, on the remote side, and in recordings |
| Voice changer | A short tone mixed into the output every 30 seconds |

The license doesn't affect how well masking or the voice changer hides the person: original video or original voice is never exposed because a license is missing. Turning the feature off also removes the watermark or tone.

---

### Status codes

Every plugin has a method to query the status, and they all return the same values:

| Value | Meaning | What to do |
| --- | --- | --- |
| `0` | Valid | — |
| `1` | No license code set | Pass a license code. Also returned before the plugin starts processing |
| `2` | Invalid format or signature | Check that the code was copied in full, without extra spaces or line breaks |
| `3` | Binding mismatch | Check the server address, domain, package name, or Bundle ID. It's normal to see this before joining; query again after you join |
| `4` | Demo license expired | Contact SeaStart for a full license |
| `5` | The plugin version was released after the license's free-upgrade cutoff date | Renew, or keep using a version released before the cutoff date |
| `6` | The code is valid but doesn't include this feature | Contact SeaStart to add the capability |

| Platform | Virtual background / person masking | Voice changer |
| --- | --- | --- |
| Web | `vk.licenseStatus("vb")`, `vk.licenseStatus("anon")` | `vc.licenseStatus` |
| Android | `vb.licenseStatus("vb")`, `vb.licenseStatus("anon")` | `vc.licenseStatus` |
| Swift | `SRTCVirtualBackground.shared.licenseStatus("vb")` and so on | `vc.licenseStatus` (an enum; its `rawValue` is the value above) |
| Objective-C | `virtualBackgroundLicenseStatus:@"vb"` and so on | — |

We recommend querying once after you join and turn the feature on, and logging any result other than `0`.

---

### Validity and upgrades

+ **A full license never expires.** It includes a **free-upgrade cutoff date**: you can keep using any plugin version released before that date. Newer versions need a renewal; older versions aren't affected.
+ **A demo license** has an expiration time, after which it's treated as unlicensed.
