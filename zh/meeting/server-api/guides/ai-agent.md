---
title: "AI 智能体与会中告警"
description: "在会议里使用 AI 智能体：会议开始时自动拉起（ai_agents 配置）或按会议 ID 启停，以及告警怎么回调给你、怎么提示给会中的主持人（meeting_alarm）。"
---

AI 智能体是你自己开发和部署的 AI 程序（如视觉行为分析），由 SRTC 层负责登记、派发和兜底。
**智能体的登记、webhook 通知格式、入会与回写告警，全部见 SRTC 的 [AI 智能体接入指南](/zh/rtc/server-api/guides/ai-agent)**，
本页只讲会议层多出来的部分：什么时候把智能体拉进会议、告警怎么到会中。

## 准备

1. 用 SRTC 服务端接口[登记 AI 智能体](/zh/rtc/server-api/ai-agent#登记-ai-智能体)，拿到 `agent_id` 与签名密钥 `secret`
2. 按 SRTC 指南实现智能体的 webhook：收到 `agent_start` 后用其中的 `rtc_token` 入会

在会议里，智能体收到的 `channel` 就是会议 ID，`biz` 固定为会议信息：

```json
{ "meeting_id": "jd8w2k", "room_no": "803707296", "title": "项目评审会" }
```

智能体以观众身份入会：只收流、不显示在成员列表里、不计入并发授权。

## 让智能体进会议

两种方式，按需选一种：

### 会议开始时自动拉起（推荐）

由部署方在会议服务端配置 `app.ai_agents`，列出要自动拉起的智能体，不用写代码：

```yaml
app:
  ai_agents:
    - agent_id: a8k2mq      # 登记时返回的智能体 ID
      # app_id: xxx         # 只对这个应用生效；不写对所有应用生效
      # on: meeting_start   # 什么时候拉起，目前只有 meeting_start（默认）
```

+ 会议里第一个真人进会时拉起，会中真人全部离开或会议结束时让它退出，有人再进会时重新拉起
+ 对每场会议都生效

### 按会议启停

只想在部分会议里使用时，调会议服务端接口：

| 接口 | 用途 |
| --- | --- |
| [在会议里启动 AI 智能体](/zh/meeting/server-api/ai-agent#在会议里启动-ai-智能体) | 传 `meeting_id` 与 `agent_id`，会议须已开始；同一会议同一智能体重复调用返回已有任务 |
| [停止会议里的 AI 智能体](/zh/meeting/server-api/ai-agent#停止会议里的-ai-智能体) | 传 `meeting_id`，再传 `task_id` 或 `agent_id` |
| [会议里的 AI 智能体任务](/zh/meeting/server-api/ai-agent#会议里的-ai-智能体任务) | 查这场会议的智能体任务与状态 |

会中真人全部离开或会议结束时，智能体同样会自动退出。

## 告警回调

智能体回写的告警、智能体没能进入会议，以及录制异常、推流持续失败，都经 [`alarm` 回调](/zh/meeting/server-api/guides/callbacks#alarm-—-业务告警)通知你的业务后端。
相比 SRTC 层，会议层的回调多了 `meeting_id`、`room_no`，以及被告警成员的会中昵称 `target_name`。

## 会中告警提示

级别为警告（`2`）及以上的告警，会以会中消息 `meeting_alarm` **私发**给在会且有权查看告警的成员，客户端可据此弹出提示：

+ 未启用[自定义角色](/zh/meeting/key-concepts#自定义角色)时：主持人、联席主持人
+ 启用自定义角色时：配置了「会中告警」（`perms` 含 `alarm`）的角色

消息只私发、不广播，被告警的人收不到针对自己的告警。提示级（`1`）的告警只回调、不进会中。

消息内容：`alarm_id`、`source`、`kind`、`level`、`brief`、`detail`、`target_uid`、`target_name`、`alarm_at`，含义同 `alarm` 回调。
`target_uid` 是被告警成员的会中用户 ID，客户端可据此定位到其画面。各端 SDK 的收法：

| 端 | 收法 | 起始版本 |
| --- | --- | --- |
| Web | 房间事件 `MEETING_ALARM`，data 为 `MeetingAlarmEventData`，见[事件参考](/zh/meeting/web/events) | 0.6.1 |
| 微信小程序 | 房间事件 `MEETING_ALARM`，见[事件参考](/zh/meeting/wechat-miniprogram/events) | 0.2.1 |
| Android | `MeetingRoomEvent.onMeetingAlarm(alarm)`，见 [MeetingRoomEvent](/zh/meeting/android/api-reference/MeetingRoomEvent#onmeetingalarm-alarm) | 2.1.5 |
