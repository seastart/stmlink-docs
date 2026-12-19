---
title: "AI agents"
description: "Register your own AI agents: the platform dispatches tasks through a webhook, the agent joins the channel as an audience member, and can report alarms back"
---

{/* The API reference on this page is auto-generated from the backend source. Do not edit it by hand—changes are overwritten on the next sync.
    Edit the rtc-backend source instead; see the "对外接口文档（srvapi）" section of its README. */}

## Report an AI agent alarm

`POST /server/v1/ai-agent/task/alarm`

Authentication: not required

Reports an alarm from an AI agent. Called by the agent: instead of signing with app_key, put the task_token from the agent_start notification in the task-token request header.

- The alarm is recorded in the platform's alarms and sent to your business system through the alarm callback (source is agent); with the meeting service, it is also shown to in-meeting members allowed to see alarms
- Only one alarm of the same kind for the same target_uid is recorded within 10 seconds; extras are ignored (success is still returned)
- Error code 1072 is returned for an invalid token, and 1073 if the task has ended

**Request parameters**

<ParamField body="level" type="integer">
  Level: 1 info, 2 warning (default), 3 critical. Info-level alarms are only recorded and called back, with no in-meeting prompt
  Example: `2`
</ParamField>

<ParamField body="kind" type="string">
  Custom alarm type; only one alarm of the same type for the same target is recorded within 10 seconds. Defaults to agent_alarm (max length 40)
  Example: `leave_seat`
</ParamField>

<ParamField body="brief" type="string" required>
  One-line summary (truncated beyond 60 characters) (max length 200)
  Example: `Expert Alice has been away from the seat for over 30 seconds`
</ParamField>

<ParamField body="detail" type="string">
  Details (truncated beyond 600 characters) (max length 2000)
  Example: `No one in view since 14:02:10`
</ParamField>

<ParamField body="target_uid" type="string">
  uid of the channel user the alarm is about; omit if none (max length 100)
  Example: `u1001`
</ParamField>

<ParamField body="extra" type="object">
  Custom extra information, delivered as is with the alarm callback
  Example: `{"snapshot_key":"x.jpg"}`
</ParamField>


Request example:

```json
{
  "brief": "Expert Alice has been away from the seat for over 30 seconds",
  "detail": "No one in view since 14:02:10",
  "extra": {
    "snapshot_key": "x.jpg"
  },
  "kind": "leave_seat",
  "level": 2,
  "target_uid": "u1001"
}
```

**Response parameters**

`data` is null

Response example:

```json
{
  "code": 0,
  "data": null
}
```

---

## Register an AI agent

`POST /server/v1/ai-agent/create`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Registers an AI agent and returns the agent ID and the notification signing secret (the secret is returned only this once).

When you need the agent in a channel, call "Start an AI agent task"; the platform sends an agent_start notification to webhook_url containing an audience token and a task token,
and the agent starts working once it joins with an SDK; agent_stop is sent when the task ends. Notifications use the same request body and signing as event callbacks, except that the signing key is the secret returned here.
The agent joins as an audience member: it only receives streams and doesn't count toward concurrency licensing.

**Request parameters**

<ParamField body="name" type="string" required>
  Name, also used as the agent's display name in the channel (max length 50)
  Example: `AI behavior analysis`
</ParamField>

<ParamField body="kind" type="string">
  Type: vision (visual analysis), voice (voice conversation), custom (default); affects display only
  Example: `vision`
</ParamField>

<ParamField body="webhook_url" type="string" required>
  URL that receives agent_start / agent_stop notifications; must start with http:// or https:// (max length 500)
  Example: `http://10.0.0.8:9000/srtc/notify`
</ParamField>

<ParamField body="enabled" type="boolean">
  Whether enabled; enabled by default
  Example: `true`
</ParamField>

<ParamField body="remark" type="string">
  Remarks (max length 200)
  Example: `Behavior analysis for the evaluation room`
</ParamField>


Request example:

