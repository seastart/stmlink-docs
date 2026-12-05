---
title: "Virtual background"
description: "Turn on virtual background (background blur / replacement) for the camera in a Web meeting: install @seastart/srtc-plugin-visionkit and hand it to the meeting layer with setVideoProcessor; it's attached when the camera opens and detached when it closes. Also covers the limits of the plugin's current trial build."
---

### Overview

The meeting layer sets a camera video processor through `setVideoProcessor`, available since `0.4.1`. The most common use is virtual background from the SRTC vision plugin `@seastart/srtc-plugin-visionkit`: background blur or replacement after person segmentation, using the same algorithm and model as the Android and iOS SDKs.

For plugin installation, static asset hosting, options, and runtime methods, see [Virtual background plugin](/en/rtc/web/advanced/virtual-background) in the SRTC docs; this page only covers how to connect it to the meeting layer. Web only; WeChat Mini Programs aren't supported.

<Warning>
The `@seastart/visionkit-web` package this plugin depends on is currently a **trial build**: it initializes only on `localhost` / `127.0.0.1`, the output picture carries a "SeaStart 试用版" (SeaStart trial) watermark, and it **expires on 2027-01-30**. Using it on a production domain without the watermark requires a formal license; contact SeaStart.
</Warning>

---

### Installation

```bash
npm install @seastart/smeeting-web-sdk@latest @seastart/srtc-plugin-visionkit --save
```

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
```

Turn off virtual background:

```typescript
await meeting.setVideoProcessor(undefined);
```

---

### Meeting-layer behavior

+ **The SDK remembers the setting**: the camera track in a meeting is created anew every time the camera opens, so the SDK keeps the processor and attaches it every time the camera opens, after capture and before preview and publishing (so no raw frame is shown first), and detaches it when the camera closes or you leave the meeting. The setting is kept after you leave, and it applies again when you open the camera in the next meeting.
+ **The same instance can be reused**: the processor is released when the camera closes and reinitialized when it opens again; parameters adjusted at runtime (such as the background) are kept by the processor itself, so you don't need a new instance each time. When the camera switches, it's rebuilt automatically with the new picture.
+ **A failed attach doesn't stop the camera from opening** (for example, if the model fails to load): the camera opens with the raw picture and the SDK only logs a warning to the console. Calling `setVideoProcessor` while the camera is already on throws directly on failure, so call it that way when you need to confirm the attach result.
+ **Camera only** (the picture opened by `requestOpenCamera`); the document camera and screen sharing aren't affected.
+ Pass an array to chain multiple processors in order; see [Audio and video processors](/en/rtc/web/advanced/audio-processor#chaining-multiple-processors) in the SRTC docs for the rules.
+ Requires SRTC Web `0.7.10` or later, which `0.4.1` already depends on.
