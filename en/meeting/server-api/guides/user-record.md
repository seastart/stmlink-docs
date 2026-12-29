---
title: "Individual recording guide"
description: "Record specific users, each saved as a separate recording (MP4), or audio only (M4A): how to start, what is recorded when the camera is off or the user disconnects, and how to find a recording by user and time"
---

Each user gets a separate recording at original resolution, with their own audio.
To record the whole meeting in one video, use [composite recording](/en/meeting/server-api/guides/recording). Not sure which one you need? See [Recording, pushing, or pulling: which to use](/en/meeting/server-api/guides/record-and-stream).

## Easiest: list the users when creating the meeting

Pass `user_record` when [creating the meeting](/en/meeting/server-api/meet#create-a-meeting). Recording starts when the meeting starts and stops when it ends:

```json
{
  "user_record": {
    "uids": ["expert_1", "expert_2"],
    "videos": ["camera_big", "screen"]
  }
}
```

+ `uids`: who to record, up to 500; users who haven't joined yet can be listed
+ `videos`: which video tracks to record for each user: `camera_big` camera, `screen` shared desktop, `extra_screen` extra screen. If omitted, only the camera is recorded. The example above produces 2 users × 2 tracks = 4 recordings
+ To add or remove users during the meeting, [modify the meeting](/en/meeting/server-api/meet#update-a-meeting-before-it-starts) with the **complete new list**: added users start being recorded right away, removed users stop; an empty `uids` stops everyone

It is independent of `auto_record` (composite recording of the whole meeting); both can be on at the same time.

## Deciding who to record during the meeting

Call [Start individual recording](/en/meeting/server-api/record#start-individual-recording). Each entry in `items` is one recording:

```json
{
  "meeting_id": "sny038",
  "items": [
    { "video": "user", "video_uid": "expert_1", "video_desc": "camera_big" },
    { "video": "user", "video_uid": "expert_1", "video_desc": "screen" },
    { "video": "user", "video_uid": "expert_2", "video_desc": "camera_big" }
  ]
}
```

+ One item = one video track + one audio source. To record both a user's camera and desktop, add two items
+ A `task_id` or an error is returned for each item; one failed item doesn't affect the others
+ The meeting must be in progress, but you can start before a user joins; recording begins automatically once they join
+ Starting the same content again returns the original `task_id` and doesn't record twice
+ Use [Stop individual recording](/en/meeting/server-api/record#stop-individual-recording) to stop some or all of them; recording stops automatically when the meeting ends
+ **To stop recording users on the list, modify the list**; use the stop endpoint only for users who aren't on it

### Audio

You don't need to set anything: by default the audio is that of the user in the video, with their microphone and shared desktop audio mixed together.
To change it, pass `audio`: `mix` records the meeting's mixed audio (requires a stream mixing task in progress), `user` records another user's audio (with `audio_uid`), and `none` records no audio.

### Audio only

```json
{ "video": "none", "audio": "user", "audio_uid": "expert_1" }
```

This produces M4A files covering the time from when the user joins until they leave; periods without speech are silent.

## What is recorded in each situation

| Situation | Recording |
| --- | --- |
| The user hasn't joined yet | Waits, and starts automatically once they join |
| The user joined without turning on the camera, or turned it off midway | Keeps recording: the video is a black screen with a "camera is off" notice (in Chinese), and audio continues |
| The camera is on but no video is received | Keeps recording: the video is a black screen with a "video signal interrupted" notice (in Chinese), and audio continues |
| Recording a shared desktop, but nothing is shared yet | Waits until sharing starts |
| Sharing stops | Ends the current file; sharing again starts a new one |
| The user leaves or disconnects | Ends the current file; coming back starts a new one |
| 1 hour is reached | Continues in the next file with no gap. Use `segment_sec` to change the length |

So **one user may have several files**; sort by `began_at_ms` to get them in order.

<Warning>
  Only H.264 video is supported. If the publisher uses another codec (such as VP8), a black screen with an "unsupported video codec" notice (in Chinese) is recorded, audio continues, and an `alarm` callback is sent. Have the publisher use H.264.
</Warning>

## Find and play recordings

1. After each file is uploaded, the [`user_record_file` callback](/en/meeting/server-api/guides/callbacks#user_record_file-—-an-individual-recording-file-is-ready) is sent with its `file_id`
2. You can also query [List individual recording files](/en/meeting/server-api/record#list-individual-recording-files), filtering by `uid` and `video_desc`
3. Use the `file_id` to [get the playback URL](/en/meeting/server-api/record#get-an-individual-recording-playback-url). It is valid for 2 hours; get a new one before each playback and don't store it

**To watch "this user at 10:30"**: pass `uid` and `at_ms` (timestamp in milliseconds) when listing files. The file covering that moment is returned, and
`offset_ms` is the position to seek to.

`placeholders` in each file lists the periods showing the black notice screen and why, so you can see at a glance when the user turned off their camera.

## Check recording status

`state` in [List individual recording tasks](/en/meeting/server-api/record#list-individual-recording-tasks):

| `state` | Meaning |
| --- | --- |
| `waiting` | Waiting for the user to join or start sharing |
| `recording` | Recording |
| `placeholder` | Recording, but there is no video (a black notice screen is recorded) |
| `retrying` | An error occurred and it is retrying automatically; see `err` for the reason |
| `stopped` | Stopped |

When something goes wrong with recording, an [`alarm` callback](/en/meeting/server-api/guides/callbacks#alarm-—-business-alarm) is sent with `source` set to `stream_record`.

## Error codes

| Error code | Meaning | What to do |
| --- | --- | --- |
| `1024` | The channel is not open | Call again after the meeting starts (someone has joined); if you know who to record beforehand, use `user_record` |
| `1107` | No recording service available | On-premises deployments need the media gateway with its recording module enabled; check with your deployer |
| `1108` | The recording task doesn't exist | Check that the `task_id` belongs to this meeting |
| `1109` | The recording file doesn't exist | Check the `file_id`; the file may have been deleted |

<Note>Recordings take considerable storage: about 0.5 GB per user per hour at 720P. For on-premises deployments, reserve space based on the number of users, recording time, and retention days. Retention is set by the deployer; by default, recordings aren't deleted automatically.</Note>
