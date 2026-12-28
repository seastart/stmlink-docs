---
title: "AI noise suppression plugin (DeepFilterNet)"
description: "Enable AI noise suppression with adjustable strength on a microphone track with @seastart/srtc-plugin-deepfilternet: install, self-host the wasm and model, attach with setProcessor, adjust suppressionLevel or bypass at runtime, and trade-offs vs. the RNNoise plugin."
---

### Overview

`@seastart/srtc-plugin-deepfilternet` is the AI noise suppression plugin for Web (AudioWorklet + WebAssembly). Since `0.2.0` it uses the [DPDFNet](https://github.com/ceva-ip/DPDFNet) model, which keeps voices more complete and removes noise more cleanly; the package name, class name, and API keep the DeepFilterNet name, so you don't need to change code. It implements the SDK's [`TrackProcessor`](/en/rtc/web/advanced/audio-processor) interface. Compared with the [RNNoise plugin](/en/rtc/web/advanced/rnnoise), it delivers higher noise suppression quality and supports **suppression strength adjustable at runtime** and a **bypass switch**; the cost is more computation and larger assets.

---

### Installation

```bash
npm i @seastart/srtc-web-sdk @seastart/srtc-plugin-deepfilternet
```

---

### Host the static assets

The plugin depends on two static assets (wasm + model, about 11 MB in total) that you need to self-host:

- `v3/audiokit_denoise.wasm`
- `v3/dpdfnet2_48khz_hr.akm`

<Warning>
The `v3` directory is a fixed relative path. When copying, you **must keep it**, and point `assetBasePath` to its parent directory.

**When upgrading from 0.1.x to 0.2.0, you must copy the static assets again**: the old `v2/` directory is no longer used, and upgrading only the npm package makes loading fail.
</Warning>

The assets aren't checked into the source repository; after installation, a script in the package fetches them, and then you copy them to your static directory (keeping the `v3/` directory):

```bash
# Fetch the assets into the package's assets/ (versions published to npm already include them; this step is only a fallback)
npm run fetch-assets --prefix node_modules/@seastart/srtc-plugin-deepfilternet

# Copy to your static directory
cp -r node_modules/@seastart/srtc-plugin-deepfilternet/assets/v3 public/deepfilternet/v3
```

> In Vite projects you can also copy them automatically at build time with `vite-plugin-static-copy`.

---

### Usage

```typescript
import { SRTC } from "@seastart/srtc-web-sdk";
import { DeepFilterNetProcessor } from "@seastart/srtc-plugin-deepfilternet";

const srtc = new SRTC();

// 1. Create the microphone track and start capture
const mic = srtc.createLocalMicTrack();
await mic.startCapture({ deviceId });

// 2. Enable noise suppression (assetBasePath points to the directory hosting the assets from the previous step)
const processor = new DeepFilterNetProcessor({
  assetBasePath: "/deepfilternet/",
  suppressionLevel: 50,
});
await mic.setProcessor(processor);

// 3. Publish
await srtc.publishLocalTrack(mic);
```

Adjust the suppression strength at runtime (without rebuilding the audio stream), or bypass:

```typescript
processor.setSuppressionLevel(80); // 0–100
processor.setEnabled(false);       // Bypass (output the original audio)
processor.setEnabled(true);        // Resume noise suppression
```

To turn off noise suppression and restore the original microphone track:

```typescript
await mic.removeProcessor();
```

---

### Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `suppressionLevel` | `number` | `50` | Suppression strength 0–100; higher suppresses more; adjustable at runtime |
| `assetBasePath` | `string` | `"/"` | Root directory of the self-hosted assets (must contain `v3/`) |
| `cdnUrl` | `string` | — | Advanced: overrides the asset root URL directly; takes precedence over `assetBasePath` |

---

### Runtime methods

| Method | Description |
| --- | --- |
| `setSuppressionLevel(level: number)` | Adjusts suppression strength 0–100 without rebuilding the audio stream |
| `setEnabled(enabled: boolean)` | Bypass (`false` outputs the original audio) / resume noise suppression (`true`) |

---

### Trade-offs vs. the RNNoise plugin

| | This plugin | RNNoise plugin |
| --- | --- | --- |
| Noise suppression | Higher | Strong |
| Adjustable strength | Supported (at runtime) | Not supported |
| Extra cost | Higher, assets about 11 MB | Lower, wasm ~125 KB |
| Latency | About 60 ms | About 10 ms |

> Use this plugin when noise suppression quality matters and device performance allows; for low-end devices or when lightweight and low latency matter more, use the [RNNoise plugin](/en/rtc/web/advanced/rnnoise).

---

### Notes

- Supports audio tracks only.
- On attach, the SDK automatically turns off the browser's own noise suppression (the microphone is recaptured once, so audio drops out briefly) and restores it on detach, so the two noise suppressors don't stack and muffle voices; echo cancellation and auto gain control are unaffected. See [Declaring browser 3A requirements](/en/rtc/web/advanced/audio-processor). Requires `@seastart/srtc-web-sdk` 0.7.3 or later.
- Must run over HTTPS (or localhost); `AudioContext` may need a user gesture before it can `resume`.
- The sample rate is fixed at 48 kHz.
- The browser must support WebAssembly SIMD: Chrome / Edge 91, Safari 16.4, Firefox 89, or later.
- `.akm` is a plain binary file; serving it as `application/octet-stream` is fine. We recommend serving `.wasm` as `application/wasm`.
- Computation is higher than RNNoise; measure CPU usage and end-to-end latency on your target devices.
- After switching the microphone device (`changeDeviceId`) or calling `startCapture` again, noise suppression resumes automatically; you don't need to call `setProcessor` again.
- Can be chained with other processors; see [Audio/video processors](/en/rtc/web/advanced/audio-processor#chaining-multiple-processors).
- License: the noise suppression model, DPDFNet, is licensed under Apache-2.0; the license text ships with the plugin.
