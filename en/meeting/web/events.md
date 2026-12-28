---
title: "Events"
description: "Every room event the SMeeting Web SDK delivers through on() or onNotifyRoomEvent: how to listen, the RoomEvent structure, each CommonRoomEventType and RoomEventType value, when it fires, and which data type it carries."
---

## Listen to room events

We recommend `on` / `once` / `off` (since 0.7.0). You can listen in several places at once, and the data type is inferred from the event name:

```typescript
import { RoomEventType } from '@seastart/smeeting-web-sdk';

// on returns an unsubscribe function; call it when you no longer need the listener
const offChat = smeeting.on(RoomEventType.ROOM_CHAT_MSG, ({ data }) => {
  console.log(data.uid, data.msg); // data is inferred as RoomChatMsgEventData
});

// Listen only once; the listener is removed after it fires
smeeting.once(RoomEventType.ROOM_ENTERED, () => {
  console.log('Entered; getRoomInfo / getUsersInfo are now readable');
});

// '*' listens to all room events; data is narrowed inside each switch (evt.type) branch
smeeting.on('*', (evt) => {
  console.log('Received room event', evt.type, evt.data);
});

offChat(); // same as smeeting.off(RoomEventType.ROOM_CHAT_MSG, listener)
```

+ The callback receives `{ type, data }`; `once` also returns an unsubscribe function, so you can cancel it before it fires
+ Dispatch order: `onNotifyRoomEvent` first, then listeners in registration order (type-specific ones first, `'*'` last)
+ An exception in one listener is only logged and does not affect other listeners or the SDK
+ **Listeners are not removed automatically when you leave the meeting** (nor is `onNotifyRoomEvent` cleared), and they stay in effect the next time you enter; unsubscribe with the returned function or `off` when you no longer need them
+ The type → data map is `WebRoomEventDataMap` (Web-only events plus the shared `RoomEventDataMap`); a single event is `RoomEventOf<K, M>`, and the union of all events is `AnyRoomEvent<M>`

If you need only one listener, you can keep using the single callback `onNotifyRoomEvent`:

```typescript
smeeting.onNotifyRoomEvent = (evt: RoomEvent) => {
  console.log('Received room event', evt);
  switch (evt.type) {
      // ...
  }
};
```

RoomEvent is defined as follows:

```typescript
/** Room event notification (what both onNotifyRoomEvent and on() listeners receive) */
declare class RoomEvent {
    /** Event type; values are the static members of RoomEventType / CommonRoomEventType */
    type: string;
    /** Data carried by the event */
    data?: any;
}
```

## Enter, exit and snapshot refresh events (since 0.7.0)

| Event | When it fires |
| --- | --- |
| `ROOM_ENTERED` | After `enterRoom` has built the meeting snapshot and before it returns. Useful for a state layer (such as a component library) that attaches listeners before entering and needs to know when the snapshot is readable |
| `ROOM_EXITED` | You have left and the meeting state is cleared. **Fires only once per session**, in all three cases: an explicit `exitRoom` (after the channel is left and local tracks are stopped; a `DISCONNECTED` with reason Self comes first); a passive disconnect (right after `DISCONNECTED`); the host ending the meeting with `adminDestroyRoom` (right after the request succeeds) |
| `USER_INFO_UPDATED` | After a member snapshot (`getUserInfo` / `getUsersInfo`) is written; data is `{ uid }`. Not fired when members enter or leave (see `USER_ENTER` / `USER_EXIT`). Your own microphone, camera, and sharing state is written by this client when you toggle them, which also fires it |
| `ROOM_INFO_UPDATED` | After the room snapshot (`getRoomInfo`) is written; no data. Not fired for the initial build when entering |
| `HANDUP_LIST_CHANGED` | After the pending raised-hand list (`getHandupList()`) actually changes; data is the new list. Dispatched before the `USER_HANDUP` / `ADMIN_CONFIRM_HANDUP` / `USER_EXIT` and other events that caused the change |

<Note>
Specific events such as `USER_NAME_CHANGED`, `USER_ROLE_CHANGED`, and `ROOM_LOCKED_CHANGED` may arrive before the snapshot is refreshed. Use the specific events to learn what changed; to read the latest snapshot, rely on `USER_INFO_UPDATED` / `ROOM_INFO_UPDATED`.
</Note>

<Warning>
When the host ends the meeting with `adminDestroyRoom`, the SDK does not leave the channel itself: after `ROOM_EXITED` fires, the channel and local tracks stop only when the server disconnects them shortly after (usually within 1 to 2 seconds), and this disconnect no longer fires `DISCONNECTED`.
</Warning>

## Event types

CommonRoomEventType and the corresponding `data` are defined as follows:

