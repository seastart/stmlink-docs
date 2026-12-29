---
title: "Composite recording and stream mixing guide"
description: "Record a whole meeting with everyone in one composite video, record its audio, or mix streams: combining task types, when tasks start automatically, layouts, and how to get recordings. For a separate recording of each user, see the Individual recording guide"
---

**Composite recording** combines everyone's video in the meeting into one picture and records it. For the parameters and response structure of each endpoint, see [Composite recording and stream mixing](/en/meeting/server-api/mcu).

<Tip>
  For a separate recording of each user, use [individual recording](/en/meeting/server-api/guides/user-record). To stream live or let another system fetch the video, use [pushing or pulling](/en/meeting/server-api/guides/media-output).
  Not sure which one you need? Start with [Recording, pushing, or pulling: which to use](/en/meeting/server-api/guides/record-and-stream).
</Tip>

## One task, three capabilities

`task_type` is a **bit mask**. Each of the three independent capabilities takes one bit; add the values of the ones you want at the same time:

| Value | Capability | Output | How to get it |
| --- | --- | --- | --- |
| 1 | Video recording | Recording files (possibly several segments) | [Get the playback URL of a recording file](/en/meeting/server-api/mcu#get-the-playback-url-of-a-recording-file) |
| 2 | Stream mixing | Composite video and the meeting's mixed audio | Pull or push it with [media output](/en/meeting/server-api/guides/media-output) (`video=mcu`) |
| 4 | Audio recording | Audio-only file | Same as video recording |

So `3` = video recording + stream mixing, and `7` = all three.

<Warning>Don't treat `3` as a separate "hybrid mode" type. Earlier docs listed the values as "1 recording, 2 mixing, 3 hybrid", which was wrong—it left out audio recording and misrepresented how the values combine.</Warning>

<Note>The former type `8` (live stream) has been removed; passing `8` or a combination that includes `8` returns parameter error `10070` (invalid request parameters). For live streaming, use `2` (stream mixing) plus [Media output](/en/meeting/server-api/guides/media-output) to pull or push. At upgrade time, the `task_type` of historical tasks has `8` replaced with `2` (for example, `9` → `3`).</Note>

## Some tasks start automatically

This is where SMeeting differs most from the underlying SRTC: **not every recording needs you to call start manually**.
When the first person enters the meeting, the server decides whether to start a task based on the meeting's own settings:

| Meeting | Automatically started `task_type` |
| --- | --- |
| Regular meeting, `auto_record` off | None |
| Regular meeting, `auto_record` on | `1` video recording |
| **Scheduled** meeting in composite mode, `auto_record` off | `2` stream mixing |
| **Scheduled** meeting in composite mode, `auto_record` on | `3` video recording + stream mixing |

If live streaming is enabled in your deployment, a regular meeting with `auto_record` on also mixes streams and actually starts `3` (video recording + stream mixing),
so the composite video can be pulled or pushed directly. This switch is set by the deployment, not by the API. If you're not sure, ask us.

Automatically started tasks use the meeting's own `layout_data` (passed when creating or modifying the meeting) for the layout; if none is set, the server's default layout is used (`auto` by default).

So: **set `auto_record` to `true` when you create the meeting, and you don't need to manage starting and stopping recording in your business logic.**
Calling [start](/en/meeting/server-api/mcu#start-or-update-a-recording-task) manually is for cases like "deciding to record partway through the meeting".

## Calling start again for the same meeting updates the task instead of creating one

A meeting has only one in-progress task per type. Calling `start` again with different parameters changes the existing task
(for example, switching the layout). It doesn't create another task or a second recording file.

## Key differences between video recording and live streaming

| | Video recording | Live streaming (media output) |
| --- | --- | --- |
| When the URL is available | After you receive the `mcu_record_done` callback | You can pull or push while the stream mixing task is **in progress** |
| Use | Playback and archiving afterward | Distributing the video to an audience that doesn't take part in the interaction |
| URL expiration | Yes; get a new URL before each playback | Pull URLs last 24 hours by default; get a new URL before each playback |

For live pulling and pushing, see the [Media output guide](/en/meeting/server-api/guides/media-output). The `layout_data.push_url` push parameters of `mcu/start` have been removed; use `stream/push/start` instead.

<Note>To get playback URLs, wait for the [`mcu_record_done` callback](/en/meeting/server-api/guides/callbacks). Don't request them as soon as the task ends—transcoding usually isn't finished yet.</Note>

## Choosing a layout

`layout_data.layout` determines the video layout. There are two kinds:

+ **`auto` (automatic layout)**: only members with video get a view; the grid is picked by headcount and switches as people come and go. **Works for most cases.** `div_list` has no effect under `auto`
+ **Fixed layouts**: the structure does not change with headcount, and you can use `div_list` to pin specific people to specific views (see the next section)

If `layout` is omitted, the server's default layout is used (`auto` by default; the deployer can change it).

| Value | Layout | Views | Index of the large view |
| --- | --- | --- | --- |
| `auto` | Automatic: 1 person → full screen; 2–6 → `grids_2`–`grids_6`; 7–9 → `grids_9`; 10–12 → `grids_12`; 13–16 → `grids_16`; 17–20 → `grids_20`; more → `grids_25` (up to 25 people shown) | Varies | — |
| `full` | Single full-screen view | 1 | 0 |
| `grids_N` | Equal grid, where N is 2, 3, 4, 5, 6, 8, 9, 10, 12, 16, 20, or 25 (`grids_3` is a pyramid layout) | N | None, all equal |
| `right_4` | Small views on the right: large view on the left + a column of 4 small views on the right | 5 | 0 |
| `top_4` | Small views on top: a row of 4 small views on top + large view below | 5 | 4 |
| `br_7` | Bottom L-shape: large view at top left + 3 small views down the right and 4 along the bottom | 8 | 0 |
| `tl_7` | Top L-shape: 4 small views along the top and 3 down the left + large view at bottom right | 8 | 5 |
| `tb_8` | Side-by-side: two large views side by side in the middle + a row of 4 small views on top and at the bottom | 10 | 4, 5 |
| `ring_16` | Large ring: a 5×5 grid with the middle 9 cells merged into one large view, 16 small views around it | 17 | 6 |
| `ring_12` | Small ring: a 4×4 grid with the middle 4 cells merged into one large view, 12 small views around it | 13 | 5 |

Fixed layouts at a glance (the number in each view is its index `idx`; blue marks the large view):

|  |  |  |  |
| --- | --- | --- | --- |
| ![Layout full](/zh/rtc/server-api/guides/images/mcu-layout/full.svg) | ![Layout grids_2](/zh/rtc/server-api/guides/images/mcu-layout/grids_2.svg) | ![Layout grids_3](/zh/rtc/server-api/guides/images/mcu-layout/grids_3.svg) | ![Layout grids_4](/zh/rtc/server-api/guides/images/mcu-layout/grids_4.svg) |
| `full` | `grids_2` | `grids_3` | `grids_4` |
| ![Layout grids_5](/zh/rtc/server-api/guides/images/mcu-layout/grids_5.svg) | ![Layout grids_6](/zh/rtc/server-api/guides/images/mcu-layout/grids_6.svg) | ![Layout grids_8](/zh/rtc/server-api/guides/images/mcu-layout/grids_8.svg) | ![Layout grids_9](/zh/rtc/server-api/guides/images/mcu-layout/grids_9.svg) |
| `grids_5` | `grids_6` | `grids_8` | `grids_9` |
| ![Layout grids_10](/zh/rtc/server-api/guides/images/mcu-layout/grids_10.svg) | ![Layout grids_12](/zh/rtc/server-api/guides/images/mcu-layout/grids_12.svg) | ![Layout grids_16](/zh/rtc/server-api/guides/images/mcu-layout/grids_16.svg) | ![Layout grids_20](/zh/rtc/server-api/guides/images/mcu-layout/grids_20.svg) |
| `grids_10` | `grids_12` | `grids_16` | `grids_20` |
| ![Layout grids_25](/zh/rtc/server-api/guides/images/mcu-layout/grids_25.svg) | ![Layout right_4](/zh/rtc/server-api/guides/images/mcu-layout/right_4.svg) | ![Layout top_4](/zh/rtc/server-api/guides/images/mcu-layout/top_4.svg) | ![Layout br_7](/zh/rtc/server-api/guides/images/mcu-layout/br_7.svg) |
| `grids_25` | `right_4` | `top_4` | `br_7` |
| ![Layout tl_7](/zh/rtc/server-api/guides/images/mcu-layout/tl_7.svg) | ![Layout tb_8](/zh/rtc/server-api/guides/images/mcu-layout/tb_8.svg) | ![Layout ring_12](/zh/rtc/server-api/guides/images/mcu-layout/ring_12.svg) | ![Layout ring_16](/zh/rtc/server-api/guides/images/mcu-layout/ring_16.svg) |
| `tl_7` | `tb_8` | `ring_12` | `ring_16` |

<Warning>A value not in this table **does not return an error**; it is silently treated as `auto`. N in `grids_N` is not continuous (there is no 7 or 11), so check the table before spelling it out.</Warning>

**The watermark and name labels can fall back to defaults; the layout cannot.** When `layout_data` omits `watermark` / `tag`,
`watermark_type` / `window_tag_type` from the [recording settings](/en/meeting/server-api/mcu#get-recording-settings) are used. The layout, however, is not taken from that configuration—if you need a fixed layout,
pass it in `layout_data.layout` every time you start a task.

## Pinning members to specific views

`layout_data.div_list` only works with **fixed layouts**. Each element pins one view:

+ `cells[0].idx`: the view index, starting at `0`, in the same order as `<td>` cells in an HTML table (left to right, top to bottom); see the table above for the index of the large view. **It must be less than the layout's view count**
+ `uids[0]`: the person pinned to this view (use the `user_id`). If that person is not in the meeting, the view stays empty for them
+ When `cells[0].bind_share` is `true`, the view always shows the current screen share (regardless of who is sharing; `uids` is ignored). When no one is sharing, the view stays empty
+ Only the **first** entry of `cells` and of `uids` in an element is used; extras are ignored. To pin several views, put several elements in `div_list`

How the remaining views are filled depends on `polling_dur`:

| `polling_dur` | Remaining views |
| --- | --- |
| `0` (default) | **Left empty**; no one is filled in automatically |
| Greater than `0` | Filled with the other members who have video, in the order they entered the meeting; when there are more people than views, a new batch rotates in every `polling_dur` seconds (values below 5 are treated as 5) |

So if you want a fixed layout with "a few people pinned and everyone else arranged automatically", **you must set `polling_dur`**; otherwise only the pinned views show video.

Typical use: "main speaker pinned to the large view, screen share pinned to one small view, everyone else rotating through the remaining small views":

```json
{
  "layout": "right_4",
  "polling_dur": 10,
  "div_list": [
    { "cells": [{ "idx": 0 }], "uids": ["main speaker's user_id"] },
    { "cells": [{ "idx": 1, "bind_share": true }] }
  ]
}
```

## Active speaker view and speaker highlight

Two switches, both set per task (pass them when starting the task or when changing the layout mid-session). They are independent and can be used together:

+ **Active speaker view**: mark a view in `div_list` with `"bind_speaker": true`, and that view **automatically shows whoever is currently speaking**, switching as the speaker changes. Only works with **fixed layouts**; at most one such view per layout; it cannot be the same view as `bind_share`; no `uids` needed for it
+ **Speaker highlight**: when `layout_data.speaker_border` is `true`, the view of the person currently speaking gets a green border. Works with both automatic and fixed layouts

Switching rhythm of the active speaker view (fixed, not configurable):

+ A person must **keep speaking for about 1.5 seconds** before being switched in; coughs and short interjections do not trigger a switch
+ Once switched in, they **stay for at least 3 seconds**; while the person in the view is still speaking, no one else can replace them
+ It usually takes **2–3 seconds** from someone starting to speak to their video appearing (a person not shown in any other view needs their video pulled first; until then the view keeps showing the previous person, so there is no black flash)
+ Before anyone has spoken, the view shows an "Active speaker" placeholder; after that it keeps the last person who spoke until the next speaker is switched in. If that person leaves the meeting, the view returns to the placeholder
+ If the speaker is also pinned to another view, both views show them; without a camera, their avatar and name are shown

Typical use: "4-view grid, the first 3 views pinned to 3 guests, the 4th view automatically showing whoever is speaking, with speaker highlight on":

```json
{
  "layout": "grids_4",
  "speaker_border": true,
  "div_list": [
    { "cells": [{ "idx": 0 }], "uids": ["guest A's user_id"] },
    { "cells": [{ "idx": 1 }], "uids": ["guest B's user_id"] },
    { "cells": [{ "idx": 2 }], "uids": ["guest C's user_id"] },
    { "cells": [{ "idx": 3, "bind_speaker": true }] }
  ]
}
```

<Note>
Who is speaking is determined by the server from the speech levels reported by each client. Requires server v1.14.0 and compositing service 1.4.0 or later; SIP / H.323 endpoints joining through the device gateway need device gateway 1.8.0 or later to be recognized as speakers. Apps whose media route is a third-party CDN do not support these two features.
</Note>

<Warning>In a fixed layout, an invalid combination (more than one active speaker view, the same view as `bind_share`, or a view index that is negative, out of range, or repeated) returns error code `1043`. In an automatic layout `div_list` is ignored entirely, so `bind_speaker` is ignored too and no error is returned.</Warning>

## Behavior when no one is in the meeting

`layout_data.nobody_text` determines what happens when no one is in the meeting:

+ **Empty** → recording pauses (recommended, to avoid long stretches of black video)
+ **Text set** → recording continues and shows the text

## Watermark and member name labels

+ `watermark.type`: `0` default, `1` none, `2` single row, `3` multiple rows. If `watermark.text` is empty, the meeting title is used as the watermark
+ The position of member name labels is written as a combination of letters: `L` left, `R` right, `T` top, `B` bottom, which can be combined (`LB` = bottom left). **Empty means no labels**
+ Leave font size, color, and outline at their defaults; set them only when you have specific visual requirements

## Full sequence

```text
1. Optional: configure the app's default recording settings    POST /server/v1/mcu/save-record-config
2. Set auto_record when creating the meeting                   POST /server/v1/meet/create
   → the task starts automatically when the first person enters; skip to step 5
   Or: start manually partway through the meeting              POST /server/v1/mcu/start        → task_id
3. Stream mixing task running → pull / push                   POST /server/v1/stream/pull-url, stream/push/start
4. End                                                         POST /server/v1/mcu/stop
5. Get playback after the mcu_record_done callback             POST /server/v1/mcu/vod-url   (one segment by record_id)
   For all segments of the meeting                             POST /server/v1/mcu/vods-url
```

## One recording produces multiple files

**Recording is not "one recording, one file".** Two situations split it into multiple files:

+ The recording is longer than the segment limit (1 hour by default): when transcoding after the task ends, it is split into rolling segments by duration, with continuous time between segments
+ The underlying recording stops automatically partway through because there has been no audio or video for 30 seconds, and is then restarted: a new segment starts, **with a time gap between segments**

So keep three things in mind when integrating:

1. **Get URLs by `record_id`, not `task_id`.** The `mcu_record_done` callback is sent per file, so one recording sends several,
   each with its own `record_id`. `task_id` identifies the whole task and only locates the task.
2. **`vods-url` returns all segments of the meeting in one call**, sorted by segment number. Each segment includes `record_id` / `seq` / `began_at` /
   `duration` / `offset_ms`. For continuous playback, play in `seq` order and use `offset_ms` to build the progress bar.
3. **There is a time gap between a `reason=2` segment and the previous one** (recording was interrupted). Continuous playback jumps there, so it's worth showing a hint in your UI.

The four `vods-url` fields `url` / `size` / `mcu_at` / `mcu_dur` keep their meaning (`mcu_at` is this segment's start time,
`mcu_dur` is this segment's duration). If you already integrated with these fields, you don't need to change anything.

<Note>
  Recording files start transcoding and uploading only **after the task ends**. So there is a wait between stopping the recording and being able to play it,
  and longer for long recordings. To tell when a recording is playable, rely on the `mcu_record_done` callback (`is_last` is `true` on the last one),
  not on the task status changing to "ended".
</Note>

## Billing note

Video recording, stream mixing, and audio recording (as well as pushes) are server-side capabilities that incur ongoing costs. Leaving `auto_record` on means every meeting is recorded—
confirm that's what you want before going live. For manually started tasks, it's best to explicitly call stop in your meeting-ending flow.
