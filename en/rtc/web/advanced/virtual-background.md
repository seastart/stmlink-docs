---
title: "Virtual background and person masking plugin"
description: "Turn on virtual background (blur / replacement) or person masking for the camera with @seastart/srtc-plugin-visionkit: installation, hosting the model and onnxruntime assets, setProcessor, license codes, low-end device settings, and publishing only after masking is confirmed."
---

### Overview

`@seastart/srtc-plugin-visionkit` is the SRTC vision plugin. It provides **virtual background** and **person masking**: person segmentation on the camera picture (onnxruntime-web inference), then WebGL2 compositing for background blur, background replacement, or person masking. It implements the SDK's `VideoTrackProcessor` interface, takes effect once attached to the camera track, and uses the same algorithm and model as the Android and iOS SDKs.

The SDK itself doesn't depend on this plugin, so apps that don't use these features don't bundle anything extra. Plugin `0.2.0` requires `@seastart/srtc-web-sdk` `0.7.11` or later.

<Warning>
Virtual background and person masking may require a purchased license; contact SeaStart. For how to set it, see [License](#license).
</Warning>

---

### Installation

```bash
npm i @seastart/srtc-web-sdk @seastart/srtc-plugin-visionkit
```

The algorithm package `@seastart/visionkit-web` and the inference runtime `onnxruntime-web` are installed automatically as dependencies.

---

### Host static assets

At runtime the plugin loads two kinds of static assets, which you need to copy to your site:

| Asset | Source | Description |
| --- | --- | --- |
| `selfie_segmenter_fixed.onnx` | `node_modules/@seastart/visionkit-web/dist/` | Person segmentation model; pass its URL in the `model` option |
| `*.wasm` / `*.mjs` | `node_modules/onnxruntime-web/dist/` | Inference runtime; point the `ort.wasmPaths` option at its directory |

```bash
mkdir -p public/visionkit/ort
cp node_modules/@seastart/visionkit-web/dist/selfie_segmenter_fixed.onnx public/visionkit/
cp node_modules/onnxruntime-web/dist/*.wasm node_modules/onnxruntime-web/dist/*.mjs public/visionkit/ort/
```

<Warning>
`ort.wasmPaths` must be an **absolute URL resolved against the page**, such as `new URL("/visionkit/ort/", location.href).href`. A relative path is resolved against the bundled SDK script's URL and always ends in a 404.
</Warning>

Old Chromium cores below version 100 (such as the built-in browser of some UnionTech UOS versions) need an older runtime deployed in addition. Use `VisionKitProcessor.isLegacyEngineNeeded()` to check; for how to deploy it, see the README inside the `@seastart/visionkit-web` package.

---

### Usage

```typescript
import { SRTC } from "@seastart/srtc-web-sdk";
import { VisionKitProcessor } from "@seastart/srtc-plugin-visionkit";

const srtc = new SRTC();

// 1. Create and capture the camera
const camera = srtc.createLocalCameraTrack();
await camera.startCapture();

// 2. Create the processor (one is enough; the SDK rebuilds it automatically when capture restarts or the camera switches)
const vk = new VisionKitProcessor({
  model: "/visionkit/selfie_segmenter_fixed.onnx",
  ort: { wasmPaths: new URL("/visionkit/ort/", location.href).href },
  background: { type: "blur", level: 5 },
  license: "SKL1.xxxx",
});

// 3. Attach it to the camera track: the first attach loads the model, taking about 1 second
await camera.setProcessor(vk);
camera.addPlayView(previewEl);          // both the preview and the published stream show the processed picture

// 4. Publish
await srtc.publishLocalTrack(camera);
```

Switch effects at runtime without reattaching:

```typescript
await vk.setBackground({ type: "image", source: "/bg.jpg" }); // background replacement
await vk.setBackground({ type: "blur", level: 8 });           // background blur, level 1–10
await vk.setBackground({ type: "anonymize" });                // person masking
await vk.setBackground({ type: "none" });                     // passthrough (no processing)
```

Turn off virtual background and restore the raw camera picture (seamless to the remote side if already published):

```typescript
await camera.removeProcessor();
```

---

### Person masking

Covers the person in the video with a mosaic or Gaussian blur and keeps the background clear, for example in anonymous reviews or to protect the identity of the person on camera. Available since plugin `0.2.0`:

```typescript
await vk.setBackground({
  type: "anonymize",
  style: "mosaic",
  level: 5,
  target: "person",
});
```

| Field | Values | Default | Description |
| --- | --- | --- | --- |
| `style` | `"mosaic"` / `"blur"` | `"mosaic"` | Mosaic or Gaussian blur |
| `level` | 1–10 | `5` | Masking strength; higher means larger blocks or stronger blur. Below 3, the person may still be recognizable |
| `target` | `"person"` / `"frame"` | `"person"` | Only the person (with a margin around the outline), or the whole frame |

The preview, the remote side, and recordings all show the masked video. To avoid exposing the person, masking mode follows these rules:

+ **The whole frame is masked until a person is recognized**: right after masking turns on, or when recognition stalls for about 1 second or more, the whole frame is masked. It goes back to masking only the person once recognition recovers.
+ **Even if attaching fails, the original video isn't sent** (requires SDK `0.7.13` or later): black frames are sent while `setProcessor` initializes; on failure (the model fails to load, the browser doesn't support WebGL2, and so on) it throws, and the processor stays attached, still sending black frames. Don't publish in that case, or stop capture; `removeProcessor()` goes back to the original video.