```typescript
    /** Automatic reconnection after a disconnect has started, no data */
    static readonly RECONNECTING = 'reconnecting';
    /** Reconnected; fires after reconnecting successfully following a disconnect, no data */
    static readonly RECONNECTED = 'reconnected';
    /** You were forced to exit the meeting (removed, replaced by another login, heartbeat timeout, meeting ended, etc.); data is DisconnectEventData. The SDK clears its meeting state once the callback returns, so you can call enterRoom again directly (since v0.3.3) */
    static readonly DISCONNECTED = 'disconnected';
    /** You have entered the meeting (the meeting snapshot is readable), no data (since 0.7.0) */
    static readonly ROOM_ENTERED = 'room_entered';
    /** You have left the meeting and the meeting state is cleared, no data; fires only once per session (since 0.7.0) */
    static readonly ROOM_EXITED = 'room_exited';

    /** Another user entered the meeting; data is UserInfo */
    static readonly USER_ENTER = 'user_enter';
    /** Another user exited the meeting; data is UserExitEventData */
    static readonly USER_EXIT = 'user_exit';
    /** A user's camera state changed (changed by yourself/others, or by the host); data is UserCameraStateChangeEventData */
    static readonly USER_CAMREA_STATE_CHANGED = "user_camera_state_changed";
    /** A user's extra screen-share stream (EXTRA_SCREEN) started or stopped; data is UserExtraScreenChangeEventData. For scenarios where several people publish EXTRA_SCREEN at once; receivers use it to subscribe or release */
    static readonly USER_EXTRA_SCREEN_CHANGED = "user_extra_screen_changed";
    /** A user's mic state changed (changed by yourself/others, or by the host); data is UserMicStateChangeEventData */
    static readonly USER_MIC_STATE_CHANGED = "user_mic_state_changed";
    /** A user's display name changed (changed by yourself/others, or by the host); data is UserNameChangeEventData */
    static readonly USER_NAME_CHANGED = "user_name_changed";
    /** A user's role changed; data is UserRoleChangeEventData */
    static readonly USER_ROLE_CHANGED = 'user_role_changed';
    /** A user's chat-disabled state changed; data is UserChatDisabledChangeEventData */
    static readonly USER_CHAT_DISABLED_CHANGED = 'user_chat_disabled_changed';
    /** User raise-hand events (received only by the host and co-hosts); data is UserHandupEventData */
    static readonly USER_HANDUP = 'user_handup';
    /** A member snapshot was refreshed; data is UserInfoUpdatedEventData (since 0.7.0) */
    static readonly USER_INFO_UPDATED = 'user_info_updated';
    /** The room snapshot was refreshed, no data (since 0.7.0) */
    static readonly ROOM_INFO_UPDATED = 'room_info_updated';
    /** The pending raised-hand list (getHandupList) changed; data is the new list ReadonlyArray<HandupInfo> (since 0.7.0) */
    static readonly HANDUP_LIST_CHANGED = 'handup_list_changed';

    /** The room's camera-disabled state changed; data is RoomCameraStateChangeEventData */
    static readonly ROOM_CAMREA_STATE_CHANGED = 'room_camera_state_changed';
    /** The room's mic-disabled state changed; data is RoomMicStateChangeEventData */
    static readonly ROOM_MIC_STATE_CHANGED = 'room_mic_state_changed';
    /** The room's share-disabled state changed; data is RoomShareStateChangeEventData */
    static readonly ROOM_SHARE_STATE_CHANGED = 'room_share_state_changed';
    /** The room's chat-disabled state changed; data is RoomChatDisabledChangeEventData */
    static readonly ROOM_CHAT_DISABLED_CHANGED = 'room_chat_disabled_changed';
    /** The room's screenshot-disabled state changed; data is RoomScreenshotDisabledChangeEventData */
    static readonly ROOM_SCREENSHOT_DISABLED_CHANGED = 'room_screenshot_disabled_changed';
    /** The room's watermark-disabled state changed; data is RoomWatermarkDisabledChangeEventData */
    static readonly ROOM_WATERMARK_DISABLED_CHANGED = 'room_watermark_disabled_changed';
    /** The room's locked state changed; data is RoomLockedChangeEventData */
    static readonly ROOM_LOCKED_CHANGED = 'room_locked_changed';
    /** Sharing started in the room; data is RoomShareStartEventData */
    static readonly ROOM_SHARE_START = 'room_share_start';
    /** Sharing stopped in the room; data is RoomShareStopEventData */
    static readonly ROOM_SHARE_STOP = 'room_share_stop';
    /** Room chat message; data is RoomChatMsgEventData */
    static readonly ROOM_CHAT_MSG = 'room_chat_msg';
    /** Room custom message; in-meeting messages the SDK does not recognize also arrive here (since 0.7.2); data is RoomCustomMsgEventData */
    static readonly ROOM_CUSTOM_MSG = 'room_custom_msg';
    /** Room MCU task; data is RoomMcuTaskEventData */
    static readonly ROOM_MCU_TASK = 'room_mcu_task';
    /** In-meeting alarm (recording error, push failure, an issue detected by an AI agent, etc.), received only by members whose role is allowed to see alarms; data is MeetingAlarmEventData (since 0.6.1) */
    static readonly MEETING_ALARM = 'meeting_alarm';
    /** Failed to enter the room; data is RoomJoinFailedEventData */
    static readonly ROOM_JOIN_FAILED = 'room_join_failed';
    /** Meeting transcription (captions) turned on or off; data is RoomAsrStateChangeEventData (since 0.3.6) */
    static readonly ROOM_ASR_STATE_CHANGED = 'room_asr_state_changed';
    /** The live translation language for this session changed (switched by the host mid-meeting); data is RoomAsrTransLangChangeEventData (since 0.6.3) */
    static readonly ROOM_ASR_TRANS_LANG_CHANGED = 'room_asr_trans_lang_changed';
    /** Transcription result (caption text); data is AsrResultEventData (since 0.3.6) */
    static readonly ASR_RESULT = 'asr_result';
    /** Translated caption (live translation); data is AsrTranslationEventData (since 0.3.6) */
    static readonly ASR_TRANSLATION = 'asr_translation';
    /** Meeting minutes finished or failed; data is AiSummaryReadyEventData (since 0.3.6) */
    static readonly AI_SUMMARY_READY = 'ai_summary_ready';
    /** Simultaneous interpretation on/off state changed; data is RoomInterpStateChangeEventData (since 0.3.9) */
    static readonly ROOM_INTERP_STATE_CHANGED = 'room_interp_state_changed';
    /** A member's interpretation language ("my language") changed; data is UserInterpLangChangeEventData (since 0.3.9) */
    static readonly USER_INTERP_LANG_CHANGED = 'user_interp_lang_changed';

    /** In-meeting sign-in; data is SignInActivityEventData */
    static readonly SIGN_IN_ACTIVITY = 'sign_in_activity';
    /** In-meeting sign-in ended (manually or automatically); data is SignInFinishEventData */
    static readonly SIGN_IN_FINISH = 'sign_in_finish';
    /** A user entered the waiting room; data is UserEnterWaitingRoomEventData */
    static readonly USER_ENTER_WAITING_ROOM = 'user_enter_waiting_room';
    /** A user left the waiting room; data is UserExitWaitingRoomEventData */
    static readonly USER_EXIT_WAITING_ROOM = 'user_exit_waiting_room';
    /** The waiting-room-disabled state changed; data is AdminUpdateWaitingRoomDisabledEventData */
    static readonly ADMIN_UPDATE_WAITING_ROOM_DISABLED = 'admin_update_waiting_room_disabled';
    /** The host moved you into the waiting room (sent privately to that member); no data */
    static readonly ADMIN_MOVE_IN_WAITING_ROOM = 'admin_move_in_waiting_room';
    /** The host started breakout groups; data is AdminStartSubMeetingEventData */
    static readonly ADMIN_START_SUB_MEETING = 'admin_start_sub_meeting';
    /** The host ended breakout groups; data is AdminStopSubMeetingEventData */
    static readonly ADMIN_STOP_SUB_MEETING = 'admin_stop_sub_meeting';
    /** A user was moved between groups, or between a group and the main meeting; data is AdminMoveSubMeetingUserEventData */
    static readonly ADMIN_MOVE_SUB_MEETING_USER = 'admin_move_sub_meeting_user';
    /** In-meeting roll call; data is RollCallNamedEventData */
    static readonly ROLL_CALL_NAMED = 'roll_call_named';

    /** The host handled your raise-hand request; data is AdminConfirmHandupEventData */
    static readonly ADMIN_CONFIRM_HANDUP = 'admin_confirm_handup';
    /** The host asks you to unmute your mic; data is AdminRequestOpenMicEventData */
    static readonly ADMIN_REQUEST_OPEN_MIC = 'admin_request_open_mic';
    /** The host asks you to turn on your camera; data is AdminRequestOpenCameraEventData */
    static readonly ADMIN_REQUEST_OPEN_CAMERA = 'admin_request_open_camera';
    /** The host asks you to share your screen; data is AdminRequestOpenShareEventData (op_uid = the requesting host).
     *  To accept, call requestShare(shareType, preset, audioPreset, container, true, data.op_uid); to decline, just ignore it (since 0.3.7) */
    static readonly ADMIN_REQUEST_OPEN_SHARE = 'admin_request_open_share';

```