```json
{
  "enabled": true,
  "kind": "vision",
  "name": "AI behavior analysis",
  "remark": "Behavior analysis for the evaluation room",
  "webhook_url": "http://10.0.0.8:9000/srtc/notify"
}
```

**Response parameters**

<ResponseField name="agent_id" type="string">
  Agent ID
</ResponseField>

<ResponseField name="secret" type="string">
  Notification signing secret, returned only this once; store it securely and configure it in the agent
</ResponseField>


Response example:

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

## Update an AI agent

`POST /server/v1/ai-agent/update`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Updates an AI agent; only the fields passed are changed. Error code 1069 is returned if the agent doesn't exist.

**Request parameters**

<ParamField body="agent_id" type="string" required>
  Agent ID
  Example: `a8k2mq`
</ParamField>

<ParamField body="name" type="string">
  Name; unchanged if omitted (max length 50)
</ParamField>

<ParamField body="kind" type="string">
  Type; unchanged if omitted
</ParamField>

<ParamField body="webhook_url" type="string">
  Notification URL; unchanged if omitted (max length 500)
</ParamField>

<ParamField body="enabled" type="boolean">
  Whether enabled; unchanged if omitted. Once disabled, no new tasks can be started; running tasks are not affected
</ParamField>

<ParamField body="remark" type="string">
  Remarks; unchanged if omitted (max length 200)
</ParamField>


Request example:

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

**Response parameters**

`data` is null

Response example:

```json
{
  "code": 0,
  "data": null
}
```

---

## Delete an AI agent

`POST /server/v1/ai-agent/delete`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Deletes an AI agent; its running tasks are stopped as well.

**Request parameters**

<ParamField body="agent_id" type="string" required>
  Agent ID
  Example: `a8k2mq`
</ParamField>


Request example:

```json
{
  "agent_id": "a8k2mq"
}
```

**Response parameters**

`data` is null

Response example:

```json
{
  "code": 0,
  "data": null
}
```

---

## Reset an AI agent's secret

`POST /server/v1/ai-agent/reset-secret`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Resets an AI agent's notification signing secret and returns the new one. The old secret stops working immediately; update the agent's configuration accordingly.

**Request parameters**

<ParamField body="agent_id" type="string" required>
  Agent ID
  Example: `a8k2mq`
</ParamField>


Request example:

```json
{
  "agent_id": "a8k2mq"
}
```

**Response parameters**

<ResponseField name="agent_id" type="string">
  Agent ID
</ResponseField>

<ResponseField name="secret" type="string">
  Notification signing secret, returned only this once; store it securely and configure it in the agent
</ResponseField>


Response example:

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

## List AI agents

`POST /server/v1/ai-agent/list`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Lists all AI agents registered for the app (signing secrets not included).

**Request parameters**

None

**Response parameters**

<ResponseField name="agent_id" type="string">
  Agent ID
</ResponseField>

<ResponseField name="name" type="string">
  Name
</ResponseField>

<ResponseField name="kind" type="string">
  Type: vision/voice/custom
</ResponseField>

<ResponseField name="webhook_url" type="string">
  Notification URL
</ResponseField>

<ResponseField name="enabled" type="boolean">
  Whether to turn it on
</ResponseField>

<ResponseField name="remark" type="string">
  Remarks
</ResponseField>

<ResponseField name="created_at" type="integer">
  Creation time
</ResponseField>


Response example:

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

## Start an AI agent task

`POST /server/v1/ai-agent/start`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Starts an AI agent task: dispatches the agent into the channel and returns the task ID.

- The channel must already be open, otherwise error code 1024 is returned; 1069 is returned if the agent doesn't exist, and 1070 if it is disabled
- If the same agent already has an unfinished task in the same channel, no new task is started and that task is returned
- If the agent doesn't join the channel within 60 seconds of dispatch, or drops while running and doesn't return within 60 seconds, the platform re-dispatches it, up to 3 times in total; if it still fails, the task fails and an alarm is raised (alarm callback, source is agent)
- The task ends automatically when the channel is destroyed

**Request parameters**

