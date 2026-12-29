---
title: "Meeting management"
description: "Meeting scheduling before and after the meeting: create, update, cancel, and query meetings, plus attendance records and chat history"
---

{/* The API reference on this page is auto-generated from the backend source. Do not edit it by hand—changes are overwritten on the next sync.
    Edit the meeting-backend source instead; see the "对外接口文档（srvapi）" section of its README. */}

## Configure event notifications

`POST /server/v1/meet/set-callback`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Sets the callback URL for event notifications and the events to subscribe to.

The required underlying events are enabled automatically after you subscribe; no configuration by the deployer is needed.

+ Without `name`: sets the default callback URL. Each call completely overwrites the previous settings
+ With `name`: adds or updates one callback URL by name in addition to the default one, without affecting the others. If both `cb_url` and `events` are empty, that URL is deleted. Up to 5 additional URLs can be set

When multiple URLs subscribe to the same event, each URL receives its own copy and is retried independently.

**Request parameters**

<ParamField body="name" type="string">
  Callback name, used to tell callback URLs apart when multiple business backends each need to receive events. Only letters, digits, underscores, and hyphens are allowed, up to 32 characters. If omitted, the default callback URL is set
  Example: `platform_a`
</ParamField>

<ParamField body="events" type="array<string>">
  Events to subscribe to. For the available values, see the callback integration guide
  Example: `["user_enter","user_exit"]`
</ParamField>

<ParamField body="cb_url" type="string">
  Callback URL
  Example: `https://your-domain.com/callback/meeting`
</ParamField>


Request example:

```json
{
  "cb_url": "https://your-domain.com/callback/meeting",
  "events": [
    "user_enter",
    "user_exit"
  ],
  "name": "platform_a"
}
```

**Response parameters**

<ResponseField name="data" type="string">
  Response data
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": ""
}
```

---

## List meetings

`POST /server/v1/meet/list-meet`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Meeting list

**Request parameters**

<ParamField body="room_no" type="string">
  Room number
</ParamField>

<ParamField body="meeting_id" type="string">
  Meeting ID
</ParamField>

<ParamField body="meeting_ids" type="array<string>">
  Meeting ID list
</ParamField>

<ParamField body="meeting_type" type="integer">
  Filter by meeting type. 1: instant meeting, 2: scheduled meeting
</ParamField>

<ParamField body="meeting_status" type="array<integer>">
  Filter by meeting status, multiple allowed. 1: not started, 2: in progress, 3: ended
</ParamField>

<ParamField body="creator" type="string">
  Filter by creator user ID
</ParamField>

<ParamField body="begin_at" type="integer">
  Start time
</ParamField>

<ParamField body="end_at" type="integer">
  End time
</ParamField>

<ParamField body="plan_begin_at" type="integer">
  Range of scheduled meeting start time
</ParamField>

<ParamField body="plan_end_at" type="integer">
  Range of scheduled meeting start time
</ParamField>

<ParamField body="plan_time" type="integer">
  Start time (timestamp); required for scheduled meetings
</ParamField>

<ParamField body="sort" type="string">
  Sort order. Sortable field: created_at; prefix - for descending order (sortable fields: created_at)
</ParamField>

<ParamField body="page" type="integer">
  Page number, starting from 1
  Example: `1`
</ParamField>

<ParamField body="per-page" type="integer">
  Items per page
  Example: `10`
</ParamField>


Request example:

```json
{
  "begin_at": 0,
  "creator": "",
  "end_at": 0,
  "meeting_id": "",
  "meeting_ids": [
    ""
  ],
  "meeting_status": [
    0
  ],
  "meeting_type": 0,
  "page": 1,
  "per-page": 10,
  "plan_begin_at": 0,
  "plan_end_at": 0,
  "plan_time": 0,
  "room_no": "",
  "sort": ""
}
```

**Response parameters**

<ResponseField name="id" type="string">
  Meeting ID
</ResponseField>

<ResponseField name="room_no" type="string">
  Room number
</ResponseField>

<ResponseField name="title" type="string">
  Meeting title
</ResponseField>

<ResponseField name="content" type="string">
  Meeting description
</ResponseField>

<ResponseField name="meeting_status" type="integer">
  Meeting status. 1: not started, 2: in progress, 3: ended
</ResponseField>

<ResponseField name="attend_type" type="integer">
  1: unrestricted (default), 2: password required, 3: invitees only
</ResponseField>

<ResponseField name="meeting_type" type="integer">
  Meeting type. 1: instant meeting, 2: scheduled meeting
</ResponseField>

<ResponseField name="plan_time" type="integer">
  Start time (timestamp); required for scheduled meetings
</ResponseField>

<ResponseField name="plan_dur" type="integer">
  Duration (minutes); required for scheduled meetings
</ResponseField>

<ResponseField name="begin_time" type="integer">
  Start time
</ResponseField>

<ResponseField name="end_time" type="integer">
  End time
</ResponseField>

<ResponseField name="last_exit_time" type="integer">
  Timestamp when the last member exited; 0 if the meeting has not ended
</ResponseField>

<ResponseField name="entry_mute_policy" type="integer">
  Mute-on-entry option
</ResponseField>

<ResponseField name="watermark_disabled" type="boolean">
  Whether the watermark is off. false: on, true: off
</ResponseField>

<ResponseField name="screenshot_disabled" type="boolean">
  Whether screenshots are disabled. false: allowed, true: disabled
</ResponseField>

<ResponseField name="self_unmute_mic_disabled" type="boolean">
  Whether members can unmute themselves when audio is disabled in the room. false: allowed, true: not allowed
</ResponseField>

<ResponseField name="self_unmute_camera_disabled" type="boolean">
  Whether members can turn their camera back on when the camera is off for everyone in the room. false: allowed, true: not allowed
</ResponseField>

<ResponseField name="mic_disabled" type="boolean">
  Audio disabled in the room. false: allowed, true: disabled
</ResponseField>

<ResponseField name="camera_disabled" type="boolean">
  Camera off for everyone in the room. false: no, true: yes
</ResponseField>

<ResponseField name="share_disabled" type="boolean">
  Disable sharing. false: no (default), true: yes
</ResponseField>

<ResponseField name="chat_disabled" type="boolean">
  Chat disabled in the room. false: allowed, true: disabled
</ResponseField>

<ResponseField name="waiting_room_disabled" type="boolean">
  Whether the waiting room is off. false: on, true: off
</ResponseField>

<ResponseField name="enter_before_host_disabled" type="boolean">
  Block entry before the host. false: allowed, true: blocked
</ResponseField>

<ResponseField name="force_join" type="boolean">
  Force entry
</ResponseField>

<ResponseField name="locked" type="boolean">
  Lock status. false: unlocked, true: locked
</ResponseField>

<ResponseField name="extend_info" type="object">
  Extension field
</ResponseField>

<ResponseField name="creator" type="string">
  Meeting creator ID
</ResponseField>

<ResponseField name="creator_name" type="string">
  Meeting creator name
</ResponseField>

<ResponseField name="host_uid" type="string">
  Host user ID
</ResponseField>

<ResponseField name="co_hosts" type="array<string>">
  Co-host user ID list
</ResponseField>

<ResponseField name="conferee" type="array<string>">
  Invitee ID list
</ResponseField>

<ResponseField name="conferee_details" type="array<object>">
  Invitee details list
  <Expandable title="Element fields">
    <ResponseField name="user_id" type="string">
      User ID
    </ResponseField>

    <ResponseField name="real_name" type="string">
      Real name
    </ResponseField>

    <ResponseField name="nickname" type="string">
      In-meeting display name
    </ResponseField>

    <ResponseField name="avatar" type="string">
      User avatar
    </ResponseField>

    <ResponseField name="role" type="integer">
      User role. 0: regular member, 1: host, 2: co-host
    </ResponseField>

  </Expandable>
</ResponseField>

<ResponseField name="meeting_mode" type="integer">
  Meeting mode. 1: normal, 2: composite
</ResponseField>

<ResponseField name="auto_record" type="boolean">
  Whether to record automatically
</ResponseField>

<ResponseField name="layout_data" type="any">
  Layout data
</ResponseField>

<ResponseField name="record_status" type="integer">
  Recording status. 0: pending, 1: in progress, 2: stopping, 3: ended abnormally, 4: ended normally
</ResponseField>

<ResponseField name="created_at" type="integer">
  Creation time (timestamp)
</ResponseField>

<ResponseField name="updated_at" type="integer">
  Update time
</ResponseField>


Response example:

```json
{
  "_meta": {
    "currentPage": 1,
    "pageCount": 5,
    "perPage": 20,
    "totalCount": 100
  },
  "code": 0,
  "data": [
    {
      "attend_type": 0,
      "auto_record": false,
      "begin_time": 0,
      "camera_disabled": false,
      "chat_disabled": false,
      "co_hosts": [
        ""
      ],
      "conferee": [
        ""
      ],
      "conferee_details": [
        {
          "avatar": "",
          "nickname": "",
          "real_name": "",
          "role": 0,
          "user_id": ""
        }
      ],
      "content": "",
      "created_at": 0,
      "creator": "",
      "creator_name": "",
      "end_time": 0,
      "enter_before_host_disabled": false,
      "entry_mute_policy": 0,
      "extend_info": {},
      "force_join": false,
      "host_uid": "",
      "id": "",
      "last_exit_time": 0,
      "layout_data": null,
      "locked": false,
      "meeting_mode": 0,
      "meeting_status": 0,
      "meeting_type": 0,
      "mic_disabled": false,
      "plan_dur": 0,
      "plan_time": 0,
      "record_status": 0,
      "room_no": "",
      "screenshot_disabled": false,
      "self_unmute_camera_disabled": false,
      "self_unmute_mic_disabled": false,
      "share_disabled": false,
      "title": "",
      "updated_at": 0,
      "waiting_room_disabled": false,
      "watermark_disabled": false
    }
  ]
}
```

---

## List in-meeting members

`POST /server/v1/meet/list-user`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

In-meeting members

**Request parameters**

<ParamField body="room_no" type="string">
  Room number
</ParamField>

<ParamField body="meeting_id" type="string">
  Meeting ID
</ParamField>

<ParamField body="page" type="integer">
  Page number, starting from 1
  Example: `1`
</ParamField>

<ParamField body="per-page" type="integer">
  Items per page
  Example: `10`
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "page": 1,
  "per-page": 10,
  "room_no": ""
}
```