RoomEventType and the corresponding `data` are defined as follows:

```typescript
/** Room event types */
export class RoomEventType extends CommonRoomEventType {
     /** Device plugged in; data is MediaDeviceInfo */
     static readonly DEVICE_ADD = 'device_add';
     /** Device unplugged; data is MediaDeviceInfo */
     static readonly DEVICE_REMOVE = 'device_remove';
     /** Track stopped; data is BaseTrack */
     static readonly TRACK_ENDED = 'track_ended';
     /** Track has no data */
     static readonly TRACK_MUTED = 'track_muted';
     /** Track data resumed */
     static readonly TRACK_UNMUTED = 'track_unmuted';
     /** The active speaker list changed; data is ActiveSpeakersEventData (full snapshot, sorted by level descending). Only fired by the SeaStart SFU engine */
     static readonly ACTIVE_SPEAKERS_CHANGED = 'active_speakers_changed';
     /**
      * The local camera / mic processor (set with setVideoProcessor / setAudioProcessor) failed to rebuild after the source changed
      * (switching devices, falling back to the default device after a device is unplugged, etc.); data is TrackProcessorErrorEventData (since 0.6.2).
      * By default the SDK has closed the device (the device-closed event fires first, then this one);
      * if `fallbackToRaw: true` was passed when setting it, the SDK has detached the processor and sends the original content instead
      */
     static readonly TRACK_PROCESSOR_ERROR = 'track_processor_error';
     /**
      * The browser's autoplay policy blocked remote audio playback; data is the blocked track BaseTrack (since 0.7.0).
      * Fires only with the initialization parameter `autoPlayDialog: false` (the SDK's built-in dialog disabled): call
      * `toggleRemoteAudioMute(false)` / `startPlayRemoteAudio(uid)` (or `track.startPlay()`) again inside a user gesture such as a click to resume playback
      */
     static readonly TRACK_AUTOPLAY_FAIL = 'track_autoplay_fail';
}

```

