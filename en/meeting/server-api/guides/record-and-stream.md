---
title: "Recording, pushing, or pulling: which to use"
description: "Read this first: which endpoint to use to save recordings, stream live, or let another system fetch the video; how composite and individual recording differ; how recording, pushing, and pulling differ"
---

## What do you want to do

| I want to | Use | How to start |
| --- | --- | --- |
| Record the whole meeting in one video (multi-person grid) | [Composite recording](/en/meeting/server-api/guides/recording) | `auto_record: true` when creating the meeting |
| **Get a separate recording of each user** | [Individual recording](/en/meeting/server-api/guides/user-record) | Pass a `user_record` list when creating the meeting |
| Record only the audio of specific users, from start to finish | [Individual recording](/en/meeting/server-api/guides/user-record#audio-only) | `stream/record/start` with `video=none` |
| Record the whole meeting as one mixed audio file | [Composite recording](/en/meeting/server-api/guides/recording) | `mcu/start` with `task_type=4` |
| Stream live to a live streaming platform | [Push](/en/meeting/server-api/guides/media-output) | `stream/push/start` |
| Let a web player, monitoring platform, NVR, or another system view live video | [Pull](/en/meeting/server-api/guides/media-output) | `stream/pull-url` |
| Feed several users' audio to speech recognition on separate channels | [Multichannel PCM](/en/meeting/server-api/guides/media-output#multichannel-pcm) | `stream/pcm-url` |

## Recording vs. pushing vs. pulling

| | What it does | What you get |
| --- | --- | --- |
| **Recording** | Saves it for later | Recording files |
| **Pushing** | We **send** live video to the address you give us | A live stream on the streaming platform; no file is saved |
| **Pulling** | We give you a URL, and the other side **fetches** live video from it | A playback URL; no file is saved |

Both kinds of recording, pushing, and pulling are independent of each other and can run at the same time.

## The two kinds of recording

| | Composite recording | Individual recording |
| --- | --- | --- |
| Who is recorded | The whole meeting | The users you specify |
| What's in one file | Everyone in one video + mixed audio | One video track of one user + their audio |
| Each user's video | Gets smaller as more people join | Original resolution |
| How files are split | One recording for the whole meeting, split every hour by default | One recording per user per video track, split every hour by default; leaving and coming back starts a new file |
| When it can be played | After recording **stops and transcoding finishes** | As soon as each file is recorded and uploaded, **without waiting for the meeting to end** |
| Format | MP4; audio recording produces audio-only files | MP4, or M4A for audio only |
| Best for | Seeing how the whole session went, archiving | Reviewing a specific user, checking users one by one |

## What is stream mixing

Stream mixing combines several users' video into one picture and their audio into one track. By itself it **saves no file and streams nothing live**; it only provides video for other features:

+ To save a file, add video recording to the same task: `task_type=3` (recording 1 + stream mixing 2)
+ To stream live or let another system view it, start stream mixing (`task_type=2`), then push or pull with `video=mcu`
+ If you only need one user's video, **you don't need stream mixing**: recording, pushing, and pulling can all take that user directly (`video=user`)

## Common situations

**Every person must be clearly visible. Which recording should I use?**
Individual recording. In composite recording, views get smaller as more people join, and at most 25 people are shown.

**A monitoring wall must show 100 people at once, each in their own window?**
Use pulling: get one URL per user (`video=user`) and let the wall arrange them.

**I need both live streaming and a recording?**
Pushing saves no file; start recording separately.

**What about per-speaker segments (push-to-talk records)?**
That is SRTC's [Per-speaker voice recording](/en/rtc/server-api/talkrec); there is no meeting endpoint for it. To keep each user's audio in a meeting, use audio-only individual recording.