**Response parameters**

<ResponseField name="user_id" type="string">
  User ID
</ResponseField>

<ResponseField name="nickname" type="string">
  In-meeting display name
</ResponseField>

<ResponseField name="role" type="integer">
  User role. 0: regular member, 1: host, 2: co-host
</ResponseField>

<ResponseField name="mic_state" type="integer">
  Audio status. 1: on, 2: off
</ResponseField>

<ResponseField name="camera_state" type="integer">
  Video status. 1: on, 2: off
</ResponseField>

<ResponseField name="share_state" type="integer">
  Sharing status. 0: none, 1: screen, 2: whiteboard
</ResponseField>

<ResponseField name="is_kickout" type="boolean">
  Whether the member has been removed
</ResponseField>

<ResponseField name="chat_disabled" type="boolean">
  Whether chat is disabled for this member. false: allowed, true: disabled
</ResponseField>

<ResponseField name="device_type" type="integer">
  Device type. 0: unknown, 1: Windows, 2: Android, 3: iOS, 4: Linux, 5: macOS, 6: WebRTC, 7: Mini Program, 8: HarmonyOS; 80 and above: devices connected via device integration
</ResponseField>

<ResponseField name="extend_info" type="string">
  Extension field, supplied by the client when entering the meeting
</ResponseField>

<ResponseField name="join_at" type="integer">
  Entry time
</ResponseField>


Response example:

```json
{
  "_meta": {
    "currentPage": 1,
    "pageCount": 5,
    "perPage": 20,
    "totalCount": 100
  },
  "code": 0,
  "data": [
    {
      "camera_state": 0,
      "chat_disabled": false,
      "device_type": 0,
      "extend_info": "",
      "is_kickout": false,
      "join_at": 0,
      "mic_state": 0,
      "nickname": "",
      "role": 0,
      "share_state": 0,
      "user_id": ""
    }
  ]
}
```

---

## List meeting-related users

`POST /server/v1/meet/meeting-users`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Meeting-related users

**Request parameters**

<ParamField body="room_no" type="string">
  Room number
</ParamField>

<ParamField body="meeting_id" type="string">
  Meeting ID
</ParamField>

<ParamField body="page" type="integer">
  Page number, starting from 1
  Example: `1`
</ParamField>

<ParamField body="per-page" type="integer">
  Items per page
  Example: `10`
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "page": 1,
  "per-page": 10,
  "room_no": ""
}
```

**Response parameters**

<ResponseField name="user_id" type="string">
  User ID
</ResponseField>

<ResponseField name="real_name" type="string">
  Real name
</ResponseField>

<ResponseField name="nickname" type="string">
  In-meeting display name
</ResponseField>

<ResponseField name="avatar" type="string">
  User avatar
</ResponseField>

<ResponseField name="role" type="integer">
  User role. 0: regular member, 1: host, 2: co-host
</ResponseField>

<ResponseField name="is_invite" type="boolean">
  Whether invited (allowlist)
</ResponseField>

<ResponseField name="enter_at" type="integer">
  First entry time
</ResponseField>

<ResponseField name="exit_at" type="integer">
  Last exit time
</ResponseField>


Response example:

```json
{
  "_meta": {
    "currentPage": 1,
    "pageCount": 5,
    "perPage": 20,
    "totalCount": 100
  },
  "code": 0,
  "data": [
    {
      "avatar": "",
      "enter_at": 0,
      "exit_at": 0,
      "is_invite": false,
      "nickname": "",
      "real_name": "",
      "role": 0,
      "user_id": ""
    }
  ]
}
```

---

## List attendance records

`POST /server/v1/meet/list-record`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Attendance records

**Request parameters**

<ParamField body="room_no" type="string">
  Room number
</ParamField>

<ParamField body="meeting_id" type="string">
  Meeting ID
</ParamField>

<ParamField body="user_id" type="string">
  User ID
</ParamField>

<ParamField body="begin_at" type="integer">
  Start time
</ParamField>

<ParamField body="end_at" type="integer">
  End time
</ParamField>

<ParamField body="sort" type="string">
  Sort order. Sortable fields: updated_at / created_at, comma-separated; prefix - for descending order (sortable fields: updated_at, created_at)
</ParamField>

<ParamField body="page" type="integer">
  Page number, starting from 1
  Example: `1`
</ParamField>

<ParamField body="per-page" type="integer">
  Items per page
  Example: `10`
</ParamField>


Request example:

```json
{
  "begin_at": 0,
  "end_at": 0,
  "meeting_id": "",
  "page": 1,
  "per-page": 10,
  "room_no": "",
  "sort": "",
  "user_id": ""
}
```

**Response parameters**

<ResponseField name="app_id" type="string">
  App ID
</ResponseField>

<ResponseField name="meeting_id" type="string">
  Meeting ID
</ResponseField>

<ResponseField name="user_id" type="string">
  User ID
</ResponseField>

<ResponseField name="nickname" type="string">
  In-meeting display name
</ResponseField>

<ResponseField name="mobile" type="string">
  Mobile number
</ResponseField>

<ResponseField name="role" type="integer">
  User role. 0: regular member, 1: host, 2: co-host
</ResponseField>

<ResponseField name="enter_time" type="integer">
  Entry time
</ResponseField>

<ResponseField name="exit_time" type="integer">
  Exit time
</ResponseField>

<ResponseField name="device_type" type="integer">
  Device type. 0: unknown, 1: Windows, 2: Android, 3: iOS, 4: Linux, 5: macOS, 6: WebRTC, 7: Mini Program, 8: HarmonyOS; 80 and above: devices connected via device integration
</ResponseField>

<ResponseField name="extend_info" type="string">
  Extension field, supplied by the client when entering the meeting
</ResponseField>


Response example:

```json
{
  "_meta": {
    "currentPage": 1,
    "pageCount": 5,
    "perPage": 20,
    "totalCount": 100
  },
  "code": 0,
  "data": [
    {
      "app_id": "",
      "device_type": 0,
      "enter_time": 0,
      "exit_time": 0,
      "extend_info": "",
      "meeting_id": "",
      "mobile": "",
      "nickname": "",
      "role": 0,
      "user_id": ""
    }
  ]
}
```

---

## Send an in-meeting custom message

`POST /server/v1/meet/send-room-custom-message`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
</ParamField>

<ParamField body="content" type="string" required>
  Message content, up to 500 characters (max length 500)
</ParamField>

<ParamField body="target_id" type="string">
  User ID
</ParamField>


Request example:

```json
{
  "content": "",
  "meeting_id": "",
  "target_id": ""
}
```

**Response parameters**

<ResponseField name="data" type="string">
  Response data
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": ""
}
```

