---
title: "Voice changer plugin"
description: "Hide the speaker's original voice in real time with @seastart/srtc-plugin-voicechanger: installation, presets, pitch and formant ranges, random parameters, chaining with noise suppression, silence on errors, and why not to publish the microphone if initialization fails."
---

### Overview

`@seastart/srtc-plugin-voicechanger` changes the speaker's pitch and formants locally in the browser, in real time. Use it to **hide the original voice while keeping speech clear**, for example in anonymous reviews or to protect a speaker's identity. It implements the SDK's `AudioTrackProcessor` interface and takes effect once attached to the microphone track. Its parameters have the same names and meanings as on Android and Swift.

Requires `@seastart/srtc-web-sdk` `0.7.11` or later. The voice changer may require a purchased license; contact SeaStart.

---

### Installation

```bash
npm i @seastart/srtc-web-sdk@latest @seastart/srtc-plugin-voicechanger
```

The wasm is inlined in the plugin, so there are no static assets to host. If your site sets a content security policy (CSP), allow `blob:` scripts.

---

### Usage

```typescript
import { SRTC } from "@seastart/srtc-web-sdk";
import { VoiceChangerProcessor, VOICE_PRESETS } from "@seastart/srtc-plugin-voicechanger";

const srtc = new SRTC();
const mic = srtc.createLocalMicTrack();
await mic.startCapture();

const vc = new VoiceChangerProcessor({
  ...VOICE_PRESETS.deep,      // deep (default)
  license: "SKL1.xxxx",
  onError: (err) => console.error("Voice changer failed, output is muted", err),
});

try {
  await mic.setProcessor(vc);
  await srtc.publishLocalTrack(mic);
} catch (e) {
  // Initialization failed: don't publish; prompt the user to retry
  mic.stopCapture();
  throw e;
}
```

Since SDK `0.7.13`, silence is sent while `setProcessor` initializes; if it throws, the processor stays attached and keeps sending silence, so the original voice isn't sent. Only `removeProcessor()` restores the original voice.

<Warning>
SDK `0.7.12` and earlier: if `setProcessor` throws, the microphone track **still carries the original voice**. If you need to hide it, publish only after `setProcessor` succeeds; on failure, tell the user and stop capturing, or upgrade to `0.7.13`.
</Warning>

Adjust it at runtime without reattaching:

```typescript
vc.setParams(VOICE_PRESETS.bright);                  // switch to bright
vc.setParams({ pitch: -5, formant: 0.85 });          // custom; you can pass just one
vc.setParams(VoiceChangerProcessor.randomParams());  // a random set
vc.setEnabled(false);                                // pass the original voice through
```

---

### Parameters

| Parameter | Range | Default | Description |
| --- | --- | --- | --- |
| `pitch` | -12 to 12 | `-4` | Pitch, in semitones. Negative is deeper, positive is higher |
| `formant` | 0.75 to 1.35 | `0.88` | Formant ratio. Below 1 is deeper, above 1 is brighter |

Out-of-range values are clamped. Presets:

| Preset | `pitch` | `formant` |
| --- | --- | --- |
| `VOICE_PRESETS.deep` | `-4` | `0.88` |
| `VOICE_PRESETS.bright` | `3` | `1.12` |

`VoiceChangerProcessor.randomParams()` generates a random set: pitch shifted by 3 to 5 semitones, and formants shifted 10% to 15% in the same direction. Fixed parameters are easier to reverse, so when anonymity matters, we recommend **a new random set for each call**. Changing pitch without formants still leaves the speaker easy to recognize; change both.

---

### API

| Option / method | Description |
| --- | --- |
| `new VoiceChangerProcessor(options)` | Options: `pitch`, `formant`, `enabled` (default `true`), `license`, `onError`. The license code can only be passed here |
| `setParams(params)` | Adjusts pitch and formants at runtime; you can pass just one |
| `getParams()` | Current parameters |
| `setEnabled(on)` | `false` passes the **original voice** through; `true` resumes the voice changer |
| `latencyMs` | Latency added by the voice changer (milliseconds), available after initialization; about 21 ms at 48 kHz |
| `licenseStatus` | License status, available after initialization; `0` means valid; for any other value, contact SeaStart |
| `onError(err)` | Called when an error occurs while running; the output is already muted at that point |

