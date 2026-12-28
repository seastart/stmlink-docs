---
title: "事件参考"
description: "Web SMeeting 会议 SDK 全量事件列表与触发时机说明"
---

## 监听房间事件

推荐用 `on` / `once` / `off`（0.7.0 起）监听，可在多处同时监听，data 类型按事件名自动推导：

```typescript
import { RoomEventType } from '@seastart/smeeting-web-sdk';

// on 返回取消函数，不再需要时调用即可解绑
const offChat = smeeting.on(RoomEventType.ROOM_CHAT_MSG, ({ data }) => {
  console.log(data.uid, data.msg); // data 自动推导为 RoomChatMsgEventData
});

// 只监听一次，触发后自动移除
smeeting.once(RoomEventType.ROOM_ENTERED, () => {
  console.log('入会完成，可以读 getRoomInfo / getUsersInfo 了');
});

// '*' 监听全部房间事件，switch (evt.type) 的分支里 data 自动收窄
smeeting.on('*', (evt) => {
  console.log('收到房间事件', evt.type, evt.data);
});

offChat(); // 等同于 smeeting.off(RoomEventType.ROOM_CHAT_MSG, listener)
```

+ 回调参数为 `{ type, data }`；`once` 也返回取消函数，触发前可提前取消
+ 派发顺序：先 `onNotifyRoomEvent`，再按注册顺序调用监听器（同类型的在前，`'*'` 在后）
+ 单个监听器抛错只记日志，不影响其它监听器和 SDK 流程
+ **离会不会自动移除监听器**（`onNotifyRoomEvent` 也不会被置空），下次入会继续生效；不再需要时用取消函数或 `off` 解绑
+ type → data 的映射表为 `WebRoomEventDataMap`（Web 独有事件 + 共有事件 `RoomEventDataMap`），单个事件的形态为 `RoomEventOf<K, M>`，全部事件的联合为 `AnyRoomEvent<M>`

只需要一个监听时，也可以继续用单个回调 `onNotifyRoomEvent`：

```typescript
smeeting.onNotifyRoomEvent = (evt: RoomEvent) => {
  console.log('收到房间事件', evt);
  switch (evt.type) {
      // ...
  }
};
```

RoomEvent 定义如下：

```typescript
/** 房间事件通知（onNotifyRoomEvent 与 on() 监听器收到的都是它） */
declare class RoomEvent {
    /** 事件类型，取值见 RoomEventType / CommonRoomEventType 的静态成员 */
    type: string;
    /** 事件携带的数据 */
    data?: any;
}
```

## 入会、离会与快照刷新事件（0.7.0 起）

| 事件 | 触发时机 |
| --- | --- |
| `ROOM_ENTERED` | `enterRoom` 建好会议快照后、返回之前触发。适合在入会前就挂好监听的状态层（如组件库）得知「可以读快照了」 |
| `ROOM_EXITED` | 本端已离会、会议状态已清空。**每次会话只发一次**，三种情况都会触发：主动 `exitRoom`（频道已离开、本地轨道已停止后发，之前还会先收到一次 `DISCONNECTED`，reason 为 Self）；被动断开（紧随 `DISCONNECTED` 之后）；主持人调 `adminDestroyRoom` 结束会议（请求成功后立即发） |
| `USER_INFO_UPDATED` | 成员快照（`getUserInfo` / `getUsersInfo`）写入之后触发，data 为 `{ uid }`。成员入会 / 离会不发本事件（见 `USER_ENTER` / `USER_EXIT`）。本人的麦克风、摄像头、共享状态由本端开关时写入，同样会触发 |
| `ROOM_INFO_UPDATED` | 房间快照（`getRoomInfo`）写入之后触发，无 data。入会时的首次构建不发 |
| `HANDUP_LIST_CHANGED` | 待处理的举手列表（`getHandupList()`）真正变化后触发，data 为变化后的列表，先于引起变化的 `USER_HANDUP` / `ADMIN_CONFIRM_HANDUP` / `USER_EXIT` 等事件派发 |

<Note>
`USER_NAME_CHANGED`、`USER_ROLE_CHANGED`、`ROOM_LOCKED_CHANGED` 等专项事件可能早于快照刷新到达。只想知道「什么变了」用专项事件；要读最新快照，以 `USER_INFO_UPDATED` / `ROOM_INFO_UPDATED` 为准。
</Note>

<Warning>
主持人调 `adminDestroyRoom` 结束会议时，SDK 不主动离开频道：`ROOM_EXITED` 发出后，频道与本地轨道要等服务端随后断开（通常 1~2 秒内）才停止，这次断开不再发 `DISCONNECTED`。
</Warning>

## 事件类型

CommonRoomEventType及对应`data`定义如下：

