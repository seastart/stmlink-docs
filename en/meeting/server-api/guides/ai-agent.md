---
title: "AI agents and in-meeting alarms"
description: "Use AI agents in meetings: bring them in automatically when a meeting starts (ai_agents configuration) or start and stop them per meeting, and how alarms reach your backend through callbacks and the host in the meeting (meeting_alarm)."
---

An AI agent is an AI program you develop and deploy yourself (such as visual behavior analysis); the SRTC layer handles its registration, dispatch, and fallback.
**For agent registration, the webhook notification format, joining, and reporting alarms, see the SRTC [AI agent integration guide](/en/rtc/server-api/guides/ai-agent)**.
This page covers only what the meeting layer adds: when agents are brought into a meeting, and how alarms reach the meeting.

## Preparation

1. Register the agent with the SRTC Server API [Register an AI agent](/en/rtc/server-api/ai-agent#register-an-ai-agent) to get the `agent_id` and signing secret `secret`
2. Implement the agent's webhook as described in the SRTC guide: on `agent_start`, join with the `rtc_token` it contains

In a meeting, the `channel` the agent receives is the meeting ID, and `biz` is always the meeting information:

```json
{ "meeting_id": "jd8w2k", "room_no": "803707296", "title": "Project review" }
```

The agent enters as an audience member: it only receives streams, isn't shown in the member list, and doesn't count toward concurrency licensing.

## Bring the agent into a meeting

There are two ways; pick one as needed:

### Bring it in automatically when a meeting starts (recommended)

The deployer configures `app.ai_agents` on the meeting server to list the agents to bring in automatically—no code required:

```yaml
app:
  ai_agents:
    - agent_id: a8k2mq      # agent ID returned at registration
      # app_id: xxx         # applies only to this app; applies to all apps if omitted
      # on: meeting_start   # when to bring it in; currently only meeting_start (default)
```

+ The agent is brought in when the first real participant enters the meeting, exits when all real participants have left or the meeting ends, and is brought in again when someone enters
+ Applies to every meeting

### Start and stop per meeting

To use it only in some meetings, call the meeting Server API:

| Endpoint | Purpose |
| --- | --- |
| [Start an AI agent in a meeting](/en/meeting/server-api/ai-agent#start-an-ai-agent-in-a-meeting) | Pass `meeting_id` and `agent_id`; the meeting must have started. Repeated calls for the same agent in the same meeting return the existing task |
| [Stop an AI agent in a meeting](/en/meeting/server-api/ai-agent#stop-an-ai-agent-in-a-meeting) | Pass `meeting_id`, plus `task_id` or `agent_id` |
| [List AI agent tasks in a meeting](/en/meeting/server-api/ai-agent#list-ai-agent-tasks-in-a-meeting) | Query the agent tasks and their status in this meeting |

The agent also exits automatically when all real participants have left or the meeting ends.

## Alarm callback

Alarms reported by agents, agents that fail to enter the meeting, recording errors, and pushes that keep failing are all sent to your backend through the [`alarm` callback](/en/meeting/server-api/guides/callbacks#alarm-—-business-alarm).
Compared with the SRTC layer, the meeting-layer callback adds `meeting_id`, `room_no`, and `target_name`, the in-meeting display name of the member the alarm is about.

## In-meeting alarm prompts

Alarms at warning level (`2`) or above are sent **privately** as the in-meeting message `meeting_alarm` to members in the meeting who are allowed to see alarms, so clients can show a prompt:

+ When [custom roles](/en/meeting/key-concepts#custom-roles) aren't enabled: the host and co-hosts
+ When custom roles are enabled: roles configured with "In-meeting alarms" (`perms` includes `alarm`)

The message is sent privately, not broadcast, so the person an alarm is about doesn't receive it. Info-level (`1`) alarms are only called back, not shown in the meeting.

Message content: `alarm_id`, `source`, `kind`, `level`, `brief`, `detail`, `target_uid`, `target_name`, `alarm_at`, with the same meanings as in the `alarm` callback.
`target_uid` is the in-meeting user ID of the member the alarm is about, which clients can use to locate their video. How each client SDK receives it:

| Client | How to receive | Since |
| --- | --- | --- |
| Web | Room event `MEETING_ALARM` with data `MeetingAlarmEventData`; see [Events](/en/meeting/web/events) | 0.6.1 |
| WeChat Mini Program | Room event `MEETING_ALARM`; see [Events](/zh/meeting/wechat-miniprogram/events) (Chinese) | 0.2.1 |
| Android | `MeetingRoomEvent.onMeetingAlarm(alarm)`; see [MeetingRoomEvent](/en/meeting/android/api-reference/MeetingRoomEvent#onmeetingalarm-alarm) | 2.1.5 |
