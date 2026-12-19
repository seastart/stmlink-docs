---
title: "AI 智能体"
description: "在会议中启停 RTC 层登记的 AI 智能体；智能体的登记与 webhook 约定见 SRTC 服务端「AI 智能体」"
---

{/* 本页接口结构由后端源码自动生成，请勿手工编辑 —— 改动会在下次同步时被覆盖。
    内容一律改 meeting-backend 的源码，写法见那边 README 的「对外接口文档（srvapi）」一节。 */}

## 在会议里启动 AI 智能体

`POST /server/v1/ai-agent/start`

鉴权：需要（见[概览](/zh/meeting/server-api/overview)）

在会议里启动 AI 智能体，返回任务ID。智能体先用 SRTC 服务端接口 ai-agent/create 登记；
若想会议一开始就自动拉起，在会议服务的配置 app.ai_agents 里登记即可，不必调本接口。

- 会议须已开始（频道已开启），否则返回错误码 1024；会议不存在返回 2101；智能体不存在返回 1069，已停用返回 1070
- 同一会议同一智能体已有未结束的任务时不另起，直接返回该任务
- 智能体以观众身份入会：只收流、不在成员列表里显示、不计入并发授权；会中真人全部离开或会议结束时自动退出

**请求参数**

<ParamField body="meeting_id" type="string" required>
  会议ID
  示例：`jd8w2k`
</ParamField>

<ParamField body="agent_id" type="string" required>
  智能体ID，由 SRTC 服务端接口 ai-agent/create 登记时返回
  示例：`a8k2mq`
</ParamField>


请求示例：

```json
{
  "agent_id": "a8k2mq",
  "meeting_id": "jd8w2k"
}
```

**响应参数**

<ResponseField name="task_id" type="string">
  任务ID
</ResponseField>

<ResponseField name="status" type="integer">
  状态 1启动中 2运行中
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": {
    "status": 0,
    "task_id": ""
  }
}
```

---

## 停止会议里的 AI 智能体

`POST /server/v1/ai-agent/stop`

鉴权：需要（见[概览](/zh/meeting/server-api/overview)）

停止会议里的 AI 智能体。已结束的任务再次停止视为成功；task_id 不存在返回错误码 1071。

**请求参数**

<ParamField body="meeting_id" type="string" required>
  会议ID
  示例：`jd8w2k`
</ParamField>

<ParamField body="task_id" type="string">
  任务ID；不传时停止 agent_id 在本会议的任务
  示例：`t3n8vx`
</ParamField>

<ParamField body="agent_id" type="string">
  智能体ID，不传 task_id 时必传
  示例：`a8k2mq`
</ParamField>


请求示例：

```json
{
  "agent_id": "a8k2mq",
  "meeting_id": "jd8w2k",
  "task_id": "t3n8vx"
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

## 会议里的 AI 智能体任务

`POST /server/v1/ai-agent/task-list`

鉴权：需要（见[概览](/zh/meeting/server-api/overview)）

查询会议里的 AI 智能体任务，按创建时间倒序。
状态 status：1 启动中 2 运行中 3 已结束 4 失败。

**请求参数**

<ParamField body="meeting_id" type="string" required>
  会议ID
  示例：`jd8w2k`
</ParamField>


请求示例：

```json
{
  "meeting_id": "jd8w2k"
}
```

**响应参数**

<ResponseField name="task_id" type="string">
  任务ID
</ResponseField>

<ResponseField name="agent_id" type="string">
  智能体ID
</ResponseField>

<ResponseField name="channel" type="string">
  频道, 即会议ID
</ResponseField>

<ResponseField name="uid" type="string">
  智能体在频道里的 uid
</ResponseField>

<ResponseField name="status" type="integer">
  状态 1启动中 2运行中 3已结束 4失败
</ResponseField>

<ResponseField name="dispatch_cnt" type="integer">
  派发次数
</ResponseField>

<ResponseField name="joined_at" type="integer">
  最近一次进入频道的时间
</ResponseField>

<ResponseField name="ended_at" type="integer">
  结束时间
</ResponseField>

<ResponseField name="end_reason" type="string">
  结束原因
</ResponseField>

<ResponseField name="biz" type="any">
  启动时传入的业务信息
</ResponseField>

<ResponseField name="created_at" type="integer">
  创建时间
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": [
    {
      "agent_id": "",
      "biz": null,
      "channel": "",
      "created_at": 0,
      "dispatch_cnt": 0,
      "end_reason": "",
      "ended_at": 0,
      "joined_at": 0,
      "status": 0,
      "task_id": "",
      "uid": ""
    }
  ]
}
```

---