```typescript
    /** 开始断线自动重连，无data */
    static readonly RECONNECTING = 'reconnecting';
    /** 重连成功，断线重连成功后会触发，无data */
    static readonly RECONNECTED = 'reconnected';
    /** 自己被强制退出会议（被踢、被顶号、心跳超时、会议结束等），对应data为 DisconnectEventData。回调返回后 SDK 即清理会议状态，可直接 enterRoom 重新入会（v0.3.3 起） */
    static readonly DISCONNECTED = 'disconnected';
    /** 本端入会完成（会议快照已可读），无data（0.7.0 起） */
    static readonly ROOM_ENTERED = 'room_entered';
    /** 本端已离会、会议状态已清空，无data；每次会话只发一次（0.7.0 起） */
    static readonly ROOM_EXITED = 'room_exited';

    /** 其他用户进入会议，对应data为 UserInfo */
    static readonly USER_ENTER = 'user_enter';
    /** 其他用户退出会议，对应data为 UserExitEventData */
    static readonly USER_EXIT = 'user_exit';
    /** 用户摄像头状态变化(自己/他人主动改变或被主持人改变)，对应data为 UserCameraStateChangeEventData */
    static readonly USER_CAMREA_STATE_CHANGED = "user_camera_state_changed";
    /** 用户额外屏幕共享流（EXTRA_SCREEN）开/关状态变化，对应data为 UserExtraScreenChangeEventData。用于多人同时推 EXTRA_SCREEN 的场景，接收侧据此决定订阅或释放 */
    static readonly USER_EXTRA_SCREEN_CHANGED = "user_extra_screen_changed";
    /** 用户麦克风状态变化(自己/他人主动改变或被主持人改变)，对应data为 UserMicStateChangeEventData */
    static readonly USER_MIC_STATE_CHANGED = "user_mic_state_changed";
    /** 用户昵称变化(自己/他人主动改变或被主持人改变)，对应data为 UserNameChangeEventData */
    static readonly USER_NAME_CHANGED = "user_name_changed";
    /** 用户角色变化，对应data为 UserRoleChangeEventData */
    static readonly USER_ROLE_CHANGED = 'user_role_changed';
    /** 用户聊天禁用状态变化，对应data为 UserChatDisabledChangeEventData */
    static readonly USER_CHAT_DISABLED_CHANGED = 'user_chat_disabled_changed';
    /** 用户举手相关事件(管理员才会收到)，对应data为 UserHandupEventData */
    static readonly USER_HANDUP = 'user_handup';
    /** 成员快照被刷新，对应data为 UserInfoUpdatedEventData（0.7.0 起） */
    static readonly USER_INFO_UPDATED = 'user_info_updated';
    /** 房间快照被刷新，无data（0.7.0 起） */
    static readonly ROOM_INFO_UPDATED = 'room_info_updated';
    /** 待处理的举手列表（getHandupList）变化，对应data为变化后的列表 ReadonlyArray<HandupInfo>（0.7.0 起） */
    static readonly HANDUP_LIST_CHANGED = 'handup_list_changed';

    /** 房间摄像头禁用状态改变，对应data为 RoomCameraStateChangeEventData */
    static readonly ROOM_CAMREA_STATE_CHANGED = 'room_camera_state_changed';
    /** 房间麦克风禁用状态改变，对应data为 RoomMicStateChangeEventData */
    static readonly ROOM_MIC_STATE_CHANGED = 'room_mic_state_changed';
    /** 房间共享禁用状态改变，对应data为 RoomShareStateChangeEventData */
    static readonly ROOM_SHARE_STATE_CHANGED = 'room_share_state_changed';
    /** 房间聊天禁用状态改变，对应data为 RoomChatDisabledChangeEventData */
    static readonly ROOM_CHAT_DISABLED_CHANGED = 'room_chat_disabled_changed';
    /** 房间截屏禁用状态改变，对应data为 RoomScreenshotDisabledChangeEventData */
    static readonly ROOM_SCREENSHOT_DISABLED_CHANGED = 'room_screenshot_disabled_changed';
    /** 房间水印禁用状态改变，对应data为 RoomWatermarkDisabledChangeEventData */
    static readonly ROOM_WATERMARK_DISABLED_CHANGED = 'room_watermark_disabled_changed';
    /** 房间锁定状态改变，对应data为 RoomLockedChangeEventData */
    static readonly ROOM_LOCKED_CHANGED = 'room_locked_changed';
    /** 房间共享开始，对应data为 RoomShareStartEventData */
    static readonly ROOM_SHARE_START = 'room_share_start';
    /** 房间共享结束，对应data为 RoomShareStopEventData */
    static readonly ROOM_SHARE_STOP = 'room_share_stop';
    /** 房间聊天消息，对应data为 RoomChatMsgEventData */
    static readonly ROOM_CHAT_MSG = 'room_chat_msg';
    /** 房间自定义消息，SDK 不认识的会中消息也从这里通知（0.7.2 起），对应data为 RoomCustomMsgEventData */
    static readonly ROOM_CUSTOM_MSG = 'room_custom_msg';
    /** 房间mcu任务，对应data为 RoomMcuTaskEventData */
    static readonly ROOM_MCU_TASK = 'room_mcu_task';
    /** 会中告警（录制异常、推流失败、AI 智能体发现的异常等），只有角色有告警权限的成员才会收到，对应data为 MeetingAlarmEventData（0.6.1 起） */
    static readonly MEETING_ALARM = 'meeting_alarm';
    /** 房间加入失败事件，对应data为 RoomJoinFailedEventData */
    static readonly ROOM_JOIN_FAILED = 'room_join_failed';
    /** 会议转写（字幕）开关状态改变，对应data为 RoomAsrStateChangeEventData（0.3.6 起） */
    static readonly ROOM_ASR_STATE_CHANGED = 'room_asr_state_changed';
    /** 本场实时翻译语言改变（主持人会中切换），对应data为 RoomAsrTransLangChangeEventData（0.6.3 起） */
    static readonly ROOM_ASR_TRANS_LANG_CHANGED = 'room_asr_trans_lang_changed';
    /** 转写结果（字幕原文），对应data为 AsrResultEventData（0.3.6 起） */
    static readonly ASR_RESULT = 'asr_result';
    /** 转写译文（实时翻译），对应data为 AsrTranslationEventData（0.3.6 起） */
    static readonly ASR_TRANSLATION = 'asr_translation';
    /** 会议纪要生成完成/失败，对应data为 AiSummaryReadyEventData（0.3.6 起） */
    static readonly AI_SUMMARY_READY = 'ai_summary_ready';
    /** 同声传译开关状态改变，对应data为 RoomInterpStateChangeEventData（0.3.9 起） */
    static readonly ROOM_INTERP_STATE_CHANGED = 'room_interp_state_changed';
    /** 成员的同传语言（我的语言）改变，对应data为 UserInterpLangChangeEventData（0.3.9 起） */
    static readonly USER_INTERP_LANG_CHANGED = 'user_interp_lang_changed';

    /** 会中签到活动，对应data为 SignInActivityEventData */
    static readonly SIGN_IN_ACTIVITY = 'sign_in_activity';
    /** 会中签到活动手动/自动结束，对应data为 SignInFinishEventData */
    static readonly SIGN_IN_FINISH = 'sign_in_finish';
    /** 会中用户进入等候室，对应data为 UserEnterWaitingRoomEventData */
    static readonly USER_ENTER_WAITING_ROOM = 'user_enter_waiting_room';
    /** 会中用户离开等候室，对应data为 UserExitWaitingRoomEventData */
    static readonly USER_EXIT_WAITING_ROOM = 'user_exit_waiting_room';
    /** 等候室禁用状态改变，对应data为 AdminUpdateWaitingRoomDisabledEventData */
    static readonly ADMIN_UPDATE_WAITING_ROOM_DISABLED = 'admin_update_waiting_room_disabled';
    /** 您被主持人移进等候室（私发给该成员），无data */
    static readonly ADMIN_MOVE_IN_WAITING_ROOM = 'admin_move_in_waiting_room';
    /** 主持人开始分组讨论，对应data为 AdminStartSubMeetingEventData */
    static readonly ADMIN_START_SUB_MEETING = 'admin_start_sub_meeting';
    /** 主持人结束分组讨论，对应data为 AdminStopSubMeetingEventData */
    static readonly ADMIN_STOP_SUB_MEETING = 'admin_stop_sub_meeting';
    /** 在小组之间或小组与主会场之间移动用户，对应data为 AdminMoveSubMeetingUserEventData */
    static readonly ADMIN_MOVE_SUB_MEETING_USER = 'admin_move_sub_meeting_user';
    /** 会中点名，对应data为 RollCallNamedEventData */
    static readonly ROLL_CALL_NAMED = 'roll_call_named';

    /** 主持人处理您的举手申请，对应data为 AdminConfirmHandupEventData */
    static readonly ADMIN_CONFIRM_HANDUP = 'admin_confirm_handup';
    /** 主持人请求您开麦，对应data为 AdminRequestOpenMicEventData */
    static readonly ADMIN_REQUEST_OPEN_MIC = 'admin_request_open_mic';
    /** 主持人请求您开摄像头，对应data为 AdminRequestOpenCameraEventData */
    static readonly ADMIN_REQUEST_OPEN_CAMERA = 'admin_request_open_camera';
    /** 主持人请求您共享屏幕，对应data为 AdminRequestOpenShareEventData（op_uid=发起的主持人）。
     *  同意时调 requestShare(shareType, preset, audioPreset, container, true, data.op_uid)；不同意忽略即可（0.3.7 起） */
    static readonly ADMIN_REQUEST_OPEN_SHARE = 'admin_request_open_share';

```

