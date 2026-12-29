---
title: "单人录像接入指南"
description: "录指定的人，每人单独存成一份录像（MP4），也可以只录声音（M4A）：怎么开始、关摄像头和掉线时怎么录、怎么按人和时间找到录像"
---

每个人单独一份录像，画面是原始清晰度，带他本人的声音。
要把整场录成一个画面，用[合成录像](/zh/meeting/server-api/guides/recording)；不确定用哪种，看[录制、推流、拉流怎么选](/zh/meeting/server-api/guides/record-and-stream)。

## 最省事的做法：建会时写好名单

[创建会议](/zh/meeting/server-api/meet#创建会议)时传 `user_record`，会议开始自动录，会议结束自动停：

```json
{
  "user_record": {
    "uids": ["expert_1", "expert_2"],
    "videos": ["camera_big", "screen"]
  }
}
```

+ `uids`：录哪些人，最多 500 人，还没进会的也可以写
+ `videos`：每人录哪几路画面，`camera_big` 摄像头、`screen` 共享桌面、`extra_screen` 额外屏幕。不传只录摄像头。上例是 2 人 × 2 路 = 4 份录像
+ 会中加人、停人：用[修改会议](/zh/meeting/server-api/meet#会前修改会议)传**完整的新名单**，新加的立即开始录，去掉的停录；`uids` 传空就都不录

它和 `auto_record`（整场合成录像）互不影响，可以同时开。

## 会中临时决定录谁

[开始录制](/zh/meeting/server-api/record#开始录制)，`items` 里每一项是一份录像：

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

+ 一项 = 一路画面 + 一路声音。同一人的摄像头和桌面都要录，就写两项
+ 逐项返回 `task_id` 或错误，某一项失败不影响其它项
+ 会议须进行中，人还没进来也可以先开始，进来后自动录
+ 重复开始同样的内容，返回原来的 `task_id`，不会录两份
+ 用[停止录制](/zh/meeting/server-api/record#停止录制)停若干个或全部；会议结束时自动停止
+ **名单里的人请用修改名单来停**，名单以外的人才用停止接口

### 声音怎么录

不用传，默认就是画面里这个人的声音：麦克风和共享桌面的声音混在一起。
要改时传 `audio`：`mix` 录会议混音（须有进行中的合流任务）、`user` 录另一个人的声音（配 `audio_uid`）、`none` 不录声音。

### 只录声音

```json
{ "video": "none", "audio": "user", "audio_uid": "expert_1" }
```

得到 M4A 文件，从进会录到离开，没说话的时段是静音。

## 各种情况下录成什么样

| 情况 | 录像 |
| --- | --- |
| 人还没进来 | 等待，进来后自动开始 |
| 进来了但没开摄像头，或中途关了摄像头 | 继续录：画面为黑屏提示「摄像头已关闭」，声音照录 |
| 开着摄像头但收不到画面 | 继续录：画面为黑屏提示「视频信号中断」，声音照录 |
| 录共享桌面，但还没共享 | 等待，开始共享才录 |
| 停止共享 | 结束当前文件，再次共享时录新文件 |
| 离开或掉线 | 结束当前文件，回来后录新文件 |
| 录满 1 小时 | 自动切下一个文件，前后衔接。时长用 `segment_sec` 调 |

所以**一个人可能有多个文件**，按 `began_at_ms` 排序就是先后顺序。

<Warning>
  画面只支持 H.264。发布端用其它编码（如 VP8）时录到的是黑屏提示「视频编码不支持」，声音照录，并推送 `alarm` 回调。请让发布端使用 H.264。
</Warning>

## 找录像、播放

1. 每个文件传完，会推送 [`user_record_file` 回调](/zh/meeting/server-api/guides/callbacks#user_record_file-—-单人录像的一个文件已完成)，带 `file_id`
2. 也可以查[录制文件列表](/zh/meeting/server-api/record#录制文件列表)，按 `uid`、`video_desc` 筛选
3. 用 `file_id` [取播放地址](/zh/meeting/server-api/record#获取录制文件播放地址)。地址 2 小时有效，每次播放前重新取，不要存库

**想看「某人在 10:30 那一刻」**：查文件列表时传 `uid` 和 `at_ms`（毫秒时间戳），返回覆盖这一刻的文件，
`offset_ms` 就是要跳到的播放位置。

文件里的 `placeholders` 列出了显示黑屏提示的时段和原因，可以直接看出这个人什么时候关了摄像头。

## 看录得怎么样

[录制任务列表](/zh/meeting/server-api/record#录制任务列表)的 `state`：

| `state` | 含义 |
| --- | --- |
| `waiting` | 等人进来，或等他开始共享 |
| `recording` | 录制中 |
| `placeholder` | 录制中，但没有画面（录的是黑屏提示） |
| `retrying` | 出错，正在自动重试，原因见 `err` |
| `stopped` | 已停止 |

录制出问题时会推送 [`alarm` 回调](/zh/meeting/server-api/guides/callbacks#alarm-—-业务告警)，`source` 为 `stream_record`。

## 错误码

| 错误码 | 含义 | 处理 |
| --- | --- | --- |
| `1024` | 频道未开启 | 会议开始（有人进会）后再调；会前就定好录谁，用 `user_record` |
| `1107` | 没有可用的录制服务 | 私有化部署需部署媒体网关并启用录像模块，找部署方确认 |
| `1108` | 录制任务不存在 | 检查 `task_id` 是否属于这个会议 |
| `1109` | 录制文件不存在 | 检查 `file_id`，或文件已被删除 |

<Note>录像占用存储较多，720P 每人每小时约 0.5 GB。私有化部署请按人数、时长和保存天数预留空间，保存天数由部署方配置，默认不自动删除。</Note>
