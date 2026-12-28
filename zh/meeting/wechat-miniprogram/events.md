---
title: "事件参考"
description: "微信小程序 SMeeting 会议 SDK 全量事件列表与触发时机说明"
---

推荐用 `on` / `once` / `off`（0.3.0 起）监听房间事件，可在多处同时监听，data 类型按事件名自动推导：

```typescript
import { CommonRoomEventType } from '@seastart/smeeting-wx-sdk';

// on 返回取消函数，页面 onUnload 时调用即可解绑
const offChat = smeeting.on(CommonRoomEventType.ROOM_CHAT_MSG, ({ data }) => {
  console.log(data.uid, data.msg); // data 自动推导为 RoomChatMsgEventData
});
// 只监听一次
smeeting.once(CommonRoomEventType.ROOM_EXITED, () => {
  wx.navigateBack();
});
// '*' 监听全部房间事件
smeeting.on('*', (evt) => console.log(evt.type, evt.data));
```

+ 回调参数为 `{ type, data }`；先调 `onNotifyRoomEvent`，再按注册顺序调用监听器；单个监听器抛错不影响其它监听器
+ **离会不会自动移除监听器**，不再需要时用取消函数或 `off` 解绑
+ 会外消息（IM）事件用单独一组 `onIm` / `onceIm` / `offIm`，用法相同

只需要一个监听时，也可以继续用单个回调`smeeting.onNotifyRoomEvent`：

```typescript
// 回调事件响应
smeeting.onNotifyRoomEvent = (evt: RoomEvent) => {
  console.log('收到房间事件', evt);
  switch (evt.type) {
      // ...
  }
})
```

RoomEvent 定义如下：

```typescript
/** 房间事件通知 */
declare class RoomEvent {
    /** 事件类型 */
    type: CommonRoomEventType;
    /** 事件携带的数据 */
    data?: any;
}
```

CommonRoomEventType及对应`data`定义如下：