RoomEventType及对应`data`定义如下：

```typescript
/** 房间事件类型 */
export class RoomEventType extends CommonRoomEventType {
     /** 设备插入 对应data为 MediaDeviceInfo */
     static readonly DEVICE_ADD = 'device_add';
     /** 设备拔出 对应data为 MediaDeviceInfo */
     static readonly DEVICE_REMOVE = 'device_remove';
     /** 流轨道停止，对应data为BaseTrack */
     static readonly TRACK_ENDED = 'track_ended';
     /** 流轨道没有数据 */
     static readonly TRACK_MUTED = 'track_muted';
     /** 流轨道恢复数据 */
     static readonly TRACK_UNMUTED = 'track_unmuted';
     /** 活跃说话人列表变化，对应data为 ActiveSpeakersEventData（全量快照，按 level 降序）。仅 SeaStart SFU 引擎触发 */
     static readonly ACTIVE_SPEAKERS_CHANGED = 'active_speakers_changed';
     /**
      * 本地摄像头 / 麦克风的处理器（setVideoProcessor / setAudioProcessor 设置的）在切换设备、设备拔出自动换默认设备等
      * 换源后重建失败，对应data为 TrackProcessorErrorEventData（0.6.2 起）。默认 SDK 已关闭该设备（先发设备关闭事件，再发本事件）；
      * 设置时传了 `fallbackToRaw: true` 的，SDK 已自动卸下处理器、改发原始内容
      */
     static readonly TRACK_PROCESSOR_ERROR = 'track_processor_error';
     /**
      * 播放远端声音被浏览器自动播放策略拦截，对应data为被拦的轨道 BaseTrack（0.7.0 起）。
      * 只在初始化参数 `autoPlayDialog: false`（关闭 SDK 自带弹窗）时触发：在用户点击等手势里
      * 再调一次 `toggleRemoteAudioMute(false)` / `startPlayRemoteAudio(uid)`（或 `track.startPlay()`）即可恢复播放
      */
     static readonly TRACK_AUTOPLAY_FAIL = 'track_autoplay_fail';
}

```

