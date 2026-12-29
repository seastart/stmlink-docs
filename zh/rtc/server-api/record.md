---
title: "单人录像"
description: "录指定的人，每人单独存成文件（MP4，只录声音时为 M4A）：启停、文件列表与播放地址；整场合成一个画面见「合成录像与合流」"
---

{/* 本页接口结构由后端源码自动生成，请勿手工编辑 —— 改动会在下次同步时被覆盖。
    内容一律改 rtc-backend 的源码，写法见那边 README 的「对外接口文档（srvapi）」一节。 */}

## 开始录制

`POST /server/v1/stream/record/start`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

录指定的人，每人单独存成文件（MP4，只录声音时为 M4A）。要整场合成一个画面的录像，用「合成录像与合流」。

- 人还没进会也可以先开始，进会后自动录；离会结束当前文件，回来后接着录新文件。
- 录摄像头时，中途关了摄像头不会断：画面变成黑屏提示，声音照录。录共享桌面时，停止共享就结束当前文件。
- 同一频道里录同样的内容重复调用，返回原来的 task_id，不会重复录。
- 逐项返回结果，某一项失败不影响其它项。
- 频道销毁时自动停止。每个文件传完后回调 stream_record_file。

**请求参数**

<ParamField body="channel" type="string" required>
  频道，须已开启（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="items" type="array<object>" required>
  要录的内容，每项建一个任务，一次最多 200 项。同一人的摄像头和桌面都要录就写两项
  <Expandable title="元素字段">
    <ParamField body="video" type="string" required>
      录什么画面：user 某个人的画面、mcu 房间合成画面（频道内须有进行中的合流任务）、none 只录声音
      示例：`user`
    </ParamField>

    <ParamField body="video_uid" type="string">
      video 为 user 时必填：录谁（仅支持大小写字母、数字、下划线 _ 与连字符 -）
      示例：`1001`
    </ParamField>

    <ParamField body="video_desc" type="string">
      video 为 user 时必填：录哪一路，camera_big 摄像头、screen 共享桌面、extra_screen 额外屏幕（最大长度 50）
      示例：`camera_big`
    </ParamField>

    <ParamField body="audio" type="string">
      录什么声音：auto 跟随画面（默认，录某人画面时就是他本人的声音）、mix 房间混音、user 某个人的声音、none 不要声音。只录声音时不能用 auto
      示例：`auto`
    </ParamField>

    <ParamField body="audio_uid" type="string">
      audio 为 user 时必填：录谁的声音（仅支持大小写字母、数字、下划线 _ 与连字符 -）
      示例：`1001`
    </ParamField>

    <ParamField body="audio_desc" type="string">
      只录其中一路声音时指定，如 mic；不传则把此人的麦克风和共享声音混在一起（最大长度 50）
      示例：`mic`
    </ParamField>

  </Expandable>
</ParamField>

<ParamField body="segment_sec" type="integer">
  单个文件最长多久（秒），到点自动切下一个，默认 3600
  示例：`3600`
</ParamField>


请求示例：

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

**响应参数**

<ResponseField name="task_id" type="string">
  录制任务ID，失败时为空
  示例：`p7k2xq`
</ResponseField>

<ResponseField name="code" type="integer">
  0 成功，其它为错误码
</ResponseField>

<ResponseField name="msg" type="string">
  失败原因，成功时为空
</ResponseField>


响应示例：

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

## 停止录制

`POST /server/v1/stream/record/stop`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

可传 task_ids 停止若干个，或传 all 停止该频道全部。已停止的再停算成功；
任何一个 task_id 不存在则返回 1108，此时一个都不停。最后一个文件会在停止后上传完成。

**请求参数**

<ParamField body="channel" type="string" required>
  频道（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="task_ids" type="array<string>">
  要停止的录制任务ID，all 为 true 时忽略（最大长度 200）
  示例：`["p7k2xq"]`
</ParamField>

<ParamField body="all" type="boolean">
  停止该频道全部录制任务
  示例：`false`
</ParamField>


请求示例：