---

## Get meeting details

`POST /server/v1/meet/detail`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

**Request parameters**

<ParamField body="room_no" type="string">
  Room number
</ParamField>

<ParamField body="meeting_id" type="string">
  Meeting ID
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "room_no": ""
}
```

**Response parameters**

<ResponseField name="id" type="string">
  Device ID
</ResponseField>

<ResponseField name="room_no" type="string">
  Room number
</ResponseField>

<ResponseField name="title" type="string">
  Meeting title
</ResponseField>

<ResponseField name="content" type="string">
  Meeting description
</ResponseField>

<ResponseField name="meeting_status" type="integer">
  Meeting status. 1: not started, 2: in progress, 3: ended
</ResponseField>

<ResponseField name="attend_type" type="integer">
  1: unrestricted (default), 2: password required, 3: invitees only
</ResponseField>

<ResponseField name="meeting_type" type="integer">
  Meeting type. 1: instant meeting, 2: scheduled meeting
</ResponseField>

<ResponseField name="password" type="string">
  Password; required when attend_type is 2
</ResponseField>

<ResponseField name="plan_time" type="integer">
  Start time (timestamp); required for scheduled meetings
</ResponseField>

<ResponseField name="plan_dur" type="integer">
  Duration (minutes); required for scheduled meetings
</ResponseField>

<ResponseField name="begin_time" type="integer">
  Actual start time (timestamp); 0 if not started
</ResponseField>

<ResponseField name="end_time" type="integer">
  End time
</ResponseField>

<ResponseField name="last_exit_time" type="integer">
  Timestamp when the last member exited; 0 if the meeting has not ended
</ResponseField>

<ResponseField name="online_num" type="integer">
  Current number of online members
</ResponseField>

<ResponseField name="entry_mute_policy" type="integer">
  Mute on entry. 1: on (everyone is muted on entry), 2: off (follows the client's initial audio state), 3: mute beyond 6 (members entering after the first 6 are muted). Default: 3
</ResponseField>

<ResponseField name="watermark_disabled" type="boolean">
  Whether the watermark is off. false: on, true: off
</ResponseField>

<ResponseField name="screenshot_disabled" type="boolean">
  Whether screenshots are disabled. false: allowed, true: disabled
</ResponseField>

<ResponseField name="self_unmute_mic_disabled" type="boolean">
  Whether members are prevented from unmuting themselves when everyone is muted. false: not prevented, true: prevented
</ResponseField>

<ResponseField name="self_unmute_camera_disabled" type="boolean">
  Whether members are prevented from turning their camera back on when the camera is off for everyone. false: not prevented, true: prevented
</ResponseField>

<ResponseField name="mic_disabled" type="boolean">
  Mute all. false: not muted, true: muted
</ResponseField>

<ResponseField name="camera_disabled" type="boolean">
  Camera off for everyone. false: no, true: yes
</ResponseField>

<ResponseField name="share_disabled" type="boolean">
  Disable sharing. false: no (default), true: yes
</ResponseField>

<ResponseField name="chat_disabled" type="boolean">
  Whether chat is disabled for everyone. false: allowed, true: disabled
</ResponseField>

<ResponseField name="waiting_room_disabled" type="boolean">
  Whether the waiting room is off. false: on, true: off
</ResponseField>

<ResponseField name="enter_before_host_disabled" type="boolean">
  Whether others are blocked from entering before the host. false: allowed, true: blocked
</ResponseField>

<ResponseField name="force_join" type="boolean">
  Force entry
</ResponseField>

<ResponseField name="locked" type="boolean">
  Lock status; once locked, no one new can enter. false: unlocked, true: locked
</ResponseField>

<ResponseField name="extend_info" type="object">
  Extension field
</ResponseField>

<ResponseField name="creator" type="string">
  Meeting creator ID
</ResponseField>

<ResponseField name="creator_name" type="string">
  Meeting creator name
</ResponseField>

<ResponseField name="host_uid" type="string">
  Host user ID
</ResponseField>

<ResponseField name="co_hosts" type="array<string>">
  Co-host user ID list
</ResponseField>

<ResponseField name="conferee" type="array<string>">
  Invitee ID list
</ResponseField>

<ResponseField name="conferee_details" type="array<object>">
  Invitee details list
  <Expandable title="Element fields">
    <ResponseField name="user_id" type="string">
      User ID
    </ResponseField>

    <ResponseField name="real_name" type="string">
      Real name
    </ResponseField>

    <ResponseField name="nickname" type="string">
      In-meeting display name
    </ResponseField>

    <ResponseField name="avatar" type="string">
      User avatar
    </ResponseField>

    <ResponseField name="role" type="integer">
      User role. 0: regular member, 1: host, 2: co-host
    </ResponseField>

  </Expandable>
</ResponseField>

<ResponseField name="meeting_mode" type="integer">
  Meeting mode. 1: normal, 2: composite, 3: voice, 4: training, 5: sub-meeting
</ResponseField>

<ResponseField name="auto_record" type="boolean">
  Whether to record automatically
</ResponseField>

<ResponseField name="user_record" type="object">
  Automatic individual recording list; null if not set
  <Expandable title="Fields">
    <ResponseField name="uids" type="array<string>">
      Who to record (in-meeting user IDs)
      Example: `["expert_1"]`
    </ResponseField>

    <ResponseField name="videos" type="array<string>">
      Which video tracks to record for each user: camera_big for the camera, screen for the shared desktop, extra_screen for the extra screen
      Example: `["camera_big"]`
    </ResponseField>

  </Expandable>
</ResponseField>

<ResponseField name="layout_data" type="any">
  Layout data
</ResponseField>

<ResponseField name="record_status" type="integer">
  Recording status. 0: pending, 1: in progress, 2: stopping, 3: ended abnormally, 4: ended normally
</ResponseField>

<ResponseField name="created_at" type="integer">
  Creation time (timestamp)
</ResponseField>

<ResponseField name="updated_at" type="integer">
  Update time
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": {
    "attend_type": 0,
    "auto_record": false,
    "begin_time": 0,
    "camera_disabled": false,
    "chat_disabled": false,
    "co_hosts": [
      ""
    ],
    "conferee": [
      ""
    ],
    "conferee_details": [
      {
        "avatar": "",
        "nickname": "",
        "real_name": "",
        "role": 0,
        "user_id": ""
      }
    ],
    "content": "",
    "created_at": 0,
    "creator": "",
    "creator_name": "",
    "end_time": 0,
    "enter_before_host_disabled": false,
    "entry_mute_policy": 0,
    "extend_info": {},
    "force_join": false,
    "host_uid": "",
    "id": "",
    "last_exit_time": 0,
    "layout_data": null,
    "locked": false,
    "meeting_mode": 0,
    "meeting_status": 0,
    "meeting_type": 0,
    "mic_disabled": false,
    "online_num": 0,
    "password": "",
    "plan_dur": 0,
    "plan_time": 0,
    "record_status": 0,
    "room_no": "",
    "screenshot_disabled": false,
    "self_unmute_camera_disabled": false,
    "self_unmute_mic_disabled": false,
    "share_disabled": false,
    "title": "",
    "updated_at": 0,
    "user_record": {
      "uids": [
        "expert_1"
      ],
      "videos": [
        "camera_big"
      ]
    },
    "waiting_room_disabled": false,
    "watermark_disabled": false
  }
}
```

---

## Cancel a meeting

`POST /server/v1/meet/cancel`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Cancel a meeting (only before it starts)

**Request parameters**

<ParamField body="room_no" type="string">
  Room number
</ParamField>

<ParamField body="meeting_id" type="string">
  Meeting ID
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "room_no": ""
}
```

**Response parameters**

<ResponseField name="data" type="string">
  Response data
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": ""
}
```

---

## Create a meeting

`POST /server/v1/meet/create`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

**Request parameters**