```typescript
await camera.startCapture();
try {
  await camera.setProcessor(vk);            // vk's background is already set to anonymize
  await srtc.publishLocalTrack(camera);     // publish only after masking is confirmed
} catch (e) {
  camera.stopCapture();                     // failed: don't publish; prompt the user to retry
  throw e;
}
```

+ **Switching cameras or unplugging a device doesn't leak the original video** (requires SDK `0.7.13` or later): with a processor attached, when you switch cameras or front/rear cameras, or the default device is restored automatically after a device is unplugged, the SDK rebuilds the processor for the new picture and sends black frames in the meantime, then switches to the masked video once it's ready. A published track doesn't need to be unpublished first. If the rebuild fails, black frames continue and the channel event `TRACK_PROCESSOR_ERROR` is emitted (data is `{ track, error }`); your app can notify the user, turn off the camera, or call `setProcessor` again:

```typescript
srtc.on(ChannelEventType.TRACK_PROCESSOR_ERROR, (evt) => {
  if (evt.data.track === camera) {
    // The track is still sending black frames and never exposes the original video; turn off the camera or retry as your app requires
  }
});
await camera.changeDeviceId(deviceId);      // can switch directly even when published
```

<Warning>
SDK `0.7.12` and earlier: if attaching fails, the track carries the original video, and when you switch cameras or restart capture it also carries the original video until the rebuild finishes, so masking requires unpublishing before switching. For masking, upgrade to `0.7.13`.

`setBackground({ type: "none" })` and `removeProcessor()` go back to the original video. If the track is published, the remote side sees it immediately.
</Warning>

---

### Receiver-side masking

Masking can also run on a **remote video track**, so each receiver decides on its own device what it sees (since v0.7.12; the same plugin works unchanged). A typical case is remote bid evaluation: the expert sends original video, bidders see masked video, and supervisors see the original. Attach it before subscribing so the masked video shows from the first frame:

```typescript
const remote = channel.getRemoteTrack(expertUid, trackId);  // available before subscribing
const vk = new VisionKitProcessor({
  model: "/visionkit/selfie_segmenter_fixed.onnx",
  ort: { wasmPaths: new URL("/visionkit/ort/", location.href).href },
  background: { type: "anonymize", style: "blur", target: "person", level: 5 },
  license: "SKL1.xxxx",
});
await remote.setProcessor(vk);                               // before subscribing this only records the processor; it initializes once video arrives
await channel.subscribeRemoteVideoTrack(expertUid, trackId);
remote.addPlayView(el);                                      // rendering, picture-in-picture, and local recording all get masked video

await remote.removeProcessor();                              // only an explicit removal restores the original video
```

+ **The original video is never exposed**: until masked video is ready, and whenever initialization fails or processing fails while running, black frames are shown. If `setProcessor` fails to initialize it throws; if rebuilding fails after resubscribing or reconnecting, or processing fails while running, the channel event `TRACK_PROCESSOR_ERROR` is fired with data `{ track, error }`
+ Resubscribing and reconnecting rebuild the processor on the new track automatically; unsubscribing or leaving releases resources while the processor stays attached
+ It only changes what this device sees: the server, cloud recording, and other members still get the original video
+ When the remote user republishes the camera, a new track object is created (`USER_TRACK_ADD`) and you need to attach the processor again
+ Each remote video runs its own person segmentation, so the compute cost grows with the number of streams; limit how many streams you mask at once on low-end computers