```json
{
  "all": false,
  "channel": "fire",
  "task_ids": [
    "p7k2xq"
  ]
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 录制任务列表

`POST /server/v1/stream/record/list`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

查看录制任务和当前状态，按创建时间倒序。

**请求参数**

<ParamField body="channel" type="string" required>
  频道（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="task_id" type="string">
  只看某个录制任务
  示例：`p7k2xq`
</ParamField>

<ParamField body="uid" type="string">
  只看录某个人的（最大长度 100）
  示例：`1001`
</ParamField>

<ParamField body="status" type="integer">
  1 进行中、2 已停止，不传不限
  示例：`1`
</ParamField>

<ParamField body="page" type="integer">
  页数，从1开始
  示例：`1`
</ParamField>

<ParamField body="per-page" type="integer">
  每页数据量
  示例：`10`
</ParamField>


请求示例：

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

**响应参数**

<ResponseField name="task_id" type="string">
  录制任务ID
  示例：`p7k2xq`
</ResponseField>

<ResponseField name="channel" type="string">
  频道
  示例：`fire`
</ResponseField>

<ResponseField name="uid" type="string">
  录的是谁；录合成画面或房间混音时为空
  示例：`1001`
</ResponseField>

<ResponseField name="video" type="string">
  画面来源 mcu 合成画面 / user 某个用户 / none 只录声音
</ResponseField>

<ResponseField name="video_uid" type="string">
  video 为 user 时录谁的画面
  示例：`1001`
</ResponseField>

<ResponseField name="video_desc" type="string">
  video 为 user 时录哪路画面
  示例：`camera_big`
</ResponseField>

<ResponseField name="audio" type="string">
  声音来源 auto 跟随画面 / mix 房间混音 / user 某个用户 / none 不要声音
</ResponseField>

<ResponseField name="audio_uid" type="string">
  audio 为 user 时录谁的声音
  示例：`1001`
</ResponseField>

<ResponseField name="audio_desc" type="string">
  只录哪路声音，空表示混合此人的麦克风与共享声音
  示例：`mic`
</ResponseField>

<ResponseField name="segment_sec" type="integer">
  单个文件最长多久（秒）
  示例：`3600`
</ResponseField>

<ResponseField name="status" type="integer">
  任务状态：1 进行中、2 已停止
  示例：`1`
</ResponseField>

<ResponseField name="state" type="string">
  当前在做什么：waiting 等人进会或开始共享、recording 录制中、placeholder 录制中但没有画面（录的是黑屏提示，声音照录）、 retrying 出错重试中（原因见 err）、stopped 已停止
  示例：`recording`
</ResponseField>

<ResponseField name="err" type="string">
  当前的问题，正常时为空
</ResponseField>

<ResponseField name="file_count" type="integer">
  已生成的文件数
  示例：`3`
</ResponseField>

<ResponseField name="total_size" type="integer">
  文件总大小（字节）
</ResponseField>

<ResponseField name="total_duration_ms" type="integer">
  文件总时长（毫秒）
</ResponseField>

<ResponseField name="created_at" type="integer">
  创建时间，秒级时间戳
  示例：`1718194666`
</ResponseField>

<ResponseField name="started_at" type="integer">
  开始录制时间（首次真正开录），秒级时间戳；0 表示还没录到
  示例：`1718194667`
</ResponseField>

<ResponseField name="ended_at" type="integer">
  停止时间，秒级时间戳；0 表示未停止
  示例：`1718198266`
</ResponseField>


响应示例：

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

## 录制文件列表

`POST /server/v1/stream/record/list-file`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

已上传完成的录像文件，按开始时间排序。

想看「某人在某个时刻」的录像：传 uid 和 at_ms，返回覆盖该时刻的文件，offset_ms 就是要跳到的播放位置。

**请求参数**

<ParamField body="channel" type="string" required>
  频道（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="task_id" type="string">
  只看某个录制任务的文件
  示例：`p7k2xq`
</ParamField>

<ParamField body="uid" type="string">
  只看录某个人的（最大长度 100）
  示例：`1001`
</ParamField>

<ParamField body="video_desc" type="string">
  只看某一路画面的（最大长度 50）
  示例：`camera_big`
</ParamField>

<ParamField body="at_ms" type="integer">
  只返回覆盖这一时刻的文件，毫秒时间戳；同时返回该时刻在文件里的播放位置 offset_ms
  示例：`1718194791000`
</ParamField>

<ParamField body="page" type="integer">
  页数，从1开始
  示例：`1`
</ParamField>

<ParamField body="per-page" type="integer">
  每页数据量
  示例：`10`
</ParamField>


请求示例：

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

**响应参数**

<ResponseField name="file_id" type="string">
  文件ID，取播放地址、删除时用
  示例：`p7k2xq`
</ResponseField>

<ResponseField name="task_id" type="string">
  所属录制任务ID
</ResponseField>

<ResponseField name="channel" type="string">
  频道
  示例：`fire`
</ResponseField>

<ResponseField name="uid" type="string">
  录的是谁；录合成画面或房间混音时为空
  示例：`1001`
</ResponseField>

<ResponseField name="name" type="string">
  录制时的会中昵称
  示例：`张三`
</ResponseField>

<ResponseField name="video" type="string">
  画面来源 mcu 合成画面 / user 某个用户 / none 只录声音
</ResponseField>

<ResponseField name="video_uid" type="string">
  video 为 user 时录谁的画面
  示例：`1001`
</ResponseField>

<ResponseField name="video_desc" type="string">
  video 为 user 时录哪路画面
  示例：`camera_big`
</ResponseField>

<ResponseField name="audio" type="string">
  声音来源 auto 跟随画面 / mix 房间混音 / user 某个用户 / none 不要声音
</ResponseField>

<ResponseField name="audio_uid" type="string">
  audio 为 user 时录谁的声音
  示例：`1001`
</ResponseField>

<ResponseField name="audio_desc" type="string">
  只录哪路声音，空表示混合此人的麦克风与共享声音
  示例：`mic`
</ResponseField>

<ResponseField name="vod_size" type="integer">
  文件大小（字节）
</ResponseField>

<ResponseField name="began_at_ms" type="integer">
  文件开始时间，毫秒时间戳
  示例：`1718194666000`
</ResponseField>

<ResponseField name="ended_at_ms" type="integer">
  文件结束时间，毫秒时间戳
  示例：`1718198266000`
</ResponseField>

<ResponseField name="duration_ms" type="integer">
  时长（毫秒）
  示例：`3600000`
</ResponseField>

<ResponseField name="offset_ms" type="integer">
  按 at_ms 查询时，该时刻在文件里的播放位置（毫秒）；没传 at_ms 时为 0
  示例：`125000`
</ResponseField>

<ResponseField name="placeholders" type="array<object>">
  没有画面、显示黑屏提示的时段；空数组表示全程有画面
  <Expandable title="元素字段">
    <ResponseField name="from_ms" type="integer">
      起点，相对文件开头（毫秒）
      示例：`60000`
    </ResponseField>

    <ResponseField name="to_ms" type="integer">
      终点，相对文件开头（毫秒）
      示例：`95000`
    </ResponseField>

    <ResponseField name="reason" type="string">
      原因：camera_off 摄像头已关闭、no_signal 收不到画面、codec_unsupported 画面编码不支持
      示例：`camera_off`
    </ResponseField>

  </Expandable>
</ResponseField>

<ResponseField name="end_reason" type="integer">
  结束原因：1 录满切到下一个文件、2 任务停止、3 离会或掉线、4 停止共享、5 录制服务异常后恢复
  示例：`1`
</ResponseField>


响应示例：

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
      "name": "张三",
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

## 获取录制文件播放地址

`POST /server/v1/stream/record/vod-url`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

地址有效期 2 小时，每次播放前重新获取，不要存库。

**请求参数**

<ParamField body="channel" type="string">
  频道，不传不限；传了则文件须属于该频道（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="file_id" type="string" required>
  录制文件ID
  示例：`p7k2xq`
</ParamField>

<ParamField body="is_lan" type="boolean">
  是否返回内网地址，默认返回外网地址
</ParamField>


请求示例：

```json
{
  "channel": "fire",
  "file_id": "p7k2xq",
  "is_lan": false
}
```

**响应参数**

<ResponseField name="file_id" type="string">
  文件ID
</ResponseField>

<ResponseField name="addr" type="string">
  播放地址，有效期 2 小时；批量获取时签发失败的为空
</ResponseField>

<ResponseField name="vod_size" type="integer">
  文件大小（字节）
</ResponseField>

<ResponseField name="duration_ms" type="integer">
  时长（毫秒）
</ResponseField>


响应示例：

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

## 批量获取录制文件播放地址

`POST /server/v1/stream/record/vod-url/batch`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

一次最多 50 个。个别文件签发失败时该条 addr 为空，不影响其它。

**请求参数**

<ParamField body="channel" type="string">
  频道，不传不限；传了则文件须属于该频道（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="file_ids" type="array<string>" required>
  录制文件ID，一次最多 50 个（最大长度 50）
  示例：`["p7k2xq"]`
</ParamField>

<ParamField body="is_lan" type="boolean">
  是否返回内网地址，默认返回外网地址
</ParamField>


请求示例：

```json
{
  "channel": "fire",
  "file_ids": [
    "p7k2xq"
  ],
  "is_lan": false
}
```

**响应参数**

<ResponseField name="file_id" type="string">
  文件ID
</ResponseField>

<ResponseField name="addr" type="string">
  播放地址，有效期 2 小时；批量获取时签发失败的为空
</ResponseField>

<ResponseField name="vod_size" type="integer">
  文件大小（字节）
</ResponseField>

<ResponseField name="duration_ms" type="integer">
  时长（毫秒）
</ResponseField>


响应示例：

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

## 删除录制文件

`POST /server/v1/stream/record/del-file`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

删除后立即查不到，存储上的文件约 7 天后清理。

**请求参数**

<ParamField body="channel" type="string">
  频道，不传不限；传了则文件须属于该频道（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="file_id" type="string" required>
  录制文件ID
  示例：`p7k2xq`
</ParamField>


请求示例：

```json
{
  "channel": "fire",
  "file_id": "p7k2xq"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