## Data of room events

The `data` types of the `CommonRoomEventType` / `RoomEventType` events, grouped by purpose. For `UserInfo`, `ShareType`, `CameraState`, `MicState`, `Role`, `HandupType`, `UserHandupStep`, `ChatMsgType`, `McuTaskType`, `McuTaskStatus`, `DisconnectReason` and similar types, see [Data types](/en/meeting/web/types).

### Disconnecting and leaving

```typescript
/** DISCONNECTED: you were forced out of the meeting */
export interface DisconnectEventData {
    /** Reason for leaving */
    reason: DisconnectReason;
    /** Error */
    error?: any;
}

/** USER_EXIT: another user left the meeting */
export interface UserExitEventData {
    /** User id */
    uid: string;
    /** Reason for leaving */
    reason: DisconnectReason;
}

/** ROOM_JOIN_FAILED: joining the room failed */
export interface RoomJoinFailedEventData {
    /** User id */
    uid: string;
    /** User nickname */
    name: string;
    /** Error description */
    err_desc: string;
    /** Failure type */
    failed_type: string;
}
```

### Member state

```typescript
/** USER_INFO_UPDATED: a member snapshot was refreshed (since 0.7.0); re-read getUserInfo(uid) */
export interface UserInfoUpdatedEventData {
    /** The member whose snapshot was refreshed */
    uid: string;
}

/** Element of the HANDUP_LIST_CHANGED data and of getHandupList() (since 0.7.0) */
export interface HandupInfo {
    /** The member who raised a hand */
    uid: string;
    /** Raised-hand type (request microphone / camera / chat / sharing / drawing) */
    type: HandupType;
}

/** USER_CAMREA_STATE_CHANGED: a user's camera state changed */
export interface UserCameraStateChangeEventData {
    /** User */
    uid: string;
    /** Camera state */
    camera_state: CameraState;
    /** Whether a host made the change */
    by_admin: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** USER_EXTRA_SCREEN_CHANGED: a user's extra screen-share stream (EXTRA_SCREEN) started or stopped */
export interface UserExtraScreenChangeEventData {
    /** User */
    uid: string;
    /** Whether the stream is being published */
    active: boolean;
}

/** USER_MIC_STATE_CHANGED: a user's mic state changed */
export interface UserMicStateChangeEventData {
    /** User */
    uid: string;
    /** Mic state */
    mic_state: MicState;
    /** Whether a host made the change */
    by_admin: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** USER_NAME_CHANGED: a user's nickname changed */
export interface UserNameChangeEventData {
    /** User */
    uid: string;
    /** Nickname */
    nickname: string;
    /** Whether a host made the change */
    by_admin: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** USER_ROLE_CHANGED: a user's role changed */
export interface UserRoleChangeEventData {
    /** User */
    uid: string;
    /** Role */
    role: Role;
    /** Operator user id */
    op_uid?: string;
}

/** USER_CHAT_DISABLED_CHANGED: a user's chat-disabled state changed */
export interface UserChatDisabledChangeEventData {
    /** User */
    uid: string;
    /** Whether chat is disabled */
    chat_disabled: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** USER_HANDUP: raise-hand events (hosts only) */
export interface UserHandupEventData {
    /** User */
    uid: string;
    /** Raise-hand type */
    type: HandupType;
    /** Raise-hand step */
    step: UserHandupStep;
}

/** ACTIVE_SPEAKERS_CHANGED: the active speaker list changed (full snapshot). Only fired by the SeaStart SFU engine */
export interface ActiveSpeakersEventData {
    /** Server timestamp (unix ms), for ordering and diagnostics */
    ts: number;
    /** Users currently speaking, sorted by level from high to low */
    speakers: ActiveSpeakerInfo[];
}

export interface ActiveSpeakerInfo {
    /** User id */
    uid: string;
    /** Audio track id; tells tracks apart when one user publishes several audio tracks */
    trackId: string;
    /** Current volume, normalized linear 0–1 (0 is silence, 1 is 0 dBov), quantized to steps of 1/8, so it can drive a level meter directly; for dB use 20 * Math.log10(level) */
    level: number;
}
```

