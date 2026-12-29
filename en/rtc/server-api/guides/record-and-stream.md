---
title: "Recording, pushing, or pulling: which to use"
description: "Read this first: which endpoint to use to save recordings, stream live, or let another system fetch the video; how composite, individual, and voice recording differ; how recording, pushing, and pulling differ"
---

## What do you want to do

| I want to | Use | How to start |
| --- | --- | --- |
| Record the whole channel in one video (multi-person grid) | [Composite recording](/en/rtc/server-api/guides/recording) | `mcu/start` with `task_type=1` |
| **Get a separate recording of each user** | [Individual recording](/en/rtc/server-api/guides/user-record) | `stream/record/start` |
| Record only the audio of specific users, from start to finish | [Individual recording](/en/rtc/server-api/guides/user-record#audio-only) | `stream/record/start` with `video=none` |
| Record the whole channel as one mixed audio file | [Composite recording](/en/rtc/server-api/guides/recording) | `mcu/start` with `task_type=4` |
| Keep push-to-talk records: who spoke, one segment per utterance | [Per-speaker voice recording](/en/rtc/server-api/talkrec) | `talkrec/start` |
| Stream live to a live streaming platform | [Push](/en/rtc/server-api/guides/media-output) | `stream/push/start` |
| Let a web player, monitoring platform, NVR, or another system view live video | [Pull](/en/rtc/server-api/guides/media-output) | `stream/pull-url` |
| Feed several users' audio to speech recognition on separate channels | [Multichannel PCM](/en/rtc/server-api/guides/media-output#multichannel-pcm) | `stream/pcm-url` |

## Recording vs. pushing vs. pulling

| | What it does | What you get |
| --- | --- | --- |
| **Recording** | Saves it for later | Recording files |
| **Pushing** | We **send** live video to the address you give us | A live stream on the streaming platform; no file is saved |
| **Pulling** | We give you a URL, and the other side **fetches** live video from it | A playback URL; no file is saved |

All three kinds of recording, pushing, and pulling are independent of each other and can run at the same time.

## The three kinds of recording

| | Composite recording | Individual recording | Voice recording |
| --- | --- | --- | --- |
| Who is recorded | The whole channel | The users you specify | Everyone in the channel |
| What's in one file | Everyone in one video + mixed audio | One video track of one user + their audio | One utterance by one user |
| Each user's video | Gets smaller as more people join | Original resolution | No video |
| How files are split | One recording for the whole channel, split every hour by default | One recording per user per video track, split every hour by default; leaving and coming back starts a new file | One file per utterance; silence is not recorded |
| When it can be played | After recording **stops and transcoding finishes** | As soon as each file is recorded and uploaded, **without waiting for everything to end** | As soon as each segment ends |
| Format | MP4; audio recording produces audio-only files | MP4, or M4A for audio only | Audio files |
| Best for | Seeing how the whole session went, archiving | Reviewing a specific user, checking users one by one | Push-to-talk, dispatch, sentence-by-sentence transcription |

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