## 房间事件的 data 定义

下面按用途分组列出 `CommonRoomEventType` / `RoomEventType` 各事件 `data` 的类型。`UserInfo`、`ShareType`、`CameraState`、`MicState`、`Role`、`HandupType`、`UserHandupStep`、`ChatMsgType`、`McuTaskType`、`McuTaskStatus`、`DisconnectReason` 等见 [数据类型](/zh/meeting/web/types)。

### 断线与离会

```typescript
/** DISCONNECTED：自己被强制退出会议 */
export interface DisconnectEventData {
    /** 离开原因 */
    reason: DisconnectReason;
    /** 错误 */
    error?: any;
}

/** USER_EXIT：其他用户退出会议 */
export interface UserExitEventData {
    /** 用户id */
    uid: string;
    /** 离开原因 */
    reason: DisconnectReason;
}

/** ROOM_JOIN_FAILED：房间加入失败 */
export interface RoomJoinFailedEventData {
    /** 用户id */
    uid: string;
    /** 用户昵称 */
    name: string;
    /** 错误描述 */
    err_desc: string;
    /** 失败类型 */
    failed_type: string;
}
```

### 成员状态

```typescript
/** USER_INFO_UPDATED：成员快照被刷新（0.7.0 起），收到后重读 getUserInfo(uid) 即可 */
export interface UserInfoUpdatedEventData {
    /** 快照被刷新的成员 */
    uid: string;
}

/** HANDUP_LIST_CHANGED 的 data 元素，也是 getHandupList() 的元素（0.7.0 起） */
export interface HandupInfo {
    /** 举手的成员 */
    uid: string;
    /** 举手类型（申请开麦克风 / 摄像头 / 聊天 / 共享 / 涂鸦） */
    type: HandupType;
}

/** USER_CAMREA_STATE_CHANGED：用户摄像头状态变化 */
export interface UserCameraStateChangeEventData {
    /** 用户 */
    uid: string;
    /** 摄像头状态 */
    camera_state: CameraState;
    /** 是否管理员操作 */
    by_admin: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** USER_EXTRA_SCREEN_CHANGED：用户额外屏幕共享流（EXTRA_SCREEN）开/关变化 */
export interface UserExtraScreenChangeEventData {
    /** 用户 */
    uid: string;
    /** 是否处于推流中 */
    active: boolean;
}

/** USER_MIC_STATE_CHANGED：用户麦克风状态变化 */
export interface UserMicStateChangeEventData {
    /** 用户 */
    uid: string;
    /** 麦克风状态 */
    mic_state: MicState;
    /** 是否管理员操作 */
    by_admin: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** USER_NAME_CHANGED：用户昵称变化 */
export interface UserNameChangeEventData {
    /** 用户 */
    uid: string;
    /** 昵称 */
    nickname: string;
    /** 是否管理员操作 */
    by_admin: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** USER_ROLE_CHANGED：用户角色变化 */
export interface UserRoleChangeEventData {
    /** 用户 */
    uid: string;
    /** 角色 */
    role: Role;
    /** 操作者用户id */
    op_uid?: string;
}

/** USER_CHAT_DISABLED_CHANGED：用户聊天禁用状态变化 */
export interface UserChatDisabledChangeEventData {
    /** 用户 */
    uid: string;
    /** 聊天禁用状态 */
    chat_disabled: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** USER_HANDUP：用户举手相关事件（管理员才会收到） */
export interface UserHandupEventData {
    /** 用户 */
    uid: string;
    /** 举手类型 */
    type: HandupType;
    /** 举手步骤 */
    step: UserHandupStep;
}

/** ACTIVE_SPEAKERS_CHANGED：活跃说话人列表变化（全量快照）。仅 SeaStart SFU 引擎触发 */
export interface ActiveSpeakersEventData {
    /** 服务端下发时间戳（unix 毫秒），用于排序/诊断 */
    ts: number;
    /** 当前正在说话的用户列表，按 level 从大到小排序 */
    speakers: ActiveSpeakerInfo[];
}

export interface ActiveSpeakerInfo {
    /** 用户 id */
    uid: string;
    /** 对应的音频轨道 id；同一用户发布多条音频轨道时用它区分 */
    trackId: string;
    /** 当前音量，归一化线性值 0~1（0 为静音，1 对应 0 dBov），已量化到 1/8 档位，可直接映射为音柱宽度；转 dB 用 20 * Math.log10(level) */
    level: number;
}
```