<ParamField body="creator" type="string">
  Creator, i.e. the meeting host. Use the user's unique ID in your system, the same value as user_id in conferee_details
</ParamField>

<ParamField body="creator_name" type="string">
  Creator's display name
</ParamField>

<ParamField body="room_no" type="string">
  Room number (meeting number). If omitted, a random one is generated. If provided, it becomes a fixed room number of this app that can be reused, with a different host for each meeting. A room number can have only one unfinished meeting at a time (including scheduled meetings that have not started). A number not yet registered is rejected if any meeting used it within the last 90 days (max length 50)
</ParamField>

<ParamField body="title" type="string" required>
  Meeting title (max length 100)
</ParamField>

<ParamField body="content" type="string">
  Meeting description (max length 500)
</ParamField>

<ParamField body="password" type="string">
  Meeting password (max length 50)
</ParamField>

<ParamField body="meeting_type" type="integer" required>
  Meeting type. 1: instant meeting, 2: scheduled meeting
</ParamField>

<ParamField body="attend_type" type="integer">
  Entry type. 1: unrestricted, 2: password required, 3: invitees only, 4: password + allowlist
</ParamField>

<ParamField body="co_hosts" type="array<string>">
  Co-host ID list. Use the users' unique IDs in your system, the same values as user_id in conferee_details
</ParamField>

<ParamField body="conferee" type="array<string>">
  Invitee list (for compatibility with the legacy API)
</ParamField>

<ParamField body="conferee_details" type="array<object>">
  Invitee details list (new API)
  <Expandable title="Element fields">
    <ParamField body="user_id" type="string" required>
      User ID, i.e. the user's unique ID in your system
    </ParamField>

    <ParamField body="real_name" type="string">
      Real name
    </ParamField>

    <ParamField body="nickname" type="string">
      In-meeting display name; defaults to real_name if empty
    </ParamField>

    <ParamField body="avatar" type="string">
      User avatar
    </ParamField>

    <ParamField body="role" type="integer">
      User role. 0: regular member, 1: host, 2: co-host. Ignored with built-in roles: use creator to set the host and co_hosts to set co-hosts. The in-meeting role takes this value only when you use your own custom roles (external role mode); see the "Custom roles" section of "Key concepts". If omitted or 0, the role registered for this user in the user database is used; set it explicitly rather than relying on this fallback
    </ParamField>

  </Expandable>
</ParamField>

<ParamField body="plan_time" type="integer">
  Start time
</ParamField>

<ParamField body="plan_dur" type="integer">
  Duration (minutes)
</ParamField>

<ParamField body="entry_mute_policy" type="integer">
  Mute-on-entry option
</ParamField>

<ParamField body="watermark_disabled" type="boolean">
  Whether the watermark is off. false: on, true: off
</ParamField>

<ParamField body="screenshot_disabled" type="boolean">
  Whether screenshots are disabled. false: allowed, true: disabled
</ParamField>

<ParamField body="self_unmute_mic_disabled" type="boolean">
  Whether members can unmute themselves when audio is disabled in the room. false: allowed, true: not allowed
</ParamField>

<ParamField body="self_unmute_camera_disabled" type="boolean">
  Whether members can turn their camera back on when the camera is off for everyone in the room. false: allowed, true: not allowed
</ParamField>

<ParamField body="mic_disabled" type="boolean">
  Audio disabled in the room. false: allowed, true: disabled
</ParamField>

<ParamField body="camera_disabled" type="boolean">
  Camera off for everyone in the room. false: no, true: yes
</ParamField>

<ParamField body="share_disabled" type="boolean">
  Sharing disabled in the room. false: allowed, true: disabled
</ParamField>

<ParamField body="chat_disabled" type="boolean">
  Chat disabled in the room. false: allowed, true: disabled
</ParamField>

<ParamField body="waiting_room_disabled" type="boolean">
  Whether the waiting room is off. false: on, true: off
</ParamField>

<ParamField body="enter_before_host_disabled" type="boolean">
  Whether others are blocked from entering before the host. false: allowed, true: blocked
</ParamField>

<ParamField body="force_join" type="boolean">
  Whether to force entry
</ParamField>

<ParamField body="extend_info" type="object">
  Extension field: any JSON object, stored as is and delivered with the meeting info to every participant (visible to all, so do not put sensitive data in it). Reserved key: watermark, the text template of the on-screen watermark. Available variables: &#123;nickname&#125; in-meeting display name, &#123;uid&#125; user ID, &#123;room_no&#125; meeting number, &#123;date&#125; date, &#123;time&#125; time, &#123;terminal&#125; terminal type; use \n for a line break. If omitted or empty, the nickname is shown. Clients read it only when joining. Whether the watermark is shown is still controlled by watermark_disabled. For usage and the full variable table, see "Custom watermark text" in "Server-side low-code integration"
  Example: `{"watermark":"{nickname} {date} {time}"}`
</ParamField>

<ParamField body="meeting_mode" type="integer">
  Meeting mode. 1: normal, 2: composite
</ParamField>

<ParamField body="auto_record" type="boolean">
  Whether to record automatically
</ParamField>

<ParamField body="user_record" type="object">
  Automatically record specific users: each video track of each user is saved as its own file. Recording starts when the user joins and resumes if they leave and come back. Independent of auto_record (the whole meeting in one composite video); both can be used together. Query files with "List individual recording files"; user_record_file is called back as each file completes
  <Expandable title="Fields">
    <ParamField body="uids" type="array<string>" required>
      Who to record (in-meeting user IDs), up to 500; users who haven't joined yet can be listed and are recorded automatically once they join (max length 100)
      Example: `["expert_1"]`
    </ParamField>

    <ParamField body="videos" type="array<string>">
      Which video tracks to record for each user: camera_big for the camera, screen for the shared desktop, extra_screen for the extra screen; each includes the user's own audio. If omitted, only the camera is recorded (max length 3)
      Example: `["camera_big"]`
    </ParamField>

  </Expandable>
</ParamField>

<ParamField body="layout_data" type="object">
  Layout data
  <Expandable title="Fields">
    <ParamField body="layout" type="string">
      Layout type: auto (automatic), full (full screen), right_4 (small views on the right), top_4 (small views on top), br_7 (bottom L-shape), tl_7 (top L-shape), tb_8 (side-by-side), equal grids grids_N (N is 2, 3, 4, 5, 6, 8, 9, 12, 16, 20, 25), ring layouts ring_16 (large ring: 25-cell grid with the middle 9 cells merged) and ring_12 (small ring: 16-cell grid with the middle 4 cells merged). If omitted, the server's default layout is used (auto by default; the deployer can change it)
      Example: `auto`
    </ParamField>

    <ParamField body="watermark" type="object">
      Watermark
      <Expandable title="Fields">
        <ParamField body="type" type="integer">
          Type. 0: default, 1: none, 2: single row, 3: multiple rows
          Example: `1`
        </ParamField>

        <ParamField body="text" type="string">
          Custom text; empty means automatic (meeting title)
        </ParamField>

        <ParamField body="size" type="integer">
          Font size; 0 means the default
        </ParamField>

        <ParamField body="color" type="string">
          Font color; empty means the default
        </ParamField>

        <ParamField body="ol_color" type="string">
          Outline color; empty means the default
        </ParamField>

        <ParamField body="ol_width" type="integer">
          Outline width; 0 means the default
        </ParamField>

      </Expandable>
    </ParamField>

    <ParamField body="nobody_text" type="string">
      Text shown when no one is in the meeting; empty means recording stops when no one is present
    </ParamField>

    <ParamField body="tag" type="object">
      Default name label
      <Expandable title="Fields">
        <ParamField body="type" type="string">
          Type, a letter or combination: L left, R right, T top, B bottom; empty means no label is shown
          Example: `L`
        </ParamField>

        <ParamField body="text" type="string">
          Custom text; empty means automatic (in-meeting display name)
        </ParamField>

        <ParamField body="size" type="integer">
          Font size; 0 means default
        </ParamField>

        <ParamField body="color" type="string">
          Font color; empty means default
        </ParamField>

        <ParamField body="bg_color" type="string">
          Background color; empty means default
        </ParamField>

      </Expandable>
    </ParamField>

    <ParamField body="polling_dur" type="integer">
      Rotation interval (seconds); 0 disables rotation
    </ParamField>

    <ParamField body="div_list" type="array<object>">
      Logical block list
      <Expandable title="Element fields">
        <ParamField body="cells" type="array<object>">
          Grid cell list; empty means the remaining cells share the users here
        </ParamField>

        <ParamField body="uids" type="array<string>">
          User ID list. Empty: rotate through all remaining online users; multiple IDs: rotate among these users only
        </ParamField>

      </Expandable>
    </ParamField>

    <ParamField body="speaker_border" type="boolean">
      Speaker border highlight: when on, the video of the member who is speaking gets a highlighted border that follows the active speaker. Applies to all layouts (including auto) and can be combined with a voice-activated cell (cells[].bind_speaker); pass false when updating the layout during a meeting to turn it off
      Example: `true`
    </ParamField>

  </Expandable>
