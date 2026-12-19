---
title: "AI 智能体"
description: "登记客户自己的 AI 智能体，平台通过 webhook 派发任务、智能体以观众身份入会并可回写告警"
---

{/* 本页接口结构由后端源码自动生成，请勿手工编辑 —— 改动会在下次同步时被覆盖。
    内容一律改 rtc-backend 的源码，写法见那边 README 的「对外接口文档（srvapi）」一节。 */}

## AI 智能体上报告警

`POST /server/v1/ai-agent/task/alarm`

鉴权：不需要

AI 智能体上报告警。由智能体调用：不用 app_key 签名，改为把 agent_start 通知里的 task_token 放在请求头 task-token。

- 告警记入平台告警，并经 alarm 回调（source 为 agent）通知业务系统；使用会议服务时会提示给会中有权限查看告警的人
- 同一 kind 针对同一 target_uid 10 秒内只记一条，多余的忽略（同样返回成功）
- 凭证错误返回错误码 1072，任务已结束返回 1073

**请求参数**

<ParamField body="level" type="integer">
  级别：1 提示 2 警告（默认）3 严重。提示级只留档和回调，不弹会中提示
  示例：`2`
</ParamField>

<ParamField body="kind" type="string">
  告警类型，自定义，同一类型 10 秒内对同一对象只记一条。不传为 agent_alarm（最大长度 40）
  示例：`leave_seat`
</ParamField>

<ParamField body="brief" type="string" required>
  一句话说明（超过 60 字截断）（最大长度 200）
  示例：`专家张三离开座位超过 30 秒`
</ParamField>

<ParamField body="detail" type="string">
  详细说明（超过 600 字截断）（最大长度 2000）
  示例：`14:02:10 起画面中无人`
</ParamField>

<ParamField body="target_uid" type="string">
  告警针对的频道成员 uid，无则不传（最大长度 100）
  示例：`u1001`
</ParamField>

<ParamField body="extra" type="object">
  自定义附加信息，原样随告警回调下发
  示例：`{"snapshot_key":"x.jpg"}`
</ParamField>


请求示例：

```json
{
  "brief": "专家张三离开座位超过 30 秒",
  "detail": "14:02:10 起画面中无人",
  "extra": {
    "snapshot_key": "x.jpg"
  },
  "kind": "leave_seat",
  "level": 2,
  "target_uid": "u1001"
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

## 登记 AI 智能体

`POST /server/v1/ai-agent/create`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

登记 AI 智能体，返回智能体ID与通知签名密钥（密钥只返回这一次）。

需要智能体进频道时调「启动 AI 智能体任务」，平台向 webhook_url 发 agent_start 通知，内含观众入会令牌与任务凭证，
智能体用 SDK 入会即可开始工作；任务结束时发 agent_stop。通知的请求体与签名方式和事件回调相同，只是签名密钥用这里返回的 secret。
智能体以观众身份入会，只收流，不计入并发授权。

**请求参数**

<ParamField body="name" type="string" required>
  名称，也是智能体在频道里的昵称（最大长度 50）
  示例：`AI 行为分析`
</ParamField>

<ParamField body="kind" type="string">
  类型：vision 视觉分析、voice 语音对话、custom 自定义（默认），只影响展示
  示例：`vision`
</ParamField>

<ParamField body="webhook_url" type="string" required>
  接收 agent_start / agent_stop 通知的地址，须 http:// 或 https:// 开头（最大长度 500）
  示例：`http://10.0.0.8:9000/srtc/notify`
</ParamField>

<ParamField body="enabled" type="boolean">
  是否启用，默认启用
  示例：`true`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`评标室行为分析`
</ParamField>


请求示例：

```json
{
  "enabled": true,
  "kind": "vision",
  "name": "AI 行为分析",
  "remark": "评标室行为分析",
  "webhook_url": "http://10.0.0.8:9000/srtc/notify"
}
```

**响应参数**

<ResponseField name="agent_id" type="string">
  智能体ID
</ResponseField>