```typescript
    /** 开始断线自动重连，无data */
    static readonly RECONNECTING = "reconnecting";

    /** 重连成功，断线重连成功后会触发，无data */
    static readonly RECONNECTED = "reconnected";

    /** 自己被强制退出会议（被踢、被顶号、心跳超时、会议结束等），对应data为 DisconnectEventData。回调返回后 SDK 即清理会议状态，可直接 enterRoom 重新入会（v0.1.2 起） */
    static readonly DISCONNECTED = "disconnected";

    /** 本端入会完成（会议快照已可读），无data（0.3.0 起） */
    static readonly ROOM_ENTERED = "room_entered";

    /**
     * 本端已离会、会议状态已清空，无data（0.3.0 起）。每次会话只发一次：主动 exitRoom、被动断开（紧随 DISCONNECTED）、
     * 主持人 adminDestroyRoom 结束会议（请求成功后立即发；SDK 不主动离开频道，由服务端随后断开，这次断开不再发 DISCONNECTED）都会触发
     */
    static readonly ROOM_EXITED = "room_exited";

    /** 其他用户进入会议，对应data为 UserInfo */
    static readonly USER_ENTER = "user_enter";

    /** 其他用户退出会议，对应data为 UserExitEventData */
    static readonly USER_EXIT = "user_exit";

    /** 用户摄像头状态变化(自己/他人主动改变或被主持人改变)，对应data为 UserCameraStateChangeEventData */
    static readonly USER_CAMREA_STATE_CHANGED = "user_camera_state_changed";

    /** 用户麦克风状态变化(自己/他人主动改变或被主持人改变)，对应data为 UserMicStateChangeEventData */
    static readonly USER_MIC_STATE_CHANGED = "user_mic_state_changed";

    /** 用户昵称变化(自己/他人主动改变或被主持人改变)，对应data为 UserNameChangeEventData */
    static readonly USER_NAME_CHANGED = "user_name_changed";

    /** 用户角色变化，对应data为 UserRoleChangeEventData */
    static readonly USER_ROLE_CHANGED = "user_role_changed";

    /** 用户聊天禁用状态变化，对应data为 UserChatDisabledChangeEventData */
    static readonly USER_CHAT_DISABLED_CHANGED = "user_chat_disabled_changed";

    /** 用户举手相关事件(管理员才会收到)，对应data为 UserHandupEventData */
    static readonly USER_HANDUP = "user_handup";

    /** 成员快照（getUserInfo / getUsersInfo）被刷新，对应data为 { uid }（0.3.0 起）。改名、角色等专项事件可能早于快照刷新到达，要读最新快照以本事件为准 */
    static readonly USER_INFO_UPDATED = "user_info_updated";

    /** 房间快照（getRoomInfo）被刷新，无data（0.3.0 起） */
    static readonly ROOM_INFO_UPDATED = "room_info_updated";

    /** 待处理的举手列表（getHandupList）变化，对应data为变化后的列表 { uid, type }[]（0.3.0 起） */
    static readonly HANDUP_LIST_CHANGED = "handup_list_changed";

    /** 房间摄像头禁用状态改变，对应data为 RoomCameraStateChangeEventData */
    static readonly ROOM_CAMREA_STATE_CHANGED = "room_camera_state_changed";

    /** 房间麦克风禁用状态改变，对应data为 RoomMicStateChangeEventData */
    static readonly ROOM_MIC_STATE_CHANGED = "room_mic_state_changed";

    /** 房间聊天禁用状态改变，对应data为 RoomChatDisabledChangeEventData */
    static readonly ROOM_CHAT_DISABLED_CHANGED = "room_chat_disabled_changed";

    /** 房间截屏禁用状态改变，对应data为 RoomScreenshotDisabledChangeEventData */
    static readonly ROOM_SCREENSHOT_DISABLED_CHANGED = "room_screenshot_disabled_changed";

    /** 房间水印禁用状态改变，对应data为 RoomWatermarkDisabledChangeEventData */
    static readonly ROOM_WATERMARK_DISABLED_CHANGED = "room_watermark_disabled_changed";

    /** 房间锁定状态改变，对应data为 RoomLockedChangeEventData */
    static readonly ROOM_LOCKED_CHANGED = "room_locked_changed";

    /** 房间共享开始，对应data为 RoomShareStartEventData */
    static readonly ROOM_SHARE_START = "room_share_start";

    /** 房间共享结束，对应data为 RoomShareStopEventData */
    static readonly ROOM_SHARE_STOP = "room_share_stop";

    /** 房间聊天消息，对应data为 RoomChatMsgEventData（0.3.0 起带服务端消息 id 与私聊接收人 target_id，需服务端 v1.17.0+） */
    static readonly ROOM_CHAT_MSG = "room_chat_msg";

    /** 房间自定义消息，SDK 不认识的会中消息也从这里通知（0.3.1 起），对应data为 RoomCustomMsgEventData（含消息名 action） */
    static readonly ROOM_CUSTOM_MSG = "room_custom_msg";

    /** 会中告警（录制异常、推流失败、AI 智能体发现的异常等），只有角色有告警权限的成员才会收到，对应data为 MeetingAlarmEventData（0.2.1 起） */
    static readonly MEETING_ALARM = "meeting_alarm";

    /** 主持人处理您的举手申请，对应data为 AdminConfirmHandupEventData */
    static readonly ADMIN_CONFIRM_HANDUP = "admin_confirm_handup";

    /** 主持人请求您开麦，对应data为 AdminRequestOpenMicEventData */
    static readonly ADMIN_REQUEST_OPEN_MIC = "admin_request_open_mic";

    /** 主持人请求您开摄像头，对应data为 AdminRequestOpenCameraEventData */
    static readonly ADMIN_REQUEST_OPEN_CAMERA = "admin_request_open_camera";

```

`MeetingAlarmEventData` 定义如下：

```typescript
/** MEETING_ALARM：会中告警（0.2.1 起）。只有有告警权限的成员才会收到：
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
