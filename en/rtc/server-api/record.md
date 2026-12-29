---
title: "Individual recording"
description: "Record specific users, each saved as separate files (MP4, or M4A for audio only): start and stop, file lists, and playback URLs; for the whole session in one composite video, see Composite recording and stream mixing"
---

{/* The API reference on this page is auto-generated from the backend source. Do not edit it by hand—changes are overwritten on the next sync.
    Edit the rtc-backend source instead; see the "对外接口文档（srvapi）" section of its README. */}

## Start individual recording

`POST /server/v1/stream/record/start`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Records specific users, each saved as separate files (MP4, or M4A for audio only). To record the whole session in one composite video, use "Composite recording and stream mixing".

- You can start before the user joins; recording begins automatically once they join. Leaving ends the current file, and coming back starts a new one.
- When recording a camera, turning it off midway doesn't end the file: the video becomes a black notice screen and audio continues. When recording a shared desktop, stopping the share ends the current file.
- Calling again for the same content in the same channel returns the original task_id and doesn't record twice.
- Results are returned per item; one failed item doesn't affect the others.
- Stops automatically when the channel is destroyed. stream_record_file is called back after each file is uploaded.

**Request parameters**

<ParamField body="channel" type="string" required>
  Channel, which must already be open (up to 64 bytes; letters, digits, underscores (_), and hyphens (-) only)
  Example: `fire`
</ParamField>

<ParamField body="items" type="array<object>" required>
  What to record; each item creates one task, up to 200 per call. To record both a user's camera and desktop, add two items
  <Expandable title="Element fields">
    <ParamField body="video" type="string" required>
      What video to record: user a specific user's video, mcu the channel's composite video (requires a stream mixing task in progress in the channel), none audio only
      Example: `user`
    </ParamField>

    <ParamField body="video_uid" type="string">
      Required when video is user: who to record (letters, digits, underscores (_), and hyphens (-) only)
      Example: `1001`
    </ParamField>

    <ParamField body="video_desc" type="string">
      Required when video is user: which track to record; camera_big for the camera, screen for the shared desktop, extra_screen for the extra screen (max length 50)
      Example: `camera_big`
    </ParamField>

    <ParamField body="audio" type="string">
      What audio to record: auto follows the video (default; when recording a user's video, it is that user's own audio), mix the channel's mixed audio, user a specific user's audio, none no audio. auto can't be used for audio-only recording
      Example: `auto`
    </ParamField>

    <ParamField body="audio_uid" type="string">
      Required when audio is user: whose audio to record (letters, digits, underscores (_), and hyphens (-) only)
      Example: `1001`
    </ParamField>

    <ParamField body="audio_desc" type="string">
      Set it to record only one audio track, such as mic; if omitted, the user's microphone and shared audio are mixed together (max length 50)
      Example: `mic`
    </ParamField>

  </Expandable>
</ParamField>

<ParamField body="segment_sec" type="integer">
  Maximum length of a single file, in seconds; a new file starts automatically when it is reached. Default 3600
  Example: `3600`
</ParamField>


Request example:

```json
{
  "channel": "fire",
  "items": [
    {
      "audio": "auto",
      "audio_desc": "mic",
      "audio_uid": "1001",
      "video": "user",
      "video_desc": "camera_big",
      "video_uid": "1001"
    }
  ],
  "segment_sec": 3600
}
```

**Response parameters**

<ResponseField name="task_id" type="string">
  Individual recording task ID; empty on failure
  Example: `p7k2xq`
</ResponseField>

<ResponseField name="code" type="integer">
  0 for success; any other value is an error code
</ResponseField>