</ParamField>


Request example:

```json
{
  "attend_type": 0,
  "auto_record": false,
  "camera_disabled": false,
  "chat_disabled": false,
  "co_hosts": [
    ""
  ],
  "conferee": [
    ""
  ],
  "conferee_details": [
    {
      "avatar": "",
      "nickname": "",
      "real_name": "",
      "role": 0,
      "user_id": ""
    }
  ],
  "content": "",
  "creator": "",
  "creator_name": "",
  "enter_before_host_disabled": false,
  "entry_mute_policy": 0,
  "extend_info": {
    "watermark": "{nickname} {date} {time}"
  },
  "force_join": false,
  "layout_data": {
    "div_list": [
      {
        "cells": [
          {
            "bind_share": false,
            "bind_speaker": true,
            "idx": 0,
            "tag": {
              "bg_color": "",
              "color": "",
              "size": 0,
              "text": "",
              "type": "L"
            }
          }
        ],
        "uids": [
          ""
        ]
      }
    ],
    "layout": "auto",
    "nobody_text": "",
    "polling_dur": 0,
    "speaker_border": true,
    "tag": {
      "bg_color": "",
      "color": "",
      "size": 0,
      "text": "",
      "type": "L"
    },
    "watermark": {
      "color": "",
      "ol_color": "",
      "ol_width": 0,
      "size": 0,
      "text": "",
      "type": 1
    }
  },
  "meeting_mode": 0,
  "meeting_type": 0,
  "mic_disabled": false,
  "password": "",
  "plan_dur": 0,
  "plan_time": 0,
  "room_no": "",
  "screenshot_disabled": false,
  "self_unmute_camera_disabled": false,
  "self_unmute_mic_disabled": false,
  "share_disabled": false,
  "title": "",
  "user_record": {
    "uids": [
      "expert_1"
    ],
    "videos": [
      "camera_big"
    ]
  },
  "waiting_room_disabled": false,
  "watermark_disabled": false
}
```

**Response parameters**

<ResponseField name="meeting_id" type="string">
  Meeting ID, used by all subsequent meeting endpoints
</ResponseField>

<ResponseField name="room_no" type="string">
  Room number; users enter this number in the client to enter the meeting
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": {
    "meeting_id": "",
    "room_no": ""
  }
}
```

---

## Update a meeting before it starts

`POST /server/v1/meet/update`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Update a meeting

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
</ParamField>

<ParamField body="creator" type="string">
  Creator, i.e. the meeting host. Use the user's unique ID in your system, the same value as user_id in conferee_details
</ParamField>

<ParamField body="title" type="string">
  Meeting title (max length 100)
</ParamField>

<ParamField body="content" type="string">
  Meeting description (max length 500)
</ParamField>

<ParamField body="attend_type" type="integer">
  Entry type. 1: unrestricted, 2: password required, 3: invitees only, 4: password + allowlist
</ParamField>

<ParamField body="password" type="string">
  Meeting password (max length 50)
</ParamField>

<ParamField body="conferee" type="array<string>">
  Invitee list (for compatibility with the legacy API)
</ParamField>

<ParamField body="conferee_details" type="array<object>">
  Invitee details list (new API)
  <Expandable title="Element fields">
    <ParamField body="user_id" type="string" required>
      User ID, i.e. the user's unique ID in your system
    </ParamField>

    <ParamField body="real_name" type="string">
      Real name
    </ParamField>

    <ParamField body="nickname" type="string">
      In-meeting display name; defaults to real_name if empty
    </ParamField>

    <ParamField body="avatar" type="string">
      User avatar
    </ParamField>

    <ParamField body="role" type="integer">
      User role. 0: regular member, 1: host, 2: co-host. Ignored with built-in roles: use creator to set the host and co_hosts to set co-hosts. The in-meeting role takes this value only when you use your own custom roles (external role mode); see the "Custom roles" section of "Key concepts". If omitted or 0, the role registered for this user in the user database is used; set it explicitly rather than relying on this fallback
    </ParamField>

  </Expandable>
</ParamField>

<ParamField body="plan_time" type="integer">
  Start time
</ParamField>

<ParamField body="plan_dur" type="integer">
  Duration (minutes)
</ParamField>

<ParamField body="entry_mute_policy" type="integer">
  Mute-on-entry option
</ParamField>

<ParamField body="watermark_disabled" type="boolean">
  Whether the watermark is off. false: on, true: off
</ParamField>

<ParamField body="screenshot_disabled" type="boolean">
  Whether screenshots are disabled. false: allowed, true: disabled
</ParamField>

<ParamField body="chat_disabled" type="boolean">
  Chat disabled in the room. false: allowed, true: disabled
</ParamField>

<ParamField body="waiting_room_disabled" type="boolean">
  Whether the waiting room is off. false: on, true: off
</ParamField>

<ParamField body="enter_before_host_disabled" type="boolean">
  Whether others are blocked from entering before the host. false: allowed, true: blocked
</ParamField>

<ParamField body="force_join" type="boolean">
  Whether to force entry
</ParamField>

<ParamField body="co_hosts" type="array<string>">
  Co-host ID list. Use the users' unique IDs in your system, the same values as user_id in conferee_details
</ParamField>

<ParamField body="extend_info" type="object">
  Extension field: any JSON object, stored as is and delivered with the meeting info to every participant (visible to all, so do not put sensitive data in it). Reserved key: watermark, the text template of the on-screen watermark. Available variables: &#123;nickname&#125; in-meeting display name, &#123;uid&#125; user ID, &#123;room_no&#125; meeting number, &#123;date&#125; date, &#123;time&#125; time, &#123;terminal&#125; terminal type; use \n for a line break. If omitted or empty, the nickname is shown. Clients read it only when joining. Whether the watermark is shown is still controlled by watermark_disabled. An update replaces the whole value; pass any existing keys you want to keep. For usage and the full variable table, see "Custom watermark text" in "Server-side low-code integration"
  Example: `{"watermark":"{nickname} {date} {time}"}`
</ParamField>

<ParamField body="meeting_mode" type="integer">
  Meeting mode. 1: normal, 2: composite
</ParamField>

<ParamField body="auto_record" type="boolean">
  Whether to record automatically
</ParamField>

<ParamField body="user_record" type="object">
  Automatically record specific users; replaces the whole list. Can be changed during the meeting: added users start being recorded right away, removed users stop. Omit to leave it unchanged; an empty uids means no one is recorded
  <Expandable title="Fields">
    <ParamField body="uids" type="array<string>" required>
      Who to record (in-meeting user IDs), up to 500; users who haven't joined yet can be listed and are recorded automatically once they join (max length 100)
      Example: `["expert_1"]`
    </ParamField>

    <ParamField body="videos" type="array<string>">
      Which video tracks to record for each user: camera_big for the camera, screen for the shared desktop, extra_screen for the extra screen; each includes the user's own audio. If omitted, only the camera is recorded (max length 3)
      Example: `["camera_big"]`
    </ParamField>

  </Expandable>
</ParamField>

<ParamField body="layout_data" type="object">
  Layout data
  <Expandable title="Fields">
    <ParamField body="layout" type="string">
      Layout type: auto (automatic), full (full screen), right_4 (small views on the right), top_4 (small views on top), br_7 (bottom L-shape), tl_7 (top L-shape), tb_8 (side-by-side), equal grids grids_N (N is 2, 3, 4, 5, 6, 8, 9, 12, 16, 20, 25), ring layouts ring_16 (large ring: 25-cell grid with the middle 9 cells merged) and ring_12 (small ring: 16-cell grid with the middle 4 cells merged). If omitted, the server's default layout is used (auto by default; the deployer can change it)
      Example: `auto`
    </ParamField>

    <ParamField body="watermark" type="object">
      Watermark
      <Expandable title="Fields">
        <ParamField body="type" type="integer">
          Type. 0: default, 1: none, 2: single row, 3: multiple rows
          Example: `1`
        </ParamField>

        <ParamField body="text" type="string">
          Custom text; empty means automatic (meeting title)
        </ParamField>

        <ParamField body="size" type="integer">
          Font size; 0 means the default
        </ParamField>

        <ParamField body="color" type="string">
          Font color; empty means the default
        </ParamField>

        <ParamField body="ol_color" type="string">
          Outline color; empty means the default
        </ParamField>

        <ParamField body="ol_width" type="integer">
          Outline width; 0 means the default
        </ParamField>

      </Expandable>
    </ParamField>

    <ParamField body="nobody_text" type="string">
      Text shown when no one is in the meeting; empty means recording stops when no one is present
    </ParamField>

    <ParamField body="tag" type="object">
      Default name label
      <Expandable title="Fields">
        <ParamField body="type" type="string">
          Type, a letter or combination: L left, R right, T top, B bottom; empty means no label is shown
          Example: `L`
        </ParamField>

        <ParamField body="text" type="string">
          Custom text; empty means automatic (in-meeting display name)
        </ParamField>

        <ParamField body="size" type="integer">
          Font size; 0 means default
        </ParamField>

        <ParamField body="color" type="string">
          Font color; empty means default
        </ParamField>

        <ParamField body="bg_color" type="string">
          Background color; empty means default
        </ParamField>

      </Expandable>
    </ParamField>

    <ParamField body="polling_dur" type="integer">
      Rotation interval (seconds); 0 disables rotation
    </ParamField>

    <ParamField body="div_list" type="array<object>">
      Logical block list
      <Expandable title="Element fields">
        <ParamField body="cells" type="array<object>">
          Grid cell list; empty means the remaining cells share the users here
        </ParamField>

        <ParamField body="uids" type="array<string>">
          User ID list. Empty: rotate through all remaining online users; multiple IDs: rotate among these users only
        </ParamField>

      </Expandable>
    </ParamField>

    <ParamField body="speaker_border" type="boolean">
      Speaker border highlight: when on, the video of the member who is speaking gets a highlighted border that follows the active speaker. Applies to all layouts (including auto) and can be combined with a voice-activated cell (cells[].bind_speaker); pass false when updating the layout during a meeting to turn it off
      Example: `true`
    </ParamField>

  </Expandable>
</ParamField>


Request example:

```json
{
  "attend_type": 0,
  "auto_record": false,
  "chat_disabled": false,
  "co_hosts": [
    ""
  ],
  "conferee": [
    ""
  ],
  "conferee_details": [
    {
      "avatar": "",
      "nickname": "",
      "real_name": "",
      "role": 0,
      "user_id": ""
    }
  ],
  "content": "",
  "creator": "",
  "enter_before_host_disabled": false,
  "entry_mute_policy": 0,
  "extend_info": {
    "watermark": "{nickname} {date} {time}"
  },
  "force_join": false,
  "layout_data": {
    "div_list": [
      {
        "cells": [
          {
            "bind_share": false,
            "bind_speaker": true,
            "idx": 0,
            "tag": {
              "bg_color": "",
              "color": "",
              "size": 0,
              "text": "",
              "type": "L"
            }
          }
        ],
        "uids": [
          ""
        ]
      }
    ],
    "layout": "auto",
    "nobody_text": "",
    "polling_dur": 0,
    "speaker_border": true,
    "tag": {
      "bg_color": "",
      "color": "",
      "size": 0,
      "text": "",
      "type": "L"
    },
    "watermark": {
      "color": "",
      "ol_color": "",
      "ol_width": 0,
      "size": 0,
      "text": "",
      "type": 1
    }
  },
  "meeting_id": "",
  "meeting_mode": 0,
  "password": "",
  "plan_dur": 0,
  "plan_time": 0,
  "screenshot_disabled": false,
  "title": "",
  "user_record": {
    "uids": [
      "expert_1"
    ],
    "videos": [
      "camera_big"
    ]
  },
  "waiting_room_disabled": false,
  "watermark_disabled": false
}
```

**Response parameters**

<ResponseField name="data" type="string">
  Response data
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": ""
}
```