<ResponseField name="secret" type="string">
  通知签名密钥，只在此时返回一次，请妥善保存并配置给智能体
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": {
    "agent_id": "",
    "secret": ""
  }
}
```

---

## 修改 AI 智能体

`POST /server/v1/ai-agent/update`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

修改 AI 智能体，只改传了的字段。智能体不存在返回错误码 1069。

**请求参数**

<ParamField body="agent_id" type="string" required>
  智能体ID
  示例：`a8k2mq`
</ParamField>

<ParamField body="name" type="string">
  名称，不传不改（最大长度 50）
</ParamField>

<ParamField body="kind" type="string">
  类型，不传不改
</ParamField>

<ParamField body="webhook_url" type="string">
  通知地址，不传不改（最大长度 500）
</ParamField>

<ParamField body="enabled" type="boolean">
  是否启用，不传不改；停用后不能再启动新任务，已在运行的不受影响
</ParamField>

<ParamField body="remark" type="string">
  备注，不传不改（最大长度 200）
</ParamField>


请求示例：

```json
{
  "agent_id": "a8k2mq",
  "enabled": false,
  "kind": "",
  "name": "",
  "remark": "",
  "webhook_url": ""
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

## 删除 AI 智能体

`POST /server/v1/ai-agent/delete`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

删除 AI 智能体，它正在运行的任务一并停止。

**请求参数**

<ParamField body="agent_id" type="string" required>
  智能体ID
  示例：`a8k2mq`
</ParamField>


请求示例：

```json
{
  "agent_id": "a8k2mq"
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

## 重置 AI 智能体密钥

`POST /server/v1/ai-agent/reset-secret`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

重置 AI 智能体的通知签名密钥，返回新密钥。旧密钥立即失效，请同步更新智能体的配置。

**请求参数**

<ParamField body="agent_id" type="string" required>
  智能体ID
  示例：`a8k2mq`
</ParamField>


请求示例：

```json
{
  "agent_id": "a8k2mq"
}
```

**响应参数**

<ResponseField name="agent_id" type="string">
  智能体ID
</ResponseField>

<ResponseField name="secret" type="string">
  通知签名密钥，只在此时返回一次，请妥善保存并配置给智能体
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": {
    "agent_id": "",
    "secret": ""
  }
}
```

---

## AI 智能体列表

`POST /server/v1/ai-agent/list`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

查询应用登记的全部 AI 智能体（不含签名密钥）。

**请求参数**

无

**响应参数**

<ResponseField name="agent_id" type="string">
  智能体ID
</ResponseField>

<ResponseField name="name" type="string">
  名称
</ResponseField>

<ResponseField name="kind" type="string">
  类型 vision/voice/custom
</ResponseField>

<ResponseField name="webhook_url" type="string">
  通知地址
</ResponseField>

<ResponseField name="enabled" type="boolean">
  是否启用
</ResponseField>

<ResponseField name="remark" type="string">
  备注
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
      "created_at": 0,
      "enabled": false,
      "kind": "",
      "name": "",
      "remark": "",
      "webhook_url": ""
    }
  ]
}
```

---

## 启动 AI 智能体任务

`POST /server/v1/ai-agent/start`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

启动 AI 智能体任务：把智能体派进频道，返回任务ID。

- 频道须已开启，否则返回错误码 1024；智能体不存在返回 1069，已停用返回 1070
- 同一频道同一智能体已有未结束的任务时不另起，直接返回该任务
- 派发后 60 秒内智能体没有进入频道、或运行中掉线 60 秒没回来，平台会重新派发，共 3 次；仍不成功则任务失败，并产生一条告警（alarm 回调，source 为 agent）
- 频道销毁时任务自动结束

**请求参数**

<ParamField body="agent_id" type="string" required>
  智能体ID
  示例：`a8k2mq`
</ParamField>

<ParamField body="channel" type="string" required>
  频道，须已开启（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="biz" type="object">
  业务信息，原样转交给智能体（在 agent_start 通知的 biz 里）
  示例：`{"meeting_id":"m123","title":"评标会"}`
</ParamField>


请求示例：

```json
{
  "agent_id": "a8k2mq",
  "biz": {
    "meeting_id": "m123",
    "title": "评标会"
  },
  "channel": "fire"
}
```

**响应参数**

<ResponseField name="task_id" type="string">
  任务ID
</ResponseField>

<ResponseField name="status" type="integer">
  状态：1 启动中 2 运行中（重复启动时返回已有任务的状态）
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

## 停止 AI 智能体任务

`POST /server/v1/ai-agent/stop`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

停止 AI 智能体任务：平台发 agent_stop 通知并把智能体移出频道。已结束的任务再次停止视为成功；task_id 不存在返回错误码 1071。

**请求参数**

<ParamField body="task_id" type="string">
  任务ID；不传时按 agent_id + channel 停止
  示例：`t3n8vx`
</ParamField>

<ParamField body="agent_id" type="string">
  智能体ID，与 channel 一起使用
  示例：`a8k2mq`
</ParamField>

<ParamField body="channel" type="string">
  频道，与 agent_id 一起使用
  示例：`fire`
</ParamField>


请求示例：

```json
{
  "agent_id": "a8k2mq",
  "channel": "fire",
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

## AI 智能体任务列表

`POST /server/v1/ai-agent/task-list`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

查询 AI 智能体任务，按创建时间倒序。

**请求参数**

<ParamField body="channel" type="string">
  频道，不传不限
  示例：`fire`
</ParamField>

<ParamField body="agent_id" type="string">
  智能体ID，不传不限
  示例：`a8k2mq`
</ParamField>

<ParamField body="status" type="integer">
  状态：1 启动中 2 运行中 3 已结束 4 失败，不传不限
  示例：`2`
</ParamField>

<ParamField body="limit" type="integer">
  返回条数，默认 50，最多 200
  示例：`50`
</ParamField>


请求示例：

```json
{
  "agent_id": "a8k2mq",
  "channel": "fire",
  "limit": 50,
  "status": 2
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
  频道
</ResponseField>

<ResponseField name="uid" type="string">
  智能体在频道里的 uid
</ResponseField>

<ResponseField name="status" type="integer">
  状态：1 启动中 2 运行中 3 已结束 4 失败
</ResponseField>

<ResponseField name="dispatch_cnt" type="integer">
  派发次数（首次加重派）
</ResponseField>

<ResponseField name="joined_at" type="integer">
  最近一次进入频道的时间，0 表示还没进来过
</ResponseField>

<ResponseField name="ended_at" type="integer">
  结束时间，0 表示未结束
</ResponseField>

<ResponseField name="end_reason" type="string">
  结束原因：stop 主动停止、channel_destroy 频道销毁、notify_failed 通知送不到、join_timeout 迟迟未进入频道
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

