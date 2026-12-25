---
title: "Recording and composite layout"
description: "Control server-side recording and stream mixing tasks from the SMeeting Swift SDK: build LayoutData and McuStartReq, start and stop tasks, change the composite layout during the meeting, query recording config and details, and handle recording state events. Read when adding a record button."
---

### Overview

The recording and compositing described on this page are both done on the server; the client only sends commands and shows the status. To save a recording directly to the local machine on macOS, see [Local recording](/en/meeting/swift/api-reference/SMeetingEngine#local-recording). Task types are distinguished by `McuTaskType`:

| Type | Description |
| --- | --- |
| `.record` | Video recording, producing a recording file |
| `.mix` | Stream mixing, compositing multiple videos into one stream for viewers to pull |
| `.mixAndRecord` | Stream mixing plus recording |
| `.audio` | Audio recording |

You can also use `MeetingCreateReq.autoRecord` when creating the meeting so that recording starts automatically once the meeting begins.

---

### Build the layout and task parameters

`LayoutData`, `McuStartReq`, and the layout's `Watermark` / `Tag` / `Cell` / `DivList` can all be constructed directly; optional parameters have default values:

```swift
// Simplest: 4-grid, everything else uses defaults
let layout = LayoutData(layout: .grids4)

// With a watermark and name tags
let layout = LayoutData(
    layout: .grids4,
    pollingDur: 0,
    watermark: Watermark(type: 2, text: "Internal meeting"),
    tag: Tag(type: "LB")
)

// Pin specified members to specified grid cells
let layout = LayoutData(
    layout: .grids4,
    divList: [
        DivList(
            cell: [Cell(idx: 0, bindShare: true, tag: Tag(type: "LB"))],
            uids: ["u1001"]
        )
    ]
)

// Active-speaker cell: cell 0 automatically shows the current speaker, and the speaker's cell gets a highlight border
let layout = LayoutData(
    layout: .grids4,
    speakerBorder: true,
    divList: [
        DivList(cell: [Cell(idx: 0, bindSpeaker: true, tag: Tag(type: "LB"))], uids: [])
    ]
)
```

<Note>
The active-speaker cell and the speaker border require rtc-backend v1.14.0 and MCU 1.4.0 or later on the server.
</Note>

These types are also `Codable`; the mapping between fields and JSON keys is in the tables below—if your layout configuration is JSON delivered by your backend, you can also decode it directly with `JSONDecoder`.

---

### Layout fields

`LayoutData`:

| Field | JSON key | Type | Description |
| --- | --- | --- | --- |
| `layout` | `layout` | `LayoutType` | Layout type, such as `auto`, `grids_4`, `right_4`, `full` |
| `pollingDur` | `polling_dur` | `Int?` | Polling interval; `0` means no polling |
| `watermark` | `watermark` | `Watermark?` | Watermark configuration |
| `speakerBorder` | `speaker_border` | `Bool?` | Speaker border highlight; `nil` is the same as `false`. When enabled, the cell of the member who is speaking gets a highlight border that follows the speaker; works in all layouts (including `auto`) and can be combined with the active-speaker cell. Available since 1.15.0 |
| `tag` | `tag` | `Tag?` | Video label (name tag) configuration |
| `divList` | `div_list` | `[DivList]?` | Logical blocks that pin specified members to specified grid cells |

`Watermark`:

| Field | JSON key | Type | Description |
| --- | --- | --- | --- |
| `type` | `type` | `Int` | `0` default, `1` none, `2` single row, `3` multiple rows |
| `text` | `text` | `String` | Specified content; empty means the meeting title is used automatically |
| `size` | `size` | `Int?` | Font size; `0` is the default |
| `color` | `color` | `String?` | Font color |
| `olColor` | `ol_color` | `String?` | Outline color |
| `olWidth` | `ol_width` | `Int?` | Outline width |

`Tag`:

| Field | JSON key | Type | Description |
| --- | --- | --- | --- |
| `type` | `type` | `String` | Combination of position letters: `L` left, `R` right, `T` top, `B` bottom |
| `text` | `text` | `String` | Specified content; empty means the in-meeting display name is used automatically |
| `size` | `size` | `Int?` | Font size |
| `color` | `color` | `String?` | Font color |
| `bgColor` | `bg_color` | `String?` | Background color |

`DivList` and `Cell`:

| Field | JSON key | Type | Description |
| --- | --- | --- | --- |
| `DivList.cell` | `cells` | `[Cell]` | Grid cells in this block. Since 1.15.0 the JSON key is `cells` (matching the server); missing values decode as an empty array |
| `DivList.uids` | `uids` | `[String]` | Members pinned in this block; missing values decode as an empty array |
| `Cell.idx` | `idx` | `Int` | Grid cell index |
| `Cell.bindShare` | `bind_share` | `Bool` | Whether to bind the shared video first |
| `Cell.bindSpeaker` | `bind_speaker` | `Bool?` | Whether this is the active-speaker cell; `nil` is the same as `false`. The cell automatically shows the member who is currently speaking. Only applies to fixed layouts (ignored for `auto`); at most one per layout; cannot be on the same cell as `bindShare`; no member needs to be specified (the block's `uids` can be empty). Available since 1.15.0 |
| `Cell.tag` | `tag` | `Tag` | Label configuration for this cell |

For all `LayoutType` enum values, see [Types](/en/meeting/swift/types#layouttype).

---

### Start and stop tasks

```swift
let req = McuStartReq(
    taskType: .mixAndRecord,
    title: "Weekly project sync",
    userName: "Alice",
    layoutData: LayoutData(layout: .grids4)
)

try await meeting.mcuStart(meetingId: meetingId, req: req)

// When stopping, specify which type of task to stop
try await meeting.mcuStop(meetingId: meetingId, taskType: .mixAndRecord)
```

`McuStartReq` fields:

| Field | JSON key | Type | Description |
| --- | --- | --- | --- |
| `taskType` | `task_type` | `McuTaskType` | Task type |
| `title` | `title` | `String` | Recording file title |
| `userName` | `user_name` | `String` | Operator name |
| `layoutData` | `layout_data` | `LayoutData` | Composite layout |

---

### Change the composite layout during the meeting

```swift
try await meeting.adminUpdateLayout(layout)
```

Requires the host / co-host role. After the change, the server recomposites with the new layout; clients currently pulling the composite video don't need to resubscribe.

---

### Query recording configuration and details

```swift
// Default recording configuration at the app level
let config = try await meeting.mcuRecordConfig()

// Recording details of a meeting
let detail = try await meeting.mcuRecordDetail(meetingId: meetingId)
```

Frequently used fields in `McuRecordDetail`:

| Field | Description |
| --- | --- |
| `taskStatus` | `McuTaskStatus`: `.waitStart` waiting to start / `.running` in progress / `.waitEnd` waiting to end / `.normal` ended normally / `.exception` ended abnormally |
| `errDesc` | The reason when it ended abnormally |
| `beganAt` / `endedAt` | Recording start / end time (Unix timestamp in seconds; 0 means not started / not ended yet) |
| `totalDuration` / `totalSize` | Total duration (seconds) and total bytes of all recording files |
| `records` | List of recording files (`[McuRecordFile]?`): one recording can produce multiple files when split by duration or resumed after an interruption; sort by `seq` for playback order, and `addr` is a presigned playback URL valid for 2 hours |

`vodKey` / `vodSize` / `mcuAt` / `mcuDur` are deprecated as of 1.4.1 (the new server no longer returns `vodKey` / `vodSize`); use `records`, `totalSize`, `beganAt`, and `totalDuration` instead.

---

### Recording state events

When the task state changes, all members in the meeting receive:

```swift
func meeting(_ meeting: SMeetingEngine, roomMcuTask data: RoomMcuTaskEventData) {
    // data.taskType   task type
    // data.taskStatus task status
    // data.errDesc    error description
    // when an enum is .unknown, data.taskTypeRaw / data.taskStatusRaw hold the server's raw values
}
```

You can also read the meeting's current recording status directly from `RoomInfo.recordStatus`, which suits initializing a "recording" badge when entering the meeting.

---

### Watch the composite video

Once a stream mixing task is running, clients can pull a single composite video instead of subscribing to members' video one by one; see [Video rendering](/en/meeting/swift/advanced/video-rendering).

---

### Related pages

+ [Meeting materials](/en/meeting/swift/advanced/resources)
+ [Video rendering](/en/meeting/swift/advanced/video-rendering)
+ [Types](/en/meeting/swift/types)
