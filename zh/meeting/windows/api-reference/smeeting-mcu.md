---
title: "MCU 接口"
description: "Windows SMeeting SDK MCU 合成视频 C++ 接口参考"
---

以下接口均在 [ISMeetingChannel](/zh/meeting/windows/api-reference/smeeting-channel) 上调用。

---

## 启动 MCU
```cpp
virtual StatusCode mcuStart(std::string laydata, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| laydata | std::string | 布局 JSON，见[布局格式](#布局格式) |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

## 停止 MCU
```cpp
virtual StatusCode mcuStop(Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

## MCU 录制配置
```cpp
virtual StatusCode mcuRecordConfig(Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

## MCU 录制详情
```cpp
virtual StatusCode mcuRecordDetail(Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

---

## 布局格式

`mcuStart` 与 `adminUpdateLayout` 使用同样的布局 JSON：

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

| 字段 | 说明 |
| --- | --- |
| layout | 布局类型，如 `auto`、`full`、`grids_4`、`right_4` |
| polling_dur | 轮询时长（秒），0 不轮询 |
| speaker_border | 正在说话的成员画面加高亮边框，所有布局都可用，默认关闭 |
| div_list | 固定布局里每一块显示谁，`auto` 布局不需要 |
| cells[].idx | 格子序号，从 0 开始 |
| cells[].bind_share | 该格显示共享画面 |
| cells[].bind_speaker | 该格自动显示当前说话人。只对固定布局生效，一个布局最多一格，不能与 `bind_share` 用在同一格，`uids` 留空 |
| uids | 该块显示的成员 UID |

`bind_speaker` 和 `speaker_border` 需要服务端 rtc-backend v1.14.0、MCU 1.4.0 及以上版本。全部字段见服务端 API 的 [MCU](/zh/meeting/server-api/mcu)。
