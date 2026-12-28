---
title: "MCU APIs"
description: "C++ MCU APIs of the SMeeting Windows SDK on ISMeetingChannel: start and stop the MCU composite video with layout data, and get the MCU recording configuration and recording details."
---

All of the following APIs are called on [ISMeetingChannel](/en/meeting/windows/api-reference/smeeting-channel).

---

## Start the MCU
```cpp
virtual StatusCode mcuStart(std::string laydata, Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| laydata | std::string | Layout JSON, see [Layout format](#layout-format) |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

## Stop the MCU
```cpp
virtual StatusCode mcuStop(Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

## MCU recording configuration
```cpp
virtual StatusCode mcuRecordConfig(Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

## MCU recording details
```cpp
virtual StatusCode mcuRecordDetail(Callback back = NULL) = 0;
```

**Parameters**

| Parameter | Type | Description |
| --- | --- | --- |
| back | Callback | Asynchronous callback |

**Returns**

`StatusCode` - Error code

---

## Layout format

`mcuStart` and `adminUpdateLayout` use the same layout JSON:

```json
{
  "meeting_id": "",
  "layout_data": {
    "layout": "grids_4",
    "polling_dur": 0,
    "speaker_border": true,
    "div_list": [
      { "cells": [{ "idx": 0, "bind_share": false }], "uids": ["uid1"] },
      { "cells": [{ "idx": 3, "bind_speaker": true }], "uids": [] }
    ]
  }
}
```

| Field | Description |
| --- | --- |
| layout | Layout type, e.g. `auto`, `full`, `grids_4`, `right_4` |
| polling_dur | Polling interval (seconds); 0 turns polling off |
| speaker_border | Adds a highlighted border to the member who is speaking; works with all layouts, off by default |
| div_list | Who each block shows in a fixed layout; not needed for `auto` |
| cells[].idx | Cell index, starting from 0 |
| cells[].bind_share | The cell shows the shared screen |
| cells[].bind_speaker | The cell automatically shows the current speaker. Works only with fixed layouts, at most one cell per layout, can't be used with `bind_share` in the same cell; leave `uids` empty |
| uids | UIDs of the members shown in the block |

`bind_speaker` and `speaker_border` require rtc-backend v1.14.0 and MCU 1.4.0 or later on the server. For all fields, see [MCU](/en/meeting/server-api/mcu) in the Server API.