<ResponseField name="msg" type="string">
  Failure reason; empty on success
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": [
    {
      "code": 0,
      "msg": "",
      "task_id": "p7k2xq"
    }
  ]
}
```

---

## Stop individual recording

`POST /server/v1/stream/record/stop`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Pass task_ids to stop specific tasks, or all to stop every task in the channel. Stopping a task that has already stopped counts as success;
if any task_id doesn't exist, 1108 is returned and nothing is stopped. The last file finishes uploading after the stop.

**Request parameters**

<ParamField body="channel" type="string" required>
  Channel (up to 64 bytes; letters, digits, underscores (_), and hyphens (-) only)
  Example: `fire`
</ParamField>

<ParamField body="task_ids" type="array<string>">
  IDs of the recording tasks to stop; ignored when all is true (max length 200)
  Example: `["p7k2xq"]`
</ParamField>

<ParamField body="all" type="boolean">
  Stop all individual recording tasks in the channel
  Example: `false`
</ParamField>


Request example:

```json
{
  "all": false,
  "channel": "fire",
  "task_ids": [
    "p7k2xq"
  ]
}
```

**Response parameters**

`data` is null

Response example:

```json
{
  "code": 0,
  "data": null
}
```

---

## List individual recording tasks

`POST /server/v1/stream/record/list`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

View recording tasks and their current state, newest first.

**Request parameters**

<ParamField body="channel" type="string" required>
  Channel (up to 64 bytes; letters, digits, underscores (_), and hyphens (-) only)
  Example: `fire`
</ParamField>

<ParamField body="task_id" type="string">
  Only this recording task
  Example: `p7k2xq`
</ParamField>

<ParamField body="uid" type="string">
  Only tasks or files recording this user (max length 100)
  Example: `1001`
</ParamField>

<ParamField body="status" type="integer">
  1 in progress, 2 stopped; omit for no filter
  Example: `1`
</ParamField>

<ParamField body="page" type="integer">
  Page number, starting from 1
  Example: `1`
</ParamField>

<ParamField body="per-page" type="integer">
  Page size
  Example: `10`
</ParamField>


Request example:

```json
{
  "channel": "fire",
  "page": 1,
  "per-page": 10,
  "status": 1,
  "task_id": "p7k2xq",
  "uid": "1001"
}
```

**Response parameters**

<ResponseField name="task_id" type="string">
  Individual recording task ID
  Example: `p7k2xq`
</ResponseField>

<ResponseField name="channel" type="string">
  Channel
  Example: `fire`
</ResponseField>

<ResponseField name="uid" type="string">
  Who is recorded; empty when recording the composite video or the channel's mixed audio
  Example: `1001`
</ResponseField>

<ResponseField name="video" type="string">
  Video source: mcu composite video / user a specific user / none audio only
</ResponseField>

<ResponseField name="video_uid" type="string">
  Whose video is recorded when video is user
  Example: `1001`
</ResponseField>

<ResponseField name="video_desc" type="string">
  Which video track is recorded when video is user
  Example: `camera_big`
</ResponseField>

<ResponseField name="audio" type="string">
  Audio source: auto follows the video / mix the channel's mixed audio / user a specific user / none no audio
</ResponseField>

<ResponseField name="audio_uid" type="string">
  Whose audio is recorded when audio is user
  Example: `1001`
</ResponseField>

<ResponseField name="audio_desc" type="string">
  The only audio track recorded; empty means the user's microphone and shared audio are mixed
  Example: `mic`
</ResponseField>

<ResponseField name="segment_sec" type="integer">
  Maximum length of a single file, in seconds
  Example: `3600`
</ResponseField>

<ResponseField name="status" type="integer">
  Task status: 1 in progress, 2 stopped
  Example: `1`
</ResponseField>

<ResponseField name="state" type="string">
  What the task is doing now: waiting for the user to join or start sharing, recording, placeholder recording without video (a black notice screen is recorded, audio continues), retrying after an error (see err), stopped
  Example: `recording`
</ResponseField>

<ResponseField name="err" type="string">
  The current problem; empty when everything is normal
</ResponseField>

<ResponseField name="file_count" type="integer">
  Number of files generated
  Example: `3`
</ResponseField>

<ResponseField name="total_size" type="integer">
  Total file size (bytes)
</ResponseField>

<ResponseField name="total_duration_ms" type="integer">
  Total file duration (milliseconds)
</ResponseField>

<ResponseField name="created_at" type="integer">
  Creation time, Unix timestamp in seconds
  Example: `1718194666`
</ResponseField>

<ResponseField name="started_at" type="integer">
  When recording first actually started, as a timestamp in seconds; 0 means nothing has been recorded yet
  Example: `1718194667`
</ResponseField>

<ResponseField name="ended_at" type="integer">
  Stop time, Unix timestamp in seconds; 0 means not stopped
  Example: `1718198266`
</ResponseField>


Response example:

```json
{
  "_meta": {
    "currentPage": 1,
    "pageCount": 5,
    "perPage": 20,
    "totalCount": 100
  },
  "code": 0,
  "data": [
    {
      "audio": "",
      "audio_desc": "mic",
      "audio_uid": "1001",
      "channel": "fire",
      "created_at": 1718194666,
      "ended_at": 1718198266,
      "err": "",
      "file_count": 3,
      "segment_sec": 3600,
      "started_at": 1718194667,
      "state": "recording",
      "status": 1,
      "task_id": "p7k2xq",
      "total_duration_ms": 0,
      "total_size": 0,
      "uid": "1001",
      "video": "",
      "video_desc": "camera_big",
      "video_uid": "1001"
    }
  ]
}
```

---

## List individual recording files

`POST /server/v1/stream/record/list-file`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Recording files that have finished uploading, sorted by start time.

To watch a specific user at a specific moment, pass uid and at_ms: the file covering that moment is returned, and offset_ms is the position to seek to.

**Request parameters**

<ParamField body="channel" type="string" required>
  Channel (up to 64 bytes; letters, digits, underscores (_), and hyphens (-) only)
  Example: `fire`
</ParamField>

<ParamField body="task_id" type="string">
  Only files of this recording task
  Example: `p7k2xq`
</ParamField>

<ParamField body="uid" type="string">
  Only tasks or files recording this user (max length 100)
  Example: `1001`
</ParamField>

<ParamField body="video_desc" type="string">
  Only this video track (max length 50)
  Example: `camera_big`
</ParamField>

<ParamField body="at_ms" type="integer">
  Return only the files that cover this moment (timestamp in milliseconds), along with its playback position in the file, offset_ms
  Example: `1718194791000`
</ParamField>

<ParamField body="page" type="integer">
  Page number, starting from 1
  Example: `1`
</ParamField>

<ParamField body="per-page" type="integer">
  Page size
  Example: `10`
</ParamField>


Request example:

```json
{
  "at_ms": 1718194791000,
  "channel": "fire",
  "page": 1,
  "per-page": 10,
  "task_id": "p7k2xq",
  "uid": "1001",
  "video_desc": "camera_big"
}
```

**Response parameters**

<ResponseField name="file_id" type="string">
  File ID, used to get the playback URL or delete the file
  Example: `p7k2xq`
</ResponseField>

<ResponseField name="task_id" type="string">
  ID of the recording task it belongs to
</ResponseField>

<ResponseField name="channel" type="string">
  Channel
  Example: `fire`
</ResponseField>

<ResponseField name="uid" type="string">
  Who is recorded; empty when recording the composite video or the channel's mixed audio
  Example: `1001`
</ResponseField>

<ResponseField name="name" type="string">
  In-meeting nickname at recording time
  Example: `Alice`
</ResponseField>

<ResponseField name="video" type="string">
  Video source: mcu composite video / user a specific user / none audio only
</ResponseField>

<ResponseField name="video_uid" type="string">
  Whose video is recorded when video is user
  Example: `1001`
</ResponseField>

<ResponseField name="video_desc" type="string">
  Which video track is recorded when video is user
  Example: `camera_big`
</ResponseField>

<ResponseField name="audio" type="string">
  Audio source: auto follows the video / mix the channel's mixed audio / user a specific user / none no audio
</ResponseField>

<ResponseField name="audio_uid" type="string">
  Whose audio is recorded when audio is user
  Example: `1001`
</ResponseField>

<ResponseField name="audio_desc" type="string">
  The only audio track recorded; empty means the user's microphone and shared audio are mixed
  Example: `mic`
</ResponseField>

<ResponseField name="vod_size" type="integer">
  File size (bytes)
</ResponseField>

<ResponseField name="began_at_ms" type="integer">
  File start time, timestamp in milliseconds
  Example: `1718194666000`
</ResponseField>

<ResponseField name="ended_at_ms" type="integer">
  File end time, timestamp in milliseconds
  Example: `1718198266000`
</ResponseField>

<ResponseField name="duration_ms" type="integer">
  Duration (milliseconds)
  Example: `3600000`
</ResponseField>

<ResponseField name="offset_ms" type="integer">
  When querying by at_ms, the playback position of that moment in the file (milliseconds); 0 if at_ms was not passed
  Example: `125000`
</ResponseField>

<ResponseField name="placeholders" type="array<object>">
  Periods without video, when the black notice screen is shown; an empty array means there was video throughout
  <Expandable title="Element fields">
    <ResponseField name="from_ms" type="integer">
      Start, relative to the beginning of the file (milliseconds)
      Example: `60000`
    </ResponseField>

    <ResponseField name="to_ms" type="integer">
      End, relative to the beginning of the file (milliseconds)
      Example: `95000`
    </ResponseField>

    <ResponseField name="reason" type="string">
      Reason: camera_off the camera is off, no_signal no video is received, codec_unsupported the video codec is not supported
      Example: `camera_off`
    </ResponseField>

  </Expandable>
</ResponseField>

<ResponseField name="end_reason" type="integer">
  End reason: 1 maximum length reached and continued in the next file, 2 task stopped, 3 user left or disconnected, 4 sharing stopped, 5 recovered after a recording service failure
  Example: `1`
</ResponseField>


Response example:

```json
{
  "_meta": {
    "currentPage": 1,
    "pageCount": 5,
    "perPage": 20,
    "totalCount": 100
  },
  "code": 0,
  "data": [
    {
      "audio": "",
      "audio_desc": "mic",
      "audio_uid": "1001",
      "began_at_ms": 1718194666000,
      "channel": "fire",
      "duration_ms": 3600000,
      "end_reason": 1,
      "ended_at_ms": 1718198266000,
      "file_id": "p7k2xq",
      "name": "Alice",
      "offset_ms": 125000,
      "placeholders": [
        {
          "from_ms": 60000,
          "reason": "camera_off",
          "to_ms": 95000
        }
      ],
      "task_id": "",
      "uid": "1001",
      "video": "",
      "video_desc": "camera_big",
      "video_uid": "1001",
      "vod_size": 0
    }
  ]
}
```

---

## Get an individual recording playback URL

`POST /server/v1/stream/record/vod-url`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

The URL is valid for 2 hours. Get a new one before each playback; don't store it.

**Request parameters**

<ParamField body="channel" type="string">
  Channel; omit for no restriction. If set, the file must belong to this channel (up to 64 bytes; letters, digits, underscores (_), and hyphens (-) only)
  Example: `fire`
</ParamField>

<ParamField body="file_id" type="string" required>
  Individual recording file ID
  Example: `p7k2xq`
</ParamField>

<ParamField body="is_lan" type="boolean">
  Whether to return the intranet URL; the public URL is returned by default
</ParamField>


Request example:

```json
{
  "channel": "fire",
  "file_id": "p7k2xq",
  "is_lan": false
}
```

**Response parameters**

<ResponseField name="file_id" type="string">
  File ID
</ResponseField>

<ResponseField name="addr" type="string">
  Playback URL, valid for 2 hours; empty in batch results if it couldn't be issued
</ResponseField>

<ResponseField name="vod_size" type="integer">
  File size (bytes)
</ResponseField>

<ResponseField name="duration_ms" type="integer">
  Duration (milliseconds)
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": {
    "addr": "",
    "duration_ms": 0,
    "file_id": "",
    "vod_size": 0
  }
}
```