### 会议设置

```typescript
/** ROOM_CAMREA_STATE_CHANGED：房间摄像头禁用状态改变 */
export interface RoomCameraStateChangeEventData {
    /** 房间视频禁用状态 */
    camera_disabled: boolean;
    /** 是否禁止自我解除视频状态 */
    self_unmute_camera_disabled: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** ROOM_MIC_STATE_CHANGED：房间麦克风禁用状态改变 */
export interface RoomMicStateChangeEventData {
    /** 房间麦克风禁用状态 */
    mic_disabled: boolean;
    /** 是否禁止自我解除麦克风状态 */
    self_unmute_mic_disabled: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** ROOM_SHARE_STATE_CHANGED：房间共享禁用状态改变 */
export interface RoomShareStateChangeEventData {
    /** 房间共享禁用状态 */
    share_disabled: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** ROOM_CHAT_DISABLED_CHANGED：房间聊天禁用状态改变 */
export interface RoomChatDisabledChangeEventData {
    /** 房间聊天禁用状态 */
    chat_disabled: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** ROOM_SCREENSHOT_DISABLED_CHANGED：房间截屏禁用状态改变 */
export interface RoomScreenshotDisabledChangeEventData {
    /** 房间截屏禁用状态 */
    screenshot_disabled: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** ROOM_WATERMARK_DISABLED_CHANGED：房间水印禁用状态改变 */
export interface RoomWatermarkDisabledChangeEventData {
    /** 房间水印禁用状态 */
    watermark_disabled: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** ROOM_LOCKED_CHANGED：房间锁定状态改变 */
export interface RoomLockedChangeEventData {
    /** 房间锁定状态 */
    locked: boolean;
    /** 操作者用户id */
    op_uid?: string;
}
```

### 共享、消息与录制

```typescript
/** ROOM_SHARE_START：房间共享开始 */
export interface RoomShareStartEventData {
    /** 共享用户 */
    uid: string;
    /** 共享类型 */
    share_type: ShareType;
}

/** ROOM_SHARE_STOP：房间共享结束 */
export interface RoomShareStopEventData {
    /** 原共享用户 */
    uid: string;
    /** 原共享类型 */
    share_type: ShareType;
    /** 是否管理员操作 */
    by_admin: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** ROOM_CHAT_MSG：房间聊天消息 */
export interface RoomChatMsgEventData {
    /**
     * 消息id，与历史消息（roomChatMsgList）的 id 是同一个值，可用来去重（0.7.0 起）。
     * 旧版服务端不带此字段；自定义类型的消息不入库，也没有 id
     */
    id?: string;
    /** 消息类型 */
    msg_type: ChatMsgType;
    /** 消息内容 */
    msg: string;
    /** 发送用户 */
    uid?: string;
    /** 是否私聊 */
    private: boolean;
    /**
     * 私聊接收者 uid（与历史消息的 target_id 同义），公开消息不带（0.7.0 起）。
     * 旧版服务端不带此字段，私聊只能看 private
     */
    target_id?: string;
}

/** ROOM_CUSTOM_MSG：房间自定义消息 */
export interface RoomCustomMsgEventData {
    /**
     * 消息名（0.7.2 起）。成员用 sendRoomCustomMessage 发的为 user_send_room_chat_message，
     * 服务端接口发的为 admin_send_room_chat_message，其余为原始消息名
     */
    action: string;
    /** 消息内容；SDK 不认识的消息为原始内容（JSON 字符串） */
    msg: string;
    /** 发送用户 */
    uid?: string;
    /** 是否私聊 */
    private: boolean;
}

/** ROOM_MCU_TASK：房间 MCU 任务消息 */
export interface RoomMcuTaskEventData {
    /** 任务类型 */
    task_type: McuTaskType;
    /** 任务状态 */
    task_status: McuTaskStatus;
    /** 错误描述 */
    err_desc: string;
}

/** MEETING_ALARM：会中告警（0.6.1 起）。只有有告警权限的成员才会收到：
 *  未启用自定义角色时为主持人、联席主持人；启用时为 perms 含 alarm 的角色 */
export interface MeetingAlarmEventData {
    /** 告警ID */
    alarm_id: string;
    /** 告警来源：mcu 云录制/合流任务、stream_push 直播推流、agent AI 智能体 */
    source: string;
    /** 告警类型，同一来源下的细分；AI 智能体上报的为其自定义类型 */
    kind: string;
    /** 告警级别：2 警告、3 严重 */
    level: number;
    /** 一句话说明 */
    brief: string;
    /** 详细说明（仅 AI 智能体上报的有） */
    detail: string;
    /** 告警针对的成员 uid，无则为空，可据此定位到其画面 */
    target_uid: string;
    /** 告警针对的成员昵称 */
    target_name: string;
    /** 触发时间（秒） */
    alarm_at: number;
}
```