---

### Chain with noise suppression

Suppress noise first, then change the voice. In the opposite order, noise is shifted along with the voice and noise suppression has trouble recognizing speech:

```typescript
import { RnnoiseProcessor } from "@seastart/srtc-plugin-rnnoise";

await mic.setProcessor([
  new RnnoiseProcessor({ basePath: "/rnnoise/" }),
  vc,   // voice changer goes last
]);
```

---

### Errors and device switching

+ **If an error occurs while running, the output is silence**, never the original voice, and `onError` is called.
+ **When you switch microphones, the default device is restored automatically after a device is unplugged, or capture restarts**, the SDK rebuilds the processor for the new device and sends silence in the meantime, then switches to the changed voice once it's ready. A published track doesn't need to be unpublished first (requires SDK `0.7.13` or later). If the rebuild fails, silence continues and the channel event `TRACK_PROCESSOR_ERROR` is emitted (data is `{ track, error }`); your app can notify the user, turn off the microphone, or call `setProcessor` again:

```typescript
srtc.on(ChannelEventType.TRACK_PROCESSOR_ERROR, (evt) => {
  if (evt.data.track === mic) {
    // The track is still sending silence and never leaks the original voice; turn off the mic or retry as your app requires
  }
});
await mic.changeDeviceId(deviceId);  // can switch directly even when published
```

With SDK `0.7.12` and earlier, the track carries the original voice until the rebuild finishes and if it fails, so to hide the original voice you must unpublish first, switch, confirm that the processor is attached, and publish again. We recommend upgrading to `0.7.13`.

---

### Receiver-side voice changing

The voice changer can also run on a **remote audio track**, so each receiver decides on its own device what it hears (since v0.7.12). A typical case is remote bid evaluation: the expert sends the original voice, bidders hear a changed voice, and supervisors hear the original. Processing happens before the audio enters local audio mixing and affects only this remote user:

```typescript
const remote = channel.getRemoteTrack(expertUid, trackId);   // available before subscribing
await remote.setProcessor(new VoiceChangerProcessor({ ...VOICE_PRESETS.deep, license: "SKL1.xxxx" }));
await channel.subscribeRemoteAudioTrack(expertUid, trackId); // the changed voice plays from the first frame

await remote.removeProcessor();                               // only an explicit removal restores the original voice
```

+ **The original voice never leaks**: until the changed voice is ready, and whenever initialization fails or processing fails while running, the track is silent. If `setProcessor` fails to initialize it throws; if rebuilding fails after resubscribing or reconnecting, or processing fails while running, the channel event `TRACK_PROCESSOR_ERROR` is fired with data `{ track, error }`
+ When playing through the mixed audio track, exclude the person in the audio mixing filter first, then subscribe to their voice separately after the processor is attached, so the original voice doesn't enter the mix before the processor is ready
+ Before the page has had any user interaction such as a click, the browser may suspend audio processing; the track is silent meanwhile (no original voice leaks) and resumes automatically after an interaction
+ It only changes what this device hears: the server, cloud recording, transcription, and other members still get the original voice
+ On older Chrome / Edge (engine below 129), you may hear echo when using speakers; headphones are recommended

---

### Notes

- When attached to the microphone, processing happens on the device. The remote side, cloud recording, and transcription all get the **changed voice**. Transcription may be less accurate, so test it in your scenario.
- It only changes the timbre, not the tone, wording, or accent.
- Must run over HTTPS (or on localhost).
- For use in the meeting layer (SMeeting Web SDK), see [Voice changer in meetings](/en/meeting/web/advanced/voice-changer).