---

## Batch get individual recording playback URLs

`POST /server/v1/stream/record/vod-url/batch`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Up to 50 per call. If a URL can't be issued for a file, its addr is empty; the others are not affected.

**Request parameters**

<ParamField body="channel" type="string">
  Channel; omit for no restriction. If set, the file must belong to this channel (up to 64 bytes; letters, digits, underscores (_), and hyphens (-) only)
  Example: `fire`
</ParamField>

<ParamField body="file_ids" type="array<string>" required>
  Individual recording file IDs, up to 50 per call (max length 50)
  Example: `["p7k2xq"]`
</ParamField>

<ParamField body="is_lan" type="boolean">
  Whether to return the intranet URL; the public URL is returned by default
</ParamField>


Request example:

```json
{
  "channel": "fire",
  "file_ids": [
    "p7k2xq"
  ],
  "is_lan": false
}
```

**Response parameters**

<ResponseField name="file_id" type="string">
  File ID
</ResponseField>

<ResponseField name="addr" type="string">
  Playback URL, valid for 2 hours; empty in batch results if it couldn't be issued
</ResponseField>

<ResponseField name="vod_size" type="integer">
  File size (bytes)
</ResponseField>

<ResponseField name="duration_ms" type="integer">
  Duration (milliseconds)
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": [
    {
      "addr": "",
      "duration_ms": 0,
      "file_id": "",
      "vod_size": 0
    }
  ]
}
```

---

## Delete an individual recording file

`POST /server/v1/stream/record/del-file`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

The file can no longer be queried right after deletion; it is removed from storage about 7 days later.

**Request parameters**

<ParamField body="channel" type="string">
  Channel; omit for no restriction. If set, the file must belong to this channel (up to 64 bytes; letters, digits, underscores (_), and hyphens (-) only)
  Example: `fire`
</ParamField>

<ParamField body="file_id" type="string" required>
  Individual recording file ID
  Example: `p7k2xq`
</ParamField>


Request example:

```json
{
  "channel": "fire",
  "file_id": "p7k2xq"
}
```

**Response parameters**

`data` is null

Response example:

```json
{
  "code": 0,
  "data": null
}
```

---