### 本地处理器（0.6.2 起）

```typescript
/** TRACK_PROCESSOR_ERROR：本地处理器换源后重建失败 */
export interface TrackProcessorErrorEventData {
    /** 出错的设备：camera 摄像头 / mic 麦克风 */
    kind: 'camera' | 'mic';
    /** 出错的本地轨道 */
    track: LocalCameraTrack | LocalMicTrack;
    /** 错误原因 */
    error: Error;
    /** true：已按 fallbackToRaw 卸下处理器、改发原始内容 */
    fallback_to_raw: boolean;
    /** true：未设 fallbackToRaw，SDK 已关闭该设备 */
    device_closed: boolean;
}
```

```typescript
smeeting.onNotifyRoomEvent = (evt: RoomEvent) => {
  if (evt.type === RoomEventType.TRACK_PROCESSOR_ERROR) {
    const data = evt.data as TrackProcessorErrorEventData;
    if (data.device_closed) {
      // 打码 / 变声没能在新设备上重建，摄像头或麦克风已被关闭，提示用户重新打开
    }
  }
};
```

### 转写与纪要（0.3.6 起）

转写结果为两遍模式：说话过程中先陆续推送若干条 `is_final = false` 的增量片段（低延迟、可能不准），一句话说完再推送一条 `is_final = true` 的整句定稿（带标点、更准确）。展示字幕时，建议按 `uid` 把增量片段拼成「正在说」的临时行，收到定稿后用整句替换。

```typescript
/** ROOM_ASR_STATE_CHANGED：会议转写（字幕）开关状态改变 */
export interface RoomAsrStateChangeEventData {
    /** 是否开启 */
    enabled: boolean;
    /** 开启失败时的错误描述 */
    err_desc: string;
    /** 开启时本场实际生效的实时翻译语言（如 en），空串表示不翻译；关闭时为空串。旧版服务端为空串（0.6.3 起） */
    trans_lang: string;
}

/** ROOM_ASR_TRANS_LANG_CHANGED：主持人会中调 adminAsrSetTranslateLang 切换了实时翻译语言（0.6.3 起） */
export interface RoomAsrTransLangChangeEventData {
    /** 实际生效的语言（如 en），空串表示不翻译 */
    lang: string;
    /** 主持人的设置值：语言码 / 'none'（不翻译）/ 空串（按应用 AI 设置） */
    translate_lang: string;
}

/** ASR_RESULT：转写结果（字幕原文） */
export interface AsrResultEventData {
    /** 说话人用户id */
    uid: string;
    /** 说话人昵称 */
    name: string;
    /** 文本：非定稿时是增量片段，定稿时是整句 */
    text: string;
    /** 是否整句定稿 */
    is_final: boolean;
    /** 识别引擎原始模式，如 2pass-online / 2pass-offline */
    mode: string;
}

/** ASR_TRANSLATION：转写译文（实时翻译），只针对定稿句，到达时间晚于对应的 ASR_RESULT */
export interface AsrTranslationEventData {
    /** 转写场次id */
    session_id: string;
    /** 句子id */
    sentence_id: string;
    /** 说话人用户id */
    uid: string;
    /** 说话人昵称 */
    name: string;
    /** 原文 */
    text: string;
    /** 译文 */
    trans_text: string;
    /** 译文语言，如 en / zh。同传开启时同一句按在会成员的语言各来一条，字幕取 lang 等于我的语言的那条 */
    lang: string;
    /**
     * 译文的合成语音地址（绝对 URL，SDK 已拼好），只有同声传译开启且合成成功时才有，10 分钟后过期（0.3.9 起）。
     * Web SDK 内置的同传播放器会按规则自动播放，业务一般不用处理
     */
    audio_url: string;
}

/** AI_SUMMARY_READY：会议纪要生成完成或失败，纪要内容用 aiSummary() 获取 */
export interface AiSummaryReadyEventData {
    /** 转写场次id */
    session_id: string;
    /** 纪要状态，2完成, 3失败 */
    status: number;
}
```

### 同声传译（0.3.9 起）

