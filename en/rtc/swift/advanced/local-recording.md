---
title: "Local recording"
description: "Composite local and remote video in a custom layout on macOS, mix in the call audio, and record to a local MP4 file in real time. Covers recording options, audio sources, events, error codes, and limits of LocalCompositeRecorder."
---

### Overview

`LocalCompositeRecorder` draws several video streams on one canvas at the coordinates you provide, mixes in local and remote audio, and writes a local MP4 file (H.264 + AAC) in real time. Available since 1.19.0, on **macOS only**.

+ You decide the layout: pass one item to record a single person, or several items to record a composite. The SDK has no built-in grid
+ Recording runs entirely on the local machine and is independent of server-side recording
+ When the network drops, the microphone is off, or there are no remote users, the timeline keeps advancing. After the network recovers, recording continues in the same file
+ A fragment is written every 2 seconds. If the app exits unexpectedly, the file plays up to the last complete fragment

---

### Basic usage

```swift
let recorder = srtc.createLocalCompositeRecorder()   // Keep a reference to it
recorder.delegates.add(delegate: self)

try await recorder.start(LocalRecordOptions(
    fileURL: url,                       // Must be .mp4, in an existing folder
    width: 1280, height: 720, fps: 15,
    videoItems: [
        LocalRecordVideoItem(id: "me", track: cameraTrack,
                             rect: CGRect(x: 0, y: 0, width: 640, height: 720), label: "Me"),
        LocalRecordVideoItem(id: "u1001", track: remoteVideoTrack,
                             rect: CGRect(x: 640, y: 0, width: 640, height: 720), label: "Alice")
    ]
))

recorder.updateVideoItems(nextItems)    // Replace all items on paging, layout changes, or users joining and leaving; applies from the next frame
recorder.audioSources = [.remote]       // Can be changed while recording

recorder.pause()
recorder.resume()                       // Continues in the same file; paused time isn't counted in the duration

let result = try await recorder.stop()  // The file is complete when this returns
print(result.fileURL, result.duration, result.fileSize)
```

`state` is the current state: `.idle`, `.recording`, `.paused`, or `.stopping`. `duration` is the recorded duration in seconds, excluding paused time.

---

### Recording options

`LocalRecordOptions`:

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fileURL` | `URL` | — | Output file, which must be a local `.mp4` path; **an existing file with the same name is overwritten** |
| `width` / `height` | `Int` | `1280` / `720` | Output size in pixels, 16–4096; odd values are rounded down to even |
| `fps` | `Int` | `15` | Frame rate, 1–60 |
| `videoBitrate` | `Int?` | `nil` | Video bitrate (bps); `nil` estimates it from the size and frame rate, about 1.4 Mbps for 720p at 15 fps and 3.1 Mbps for 1080p at 15 fps |
| `audioBitrate` | `Int` | `128000` | Audio bitrate (bps), 48 kHz mono |
| `audioSources` | `LocalRecordAudioSources` | `.all` | Audio to record; see below |
| `videoItems` | `[LocalRecordVideoItem]` | `[]` | Initial video items; can be empty |
| `background` | `CGColor?` | `nil` | Canvas background color; `nil` is `#101216` |
| `labelBackground` | `CGColor?` | `nil` | Label background color; `nil` is semi-transparent black |
| `minimumFreeDiskSpace` | `Int64` | 200 MB | When free disk space is below this value (bytes), recording can't start; if it drops below this value while recording, recording stops automatically and the recorded part is kept |

`LocalRecordVideoItem` (one item on the canvas):

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `String` | — | Stable identifier maintained by your app |
| `track` | `Track?` | — | A camera, screen sharing, or custom video track, or a remote video track; `nil` is an empty item |
| `rect` | `CGRect` | — | Position on the canvas in output pixels, with the origin at the top left |
| `fit` | `LocalRecordVideoFit` | `.contain` | `.contain` keeps the full picture; `.cover` fills the item and crops |
| `label` | `String?` | `nil` | Label at the bottom left |
| `placeholder` | `CGImage?` | `nil` | Image shown in the center when there is no video, such as an avatar |
| `background` | `CGColor?` | `nil` | Background color of this item; `nil` is `#1A1C22` |

After a track reconnects or is resubscribed, its video recovers automatically and you don't need to set it again. The placeholder is drawn when the camera is off, the track is unsubscribed, or the first frame hasn't arrived. A remote track must be subscribed to before it has video.

---

### Choose which audio to record

| Value | Content |
| --- | --- |
| `.local` | Audio sent by the local user: the microphone, plus published computer audio and custom audio. Silence is recorded while the microphone is muted |
| `.remote` | All remote audio, already mixed; you can't select individual users |
| `.all` | Both of the above; the default |

Audio that isn't played through the SDK can't be recorded, such as web page video inside the app or the app's own player.

---

### Events

Implement `LocalCompositeRecorderDelegate`. Callbacks run on the main thread:

```swift
// State changed
func localRecorder(_ recorder: LocalCompositeRecorder, didChangeState state: LocalRecordState) {}

// Finished normally; the file is complete
func localRecorder(_ recorder: LocalCompositeRecorder, didFinish result: LocalRecordResult) {}

// Stopped by an error while recording. result is non-nil when a file was recorded
func localRecorder(_ recorder: LocalCompositeRecorder, didFail error: SRTCError, result: LocalRecordResult?) {}
```

When disk space runs out or writing fails, the SDK stops automatically and reports it only through `didFail`. Implement it to notify the user.

---

### Error codes

| Error | Code | Scenario |
| --- | :---: | --- |
| `invalidState` | `105024` | Already recording, or another recorder is recording; `stop()` called when not recording |
| `invalidArgument` | `105031` | The path isn't `.mp4`, the folder doesn't exist, or the size, frame rate, or bitrate is invalid |
| `recordFileCreateFailed` | `105400` | The file can't be created: no write permission, the existing file can't be replaced, or the encoding parameters aren't supported |
| `recordWriteFailed` | `105401` | Writing or encoding failed while recording or finishing |
| `recordDiskFull` | `105402` | Not enough disk space |

---

### Notes

+ Only one recorder can record at a time. After stopping, you can call `start` again to record to a new file
+ **Leaving the channel doesn't stop recording**; call `stop()` yourself. When `SRTCEngine` is released, a recording in progress is finished and saved automatically
+ When you create a new track object (for example, a new camera track after closing the old one), call `updateVideoItems(_:)` with the new track

<Warning>
Recordings contain the video and audio of everyone in the call. Get the participants' consent before you start recording.
</Warning>