---

## Update invitees

`POST /server/v1/meet/update-conferee`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Update invitees during the meeting

**Request parameters**

<ParamField body="room_no" type="string">
  Room number
</ParamField>

<ParamField body="meeting_id" type="string">
  Meeting ID
</ParamField>

<ParamField body="conferee" type="array<string>">
  Invitees (for compatibility with the legacy API)
</ParamField>

<ParamField body="conferee_details" type="array<object>">
  Invitee details list (new API)
  <Expandable title="Element fields">
    <ParamField body="user_id" type="string" required>
      User ID, i.e. the user's unique ID in your system
    </ParamField>

    <ParamField body="real_name" type="string">
      Real name
    </ParamField>

    <ParamField body="nickname" type="string">
      In-meeting display name; defaults to real_name if empty
    </ParamField>

    <ParamField body="avatar" type="string">
      User avatar
    </ParamField>

    <ParamField body="role" type="integer">
      User role. 0: regular member, 1: host, 2: co-host. Ignored with built-in roles: use creator to set the host and co_hosts to set co-hosts. The in-meeting role takes this value only when you use your own custom roles (external role mode); see the "Custom roles" section of "Key concepts". If omitted or 0, the role registered for this user in the user database is used; set it explicitly rather than relying on this fallback
    </ParamField>

  </Expandable>
</ParamField>

<ParamField body="is_additional" type="boolean">
  Whether to append
</ParamField>

<ParamField body="force_join" type="boolean">
  Whether to force entry (takes effect only when calling users into the meeting). When true, the callee's clients enter automatically, and entering within 30 minutes of this call is not blocked by the password, meeting lock, waiting room, or "no one may join before the host"; when false, only the password is skipped
</ParamField>


Request example:

```json
{
  "conferee": [
    ""
  ],
  "conferee_details": [
    {
      "avatar": "",
      "nickname": "",
      "real_name": "",
      "role": 0,
      "user_id": ""
    }
  ],
  "force_join": false,
  "is_additional": false,
  "meeting_id": "",
  "room_no": ""
}
```

**Response parameters**

<ResponseField name="data" type="string">
  Response data
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": ""
}
```

---

## Remove invitees

`POST /server/v1/meet/delete-conferee`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Remove users from the allowlist

**Request parameters**

<ParamField body="room_no" type="string">
  Room number
</ParamField>

<ParamField body="meeting_id" type="string">
  Meeting ID
</ParamField>

<ParamField body="user_ids" type="array<string>" required>
  User ID list
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "room_no": "",
  "user_ids": [
    ""
  ]
}
```

**Response parameters**