---

### License

Virtual background and person masking may require a purchased license. Contact SeaStart to get a license code, then pass it in as follows:

```typescript
const vk = new VisionKitProcessor({ /* ... */ license: "SKL1.xxxx" });

vk.setLicense("SKL1.yyyy");     // you can also set or replace it at runtime
vk.licenseStatus("vb");         // 0 means valid; for any other value, contact SeaStart
vk.licenseStatus("anon");
```

The plugin checks the code against the SRTC server address the SDK is connected to. If you attach it before joining, it's checked again automatically after you join.

Upgrading from `0.1.x`: `0.1.x` was a trial that only worked on `localhost`; `0.2.0` and later work on production domains. Without a license code the video carries a watermark, so contact SeaStart for a code before you go live.

---

### Lifecycle

+ **It follows capture**: when capture stops (including the automatic stop when you leave the channel) or the camera switches, the SDK releases the processor's internal inference engine but keeps it attached; on the next `startCapture` it reinitializes with the new picture. It uses no compute while the camera is off, and you don't need to call `setProcessor` again. Requires `@seastart/srtc-web-sdk` `0.7.10` or later.
+ **Settings are kept**: parameters adjusted at runtime (`setBackground` and so on) are stored on the processor and restored automatically after the engine is rebuilt, so the same instance can be reused.
+ You can attach or detach on a track that's already published; the SDK switches without renegotiation, invisible to the remote side.

---

### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `string \| ArrayBuffer` | Required | URL or bytes of the person segmentation model |
| `ort.wasmPaths` | `string` | — | Directory of the inference runtime; must be an absolute URL |
| `background` | `BackgroundConfig` | `{ type: "none" }` | Initial effect: `none` / `blur` (`level` 1–10) / `image` (`source`) / `anonymize` (see [Person masking](#person-masking)) |
| `license` | `string` | — | License code; see [License](#license) |
| `outputFrameRate` | `number` | `30` | Output frame rate cap; `15` is recommended on low-end devices |
| `inferenceIntervalMs` | `number` | `0` | Minimum interval between two inferences (milliseconds); can be set to `66` on low-end devices |
| `maskSync` | `boolean` | `false` | Mask sync: removes motion trails, at the cost of the frame rate dropping to the mask frame rate |
| `onEvent` | `(code, message) => void` | — | Compatibility events (runtime fallback, self-recovery, and so on); we recommend routing them to your app logs |

---

### Runtime methods

| Method / property | Description |
| --- | --- |
| `setBackground(bg)` | Switches the effect; returns a `Promise` |
| `setLicense(license)` | Sets or replaces the license code |
| `licenseStatus(feature)` | License status; `feature` is `"vb"` or `"anon"`. Returns `1` when not capturing |
| `setOutputFrameRate(fps)` | Output frame rate cap |
| `setInferenceIntervalMs(ms)` | Minimum interval between two inferences |
| `setMaskSync(on)` | Mask sync |
| `setMaskEdge(lo, hi)` | Mask edge thresholds (0–1): lower keeps more of the person, higher gives cleaner edges |
| `setTemporalAlpha(alpha)` | Temporal smoothing coefficient (0–1); higher is steadier but trails more |
| `setMaskRefine(opt)` | Mask post-processing parameters (denoising, hole filling, feathering) |
| `stats` | Runtime statistics such as inference time and render frame rate; `undefined` when not capturing |
| `engineInfo` | Information about the engine actually in use (whether the older runtime is used, number of inference threads, and so on); `undefined` when not capturing |
| `VisionKitProcessor.isLegacyEngineNeeded()` | Static method: whether the current browser core needs the older runtime |

---

### Notes

- Video tracks only, usually the camera track; it can also be attached to a screen sharing or custom video track.
- Must run over HTTPS (or on localhost), and the browser must support WebGL2.
- On low-end devices, test with the default settings first; if the frame rate isn't enough, lower `outputFrameRate` and raise `inferenceIntervalMs`.
- It can be chained with other video processors; see [Audio and video processors](/en/rtc/web/advanced/audio-processor#chaining-multiple-processors).
- When using it with the meeting layer (SMeeting Web SDK), you don't touch the camera track directly; see [Virtual background and person masking](/en/meeting/web/advanced/virtual-background) for SMeeting.