同传的用法与内置播放器的播放规则见 [SMeeting · 同声传译](/zh/meeting/web/api-reference/SMeeting#同声传译)。入会时的同传状态看 `isInterpEnabled()` 与 `getRoomInfo()`，之后按下面两个事件增量更新；断线重连后有变化时 SDK 会补发。

```typescript
/** ROOM_INTERP_STATE_CHANGED：同声传译开关状态改变 */
export interface RoomInterpStateChangeEventData {
    /** 是否开启 */
    enabled: boolean;
    /** 播译音时说话人原声压低到的音量（0~1，0 为静音） */
    duck_volume: number;
    /** 被动关闭时的原因（如转写已停止） */
    err_desc: string;
}

/** USER_INTERP_LANG_CHANGED：成员的同传语言（我的语言）改变 */
export interface UserInterpLangChangeEventData {
    /** 成员用户id */
    uid: string;
    /** 生效的语言，如 zh / en（成员恢复默认时为会议默认语言） */
    lang: string;
}
```

### 签到、等候室、分组与点名

```typescript
/** SIGN_IN_ACTIVITY：会中签到活动 */
export interface SignInActivityEventData {
    /** 主持人用户id */
    host_id: string;
    /** 主持人昵称 */
    host_name: string;
    /** 轮次 */
    epoch: number;
    /** 开始时间 */
    begin_at: number;
    /** 预计时长 */
    dur: number;
    /** 结束时间 */
    end_at: number;
    /** 签到说明 */
    desc: string;
}

/** SIGN_IN_FINISH：会中签到活动手动/自动结束 */
export interface SignInFinishEventData {
    /** 主持人用户id */
    host_id: string;
    /** 主持人昵称 */
    host_name: string;
    /** 轮次 */
    epoch: number;
}

/** USER_ENTER_WAITING_ROOM：会中用户进入等候室 */
export interface UserEnterWaitingRoomEventData {
    /** 用户id */
    uid: string;
    /** 用户昵称 */
    name: string;
    /** 用户头像 */
    avatar: string;
}

/** USER_EXIT_WAITING_ROOM：会中用户离开等候室 */
export interface UserExitWaitingRoomEventData {
    /** 用户id */
    uid: string;
    /** 用户昵称 */
    name: string;
    /** 用户头像 */
    avatar: string;
}

/** ADMIN_UPDATE_WAITING_ROOM_DISABLED：等候室禁用状态改变 */
export interface AdminUpdateWaitingRoomDisabledEventData {
    /** 等候室禁用状态 */
    waiting_room_disabled: boolean;
    /** 操作者用户id */
    op_uid?: string;
}

/** ADMIN_START_SUB_MEETING：主持人开始分组讨论 */
export interface AdminStartSubMeetingEventData {
    /** 会议id */
    meeting_id: string;
    /** 会议标题 */
    title: string;
    /** 用户id列表 */
    uids: string[];
}

/** ADMIN_STOP_SUB_MEETING：主持人结束分组讨论 */
export interface AdminStopSubMeetingEventData {
    /** 父会议id */
    parent: string;
}

/** ADMIN_MOVE_SUB_MEETING_USER：在小组之间或小组与主会场之间移动用户 */
export interface AdminMoveSubMeetingUserEventData {
    /** 当前会议ID */
    from_meeting_id: string;
    /** 当前会议标题 */
    from_meeting_title: string;
    /** 目标会议ID */
    to_meeting_id: string;
    /** 目标会议标题 */
    to_meeting_title: string;
}

/** ROLL_CALL_NAMED：会中点名 */
export interface RollCallNamedEventData {
    /** 点名id */
    id: string;
    /** 用户ID */
    sid: string;
    /** 当前时间 */
    time: number;
}
```

### 主持人请求

```typescript
/** ADMIN_CONFIRM_HANDUP：主持人处理您的举手申请 */
export interface AdminConfirmHandupEventData {
    /** 举手类型 */
    type: HandupType;
    /** 是否同意 */
    approve: boolean;
    /** 操作者用户id */
    op_uid?: string;
    /** 目标用户id */
    target_id: string;
}

/** ADMIN_REQUEST_OPEN_MIC：主持人请求您开麦 */
export interface AdminRequestOpenMicEventData {
    /** 操作者用户id */
    op_uid?: string;
}

/** ADMIN_REQUEST_OPEN_CAMERA：主持人请求您开摄像头 */
export interface AdminRequestOpenCameraEventData {
    /** 操作者用户id */
    op_uid?: string;
}

/** ADMIN_REQUEST_OPEN_SHARE：主持人请求您共享屏幕（0.3.7 起） */
export interface AdminRequestOpenShareEventData {
    /** 发起请求的主持人用户id（服务端发起时可能为空串），同意时作为 requestShare 的 adminUid 传回 */
    op_uid?: string;
}
```

## 会外消息事件

调用 `smeeting.enableIm()` 启用会外消息后，会外消息事件用 `onIm` / `onceIm` / `offIm`（0.7.0 起）监听。
IM 事件与房间事件有同名类型（`reconnecting`、`disconnected` 等），所以是单独一组方法，不与 `on` 混用；
返回取消函数、`'*'` 通配、异常隔离、登出 / 离会不自动移除等规则与 `on` 相同，type → data 的映射表为 `ImEventDataMap`。

```typescript
import { CommonImEventType } from '@seastart/smeeting-web-sdk';

const offCall = smeeting.onIm(CommonImEventType.CALL_CALLING, ({ data }) => {
  console.log('有人呼叫入会', data.content.room_no);
});
```

也可以继续用单个回调 `smeeting.onNotifyImEvent`：

```typescript
smeeting.onNotifyImEvent = (evt: ImEvent) => {
  switch (evt.type) {
    case CommonImEventType.CALL_CALLING:
      // 有人呼叫入会
      break;
    case CommonImEventType.IM_CUSTOM_MSG: {
      // 业务自定义消息，按 action 区分
      const data = evt.data as ImCustomMsgEventData;
      console.log(data.action, data.content, data.uid);
      break;
    }
  }
};
```

CommonImEventType及对应`data`定义如下：

```typescript
    /** 开始断线自动重连，无data */
    static readonly RECONNECTING = 'reconnecting';
    /** 重连成功，无data */
    static readonly RECONNECTED = 'reconnected';
    /** 自己被强制断开会议外消息连接，对应data为 ImDisconnectEventData */
    static readonly DISCONNECTED = 'disconnected';

    /** 开始呼叫，对应data为 ImCallCallingEventData */
    static readonly CALL_CALLING = 'call_calling';
    /** 会议提醒，对应data为 ImMeetingRemindEventData */
    static readonly MEETING_REMIND = 'meeting_remind';
    /** 移出等候室消息，对应data为 ImAdminMoveOutWaitingRoomEventData */
    static readonly ADMIN_MOVE_OUT_WAITING_ROOM = 'admin_move_out_waiting_room';
    /** 小组请求帮助，对应data为 ImUserHelpSubMeetingEventData */
    static readonly USER_HELP_SUB_MEETING = 'user_help_sub_meeting';
    /** 主持人已入会，私发给被 2120 拦下、正在等主持人的成员，对应data为 ImHostEnteredEventData（v0.3.10 起） */
    static readonly HOST_ENTERED = 'host_entered';
    /** 会议已结束或取消，私发给还在等候室或等主持人的成员，对应data为 ImWaitingMeetingEndEventData（v0.3.10 起） */
    static readonly WAITING_MEETING_END = 'waiting_meeting_end';
    /** 业务自定义消息（action 不属于以上内置类型），对应data为 ImCustomMsgEventData（v0.3.2 起） */
    static readonly IM_CUSTOM_MSG = 'im_custom_msg';
```

业务自定义消息由服务端 [`im/send-msg`](/zh/rtc/server-api/im#发送im消息) 发送，`action` 自行约定（不要与上面的内置类型重名），`content` 会原样透传：

```typescript
interface ImCustomMsgEventData {
    /** 消息类型，即发送时填写的 action */
    action: string;
    /** 消息内容，即发送时填写的 content */
    content: any;
    /** 发送者会话ID */
    sid: string;
    /** 发送者用户ID */
    uid: string;
    /** 发送者名称 */
    name: string;
}
```

其余会外消息事件的 `data`：

```typescript
/** 会外消息事件 data 的公共字段（发送者） */
export interface ImBaseEventData {
    /** 会话ID */
    sid: string;
    /** 用户ID */
    uid: string;
    /** 用户名 */
    name: string;
    /** 用户头像 */
    avatar?: string;
}

/** DISCONNECTED：自己被强制断开会外消息连接 */
export interface ImDisconnectEventData {
    /** 断开原因 */
    reason: ImDisconnectReason;
    /** 错误 */
    error?: any;
}

export enum ImDisconnectReason {
    /** 错误 */
    Error = -1,
    /** 主动离开 */
    Self = 1,
    /** 被踢离开 */
    Kicked = 2,
    /** 心跳超时离开 */
    Timeout = 4,
}

/** CALL_CALLING：呼叫入会 */
export interface ImCallCallingEventData extends ImBaseEventData {
    content: {
        /** 房间号 */
        room_no: string;
        /** 会议ID */
        meeting_id: string;
        /** 会议标题 */
        title: string;
        /** 是否强制加入 */
        force_join: boolean;
    };
}

/** MEETING_REMIND：会议提醒 */
export interface ImMeetingRemindEventData extends ImBaseEventData {
    content: {
        /** 房间号 */
        room_no: string;
        /** 会议ID */
        meeting_id: string;
        /** 会议标题 */
        title: string;
        /** 创建者 */
        creator_name: string;
        /** 预计时长 */
        plan_dur: number;
        /** 预计开始时间 */
        plan_time: number;
        /** 是否强制加入 */
        force_join: boolean;
    };
}

/** ADMIN_MOVE_OUT_WAITING_ROOM：被移出等候室（私发给该成员） */
export interface ImAdminMoveOutWaitingRoomEventData extends ImBaseEventData {
    content: {
        /** 主会场会议ID */
        parent: string;
        /** 分会场会议ID */
        meeting_id: string;
        /** 小组名称 */
        title: string;
    };
}

/** HOST_ENTERED：主持人已入会（私发给等主持人的成员）。收到后重新 enterRoom（带原密码）；会议同时开着等候室时会再收到 2118 */
export interface ImHostEnteredEventData extends ImBaseEventData {
    content: {
        /** 会议ID */
        meeting_id: string;
        /** 房间号 */
        room_no: string;
        /** 会议标题 */
        title: string;
    };
}

/** WAITING_MEETING_END：会议已结束或取消（私发给等候室、等主持人的成员）。收到后提示并离开等待页 */
export interface ImWaitingMeetingEndEventData extends ImBaseEventData {
    content: {
        /** 会议ID */
        meeting_id: string;
        /** 房间号 */
        room_no: string;
        /** 会议标题 */
        title: string;
    };
}

/** USER_HELP_SUB_MEETING：小组请求帮助（私发给主持人/联席主持人） */
export interface ImUserHelpSubMeetingEventData extends ImBaseEventData {
    content: {
        /** 主会场会议ID */
        parent: string;
        /** 分会场会议ID */
        meeting_id: string;
        /** 小组名称 */
        title: string;
    };
}
```
