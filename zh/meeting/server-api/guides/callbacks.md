---
title: "回调事件接入指南"
description: "会议、成员、录制状态变化时 SMeeting 通知你的业务后端：怎么接、怎么验签、每个事件的字段结构"
---

回调让你的业务后端在不轮询的前提下感知会议侧的变化。注册地址用[设置事件通知](/zh/meeting/server-api/meet#设置事件通知)，
所有事件皆可不订阅，**未订阅的事件不会推送**。

## 请求形态

我们向你注册的 `cb_url` 发 POST 请求，事件名同时出现在查询参数与请求体里：

```text
POST {你的 cb_url}?event=user_enter
Content-Type: application/json; charset=utf-8
```

```json
{
  "app_id": "68b3ft51smhz0x5glscw9whm78bw57uu",
  "time": 1718250917,
  "event": "user_enter",
  "data": { "meeting_id": "sny038", "room_no": "803707296", "user_id": "1001" }
}
```

各事件的差异只在 `data`，外层三个字段恒定。`time` 是事件发生的秒级时间戳。

## 验签（务必做）

回调请求头带的签名**与调用服务端 API 时的算法完全一致**（见[概览](/zh/meeting/server-api/overview)），
只是方向相反：这次是我们用你的 `app_key` 签名，你来验。请求头为 `app_id` / `nonce` / `timestamp` / `signature`。

不验签意味着任何人只要知道你的回调地址就能伪造事件，**请不要跳过这一步**。

## 应答要求

+ HTTP 状态码必须为 `200`
+ 响应体必须是标准 JSON：`{"code": 0}`
+ 我们的请求超时为 **10 秒**，你的处理逻辑要在此之内返回（重活请异步化）

返回非 200、返回体不是 JSON、或 `code` 非 0，都会被记为一次失败。

## 多个后台各自接收事件

同一个应用由多个业务后台共用时，可以给每个后台设置单独的回调地址：调用
[设置事件通知](/zh/meeting/server-api/meet#设置事件通知)时带上各自的 `name` 即可，互不覆盖。

```json
{ "name": "platform_a", "cb_url": "https://a.example.com/callback", "events": ["user_enter", "user_exit"] }
```

+ 不传 `name` 设置的是默认地址，与具名地址并存；默认地址之外最多再设 5 个
+ 同一个 `name` 重复设置为更新；`cb_url` 与 `events` 都为空时删除该地址
+ 每个地址只收到自己订阅的事件，失败后各自重试，互不影响；同一个 URL 登记多次时，同一事件只推一次
+ **推送不区分会议由哪个后台发起**：每个地址都会收到该应用下全部会议的事件，请按 `meeting_id` 忽略不属于自己的会议

<Note>
  `name` 参数从 SMeeting 服务端 v1.18.0 起支持，私有化部署需与 SRTC 服务端 v1.21.0 及以上一起升级；SRTC 服务端版本过低时，带 `name` 设置会直接报错。
</Note>

## 事件一览

| 事件 | 何时触发 |
| --- | --- |
| `user_enter` | 用户进入会议 |
| `user_exit` | 用户离开会议 |
| `meeting_status_change` | 会议状态变化（未开始 / 进行中 / 已结束之间流转）|
| `mcu_status_change` | 录制或合流任务的状态变化 |
| `mcu_record_done` | 一个录像文件已就绪，可以取播放地址了（一次录制多个文件时推多条） |
| `user_record_file` | 单人录像的一个文件已完成，可以取播放地址了 |
| `alarm` | 业务告警：录制任务出现异常、推流任务持续失败、AI 智能体发现异常或没能进入会议 |
| `user_mic_state_change` | 用户打开或关闭麦克风 |
| `user_camera_state_change` | 用户打开或关闭摄像头 |
| `user_extra_screen_state_change` | 用户开始或停止推送额外屏幕（客户端推送的副屏） |
| `share_state_change` | 会议的共享状态变化（开始共享 / 结束共享） |
| `device_invite_failed` | 平台邀请的设备没能入会（终端忙、拒接、无应答、呼不通、拉流失败、入会被拒等） |
| `user_online` | 用户上线：真人建立 IM 连接，或设备注册到设备网关 / 探测可达，与是否在会无关 |
| `user_offline` | 用户下线：真人 IM 断开，或设备注销 / 心跳超时 / 探测不可达，与是否在会无关 |
| `user_invite` | 平台邀请真人入会（呼叫、提醒入会、强制入会），供你用自己的 IM 通知被邀请人 |

<Note>
  订阅即生效：服务端会按你在[设置事件通知](/zh/meeting/server-api/meet#设置事件通知)时订阅的 `events` 自动开启所需的底层事件，无需部署方配置。
  这一行为从 SMeeting 服务端 v1.8.0 起生效；此前的版本中，`device_invite_failed`、`user_online` / `user_offline`、`mcu_record_done`、`mcu_alarm`（现为 `alarm`）
  还需要部署方在服务端配置 `rtc.callback_events` 里追加对应的底层事件（分别是 `agent_invite_failed`，`im_connect`、`im_disconnect`、`agent_online`、`agent_offline`，`mcu_record`，`mcu_alarm`）才会推送。
</Note>

### `user_enter` — 用户进入会议

```json
{
  "meeting_id": "sny038",
  "room_no": "803707296",
  "user_id": "1001",
  "real_name": "张三",
  "nickname": "张三",
  "role": 1
}
```

`role`：`0` 普通成员、`1` 主持人、`2` 联席主持人。

在用户真正连入会议（进入音视频频道）之后才推送：被挡在等候室里、或入会过程中途失败的不会推。

同一个 `user_id` 在多端进会时，每一端都会触发一次。

### `user_exit` — 用户离开会议

比 `user_enter` 多两个字段：

```json
{ "meeting_id": "sny038", "user_id": "1001", "reason": 1, "online": 3 }
```

+ `reason`：`1` 主动离开、`2` 被踢、`3` 被顶号、`4` 心跳超时、`5` 会议销毁、`6` 身份变成观众、`7` 设备异常断开
+ `7` 只出现在经设备网关入会的 SIP / H323 终端上：终端信令或媒体超时、网络中断等**非正常挂断**；
  终端正常挂断仍是 `1`。据此可区分会议室终端是正常挂断还是异常掉线
+ `online` 是该用户离开**后**会中的在线人数，`0` 意味着人走空了

用 `online == 0` 判断「会议实际空了」比自己维护计数可靠。

### `meeting_status_change` — 会议状态变化

```json
{ "meeting_id": "sny038", "room_no": "803707296", "from_status": 1, "to_status": 2 }
```

状态取值：`1` 未开始、`2` 进行中、`3` 已结束。带上 `from_status` 是为了让你能区分
「正常开始」（1→2）与「异常重开」这类情况。

### `mcu_status_change` — 录制任务状态变化

```json
{
  "meeting_id": "sny038",
  "task_id": "sxjgwy",
  "task_type": 1,
  "task_status": 1,
  "err_desc": "",
  "began_at": 1718250917,
  "ended_at": 0,
  "record_count": 0,
  "total_duration": 0,
  "total_size": 0
}
```

+ `task_type` 按位组合，取值见[合成录像与合流接入指南](/zh/meeting/server-api/guides/recording)
+ `task_status`：`0` 待开始、`1` 进行中、`2` 待结束、`3` 异常结束、`4` 正常结束
+ `err_desc` 只在 `task_status=3` 时有内容
+ `record_count` / `total_duration` / `total_size` 是本次录制产出的文件数、总时长（秒）、总字节

`0` 和 `2` 是过渡状态，业务侧一般只需要关心 `1`（开始了）、`3`（出错了）、`4`（结束了）。

**任务结束时这条事件里的 `record_count` 往往还是 0**：录像文件要等任务结束后才开始转码上传。
全部文件传完后会**再补发一条本事件**，那一条的计数才完整。

### `mcu_record_done` — 一个录像文件已就绪

```json
{
  "meeting_id": "sny038",
  "task_id": "sxjgwy",
  "record_id": "rc3p9w",
  "seq": 2,
  "is_last": false,
  "task_type": 1,
  "vod_size": 481920000,
  "duration": 3600,
  "offset_ms": 3600000,
  "began_at": 1718254517,
  "ended_at": 1718258117,
  "reason": 1
}
```

**这个事件才是取回放地址的正确时机。** 任务 `task_status` 变成 `4`（正常结束）时文件
往往还在转码上传，此时取地址可能拿不到东西。

**一场会议的一次录制会产出多个文件，本事件按文件推送。** 录制超过分片上限（默认 1 小时）
会按时长切段，录制中途中断后被续上也会另起一段。因此：

+ **取播放地址用 `record_id`，不是 `task_id`**，见[单个录像文件的点播地址](/zh/meeting/server-api/mcu#单个录像文件的点播地址)
+ `seq` 从 1 开始，按它排序即播放顺序；`offset_ms` 是相对整场录制开始的偏移（毫秒），做连播用
+ `reason`：`1` 按时长切段、`2` 中断后续录（**与上一片之间有时间空洞**）、`3` 结束收尾、`0` 未知
+ `is_last` 为 `true` 表示本次录制的文件已全部就绪

`duration` 是本片时长（秒），`vod_size` 是本片字节数。

<Tip>
  想一次拿到一场会议的全部可播地址，用
  [一场会议全部录像的点播地址](/zh/meeting/server-api/mcu#一场会议全部录像的点播地址)，
  它会把每一段都返回，按分片序号排好。
</Tip>

### `user_record_file` — 单人录像的一个文件已完成

```json
{
  "meeting_id": "sny038",
  "room_no": "803707296",
  "task_id": "s7nj6v",
  "file_id": "s83nz0",
  "uid": "expert_1",
  "name": "张三",
  "video": "user",
  "video_uid": "expert_1",
  "video_desc": "camera_big",
  "audio": "auto",
  "audio_uid": "",
  "audio_desc": "",
  "vod_size": 268435456,
  "began_at_ms": 1718250917000,
  "ended_at_ms": 1718254517000,
  "duration_ms": 3600000,
  "end_reason": 1
}
```

收到就可以用 `file_id` [取播放地址](/zh/meeting/server-api/record#获取录制文件播放地址)。一个人可能有多个文件，**可能不按先后到达**，请按 `began_at_ms` 排序。

+ `uid` / `name`：录的是谁、他当时的昵称；录合成画面或混音时为空
+ `end_reason`：`1` 录满切到下一个文件、`2` 停止录制、`3` 离开或掉线、`4` 停止共享、`5` 录制服务异常后恢复（与下一个文件之间可能缺一段）

见[单人录像接入指南](/zh/meeting/server-api/guides/user-record)。

### `alarm` — 业务告警

录制 / 合流任务异常、推流持续失败、AI 智能体上报异常或没能进入会议时推送。只推属于会议的告警，同一异常持续期间只推一次。

```json
{
  "meeting_id": "sny038",
  "room_no": "803707296",
  "alarm_id": "skq4n8",
  "source": "agent",
  "kind": "leave_seat",
  "level": 2,
  "resource": "t3n8vx",
  "target_uid": "1001",
  "target_name": "张三",
  "brief": "张三离开座位超过 30 秒",
  "detail": "14:02:10 起画面中无人",
  "extra": { "agent_id": "a8k2mq", "agent_name": "AI 行为分析", "task_id": "t3n8vx" },
  "alarm_at": 1718250917
}
```

| 字段 | 说明 |
| --- | --- |
| `meeting_id` / `room_no` | 会议 ID / 会议号 |
| `alarm_id` | 告警 ID |
| `source` | 告警来源：`mcu` 云录制 / 合流任务、`stream_push` 直播推流、`stream_record` 单人录像、`agent` AI 智能体 |
| `kind` | 同一来源下的细分类型：`mcu_task` 录制任务异常、`push_retry` 推流持续失败、单人录像的 `codec_unsupported` 画面编码不支持 / `record_failed` 录制持续失败 / `upload_failed` 上传失败 / `disk_low` 录制服务器磁盘不足、`agent_failed` 智能体没能进入会议；AI 智能体上报的为它自定义的类型 |
| `level` | 级别：`1` 提示、`2` 警告、`3` 严重 |
| `resource` | 告警对象：录制任务 ID / 推流任务 ID（`push_id`）/ AI 智能体任务 ID |
| `target_uid` | 告警针对的会中用户 ID，无则为空 |
| `target_name` | 告警针对的成员会中昵称，成员不在会中时为空 |
| `brief` | 一句话说明 |
| `detail` | 详细说明，只有 AI 智能体上报的告警才有 |
| `extra` | 来源特有的附加信息：录制 / 推流告警带 `task_type`、`task_status`、`title`、`gw`（任务所在网关，排查时告诉我们能快很多）等；AI 智能体告警带 `agent_id`、`agent_name`、`task_id` 及智能体上报的自定义字段 |
| `alarm_at` | 触发时间（秒级时间戳） |

告警**不代表任务已终止** —— 录制以 `mcu_status_change` 的 `task_status` 为准，推流以[推流任务列表](/zh/meeting/server-api/stream#推流任务列表)的 `status` 为准，单人录像以[录制任务列表](/zh/meeting/server-api/record#录制任务列表)的 `state` 为准。
`source` 为 `stream_push` 时 `resource` 是推流任务的 `push_id`，不是录制任务，不要拿去调 `mcu/*` 接口，见[媒体输出接入指南](/zh/meeting/server-api/guides/media-output)。

级别为警告及以上的告警，还会以会中消息 `meeting_alarm` 私发给在会且有权查看告警的成员（默认是主持人和联席主持人），
客户端 SDK 收到后可弹出提示，见 [AI 智能体](/zh/meeting/server-api/guides/ai-agent#会中告警提示)。

<Warning>
  SMeeting 服务端 v1.15.0 起，本事件取代原来的 `mcu_alarm`，`mcu_alarm` 不再推送。升级时请改订阅 `alarm` 并按上面的结构解析：
  原 `task_id` 改为 `resource`，`alarm_brief` 改为 `brief`，`task_type` / `task_status` / `title` / `gw` 移到 `extra` 里；
  推流告警原来靠 `task_type` 为 `0` 区分，现在看 `source` 是否为 `stream_push`。
</Warning>

### `user_mic_state_change` / `user_camera_state_change` / `user_extra_screen_state_change` — 用户媒体状态变化

三个事件共用同一个结构，按事件名看对应的状态字段，其余两个状态是推送时刻的快照：

```json
{
  "meeting_id": "sny038",
  "room_no": "803707296",
  "user_id": "1001",
  "real_name": "张三",
  "nickname": "张三",
  "avatar": "https://example.com/a.png",
  "role": 1,
  "device_type": 6,
  "join_at": 1718250900,
  "mic_state": 1,
  "camera_state": 2,
  "extra_screen_state": 2,
  "ts_ms": 1718250917123
}
```

+ `mic_state` / `camera_state` / `extra_screen_state`：`1` 开、`2` 关，取值与[会中人员列表](/zh/meeting/server-api/meet#查询会中人员列表)一致
+ 只在开关真正变化时推送：摄像头的大流、小流任一在发布都算开着，两路一起出现只推一次
+ 「额外屏幕」指客户端推送的额外屏幕（副屏，如远程评标场景每人常驻的第二路画面），每人各推各的、常驻，与会议共享（`share_state_change`）互不影响
+ SIP/H.323 终端的辅流共享不走本事件，它作为会议共享由 `share_state_change` 体现
+ 一次操作同时开关多个媒体时（例如进会同时开麦和摄像头），会分别推送，`ts_ms` 相同
+ 用户离会时**不再补发**关闭事件，以 `user_exit` 视为全部关闭
+ 状态以「是否在发布」为准：只在本地静音、仍在发布的麦克风不会触发关闭

### `share_state_change` — 会议共享状态变化

开始共享和结束共享都是这个事件，屏幕共享和白板共享都会推送：

```json
{
  "meeting_id": "sny038",
  "room_no": "803707296",
  "from_state": 0,
  "to_state": 1,
  "user_id": "1001",
  "nickname": "张三",
  "ts_ms": 1718250917123
}
```

+ `from_state` / `to_state`：`0` 无共享、`1` 屏幕、`2` 白板。`0→1/2` 是开始，`1/2→0` 是结束，`1↔2` 是切换共享类型
+ `user_id` 是开始或结束共享的那个人；结束时为原共享者
+ 共享者自己结束、主持人结束、主持人禁止共享、共享者离会，都会推送结束
+ 新共享者接管已掉线者的共享时，先推一条原共享者的结束，再推一条新共享者的开始
+ 申请到共享就推送「开始」，不等客户端真正推出屏幕画面
+ SIP/H.323 终端的辅流共享也是会议共享：终端本地按共享键发起时推送本事件（平台不能远程开启这类终端的共享），`user_id` 为该设备

### `device_invite_failed` — 设备邀请失败

经[邀请设备入会](/zh/rtc/server-api/agent#邀请设备入会)（`agent/invite`）邀请的设备没能入会时推送：

```json
{
  "meeting_id": "sny038",
  "room_no": "021890611",
  "device": { "type": 2, "contact": "192.168.0.18:5060", "name": "大会议室" },
  "reason": "busy",
  "code": 0,
  "msg": "SIP/2.0 486 Busy Here"
}
```

+ `meeting_id`：按 `room_no` 找到的当前会议；找不到（如会议已删除）时为空，照样推送
+ `room_no`：邀请时填的房间号
+ `device`：被邀请的设备，`type` 为设备类型（`2` SIP、`3` H.323、`4` 国标、`5` RTSP 等），`contact` 为邀请时的设备标识，`name` 为设备名称
+ `code`：`reason` 为 `join_refused` 时是入会被拒的错误码（如会议已结束），其它情况为 `0`
+ `msg`：原始说明，如 SIP 状态行、H.323 释放原因、拉流错误、服务端提示，排查时用

`reason` 取值：

| 值 | 含义 | 典型来源 |
| --- | --- | --- |
| `busy` | 终端忙 | SIP 486 / 600，H.323 用户忙 |
| `rejected` | 终端拒接 | SIP 603 / 403，H.323 拒绝 |
| `no_answer` | 无应答 | SIP 408 / 480、振铃超时，H.323 无应答 |
| `unreachable` | 呼不通 / 连不上 | 网络不可达、SIP 404 / 5xx、H.323 连接失败 |
| `stream_failed` | 拉流失败 | RTSP / 国标 / 文件打不开或没有数据 |
| `join_refused` | 入会被拒 | 设备呼通了，但会议拒绝它入会（如会议已结束），重试后仍失败 |
| `error` | 其它 | 兜底 |

+ **只对平台邀请的设备推送**，设备自己呼入（终端拨会议号进来）的失败不推
+ 同一次邀请最多推一次；设备入会成功后再掉线不算邀请失败，那走 `user_exit`（`reason` 为 `7`）
+ 已在别的会议里的设备被邀请切过来、在新会议入会被拒，同样按 `join_refused` 推送

<Warning>
  本事件需要**设备网关新版本**才会上报，通过[设置事件通知](/zh/meeting/server-api/meet#设置事件通知)订阅即可。
  SMeeting 服务端 v1.8.0 之前的版本，还需要部署方在服务端配置的 `rtc.callback_events` 里追加 `agent_invite_failed`。
</Warning>

人员呼叫的失败没有回调，判断方法见[邀请入会与移出](/zh/meeting/server-api/guides/invite-and-kickout#邀请失败怎么知道)。

### `user_online` / `user_offline` — 用户上线 / 下线

感知用户**在不在线**，与是否在会无关（进出会议看 `user_enter` / `user_exit`）。真人与设备共用这两个事件，用 `is_agent` 区分：

+ **真人**：客户端启用会外消息（如 Web 端调用 `smeeting.enableIm()`）建立 IM 连接即上线，主动断开、被踢或心跳超时即下线
+ **设备**：经设备网关接入的 SIP / H.323 终端、国标设备注册到设备网关即上线，注销或心跳超时即下线；
  IP 直连的终端由设备网关定时探测，探测得通即上线、探测不通即下线

真人上线：

```json
{
  "user_id": "1001",
  "is_agent": false,
  "device_type": 3,
  "device_id": "aacc",
  "sid": "co63jg6g54hu3b0xhtie",
  "name": "",
  "contact": ""
}
```

设备下线（`user_offline` 比 `user_online` 多 `reason`、`heartbeat_at` 两个字段，与其余字段平铺在同一层）：

```json
{
  "user_id": "_agent_sz8nk8",
  "is_agent": true,
  "device_type": 84,
  "device_id": "sz8nk8",
  "sid": "",
  "name": "大门监控",
  "contact": "34020000001320000001",
  "reason": 4,
  "heartbeat_at": 1718250917
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `user_id` | string | 真人为你的用户 ID；设备为 `_agent_` + 设备 ID，与该设备入会后 `user_enter` 里的 `user_id` 对应（国标设备按通道入会时，入会的 `user_id` 末尾还会再加 `_通道编号`） |
| `is_agent` | boolean | `true` 为设备，`false` 为真人 |
| `device_type` | integer | 真人为端类型：`1` Windows、`2` Android、`3` iOS、`4` Linux、`5` macOS、`6` WebRTC、`7` 微信小程序、`8` 鸿蒙；设备为 `80` + 设备类型：`82` SIP、`83` H.323、`84` 国标 |
| `device_id` | string | 真人为客户端上报的设备唯一 ID；设备为设备 ID，即[设备列表](/zh/rtc/server-api/agent#设备列表)里的 `id` |
| `sid` | string | 真人的 IM 会话 ID，同一用户每一端各不相同；设备为空 |
| `name` | string | 设备名称；真人为空 |
| `contact` | string | 设备标识：SIP 为注册用户名，H.323 为短号码，国标为设备编号，IP 直连设备为登记的地址；真人为空 |
| `reason` | integer | 仅 `user_offline`。下线原因：`1` 主动断开 / 设备主动注销、`2` 被踢、`3` 被顶号、`4` 心跳超时、`7` 设备探测不可达（仅 IP 直连设备） |
| `heartbeat_at` | integer | 仅 `user_offline`。设备最后一次心跳的秒级时间戳；真人为 `0` |

+ **多端登录时按连接计**：同一个真人在多端启用会外消息，每一端各推一次上线、各推一次下线，用 `sid` 区分是哪一端。
  判断「这个人是否还在线」要自己按 `user_id` 汇总各端的 `sid`，不能收到一条 `user_offline` 就认为他已离线
+ **设备按状态翻转计**：设备周期性的注册刷新、心跳不会重复推上线，只有在线 / 离线真正切换时推一次；离线后恢复心跳会再推一次上线
+ 心跳超时的下线要等超时判定，**比真实断线晚 5~7 分钟**才推送，需要真实断线时刻时以 `heartbeat_at` 为准
+ 设备不归属某个应用，所以订阅了本事件的每个应用都会收到同一台设备的上下线

<Warning>
  通过[设置事件通知](/zh/meeting/server-api/meet#设置事件通知)订阅这两个事件即可。
  SMeeting 服务端 v1.8.0 之前的版本，还需要部署方在服务端配置的 `rtc.callback_events` 里追加
  `im_connect`、`im_disconnect`（真人上下线）以及 `agent_online`、`agent_offline`（设备上下线）；只要真人或只要设备时，追加对应的两项即可。
</Warning>

### `user_invite` — 邀请真人入会

会中邀请成员、提醒入会、[邀请人员](/zh/meeting/server-api/guides/invite-and-kickout#邀请人员：call-users)（`call-users`）、预约会议开始前的自动提醒，都会推送本事件。

呼叫和提醒默认只发到我们的客户端，被邀请人要开着我们的 App / Web 才收得到。把会议页嵌进自己的 IM / OA
（见[服务端集成](/zh/meeting/ui-sdk/server-integration)）时，用户平时不开我们的客户端，就靠本事件：收到后用你自己的 IM 通知被邀请人，
对方同意后，[换免登录 token](/zh/meeting/ui-sdk/server-integration#第-2-步：换免登录-token) 并[拉起会议页](/zh/meeting/ui-sdk/server-integration#第-3-步：拉起会议页)即可。

```json
{
  "invite_type": 1,
  "meeting_id": "sny038",
  "room_no": "021890611",
  "title": "周例会",
  "from_user_id": "1001",
  "from_nickname": "张三",
  "user_ids": ["1002", "1003"],
  "expire_at": 1765700000,
  "ts_ms": 1765699880000
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `invite_type` | integer | 邀请方式：`1` 呼叫入会（应弹来电提示）、`2` 提醒入会（会议已开始或即将开始）、`3` 强制入会（不弹窗，直接拉起会议页） |
| `meeting_id` | string | 会议 ID |
| `room_no` | string | 房间号，拉起会议页时用 |
| `title` | string | 会议标题 |
| `from_user_id` | string | 邀请人的用户 ID；由服务端接口、平台后台或预约自动提醒发起时为空 |
| `from_nickname` | string | 邀请人昵称；服务端接口、平台后台发起时为「管理员」，预约自动提醒为空 |
| `user_ids` | string[] | 这次被邀请的全部用户 ID |
| `expire_at` | integer | 有效期，秒级时间戳（推送后 2 分钟）。过期后不要再弹来电、响铃，可以只当普通消息展示 |
| `ts_ms` | integer | 邀请时间，毫秒 |

+ **额外推送**：我们的客户端照常收到呼叫 / 提醒，本事件是另推给你的；同一个人如果同时开着我们的客户端，会收到两次提醒，从哪边进都可以
+ **进会不用另外授权**：邀请时被邀请人已加进参会人员，并在 30 分钟内免会议密码，拿 token 拉起会议页就能进
+ 提醒入会会去掉已经在会里的人和发起人自己；呼叫不做这层过滤
+ 一次邀请推一条，`user_ids` 里可能有多人；投屏邀请会议室大屏不推送

<Note>
  本事件在 SMeeting 服务端 v1.12.0 起提供，通过[设置事件通知](/zh/meeting/server-api/meet#设置事件通知)订阅即可，不依赖任何底层事件。
</Note>

## 幂等与重试

推送失败后最多重试 5 次，间隔依次约为 2 秒、10 秒、1 分钟、5 分钟、10 分钟；全部失败后不再推送。

网络抖动可能导致同一事件送达多次，业务侧请按 `event` + 业务主键（`meeting_id`、`task_id`、
`user_id`）做幂等。不要用 `time` 去重 —— 同一秒内可以有多个同类事件。

媒体状态与共享状态事件不保证到达顺序（例如快速开关麦克风时，「关」可能先于「开」到达）。
请以 `ts_ms`（毫秒）最大的一条为准；三个媒体状态字段是推送时刻的完整快照，直接覆盖即可。
