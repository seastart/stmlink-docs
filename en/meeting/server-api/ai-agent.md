---
title: "AI agents"
description: "Start and stop AI agents registered at the SRTC layer in a meeting; for agent registration and the webhook contract, see \"AI agents\" in the SRTC Server API"
---

{/* The API reference on this page is auto-generated from the backend source. Do not edit it by hand—changes are overwritten on the next sync.
    Edit the meeting-backend source instead; see the "对外接口文档（srvapi）" section of its README. */}

## Start an AI agent in a meeting

`POST /server/v1/ai-agent/start`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Starts an AI agent in a meeting and returns the task ID. Register the agent first with the SRTC Server API ai-agent/create;
to have it brought in automatically when the meeting starts, list it in the meeting service configuration app.ai_agents instead of calling this endpoint.

- The meeting must have started (the channel is open), otherwise error code 1024 is returned; 2101 is returned if the meeting doesn't exist, 1069 if the agent doesn't exist, and 1070 if it is disabled
- If the same agent already has an unfinished task in the same meeting, no new task is started and that task is returned
- The agent enters as an audience member: it only receives streams, isn't shown in the member list, and doesn't count toward concurrency licensing; it exits automatically when all real participants have left or the meeting ends

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
  Example: `jd8w2k`
</ParamField>

<ParamField body="agent_id" type="string" required>
  Agent ID, returned when registering with the SRTC Server API ai-agent/create
  Example: `a8k2mq`
</ParamField>


Request example:

```json
{
  "agent_id": "a8k2mq",
  "meeting_id": "jd8w2k"
}
```

**Response parameters**

<ResponseField name="task_id" type="string">
  Task ID
</ResponseField>

<ResponseField name="status" type="integer">
  Status: 1 starting, 2 running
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

## Stop an AI agent in a meeting

`POST /server/v1/ai-agent/stop`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Stops an AI agent in a meeting. Stopping a task that has already ended is treated as success; error code 1071 is returned if the task_id doesn't exist.

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
  Example: `jd8w2k`
</ParamField>

<ParamField body="task_id" type="string">
  Task ID; if omitted, the agent_id's task in this meeting is stopped
  Example: `t3n8vx`
</ParamField>

<ParamField body="agent_id" type="string">
  Agent ID; required when task_id is omitted
  Example: `a8k2mq`
</ParamField>


Request example:

```json
{
  "agent_id": "a8k2mq",
  "meeting_id": "jd8w2k",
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

## List AI agent tasks in a meeting

`POST /server/v1/ai-agent/task-list`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Queries AI agent tasks in a meeting, newest first.
status: 1 starting, 2 running, 3 ended, 4 failed.

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
  Example: `jd8w2k`
</ParamField>


Request example:

```json
{
  "meeting_id": "jd8w2k"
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
  Channel, i.e. the meeting ID
</ResponseField>

<ResponseField name="uid" type="string">
  The agent's uid in the channel
</ResponseField>

<ResponseField name="status" type="integer">
  Status: 1 starting, 2 running, 3 ended, 4 failed
</ResponseField>

<ResponseField name="dispatch_cnt" type="integer">
  Number of dispatches
</ResponseField>

<ResponseField name="joined_at" type="integer">
  Time the agent last joined the channel
</ResponseField>

<ResponseField name="ended_at" type="integer">
  End time
</ResponseField>

<ResponseField name="end_reason" type="string">
  End reason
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