<ResponseField name="data" type="string">
  Response data
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": ""
}
```

---

## List chat history

`POST /server/v1/meet/user-chat-record`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

User chat history

**Request parameters**

<ParamField body="room_no" type="string">
  Room number
</ParamField>

<ParamField body="meeting_id" type="string">
  Meeting ID
</ParamField>

<ParamField body="sender_id" type="string">
  Filter by sender user ID
</ParamField>

<ParamField body="msg_type" type="integer">
  Message type. 1: text, 2: file, 3: image, 4: voice
</ParamField>

<ParamField body="msg" type="string">
  Message content
</ParamField>

<ParamField body="begin_at" type="integer">
  Chat time range
</ParamField>

<ParamField body="end_at" type="integer">
  Chat time range
</ParamField>

<ParamField body="sort" type="string">
  Sort fields, comma-separated; prefix - for descending order, e.g. -created_at
</ParamField>

<ParamField body="page" type="integer">
  Page number, starting from 1
  Example: `1`
</ParamField>

<ParamField body="per-page" type="integer">
  Items per page
  Example: `10`
</ParamField>


Request example:

```json
{
  "begin_at": 0,
  "end_at": 0,
  "meeting_id": "",
  "msg": "",
  "msg_type": 0,
  "page": 1,
  "per-page": 10,
  "room_no": "",
  "sender_id": "",
  "sort": ""
}
```

**Response parameters**

<ResponseField name="id" type="string">
  Device ID
</ResponseField>

<ResponseField name="meeting_id" type="string">
  Meeting ID
</ResponseField>

<ResponseField name="sender_id" type="string">
  Sender's third-party user ID
</ResponseField>

<ResponseField name="sender_name" type="string">
  Sender name
</ResponseField>

<ResponseField name="real_name" type="string">
  Sender's real name
</ResponseField>

<ResponseField name="role" type="integer">
  Sender role. 0: regular member, 1: host, 2: co-host
</ResponseField>

<ResponseField name="msg_type" type="integer">
  Message type. 1: text, 2: file, 3: image, 4: voice
</ResponseField>

<ResponseField name="msg" type="string">
  Message content
</ResponseField>

<ResponseField name="target_id" type="string">
  Private message recipient's third-party user ID; empty string means a public message
</ResponseField>

<ResponseField name="created_at" type="integer">
  Sent time (timestamp)
</ResponseField>


Response example:

```json
{
  "_meta": {
    "currentPage": 1,
    "pageCount": 5,
    "perPage": 20,
    "totalCount": 100
  },
  "code": 0,
  "data": [
    {
      "created_at": 0,
      "id": "",
      "meeting_id": "",
      "msg": "",
      "msg_type": 0,
      "real_name": "",
      "role": 0,
      "sender_id": "",
      "sender_name": "",
      "target_id": ""
    }
  ]
}
```

---

## List files in chat history

`POST /server/v1/meet/chat-record-files`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Chat history files

**Request parameters**

<ParamField body="room_no" type="string">
  Room number
</ParamField>

<ParamField body="meeting_id" type="string">
  Meeting ID
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "room_no": ""
}
```

**Response parameters**

<ResponseField name="name" type="string">
  File name
</ResponseField>

<ResponseField name="size" type="string">
  File size (bytes)
</ResponseField>

<ResponseField name="key" type="string">
  File key
</ResponseField>

<ResponseField name="url" type="string">
  Playback/download URL, valid for 2 hours
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": [
    {
      "key": "",
      "name": "",
      "size": "",
      "url": ""
    }
  ]
}
```

---

## Get today's meeting overview

`POST /server/v1/meet/today`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Today's data

**Request parameters**

None

**Response parameters**

<ResponseField name="time" type="integer">
  Date
</ResponseField>

<ResponseField name="num" type="integer">
  Count
</ResponseField>

<ResponseField name="dur" type="integer">
  Duration (seconds)
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": {
    "dur": 0,
    "num": 0,
    "time": 0
  }
}
```

---

## Get meeting count statistics

`POST /server/v1/meet/stats`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Meeting statistics

**Request parameters**

<ParamField body="begin_at" type="integer">
  Start time
</ParamField>

<ParamField body="end_at" type="integer">
  End time
</ParamField>


Request example:

```json
{
  "begin_at": 0,
  "end_at": 0
}
```

**Response parameters**

<ResponseField name="day" type="string">
  Date
</ResponseField>

<ResponseField name="num" type="integer">
  Count
</ResponseField>

<ResponseField name="dur" type="integer">
  Duration (seconds)
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": [
    {
      "day": "",
      "dur": 0,
      "num": 0
    }
  ]
}
```

---

## Start meeting transcription

`POST /server/v1/meet/asr-start`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Start real-time transcription for a meeting in progress, optionally with real-time translation. Returns the session_id of this transcription session.

+ Speech from every member in the meeting whose mic is on is transcribed; clients get captions through the channel messages asr_res (original text) and asr_trans (translation)
+ Transcription stops automatically when the meeting ends; you don't need to call "Stop meeting transcription" first
+ If the app has minutes enabled, meeting minutes are generated automatically after each transcription session ends; get them with "Get meeting minutes"

Transcription, translation, and minutes depend on the speech recognition and large language model configured on the platform; if they are not configured, the corresponding error is returned.

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID; the meeting must be in progress
</ParamField>

<ParamField body="translate_lang" type="string">
  Live translation target language; none means no translation; if omitted, the app's AI settings apply (translated into the app's default language if one is enabled) (max length 10)
  Example: `en`
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "translate_lang": "en"
}
```

**Response parameters**

<ResponseField name="session_id" type="string">
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": {
    "session_id": ""
  }
}
```

---

## Stop meeting transcription

`POST /server/v1/meet/asr-stop`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Stop real-time transcription for a meeting. Transcription results already produced are kept; if the app has minutes enabled, minutes for this session are then generated automatically.

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
</ParamField>


Request example:

```json
{
  "meeting_id": ""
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

## Change live translation language

`POST /server/v1/meet/asr-set-translate-lang`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Changes the live translation target language mid-meeting without interrupting transcription; later sentences are translated into the new language. Returns the language in effect as lang (empty means no translation).

+ Pass a language code in translate_lang to translate into that language, none for no translation, or an empty value to follow the app's AI settings again
+ The meeting must be transcribing; after the change, all members in the meeting get the channel message asr_trans_lang
+ While simultaneous interpretation is on, captions are translated into each member's own language and this setting takes effect after interpretation is turned off

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID; the meeting must be transcribing
</ParamField>

<ParamField body="translate_lang" type="string">
  Translation target language; none means no translation; empty means follow the app's AI settings (max length 10)
  Example: `ja`
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "translate_lang": "ja"
}
```

**Response parameters**

<ResponseField name="lang" type="string">
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": {
    "lang": ""
  }
}
```

---

## Get meeting minutes

`POST /server/v1/meet/ai-summary`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Get a meeting's transcription sessions and the latest minutes of each, sorted by start time ascending.

+ Turning transcription off and on again during a meeting creates multiple sessions, and minutes are generated for each session separately
+ A null summary means minutes haven't been generated for that session yet; a status of 0/1 means queued or generating, 2 completed, 3 failed (error gives the reason)
+ content is in Markdown

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
</ParamField>


Request example:

```json
{
  "meeting_id": ""
}
```

**Response parameters**

<ResponseField name="session_id" type="string">
  Transcription session ID
</ResponseField>

<ResponseField name="started_at" type="integer">
  Transcription start time (seconds)
</ResponseField>

<ResponseField name="ended_at" type="integer">
  Transcription end time (seconds); 0 while in progress
</ResponseField>

<ResponseField name="status" type="integer">
  Session status. 1: transcribing, 2: ended
</ResponseField>

<ResponseField name="sentence_count" type="integer">
  Number of transcribed sentences
</ResponseField>

<ResponseField name="summary_status" type="integer">
  Minutes status. -1: not generated, 0: queued, 1: generating, 2: completed, 3: failed
</ResponseField>

<ResponseField name="summary" type="object">
  Latest minutes; null if not generated yet (or if the app doesn't have minutes enabled)
  <Expandable title="Fields">
    <ResponseField name="summary_id" type="string">
      Minutes ID
    </ResponseField>

    <ResponseField name="session_id" type="string">
      Recognition session ID
    </ResponseField>

    <ResponseField name="channel" type="string">
      Channel name, which is the meeting ID
    </ResponseField>

    <ResponseField name="template_id" type="string">
      Minutes template ID
    </ResponseField>

    <ResponseField name="status" type="integer">
      Status. 0: queued, 1: generating, 2: completed, 3: failed
    </ResponseField>

    <ResponseField name="content" type="string">
      Minutes content (Markdown); if regeneration fails, the last successful content is kept
    </ResponseField>

    <ResponseField name="model" type="string">
      Model used for generation
    </ResponseField>

    <ResponseField name="prompt_tokens" type="integer">
      Number of input tokens
    </ResponseField>

    <ResponseField name="completion_tokens" type="integer">
      Number of output tokens
    </ResponseField>

    <ResponseField name="error" type="string">
      Failure reason (when the status is failed)
    </ResponseField>

    <ResponseField name="finished_at" type="integer">
      Completion time (seconds)
    </ResponseField>

    <ResponseField name="created_at" type="integer">
      Creation time (seconds)
    </ResponseField>

    <ResponseField name="updated_at" type="integer">
      Last-modified time (seconds)
    </ResponseField>

  </Expandable>
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": [
    {
      "ended_at": 0,
      "sentence_count": 0,
      "session_id": "",
      "started_at": 0,
      "status": 0,
      "summary": {
        "channel": "",
        "completion_tokens": 0,
        "content": "",
        "created_at": 0,
        "error": "",
        "finished_at": 0,
        "model": "",
        "prompt_tokens": 0,
        "session_id": "",
        "status": 0,
        "summary_id": "",
        "template_id": "",
        "updated_at": 0
      },
      "summary_status": 0
    }
  ]
}
```

---

## Get meeting transcripts

`POST /server/v1/meet/ai-transcript`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Get a meeting's transcripts, organized by session (sorted by start time ascending), with all finalized sentences of each session.

+ Sessions are divided the same way as in "Get meeting minutes"; pass session_id to get only that session
+ Sentences are sorted by begin_ms ascending; begin_ms / end_ms are milliseconds relative to the session's started_at
+ trans_text is the translation; empty when real-time translation is not enabled

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
</ParamField>

<ParamField body="session_id" type="string">
  Transcription session ID; omit to get all sessions of the meeting
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "session_id": ""
}
```

