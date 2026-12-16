---
title: "Virtual background and person masking"
description: "Turn on virtual background (blur / replacement) or person masking for the camera in a Web meeting: install @seastart/srtc-plugin-visionkit and hand it to the meeting layer with setVideoProcessor; it's attached when the camera opens. Also covers how to confirm masking is in effect before publishing."
---

### Overview

The meeting layer sets a camera video processor through `setVideoProcessor`, available since `0.4.1`. The most common use is virtual background and person masking from the SRTC vision plugin `@seastart/srtc-plugin-visionkit`: background blur, background replacement, or a mosaic over the person, based on person segmentation, using the same algorithm and model as the Android and iOS SDKs.

For plugin installation, static asset hosting, options, and runtime methods, see [Virtual background and person masking plugin](/en/rtc/web/advanced/virtual-background) in the SRTC docs; this page only covers how to connect it to the meeting layer. Web only; WeChat Mini Programs aren't supported.

<Warning>
Virtual background and person masking are paid features and need a license code, passed in the plugin's `license` option. Without one they still work, but the watermark "SeaStart 未授权" (*SeaStart unlicensed*) appears in the lower-right corner of the video; see [Feature license](/en/rtc/feature-license).
</Warning>

---

### Installation

```bash
npm install @seastart/smeeting-web-sdk@latest @seastart/srtc-web-sdk@latest @seastart/srtc-plugin-visionkit@latest --save
```

Plugin `0.2.0` requires SRTC Web `0.7.11` or later. When you upgrade an existing project, check that `@seastart/srtc-web-sdk` is updated in your lock file.

At runtime the plugin loads the person segmentation model and the inference runtime files, so first put them on your site as described in [Host static assets](/en/rtc/web/advanced/virtual-background#host-static-assets).

---

### Usage

```typescript
import { SMeeting } from "@seastart/smeeting-web-sdk";
import { VisionKitProcessor } from "@seastart/srtc-plugin-visionkit";

const vk = new VisionKitProcessor({
  model: "/visionkit/selfie_segmenter_fixed.onnx",                  // the model hosted in the previous step
  ort: { wasmPaths: new URL("/visionkit/ort/", location.href).href }, // must be an absolute URL
  background: { type: "blur", level: 5 },
  license: "SKL1.xxxx",
});

// Can be called before or after entering a meeting; takes effect immediately if the camera is already on
await meeting.setVideoProcessor(vk);

// From now on, virtual background is attached automatically every time the camera opens; nothing else to do
await meeting.requestOpenCamera(container);
```

To switch effects at runtime, call the plugin directly; no need to set it again:

```typescript
await vk.setBackground({ type: "image", source: "/bg.jpg" }); // background replacement
await vk.setBackground({ type: "blur", level: 8 });           // background blur, level 1–10
await vk.setBackground({ type: "anonymize" });                // person masking
```

Turn off virtual background:

```typescript
await meeting.setVideoProcessor(undefined);
```

---

### Confirm masking is in effect before publishing

For masking styles, strength, and rules such as masking the whole frame until a person is recognized, see [Person masking](/en/rtc/web/advanced/virtual-background#person-masking) in the SRTC docs.

When you open the camera directly, a failed attach **doesn't stop it from opening**: the **original video** is published, and the SDK only logs a warning to the console. If the person must not be exposed, open the camera in this order every time: preview only, attach masking, then publish:

```typescript
async function openCameraWithAnonymize(container: HTMLElement, deviceId?: string) {
  // 1. Capture and preview locally, don't publish
  await meeting.requestOpenCamera(container, deviceId, undefined, false, undefined, false);
  try {
    // 2. With the camera already on, a failed attach throws (vk's background is already set to anonymize)
    await meeting.setVideoProcessor(vk);
  } catch (e) {
    await meeting.closeCamera();   // not attached: don't publish
    throw e;
  }
  // 3. Publish the same track; it isn't captured again
  await meeting.requestOpenCamera(container);
}
```

<Warning>
When you switch cameras, the SDK rebuilds the processor in the background, and the original video is sent until that finishes or if it fails. When masking, don't call `switchCamera` directly. Call `closeCamera()` first, then open the new device with the function above.
</Warning>

---

### Meeting-layer behavior

+ **The SDK remembers the setting**: the camera track in a meeting is created anew every time the camera opens, so the SDK keeps the processor and attaches it every time the camera opens, after capture and before preview and publishing, and detaches it when the camera closes or you leave the meeting. The setting is kept after you leave, and it applies again when you open the camera in the next meeting.
+ **The same instance can be reused**: the processor is released when the camera closes and reinitialized when it opens again; parameters adjusted at runtime (such as the background) are kept by the processor itself, so you don't need a new instance each time. When the camera switches, it's rebuilt automatically with the new picture.
+ **A failed attach doesn't stop the camera from opening** (for example, if the model fails to load): the camera opens with the raw picture and the SDK only logs a warning to the console. Calling `setVideoProcessor` while the camera is already on throws directly on failure, so call it that way when you need to confirm the attach result. For person masking, open the camera in the order shown in [the previous section](#confirm-masking-is-in-effect-before-publishing).
+ **Camera only** (the picture opened by `requestOpenCamera`); the document camera and screen sharing aren't affected.
+ Pass an array to chain multiple processors in order; see [Audio and video processors](/en/rtc/web/advanced/audio-processor#chaining-multiple-processors) in the SRTC docs for the rules.
+ Meeting SDK `0.4.1` works with plugin `0.2.0`; you don't need a newer version, only SRTC Web `0.7.11` or later.
