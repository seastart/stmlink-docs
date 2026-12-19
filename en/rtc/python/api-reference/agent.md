---
title: "srtc.agent"
description: "AI agent toolkit (since 0.2.7): verify and parse the webhook notifications the platform dispatches (agent_start / agent_stop) and report alarms back with the task token. Read when turning your AI into an agent the platform can dispatch into channels."
---

`srtc.agent` works with the server-side [AI agent integration](/en/rtc/server-api/guides/ai-agent): when the platform needs the agent in a channel, it POSTs the webhook you registered,
and this module verifies the signature, parses the notification, and reports alarms back. It uses only the standard library and doesn't depend on the C library, so the webhook service can be deployed separately from the process that joins channels.

```python
import srtc
import srtc.agent as agent

evt = agent.parse_webhook(headers, body, secret)     # verify + parse
if isinstance(evt, agent.AgentStart):                # join as an audience member: receive only, not counted toward concurrency
    ch = await srtc.Channel.join(evt.rtc_token, handler=MyHandler())
    await agent.report_alarm(evt, "Expert Alice has been away from the seat for over 30 seconds", target_uid="u1001", kind="leave_seat")
elif isinstance(evt, agent.AgentStop):               # the task has ended; leave the channel
    ...
# the webhook must reply HTTP 200 + agent.WEBHOOK_OK
```

---

## parse_webhook

```python
def parse_webhook(headers: Mapping[str, str], body: bytes, secret: str,
                  max_skew: int = 300) -> AgentStart | AgentStop | _Unknown
```

Verifies the webhook signature and parses the event.

| Parameter | Description |
| --- | --- |
| `headers` | Request header mapping; key names are case-insensitive (such as `self.headers` in `http.server` or `request.headers` in Flask) |
| `body` | The **raw bytes** of the request body; don't parse and re-serialize it |
| `secret` | The signing secret you got when registering the agent |
| `max_skew` | Maximum allowed difference (seconds) between the `timestamp` header and local time; beyond it, the request is treated as a replay. Pass `0` to skip the check |

**Returns:** `AgentStart`, `AgentStop`, or an unrecognized event (so older SDK versions don't fail when the platform adds events; return `WEBHOOK_OK` for it too).

**Raises:**

+ `SdkError` (`ErrorCode.TOKEN_INVALID`): invalid signature or timestamp out of range
+ `SdkError` (`ErrorCode.MESSAGE_DECODE_FAILED`): the request body isn't valid JSON

## sign

```python
def sign(app_id: str, secret: str, nonce: str, timestamp: str, body: bytes) -> str
```

Computes the signature with the platform's algorithm: `HmacSHA256(secret, "app_id=..&nonce=..&timestamp=..&" + requestBody)`, returned as lowercase hex.
`parse_webhook` already calls it; you need it only to implement verification yourself or in tests.

## report_alarm

```python
async def report_alarm(start: AgentStart, brief: str, *, level: int = ALARM_WARNING, kind: str = "",
                       detail: str = "", target_uid: str = "", extra: dict | None = None,
                       timeout: float = 10) -> None
```

Reports an alarm: it is recorded in the platform's alarms and sent to your business system through the `alarm` callback; with the meeting service, in-meeting members allowed to see alarms get a prompt.
Internally it calls the [Report an AI agent alarm](/en/rtc/server-api/ai-agent#report-an-ai-agent-alarm) endpoint with `start.api_url` and `start.task_token`.

| Parameter | Description |
| --- | --- |
| `start` | The **most recent** `AgentStart` received for this task (re-dispatching invalidates the old token) |
| `brief` | One-line summary, truncated beyond 60 characters |
| `level` | `ALARM_INFO` / `ALARM_WARNING` (default) / `ALARM_SEVERE`; info level shows no in-meeting prompt |
| `kind` | Custom alarm type; only one alarm of the same `kind` for the same `target_uid` is recorded within 10 seconds |
| `detail` | Details, truncated beyond 600 characters |
| `target_uid` | Channel user the alarm is about |
| `extra` | Custom extra information, delivered as is with the alarm callback |
| `timeout` | Request timeout (seconds) |

**Raises:** `SdkError`

+ `code` `1073`: the task has ended; stop reporting
+ `code` `1072`: invalid task token
+ `ErrorCode.CONNECTION_FAILED`: network error or non-200 HTTP status
+ `ErrorCode.INVALID_ARGUMENT`: `start` has no `api_url` or `task_token`

## report_alarm_sync

```python
def report_alarm_sync(start: AgentStart, brief: str, *, level: int = ALARM_WARNING, kind: str = "",
                      detail: str = "", target_uid: str = "", extra: dict | None = None,
                      timeout: float = 10) -> None
```

Synchronous version of `report_alarm`, with the same parameters and exceptions, for code outside the event loop (such as inference threads).

---

## AgentStart

```python
@dataclass(frozen=True)
class AgentStart:
    task_id: str
    agent_id: str
    channel: str
    uid: str
    rtc_token: str
    task_token: str
    api_url: str
    biz: Any = None
    app_id: str = ""
```

The `agent_start` notification: join and start working. The same task may receive it again when re-dispatched; the latest one wins.

| Field | Description |
| --- | --- |
| `task_id` | Task ID, unchanged when re-dispatched |
| `agent_id` | Agent ID |
| `channel` | Channel (the meeting ID when using the meeting service) |
| `uid` | uid for joining (already in the token); use it to recognize yourself in the user list |
| `rtc_token` | Audience token; pass it to `Channel.join` |
| `task_token` | Task token used when reporting alarms; invalid once the task ends |
| `api_url` | Server API URL prefix (ending with `/`) |
| `biz` | Business information passed by the initiator; `{meeting_id, room_no, title}` when using the meeting service |
| `app_id` | App ID |

## AgentStop

```python
@dataclass(frozen=True)
class AgentStop:
    task_id: str
    channel: str
    reason: str = ""
    app_id: str = ""
```

The `agent_stop` notification: the task has ended; leave (the platform also removes the agent from the channel).
`reason`: `stop` stopped by request, `channel_destroy` channel destroyed, `notify_failed` notification failed, `join_timeout` the agent never joined.

## Constants

| Constant | Value | Description |
| --- | --- | --- |
| `WEBHOOK_OK` | `b'{"code":0}'` | Success response body for the webhook, returned with HTTP 200 |
| `EVENT_START` | `"agent_start"` | Event name |
| `EVENT_STOP` | `"agent_stop"` | Event name |
| `ALARM_INFO` | `1` | Info: only recorded and called back, no in-meeting prompt |
| `ALARM_WARNING` | `2` | Warning (default) |
| `ALARM_SEVERE` | `3` | Critical |