**Response parameters**

<ResponseField name="session_id" type="string">
  Transcription session ID
</ResponseField>

<ResponseField name="started_at" type="integer">
  Transcription start time (seconds); sentences' begin_ms/end_ms are relative to it
</ResponseField>

<ResponseField name="ended_at" type="integer">
  Transcription end time (seconds); 0 while in progress
</ResponseField>

<ResponseField name="status" type="integer">
  Session status. 1: transcribing, 2: ended
</ResponseField>

<ResponseField name="sentences" type="array<object>">
  Finalized sentences, sorted by start time ascending; an empty array when there are no sentences
  <Expandable title="Element fields">
    <ResponseField name="sentence_id" type="string">
      Sentence ID; matches sentence_id in the asr_trans channel message
    </ResponseField>

    <ResponseField name="channel" type="string">
      Channel name, which is the meeting ID
    </ResponseField>

    <ResponseField name="session_id" type="string">
      ID of the recognition session it belongs to
    </ResponseField>

    <ResponseField name="uid" type="string">
      Speaker's user ID
    </ResponseField>

    <ResponseField name="name" type="string">
      Speaker's in-meeting display name
    </ResponseField>

    <ResponseField name="sentence" type="string">
      Original text
    </ResponseField>

    <ResponseField name="begin_ms" type="integer">
      Sentence start time, in milliseconds from the start of the session
    </ResponseField>

    <ResponseField name="end_ms" type="integer">
      Sentence end time, in milliseconds from the start of the session
    </ResponseField>

    <ResponseField name="trans_text" type="string">
      Translated text; empty when translation is not enabled
    </ResponseField>

    <ResponseField name="trans_lang" type="string">
      Translation language, such as en
    </ResponseField>

    <ResponseField name="created_at" type="integer">
      Time produced (seconds)
    </ResponseField>

  </Expandable>
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": [
    {
      "ended_at": 0,
      "sentences": [
        {
          "begin_ms": 0,
          "channel": "",
          "created_at": 0,
          "end_ms": 0,
          "name": "",
          "sentence": "",
          "sentence_id": "",
          "session_id": "",
          "trans_lang": "",
          "trans_text": "",
          "uid": ""
        }
      ],
      "session_id": "",
      "started_at": 0,
      "status": 0
    }
  ]
}
```

---

## Regenerate meeting minutes

`POST /server/v1/meet/ai-summary-generate`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Regenerate the meeting minutes of a transcription session, optionally with a different minutes template. It runs asynchronously; when it finishes, get the latest result with "Get meeting minutes".

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
</ParamField>

<ParamField body="session_id" type="string" required>
  Transcription session ID, taken from the session_id returned by "Get meeting minutes"
</ParamField>

<ParamField body="template_id" type="string">
  Minutes template ID; empty means the app's default template
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "session_id": "",
  "template_id": ""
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

## Start meeting simultaneous interpretation

`POST /server/v1/meet/interp-start`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Start simultaneous interpretation for a meeting in progress: each finalized sentence is translated into the language of each member in the meeting and synthesized into speech, so participants hear interpretation in their own language. Returns session_id and duck_volume.

+ Interpretation builds on real-time transcription: if transcription is not on yet, it is started automatically, and the returned session_id is the transcription session
+ Members set their own language with "Set a member's interpretation language"; members who have not set one count as Chinese. Each sentence is translated only into "languages of members in the meeting − the speaker's language"
+ After it starts, clients receive the channel message interp_enabled, and the translated text and audio are delivered through asr_trans (lang, audio_url); duck_volume is the volume the speaker's original voice is lowered to while interpretation audio plays (0~1)
+ Repeated calls are idempotent and can be used to switch the AI profile during a meeting; interpretation stops when transcription stops

The AI profile configured for the app must include a large language model, otherwise an error is returned; if the profile has no speech synthesis, only the translated text is delivered.

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID; the meeting must be in progress
</ParamField>

<ParamField body="profile" type="string">
  AI profile name (configured under "AI Services & Profiles" in the admin console); if omitted, the profile in the app's AI settings is used (max length 64)
  Example: `default`
</ParamField>


Request example:

```json
{
  "meeting_id": "",
  "profile": "default"
}
```

**Response parameters**

<ResponseField name="session_id" type="string">
  Recognition session ID (interpretation runs on the transcription session)
</ResponseField>

<ResponseField name="duck_volume" type="number">
  Volume the speaker's original voice is lowered to while interpretation audio plays (0~1, 0 = muted), from the AI profile
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": {
    "duck_volume": 0,
    "session_id": ""
  }
}
```

---

## Stop meeting simultaneous interpretation

`POST /server/v1/meet/interp-stop`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Stop simultaneous interpretation for a meeting; real-time transcription continues as before. Returns success even if interpretation is not on.

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
</ParamField>


Request example:

```json
{
  "meeting_id": ""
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

## Set a member's interpretation language

`POST /server/v1/meet/interp-set-lang`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Set a participant's interpretation language ("My language"): it decides which language the participant's speech is recognized in, and which language other people's speech is translated into for them.

+ Can be set while the meeting is in progress; if interpretation is not on yet, the setting is kept and takes effect when it starts; cleared when the meeting ends
+ After it is set, clients receive the channel message interp_lang (uid, lang)
+ For members who mix Chinese and English when speaking, Chinese is recommended

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID; the meeting must be in progress
</ParamField>

<ParamField body="user_id" type="string" required>
  Member's user ID
</ParamField>

<ParamField body="lang" type="string">
  Language code (zh / en, etc.; regional codes such as zh-CN are treated as zh); empty restores the default language (Chinese) (max length 16)
  Example: `en`
</ParamField>


Request example:

```json
{
  "lang": "en",
  "meeting_id": "",
  "user_id": ""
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

## Get meeting interpretation status and member languages

`POST /server/v1/meet/interp-langs`

Authentication: required (see [Overview](/en/meeting/server-api/overview))

Get the interpretation status and member language table of a meeting in progress.

+ enabled is whether interpretation is on; duck_volume is the volume the speaker's original voice is lowered to while interpretation audio plays (0 when off)
+ langs only contains members who have set a language (uid → language); the others use default_lang

**Request parameters**

<ParamField body="meeting_id" type="string" required>
  Meeting ID
</ParamField>


Request example:

```json
{
  "meeting_id": ""
}
```

**Response parameters**

<ResponseField name="enabled" type="boolean">
  Whether simultaneous interpretation is on
</ResponseField>

<ResponseField name="duck_volume" type="number">
  Volume the speaker's original voice is lowered to while interpretation audio plays (0~1); 0 when interpretation is off
</ResponseField>

<ResponseField name="default_lang" type="string">
  Language used for members who have not set one, e.g. zh
</ResponseField>

<ResponseField name="langs" type="object">
  Members who have set a language: uid → language
</ResponseField>

<ResponseField name="translate_lang" type="string">
  The translation target language in effect while transcribing; empty if not translating or not transcribing
</ResponseField>

<ResponseField name="app_translate_lang" type="string">
  The app's default translation language from its AI settings (empty if not enabled); clients show "Default" as this language
</ResponseField>


Response example:

```json
{
  "code": 0,
  "data": {
    "app_translate_lang": "",
    "default_lang": "",
    "duck_volume": 0,
    "enabled": false,
    "langs": {},
    "translate_lang": ""
  }
}
```

---

