---
title: "AI agent integration guide"
description: "Bring your own AI (visual analysis, voice conversation, and more) into channels: register the agent, receive tasks the platform dispatches through a webhook, join as an audience member, and report alarms back. Read before building AI behavior analysis or AI proctoring features."
---

An AI agent is **an AI program you develop and deploy yourself**, such as a visual analysis service that watches camera video to tell whether someone has left their seat.
The platform dispatches it into the channel when needed: it notifies the agent to join, gives it a token, re-dispatches it if it drops, and tells it to leave when the channel ends;
when the agent detects an issue, it calls an endpoint to report an alarm, which is then sent to your backend through a callback and, with the meeting service, shown to the host in the meeting.

For each endpoint's parameters and response structure, see [AI agents](/en/rtc/server-api/ai-agent).

## Overall flow

```text
1. Register the agent        POST /server/v1/ai-agent/create        → agent_id + secret (returned only once)
2. Dispatch into a channel   POST /server/v1/ai-agent/start         → task_id
3. Platform notifies agent   POST {webhook_url}?event=agent_start   → carries rtc_token, task_token
4. Agent joins               join the channel as an audience member with rtc_token, subscribe to what it analyzes
5. Report alarms             POST {api_url}ai-agent/task/alarm      → platform sends you the alarm callback
6. End                       ai-agent/stop or channel destroyed → platform sends agent_stop and removes the agent from the channel
```

Steps 1 and 2 are called by your backend (signed with app_key, like other Server API endpoints); steps 3–6 happen between the platform and the agent.
With the meeting service, you can skip step 2: the meeting service can bring the agent in automatically when a meeting starts. See [AI agents](/en/meeting/server-api/guides/ai-agent) in SMeeting.

## Register the agent