### Meeting settings

```typescript
/** ROOM_CAMREA_STATE_CHANGED: the room's camera-disabled state changed */
export interface RoomCameraStateChangeEventData {
    /** Whether video is disabled in the room */
    camera_disabled: boolean;
    /** Whether members are prevented from turning their video back on */
    self_unmute_camera_disabled: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** ROOM_MIC_STATE_CHANGED: the room's mic-disabled state changed */
export interface RoomMicStateChangeEventData {
    /** Whether mics are disabled in the room */
    mic_disabled: boolean;
    /** Whether members are prevented from unmuting themselves */
    self_unmute_mic_disabled: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** ROOM_SHARE_STATE_CHANGED: the room's share-disabled state changed */
export interface RoomShareStateChangeEventData {
    /** Whether sharing is disabled in the room */
    share_disabled: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** ROOM_CHAT_DISABLED_CHANGED: the room's chat-disabled state changed */
export interface RoomChatDisabledChangeEventData {
    /** Whether chat is disabled in the room */
    chat_disabled: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** ROOM_SCREENSHOT_DISABLED_CHANGED: the room's screenshot-disabled state changed */
export interface RoomScreenshotDisabledChangeEventData {
    /** Whether screenshots are disabled in the room */
    screenshot_disabled: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** ROOM_WATERMARK_DISABLED_CHANGED: the room's watermark-disabled state changed */
export interface RoomWatermarkDisabledChangeEventData {
    /** Whether the watermark is disabled in the room */
    watermark_disabled: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** ROOM_LOCKED_CHANGED: the room's locked state changed */
export interface RoomLockedChangeEventData {
    /** Whether the room is locked */
    locked: boolean;
    /** Operator user id */
    op_uid?: string;
}
```

### Sharing, messages and recording

```typescript
/** ROOM_SHARE_START: sharing started in the room */
export interface RoomShareStartEventData {
    /** Sharing user */
    uid: string;
    /** Share type */
    share_type: ShareType;
}

/** ROOM_SHARE_STOP: sharing stopped in the room */
export interface RoomShareStopEventData {
    /** User who was sharing */
    uid: string;
    /** Share type that was in use */
    share_type: ShareType;
    /** Whether a host stopped it */
    by_admin: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** ROOM_CHAT_MSG: room chat message */
export interface RoomChatMsgEventData {
    /**
     * Message ID, the same value as the id of history messages (roomChatMsgList), usable for deduplication (since 0.7.0).
     * Older servers do not send this field; custom-type messages are not stored and have no id
     */
    id?: string;
    /** Message type */
    msg_type: ChatMsgType;
    /** Message content */
    msg: string;
    /** Sender */
    uid?: string;
    /** Whether it is a private message */
    private: boolean;
    /**
     * Private message recipient uid (same meaning as target_id of history messages); absent for public messages (since 0.7.0).
     * Older servers do not send this field, so only private tells you it is private
     */
    target_id?: string;
}

/** ROOM_CUSTOM_MSG: room custom message */
export interface RoomCustomMsgEventData {
    /**
     * Message name (since 0.7.2). user_send_room_chat_message for messages members send with sendRoomCustomMessage,
     * admin_send_room_chat_message for messages sent through the server API, and the original name for others
     */
    action: string;
    /** Message content; for messages the SDK does not recognize, the original content (JSON string) */
    msg: string;
    /** Sender */
    uid?: string;
    /** Whether it is a private message */
    private: boolean;
}

/** ROOM_MCU_TASK: room MCU task message */
export interface RoomMcuTaskEventData {
    /** Task type */
    task_type: McuTaskType;
    /** Task status */
    task_status: McuTaskStatus;
    /** Error description */
    err_desc: string;
}

/** MEETING_ALARM: in-meeting alarm (since 0.6.1). Received only by members allowed to see alarms:
 *  the host and co-hosts when custom roles aren't enabled, or roles whose perms include alarm when they are */
export interface MeetingAlarmEventData {
    /** Alarm ID */
    alarm_id: string;
    /** Alarm source: mcu cloud recording / stream mixing task, stream_push live push, agent AI agent */
    source: string;
    /** Alarm type, a subtype within the source; for alarms reported by an AI agent, its custom type */
    kind: string;
    /** Alarm level: 2 warning, 3 critical */
    level: number;
    /** One-line summary */
    brief: string;
    /** Details (only for alarms reported by AI agents) */
    detail: string;
    /** uid of the member the alarm is about; empty if none. Use it to locate their video */
    target_uid: string;
    /** Display name of the member the alarm is about */
    target_name: string;
    /** Time the alarm was raised (seconds) */
    alarm_at: number;
}
```

### Local processors (since 0.6.2)

