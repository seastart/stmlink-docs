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
+ **Setting or replacing the processor while the microphone is on**: only silence is sent while it attaches, then the changed voice takes over. If it fails, the microphone closes and the call throws (since `0.6.2`).
+ **Switching microphones, or falling back to the default device after a device is unplugged**: only silence is sent during the switch, and the changed voice resumes automatically once the voice changer is ready on the new device (since `0.6.2`; earlier versions paused publishing and resumed it). If the rebuild fails, the microphone closes (the microphone-closed event fires as usual), then the room event `TRACK_PROCESSOR_ERROR` fires with `device_closed` set to `true`. See [Events](/en/meeting/web/events).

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
To hide the original voice, don't pass `fallbackToRaw`.

`0.6.1` and earlier: if the microphone is already on with the original voice, a failure in the first `setAudioProcessor` call only throws, and the microphone keeps publishing the original voice; `0.4.1` and earlier send the original voice when the attach fails and while microphones switch. Upgrade to `0.6.2`.
</Warning>

If the voice changer fails while running, it outputs silence, never the original voice.