<ParamField body="agent_id" type="string" required>
  Agent ID
  Example: `a8k2mq`
</ParamField>

<ParamField body="channel" type="string" required>
  Channel, which must already be open (up to 64 bytes; letters, digits, underscores (_), and hyphens (-) only)
  Example: `fire`
</ParamField>

<ParamField body="biz" type="object">
  Business information, passed to the agent as is (in biz of the agent_start notification)
  Example: `{"meeting_id":"m123","title":"Bid evaluation meeting"}`
</ParamField>


Request example:

```json
{
  "agent_id": "a8k2mq",
  "biz": {
    "meeting_id": "m123",
    "title": "Bid evaluation meeting"
  },
  "channel": "fire"
}
```

**Response parameters**

<ResponseField name="task_id" type="string">
  Task ID
</ResponseField>

<ResponseField name="status" type="integer">
  Status: 1 starting, 2 running (when started again, the status of the existing task is returned)
</ResponseField>


Response example:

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

## Stop an AI agent task

`POST /server/v1/ai-agent/stop`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Stops an AI agent task: the platform sends the agent_stop notification and removes the agent from the channel. Stopping a task that has already ended is treated as success; error code 1071 is returned if the task_id doesn't exist.

**Request parameters**

<ParamField body="task_id" type="string">
  Task ID; if omitted, the task is stopped by agent_id + channel
  Example: `t3n8vx`
</ParamField>

<ParamField body="agent_id" type="string">
  Agent ID, used together with channel
  Example: `a8k2mq`
</ParamField>

<ParamField body="channel" type="string">
  Channel, used together with agent_id
  Example: `fire`
</ParamField>


Request example:

```json
{
  "agent_id": "a8k2mq",
  "channel": "fire",
  "task_id": "t3n8vx"
}
```

**Response parameters**

`data` is null

Response example:

```json
{
  "code": 0,
  "data": null
}
```

---

## List AI agent tasks

`POST /server/v1/ai-agent/task-list`

Authentication: required (see [Overview](/en/rtc/server-api/overview))

Queries AI agent tasks, newest first.

**Request parameters**

<ParamField body="channel" type="string">
  Channel; no filter if omitted
  Example: `fire`
</ParamField>

<ParamField body="agent_id" type="string">
  Agent ID; no filter if omitted
  Example: `a8k2mq`
</ParamField>

<ParamField body="status" type="integer">
  Status: 1 starting, 2 running, 3 ended, 4 failed; no filter if omitted
  Example: `2`
</ParamField>

<ParamField body="limit" type="integer">
  Number of records to return; default 50, max 200
  Example: `50`
</ParamField>


Request example:

```json
{
  "agent_id": "a8k2mq",
  "channel": "fire",
  "limit": 50,
  "status": 2
}
```

**Response parameters**

<ResponseField name="task_id" type="string">
  Task ID
</ResponseField>

<ResponseField name="agent_id" type="string">
  Agent ID
</ResponseField>

<ResponseField name="channel" type="string">
  Channel
</ResponseField>

<ResponseField name="uid" type="string">
  The agent's uid in the channel
</ResponseField>

<ResponseField name="status" type="integer">
  Status: 1 starting, 2 running, 3 ended, 4 failed
</ResponseField>

<ResponseField name="dispatch_cnt" type="integer">
  Number of dispatches (first dispatch plus re-dispatches)
</ResponseField>

<ResponseField name="joined_at" type="integer">
  Time the agent last joined the channel; 0 means it hasn't joined yet
</ResponseField>

<ResponseField name="ended_at" type="integer">
  End time; 0 means not ended
</ResponseField>

<ResponseField name="end_reason" type="string">
  End reason: stop (stopped by request), channel_destroy (channel destroyed), notify_failed (notification couldn't be delivered), join_timeout (agent never joined the channel)
</ResponseField>

<ResponseField name="biz" type="any">
  Business information passed at start
</ResponseField>

<ResponseField name="created_at" type="integer">
  Creation time
</ResponseField>


Response example:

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