```typescript
/** TRACK_PROCESSOR_ERROR: a local processor failed to rebuild after the source changed */
export interface TrackProcessorErrorEventData {
    /** The device that failed: camera or mic */
    kind: 'camera' | 'mic';
    /** The local track that failed */
    track: LocalCameraTrack | LocalMicTrack;
    /** Cause of the error */
    error: Error;
    /** true: per fallbackToRaw, the processor was detached and the original content is sent instead */
    fallback_to_raw: boolean;
    /** true: fallbackToRaw wasn't set, so the SDK closed the device */
    device_closed: boolean;
}
```

```typescript
smeeting.onNotifyRoomEvent = (evt: RoomEvent) => {
  if (evt.type === RoomEventType.TRACK_PROCESSOR_ERROR) {
    const data = evt.data as TrackProcessorErrorEventData;
    if (data.device_closed) {
      // Masking / the voice changer couldn't be rebuilt on the new device and the camera or mic was closed; ask the user to turn it back on
    }
  }
};
```

### Transcription and minutes (since 0.3.6)

Transcription works in two passes: while someone is speaking, several partial results with `is_final = false` arrive (low latency, may be inaccurate); when the sentence ends, one final result with `is_final = true` arrives (punctuated, more accurate). For captions, join the partial results per `uid` into a temporary "speaking" line and replace it with the final sentence when it arrives.

```typescript
/** ROOM_ASR_STATE_CHANGED: meeting transcription (captions) turned on or off */
export interface RoomAsrStateChangeEventData {
    /** Whether it is on */
    enabled: boolean;
    /** Error description when turning on failed */
    err_desc: string;
    /** When turned on, the live translation language in effect for this session (e.g. en); an empty string means no translation. Empty when turned off, and on older servers (since 0.6.3) */
    trans_lang: string;
}

/** ROOM_ASR_TRANS_LANG_CHANGED: the host changed the live translation language mid-meeting with adminAsrSetTranslateLang (since 0.6.3) */
export interface RoomAsrTransLangChangeEventData {
    /** The language now in effect (e.g. en); an empty string means no translation */
    lang: string;
    /** The host's setting: a language code / 'none' (no translation) / an empty string (follow the app's AI settings) */
    translate_lang: string;
}

/** ASR_RESULT: transcription result (caption text) */
export interface AsrResultEventData {
    /** Speaker user id */
    uid: string;
    /** Speaker nickname */
    name: string;
    /** Text: a partial result when not final, the full sentence when final */
    text: string;
    /** Whether this is the final sentence */
    is_final: boolean;
    /** Raw recognition mode, e.g. 2pass-online / 2pass-offline */
    mode: string;
}

/** ASR_TRANSLATION: translated caption (live translation), only for final sentences; arrives after the matching ASR_RESULT */
export interface AsrTranslationEventData {
    /** Transcription session id */
    session_id: string;
    /** Sentence id */
    sentence_id: string;
    /** Speaker user id */
    uid: string;
    /** Speaker nickname */
    name: string;
    /** Original text */
    text: string;
    /** Translated text */
    trans_text: string;
    /** Translation language, e.g. en / zh. When interpretation is on, each sentence arrives once per language of the members in the meeting; for captions, take the one whose lang equals my language */
    lang: string;
    /**
     * URL of the synthesized speech for the translation (absolute URL, already built by the SDK), present only when simultaneous interpretation is on and synthesis succeeded; expires after 10 minutes (since 0.3.9).
     * The interpretation player built into the Web SDK plays it automatically by its rules, so you usually don't need to handle it
     */
    audio_url: string;
}

/** AI_SUMMARY_READY: meeting minutes finished or failed; get the content with aiSummary() */
export interface AiSummaryReadyEventData {
    /** Transcription session id */
    session_id: string;
    /** Minutes status: 2 done, 3 failed */
    status: number;
}
```

### Simultaneous interpretation (since 0.3.9)

