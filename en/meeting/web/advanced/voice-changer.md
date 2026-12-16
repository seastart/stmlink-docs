---
title: "Voice changer"
description: "Change the speaker's voice in real time in a Web meeting to hide the original voice: install @seastart/srtc-plugin-voicechanger, hand it to the meeting layer with setAudioProcessor, and how the SDK avoids sending the original voice when the attach fails or the microphone switches."
---

### Overview

The meeting layer sets a microphone processor through `setAudioProcessor`. For the voice changer, use the SRTC plugin `@seastart/srtc-plugin-voicechanger`. For its presets, parameters, and API, see [Voice changer plugin](/en/rtc/web/advanced/voice-changer) in the SRTC docs; this page only covers how to connect it to the meeting layer. Web only; WeChat Mini Programs aren't supported.

The voice changer may require a purchased license; contact SeaStart. Pass the license code in the plugin's `license` option.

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

### The original voice isn't sent when the voice changer fails

Starting with meeting SDK `0.5.0`, once an audio processor is set, the microphone is published only if the processor is attached:

+ **The attach fails when the microphone opens**: `requestOpenMic` throws and the microphone doesn't open.
+ **When you switch microphones or replace the processor**: the SDK pauses publishing and resumes it once the processor is attached. If the attach fails, the microphone closes and the call throws.

So just set the voice changer first, then open the microphone. You only need to handle the error:

```typescript
await meeting.setAudioProcessor(vc);
try {
  await meeting.requestOpenMic();
} catch (e) {
  // The voice changer isn't attached and the microphone didn't open; ask the user to try again
}
```

<Warning>
If the microphone is already on with the original voice, a failure in the first `setAudioProcessor` call only throws: the microphone stays as it was and keeps publishing the original voice. To hide the original voice, set the voice changer before you open the microphone, and don't pass `fallbackToRaw`.

`0.4.1` and earlier don't have this protection: they send the original voice when the attach fails and while microphones switch. Upgrade to `0.5.0`.
</Warning>

If the voice changer fails while running, it outputs silence, never the original voice.