Call [Register an AI agent](/en/rtc/server-api/ai-agent#register-an-ai-agent) with a name and the `webhook_url` that receives notifications. It returns:

+ `agent_id`: used to start and stop tasks
+ `secret`: the notification signing secret, **returned only once at registration**; configure it in the agent. If it's lost or leaked, call [Reset an AI agent's secret](/en/rtc/server-api/ai-agent#reset-an-ai-agents-secret); the old secret stops working immediately

`name` is also the agent's display name in the channel. Once disabled (`enabled: false`), no new tasks can be started; running tasks are not affected.

`webhook_url` must be reachable from the SRTC server. In self-hosted deployments, the agent is usually on the same internal network as the server, so an internal address works.

## Dispatch into a channel

Call [Start an AI agent task](/en/rtc/server-api/ai-agent#start-an-ai-agent-task) with `agent_id`, `channel`, and optionally `biz`:

+ The channel must already be open, otherwise `1024` is returned
+ `biz` is your business information (such as a meeting ID and title); the platform doesn't parse it and puts it as is into the `agent_start` notification to the agent
+ If the same agent already has an unfinished task in the same channel, no new task is started and that task is returned, so repeated calls are safe

Task status: `1` starting (dispatched, waiting for the agent to join), `2` running (the agent is in the channel), `3` ended, `4` failed.
Check it with [List AI agent tasks](/en/rtc/server-api/ai-agent#list-ai-agent-tasks); `end_reason` is the end reason.

## Receive dispatch notifications (webhook)

The platform sends POST requests to `webhook_url` in the same format as [event callbacks](/en/rtc/server-api/guides/callbacks), except that **the signing key is the `secret` you got at registration**:

```text
POST {webhook_url}?event=agent_start
Content-Type: application/json; charset=utf-8
app_id: 68b3ft51smhz0x5glscw9whm78bw57uu
nonce: m4x9k2a1b2c3d4
timestamp: 1718250917
signature: 9f2c…
```

```json
{
  "app_id": "68b3ft51smhz0x5glscw9whm78bw57uu",
  "time": 1718250917,
  "event": "agent_start",
  "data": {
    "task_id": "t3n8vx",
    "agent_id": "a8k2mq",
    "channel": "fire",
    "uid": "_agentx_ai_t3n8vx",
    "rtc_token": "eyJ…",
    "task_token": "Zk3q…",
    "api_url": "https://rtc.example.com/server/v1/",
    "biz": { "meeting_id": "m123", "title": "Bid evaluation meeting" }
  }
}
```

These notifications are **not** sent to the `cb_url` you registered with "Configure callbacks", and you don't need to subscribe to them.

### Verify the signature

```text
signature = HMACSHA256(secret, "app_id={app_id}&nonce={nonce}&timestamp={timestamp}&{rawRequestBody}")
```

The result is lowercase hex. Use the **raw bytes** of the request body you received; don't parse and re-serialize it.
Reject every request that fails verification, and also check that `timestamp` is within 5 minutes of local time to prevent replay.
Both `rtc_token` and `task_token` are credentials; don't write them to logs.

### Response

+ HTTP status `200` with the body `{"code":0}`
+ The timeout is **5 seconds**. Joining takes a few seconds, so **respond first, then join asynchronously**
+ If the response fails (non-200, non-JSON, non-zero `code`, or timeout), `agent_start` is retried 3 times; if it still fails, the task fails (`end_reason` is `notify_failed`) and an alarm is raised. `agent_stop` is retried only once

### `agent_start` — Join and start working

| Field | Description |
| --- | --- |
| `task_id` | Task ID. Unchanged when the task is re-dispatched |
| `agent_id` | Agent ID |
| `channel` | Channel |
| `uid` | The agent's uid in the channel, already in the token; use it to recognize yourself in the user list |
| `rtc_token` | Audience token; pass it directly to the SDK to join the channel |
| `task_token` | Task token; put it in the `task-token` request header when reporting alarms. Invalid once the task ends |
| `api_url` | Server API URL prefix (ending with `/`); reporting an alarm is `POST {api_url}ai-agent/task/alarm` |
| `biz` | Business information passed when the task was started, forwarded as is |

**The same `task_id` may receive `agent_start` more than once**: if the agent doesn't join the channel within 60 seconds of dispatch, or drops while running and doesn't return within 60 seconds,
the platform re-dispatches it, each time with a new `rtc_token` and `task_token`; the old ones become invalid. So manage tasks by `task_id`,
and when a new `agent_start` arrives, join again with the new token. A task is dispatched at most 3 times (including the first); if it still fails, the task fails
(`end_reason` is `join_timeout`) and an alarm is raised.

### `agent_stop` — The task has ended; leave

```json
{ "task_id": "t3n8vx", "channel": "fire", "reason": "stop" }
```

`reason`: `stop` stopped by request, `channel_destroy` channel destroyed, `notify_failed` notification couldn't be delivered, `join_timeout` the agent never joined the channel.

The platform removes the agent from the channel at the same time as it sends this notification, so the agent is disconnected even if it misses the notification. On receipt, just release the task's resources.

## Join the channel

Join the channel with `rtc_token` using any SDK; for server-side AI we recommend the [Python SDK](/en/rtc/python/quickstart), which includes tools for handling the notifications (see the example below).

+ The agent joins **as an audience member**: it only receives streams and can't publish audio or video
+ It doesn't count toward concurrency licensing; its uid starts with `_`, and clients don't show it in the user list
+ Other clients can see `ai_agent_id` and `ai_agent_kind` in its user properties `props`, which tell them which agent it is
+ After joining, subscribe to the streams to analyze, the same way as any other user

## Report alarms

When the agent detects an issue, call [Report an AI agent alarm](/en/rtc/server-api/ai-agent#report-an-ai-agent-alarm):

```text
POST {api_url}ai-agent/task/alarm
Content-Type: application/json
task-token: {task_token from agent_start}
```

```json
{
  "level": 2,
  "kind": "leave_seat",
  "brief": "Expert Alice has been away from the seat for over 30 seconds",
  "detail": "No one in view since 14:02:10",
  "target_uid": "u1001",
  "extra": { "snapshot_key": "x.jpg" }
}
```

**This endpoint isn't signed with app_key** (the agent shouldn't hold app_key); it is authenticated only by the `task-token` request header.

| Field | Description |
| --- | --- |
| `brief` | Required. One-line summary, truncated beyond 60 characters |
| `level` | `1` info, `2` warning (default), `3` critical. Info-level alarms are only recorded and called back, with no in-meeting prompt |
| `kind` | Custom alarm type; defaults to `agent_alarm` |
| `detail` | Details, truncated beyond 600 characters |
| `target_uid` | Channel user the alarm is about; omit if none |
| `extra` | Custom extra information, delivered as is with the alarm callback |

+ Only one alarm of the same `kind` for the same `target_uid` is recorded within 10 seconds; extras are ignored (success is still returned), so the agent doesn't need to deduplicate
+ `1072` is returned for an invalid token and `1073` if the task has ended; stop reporting when you get `1073`
+ The alarm is sent to your backend through the [`alarm` callback](/en/rtc/server-api/guides/callbacks#alarm-—-business-alarm), with `source` `agent` and `resource` set to the task ID;
  `extra` carries `agent_id`, `agent_name`, `task_id`, and the `extra` fields you reported
+ With the meeting service, alarms at warning level or above are also shown to in-meeting members allowed to see alarms. See [AI agents](/en/meeting/server-api/guides/ai-agent#in-meeting-alarm-prompts) in SMeeting

## Build an agent with the Python SDK

The [`srtc.agent`](/en/rtc/python/api-reference/agent) module of the Python SDK (since 0.2.7) wraps signature verification, notification parsing, and alarm reporting. It uses only the standard library,
so the webhook service can be deployed separately from the process that joins channels:

```python
import srtc
import srtc.agent as agent

SECRET = "the secret you got when registering the agent"

def on_webhook(headers, body: bytes) -> tuple[int, bytes]:
    """Called when the webhook receives a request; returns (HTTP status, response body)"""
    try:
        evt = agent.parse_webhook(headers, body, SECRET)   # verify + parse; raises srtc.SdkError on failure
    except srtc.SdkError:
        return 401, b""
    if isinstance(evt, agent.AgentStart):
        start_task(evt)      # hand off to your event loop and join asynchronously; don't wait here
    elif isinstance(evt, agent.AgentStop):
        stop_task(evt.task_id)
    return 200, agent.WEBHOOK_OK                          # respond first, then do the work


async def run_task(evt: agent.AgentStart):
    async with await srtc.Channel.join(evt.rtc_token, handler=MyHandler()) as ch:
        # subscribe to the streams to analyze, and report an alarm when you detect an issue
        await agent.report_alarm(evt, "Expert Alice has been away from the seat for over 30 seconds",
                                 kind="leave_seat", target_uid="u1001")
        ...
```

For each function's parameters and exceptions, see [srtc.agent](/en/rtc/python/api-reference/agent).

## Error codes

| Error code | Meaning | What to do |
| --- | --- | --- |
| `1069` | AI agent not found | Check `agent_id` |
| `1070` | AI agent not enabled | Call the update endpoint to set `enabled` to `true` |
| `1071` | AI task not found | Check `task_id` |
| `1072` | Invalid AI task token | Use the `task_token` from the most recent `agent_start` |
| `1073` | AI task has ended | Stop reporting and wait for a new `agent_start` |

For all error codes, see [Error codes](/en/rtc/server-api/error-codes).
