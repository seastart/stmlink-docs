---
title: "Voice changer"
description: "Change the speaker's voice in real time in a Web meeting to hide the original voice: install @seastart/srtc-plugin-voicechanger, hand it to the meeting layer with setAudioProcessor, and open the microphone safely: capture without publishing, confirm the voice changer is attached, then publish."
---

### Overview

The meeting layer sets a microphone processor through `setAudioProcessor`. For the voice changer, use the SRTC plugin `@seastart/srtc-plugin-voicechanger`. For its presets, parameters, and API, see [Voice changer plugin](/en/rtc/web/advanced/voice-changer) in the SRTC docs; this page only covers how to connect it to the meeting layer. Web only; WeChat Mini Programs aren't supported.

The voice changer is a paid feature and needs a license code; see [Feature license](/en/rtc/feature-license).

---

### Installation

```bash
npm install @seastart/smeeting-web-sdk@latest @seastart/srtc-web-sdk@latest @seastart/srtc-plugin-voicechanger --save
```

The plugin requires SRTC Web `0.7.11` or later. When you upgrade an existing project, check that `@seastart/srtc-web-sdk` is updated in your lock file.

---

### Usage

```typescript
import { VoiceChangerProcessor, VOICE_PRESETS } from "@seastart/srtc-plugin-voicechanger";

const vc = new VoiceChangerProcessor({ ...VOICE_PRESETS.deep, license: "SKL1.xxxx" });

// Can be called before or after entering a meeting; from then on it's attached every time the microphone opens, and detached when it closes or you exit
await meeting.setAudioProcessor(vc);

vc.setParams(VOICE_PRESETS.bright);           // adjust at runtime by calling the plugin directly
await meeting.setAudioProcessor(undefined);   // turn it off; back to the original voice
```

To use it with noise suppression, pass an array with the voice changer last:

```typescript
await meeting.setAudioProcessor([denoiser, vc]);
```

---

### Confirm the voice changer is in effect before publishing

When you open the microphone directly, a failed attach **doesn't stop it from opening**: the microphone is published with the **original voice**, and the SDK only logs a warning to the console. If you need to hide the original voice, open the microphone in this order every time: capture only, attach the voice changer, then publish:

```typescript
async function openMicWithVoiceChanger(deviceId?: string) {
  // 1. Capture only, don't publish
  await meeting.requestOpenMic(deviceId, undefined, false, undefined, false);
  try {
    // 2. With the microphone already on, a failed attach throws
    await meeting.setAudioProcessor(vc);
  } catch (e) {
    await meeting.closeMic();   // not attached: don't publish
    throw e;
  }
  // 3. Publish the same track; it isn't captured again
  await meeting.requestOpenMic();
}
```

When you switch microphones, the SDK rebuilds the processor in the background, and the original voice is sent until that finishes or if it fails. If you need to hide it, don't call `switchMic` directly. Call `closeMic()` first, then open the new device with the function above.

If the voice changer fails while running, it outputs silence, never the original voice.