For how to use interpretation and the playback rules of the built-in player, see [SMeeting · Simultaneous interpretation](/en/meeting/web/api-reference/SMeeting#simultaneous-interpretation). For the interpretation state when entering, check `isInterpEnabled()` and `getRoomInfo()`, then update incrementally with the two events below; after reconnecting, the SDK re-emits them if anything changed.

```typescript
/** ROOM_INTERP_STATE_CHANGED: simultaneous interpretation on/off state changed */
export interface RoomInterpStateChangeEventData {
    /** Whether it's on */
    enabled: boolean;
    /** Volume the speaker's original voice is lowered to while interpretation audio plays (0–1, 0 is muted) */
    duck_volume: number;
    /** Reason for a passive shutdown (such as transcription having stopped) */
    err_desc: string;
}

/** USER_INTERP_LANG_CHANGED: a member's interpretation language ("my language") changed */
export interface UserInterpLangChangeEventData {
    /** Member user id */
    uid: string;
    /** The effective language, such as zh / en (the meeting's default language when the member resets to default) */
    lang: string;
}
```

### Sign-in, waiting room, breakout groups and roll call

```typescript
/** SIGN_IN_ACTIVITY: in-meeting sign-in */
export interface SignInActivityEventData {
    /** Host user id */
    host_id: string;
    /** Host nickname */
    host_name: string;
    /** Round */
    epoch: number;
    /** Start time */
    begin_at: number;
    /** Planned duration */
    dur: number;
    /** End time */
    end_at: number;
    /** Sign-in description */
    desc: string;
}

/** SIGN_IN_FINISH: in-meeting sign-in ended (manually or automatically) */
export interface SignInFinishEventData {
    /** Host user id */
    host_id: string;
    /** Host nickname */
    host_name: string;
    /** Round */
    epoch: number;
}

/** USER_ENTER_WAITING_ROOM: a user entered the waiting room */
export interface UserEnterWaitingRoomEventData {
    /** User id */
    uid: string;
    /** User nickname */
    name: string;
    /** User avatar */
    avatar: string;
}

/** USER_EXIT_WAITING_ROOM: a user left the waiting room */
export interface UserExitWaitingRoomEventData {
    /** User id */
    uid: string;
    /** User nickname */
    name: string;
    /** User avatar */
    avatar: string;
}

/** ADMIN_UPDATE_WAITING_ROOM_DISABLED: the waiting-room-disabled state changed */
export interface AdminUpdateWaitingRoomDisabledEventData {
    /** Whether the waiting room is disabled */
    waiting_room_disabled: boolean;
    /** Operator user id */
    op_uid?: string;
}

/** ADMIN_START_SUB_MEETING: the host started breakout groups */
export interface AdminStartSubMeetingEventData {
    /** Meeting id */
    meeting_id: string;
    /** Meeting title */
    title: string;
    /** User id list */
    uids: string[];
}

/** ADMIN_STOP_SUB_MEETING: the host ended breakout groups */
export interface AdminStopSubMeetingEventData {
    /** Parent meeting id */
    parent: string;
}

/** ADMIN_MOVE_SUB_MEETING_USER: a user was moved between groups, or between a group and the main meeting */
export interface AdminMoveSubMeetingUserEventData {
    /** Current meeting ID */
    from_meeting_id: string;
    /** Current meeting title */
    from_meeting_title: string;
    /** Target meeting ID */
    to_meeting_id: string;
    /** Target meeting title */
    to_meeting_title: string;
}

/** ROLL_CALL_NAMED: in-meeting roll call */
export interface RollCallNamedEventData {
    /** Roll call id */
    id: string;
    /** User ID */
    sid: string;
    /** Current time */
    time: number;
}
```

### Host requests

```typescript
/** ADMIN_CONFIRM_HANDUP: the host handled your raise-hand request */
export interface AdminConfirmHandupEventData {
    /** Raise-hand type */
    type: HandupType;
    /** Whether it was approved */
    approve: boolean;
    /** Operator user id */
    op_uid?: string;
    /** Target user id */
    target_id: string;
}

/** ADMIN_REQUEST_OPEN_MIC: the host asks you to unmute your mic */
export interface AdminRequestOpenMicEventData {
    /** Operator user id */
    op_uid?: string;
}

/** ADMIN_REQUEST_OPEN_CAMERA: the host asks you to turn on your camera */
export interface AdminRequestOpenCameraEventData {
    /** Operator user id */
    op_uid?: string;
}

/** ADMIN_REQUEST_OPEN_SHARE: the host asks you to share your screen (since 0.3.7) */
export interface AdminRequestOpenShareEventData {
    /** User id of the requesting host (may be an empty string when sent by the server); pass it back as adminUid of requestShare to accept */
    op_uid?: string;
}
```

## Out-of-meeting message events

After enabling out-of-meeting messages with `smeeting.enableIm()`, listen for them with `onIm` / `onceIm` / `offIm` (since 0.7.0).
IM events share some type names with room events (`reconnecting`, `disconnected`, etc.), so they have their own set of methods and are not mixed with `on`;
the unsubscribe function, the `'*'` wildcard, exception isolation, and not being removed on logout or leaving work the same as `on`. The type → data map is `ImEventDataMap`.

```typescript
import { CommonImEventType } from '@seastart/smeeting-web-sdk';

const offCall = smeeting.onIm(CommonImEventType.CALL_CALLING, ({ data }) => {
  console.log('Someone is calling you into a meeting', data.content.room_no);
});
```

You can also keep using the single callback `smeeting.onNotifyImEvent`:

```typescript
smeeting.onNotifyImEvent = (evt: ImEvent) => {
  switch (evt.type) {
    case CommonImEventType.CALL_CALLING:
      // someone is calling you into a meeting
      break;
    case CommonImEventType.IM_CUSTOM_MSG: {
      // your own business message; branch on action
      const data = evt.data as ImCustomMsgEventData;
      console.log(data.action, data.content, data.uid);
      break;
    }
  }
};
```

CommonImEventType and the corresponding `data`:

```typescript
    /** Auto-reconnect started; no data */
    static readonly RECONNECTING = 'reconnecting';
    /** Reconnected; no data */
    static readonly RECONNECTED = 'reconnected';
    /** Your IM connection was forcibly closed; data is ImDisconnectEventData */
    static readonly DISCONNECTED = 'disconnected';

    /** Incoming call; data is ImCallCallingEventData */
    static readonly CALL_CALLING = 'call_calling';
    /** Meeting reminder; data is ImMeetingRemindEventData */
    static readonly MEETING_REMIND = 'meeting_remind';
    /** Moved out of the waiting room; data is ImAdminMoveOutWaitingRoomEventData */
    static readonly ADMIN_MOVE_OUT_WAITING_ROOM = 'admin_move_out_waiting_room';
    /** A breakout group asks for help; data is ImUserHelpSubMeetingEventData */
    static readonly USER_HELP_SUB_MEETING = 'user_help_sub_meeting';
    /** The host has joined; sent privately to members blocked by 2120 who are waiting for the host; data is ImHostEnteredEventData (since v0.3.10) */
    static readonly HOST_ENTERED = 'host_entered';
    /** The meeting has ended or been canceled; sent privately to members still in the waiting room or waiting for the host; data is ImWaitingMeetingEndEventData (since v0.3.10) */
    static readonly WAITING_MEETING_END = 'waiting_meeting_end';
    /** Custom business message (action is not one of the built-in types above); data is ImCustomMsgEventData (since v0.3.2) */
    static readonly IM_CUSTOM_MSG = 'im_custom_msg';
```

Custom messages are sent with the server API [`im/send-msg`](/en/rtc/server-api/im#send-an-im-message). Choose your own `action` values (avoid the built-in names above); `content` is passed through unchanged:

```typescript
interface ImCustomMsgEventData {
    /** Message type: the action given when sending */
    action: string;
    /** Message body: the content given when sending */
    content: any;
    /** Sender's session ID */
    sid: string;
    /** Sender's user ID */
    uid: string;
    /** Sender's name */
    name: string;
}
```

`data` of the other out-of-meeting message events:

```typescript
/** Common fields (sender) of out-of-meeting message event data */
export interface ImBaseEventData {
    /** Session ID */
    sid: string;
    /** User ID */
    uid: string;
    /** User name */
    name: string;
    /** User avatar */
    avatar?: string;
}

/** DISCONNECTED: your out-of-meeting message connection was forcibly closed */
export interface ImDisconnectEventData {
    /** Disconnect reason */
    reason: ImDisconnectReason;
    /** Error */
    error?: any;
}

export enum ImDisconnectReason {
    /** Error */
    Error = -1,
    /** Left on your own */
    Self = 1,
    /** Kicked */
    Kicked = 2,
    /** Heartbeat timeout */
    Timeout = 4,
}

/** CALL_CALLING: you are being called into a meeting */
export interface ImCallCallingEventData extends ImBaseEventData {
    content: {
        /** Room number */
        room_no: string;
        /** Meeting ID */
        meeting_id: string;
        /** Meeting title */
        title: string;
        /** Whether joining is forced */
        force_join: boolean;
    };
}

/** MEETING_REMIND: meeting reminder */
export interface ImMeetingRemindEventData extends ImBaseEventData {
    content: {
        /** Room number */
        room_no: string;
        /** Meeting ID */
        meeting_id: string;
        /** Meeting title */
        title: string;
        /** Creator */
        creator_name: string;
        /** Planned duration */
        plan_dur: number;
        /** Planned start time */
        plan_time: number;
        /** Whether joining is forced */
        force_join: boolean;
    };
}

/** ADMIN_MOVE_OUT_WAITING_ROOM: you were moved out of the waiting room (sent privately to that member) */
export interface ImAdminMoveOutWaitingRoomEventData extends ImBaseEventData {
    content: {
        /** Main meeting ID */
        parent: string;
        /** Breakout meeting ID */
        meeting_id: string;
        /** Group name */
        title: string;
    };
}

/** HOST_ENTERED: the host has joined (sent privately to members waiting for the host). Call enterRoom again with the original password; if the meeting also has the waiting room on, you will get 2118 next */
export interface ImHostEnteredEventData extends ImBaseEventData {
    content: {
        /** Meeting ID */
        meeting_id: string;
        /** Room number */
        room_no: string;
        /** Meeting title */
        title: string;
    };
}

/** WAITING_MEETING_END: the meeting has ended or been canceled (sent privately to members in the waiting room or waiting for the host). Show a notice and leave the waiting page */
export interface ImWaitingMeetingEndEventData extends ImBaseEventData {
    content: {
        /** Meeting ID */
        meeting_id: string;
        /** Room number */
        room_no: string;
        /** Meeting title */
        title: string;
    };
}

/** USER_HELP_SUB_MEETING: a breakout group asks for help (sent privately to the host / co-hosts) */
export interface ImUserHelpSubMeetingEventData extends ImBaseEventData {
    content: {
        /** Main meeting ID */
        parent: string;
        /** Breakout meeting ID */
        meeting_id: string;
        /** Group name */
        title: string;
    };
}
```
