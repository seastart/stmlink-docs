---
title: "Virtual background and person masking"
description: "Turn on virtual background (blur / replacement) or person masking for the camera in a Web meeting: install @seastart/srtc-plugin-visionkit and hand it to the meeting layer with setVideoProcessor; it's attached when the camera opens. Also covers how the SDK avoids exposing the original video when masking fails or the camera switches."
---

### Overview

The meeting layer sets a camera video processor through `setVideoProcessor`, available since `0.4.1`. The most common use is virtual background and person masking from the SRTC vision plugin `@seastart/srtc-plugin-visionkit`: background blur, background replacement, or a mosaic over the person, based on person segmentation, using the same algorithm and model as the Android and iOS SDKs.

For plugin installation, static asset hosting, options, and runtime methods, see [Virtual background and person masking plugin](/en/rtc/web/advanced/virtual-background) in the SRTC docs; this page only covers how to connect it to the meeting layer. Web only; WeChat Mini Programs aren't supported.

<Warning>
Virtual background and person masking may require a purchased license; contact SeaStart. Pass the license code in the plugin's `license` option.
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

### The original video isn't exposed when masking fails

For masking styles, strength, and rules such as masking the whole frame until a person is recognized, see [Person masking](/en/rtc/web/advanced/virtual-background#person-masking) in the SRTC docs.

Starting with meeting SDK `0.5.0`, once a video processor is set, the camera is published only if the processor is attached:

+ **The attach fails when the camera opens** (for example, if the model fails to load): `requestOpenCamera` throws and the camera doesn't open.
+ **Setting or replacing the processor while the camera is on**: only black frames are sent while it attaches, then the processed video takes over. If it fails, the camera closes and the call throws (since `0.6.2`).
+ **Switching cameras, or falling back to the default device after a device is unplugged**: only black frames are sent during the switch, and the masked video resumes automatically once the processor is ready on the new device; the remote side no longer sees the camera turn off and on again (since `0.6.2`). If the rebuild fails, the camera closes (the camera-closed event fires as usual), then the room event `TRACK_PROCESSOR_ERROR` fires with `device_closed` set to `true`. See [Events](/en/meeting/web/events).

So just set the processor first, then open the camera. You only need to handle the error:

```typescript
await meeting.setVideoProcessor(vk);            // vk's background is already set to anonymize
try {
  await meeting.requestOpenCamera(container);
} catch (e) {
  // Masking isn't attached and the camera didn't open; ask the user to try again
}
```

<Warning>
Don't pass `fallbackToRaw` for masking.

`0.6.1` and earlier: if the camera is already on with the original video, a failure in the first `setVideoProcessor` call only throws, and the camera keeps publishing the original video; `0.4.1` sends the original video when the attach fails and while cameras switch. Upgrade to `0.6.2` if you use masking.
</Warning>

---

### Meeting-layer behavior

+ **The SDK remembers the setting**: the camera track in a meeting is created anew every time the camera opens, so the SDK keeps the processor and attaches it every time the camera opens, after capture and before preview and publishing, and detaches it when the camera closes or you leave the meeting. The setting is kept after you leave, and it applies again when you open the camera in the next meeting.
+ **The same instance can be reused**: the processor is released when the camera closes and reinitialized when it opens again; parameters adjusted at runtime (such as the background) are kept by the processor itself, so you don't need a new instance each time. When the camera switches, it's rebuilt automatically with the new picture.
+ **If you only use virtual background and don't want a failed attach to block the camera**: pass `setVideoProcessor(vk, { fallbackToRaw: true })` (since `0.5.0`). If the attach fails when the camera opens, the camera still opens with the original video and a warning is logged to the console; if the rebuild fails after you switch cameras, the SDK detaches the processor, sends the original video instead, and fires the room event `TRACK_PROCESSOR_ERROR` (with `fallback_to_raw` set to `true`, since `0.6.2`). Don't use this option for person masking.
+ **Camera only** (the picture opened by `requestOpenCamera`); the document camera and screen sharing aren't affected.
+ Pass an array to chain multiple processors in order; see [Audio and video processors](/en/rtc/web/advanced/audio-processor#chaining-multiple-processors) in the SRTC docs for the rules.
+ Plugin `0.2.0` requires SRTC Web `0.7.11` or later, which meeting SDK `0.5.0` already depends on.
