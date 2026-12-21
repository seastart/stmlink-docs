---
title: "类型定义"
description: "Web SMeeting 会议 SDK 完整类型与结构体定义"
---

#### 轨道描述 TrackDesc
```typescript
/** 轨道描述 */
export enum TrackDesc {
    /** 麦克风流 */
    MIC = 'mic',
    /** 摄像头大流 */
    CAMERAL_BIG = 'camera_big',
    /** 摄像头小流 */
    CAMERAL_SMALL = 'camera_small',
    /** 桌面共享流 */
    SCREEN = 'screen',
}
```

#### 举手类型 HandupType
```typescript
/**
 * 举手类型
 */
export enum HandupType {
    /**
     * 申请开麦克风
     */
    Mic = 1,
    /**
     * 申请开摄像头
     */
    Camera = 2,
    /**
     * 申请聊天
     */
    Chat = 3,
    /**
     * 申请共享
     */
    Share = 4,
    /**
     * 申请涂鸦（绘画）（0.7.0 起）
     */
    Draw = 5,
}
```

#### 待处理的举手 HandupInfo
```typescript
/**
 * 一条待处理的举手申请（getHandupList 的元素、HANDUP_LIST_CHANGED 的 data 元素）（0.7.0 起）
 */
export interface HandupInfo {
    /** 举手的成员 */
    uid: string;
    /** 举手类型（申请开麦克风 / 摄像头 / 聊天 / 共享 / 涂鸦） */
    type: HandupType;
}
```

#### 用户举手动作步骤  UserHandupStep
```typescript
/**
 * 用户举手动作步骤
 */
export enum UserHandupStep {
    /**
     * 请求举手
     */
    Request = 1,
    /**
     * 取消举手
     */
    Cancel = 2,
    /**
     * 确认打开设备
     */
    ConfirmOpen = 3,
    /**
     * 拒绝打开设备
     */
    RejectOpen = 4,
}
```

#### 摄像头状态 CameraState
```typescript
/**
 * 摄像头状态
 */
export enum CameraState {
    /**
     * 开
     */
    On = 1,
    /**
     * 关
     */
    Off = 2,
}
```

#### 麦克风状态 MicState
```typescript
/**
 * 麦克风状态
 */
export enum MicState {
    /**
     * 开
     */
    On = 1,
    /**
     * 关
     */
    Off = 2,
}

```

#### 房间共享类型 ShareType 
```typescript
/**
 * 房间共享类型
 */
export enum ShareType {
    /**
     * 屏幕共享
     */
    Screen = 1,
    /**
     * 电子白板
     */
    WhiteBoard = 2,
}

```

#### 共享状态 ShareState
```typescript
export type ShareState = 0 | ShareType;
```

#### 角色类型 Role
```typescript
/**
 * 角色类型
 */
export enum Role {
    /**
     * 普通成员
     */
    Member = 0,
    /**
     * 主持人
     */
    Host = 1,
    /**
     * 联席主持人
     */
    CoHost = 2,
}
```

#### 聊天消息类型 ChatMsgType
```typescript
/**
 * 聊天消息类型
 */
export enum ChatMsgType {
    /**
     * 文本
     */
    Text = 1,
    /**
     * 文件
     */
    File = 2,
    /**
     * 图片
     */
    Pic = 3,
    /**
     * 语音
     */
    Sound = 4,
}
```

#### 聊天消息 ChatMsgInfo
```typescript
/**
 * 聊天历史消息（roomChatMsgList 返回）
 */
export interface ChatMsgInfo {
    /** 消息id */
    id: string;
    /** 会议ID */
    meeting_id: string;
    /** 消息内容（文件/图片等为JSON字符串） */
    msg: string;
    /** 消息类型 */
    msg_type: ChatMsgType;
    /** 发送者id */
    sender_id: string;
    /** 发送者名称 */
    sender_name: string;
    /**
     * 私聊接收者 uid，空串为公开消息（0.7.0 起）。需 SMeeting 服务端 v1.17.0 及以上，历史只返回公开消息与本人收发的私聊。
     * 旧版服务端不带此字段（也不过滤别人的私聊）；服务端加此字段之前的旧私聊同样为空串，无法与公开消息区分
     */
    target_id?: string;
    /** 创建时间（秒级时间戳） */
    created_at: number;
}
```

#### 预签名上传资源类别 PresignedPutObjectType
```typescript
export enum PresignedPutObjectType {
    /** 附件 */
    Attach = 'attach',
    /** 背景图 */
    Background = 'background',
    /** 用户 */
    User = 'user',
    /** 聊天 */
    Chat = 'chat'
}
```

#### 用户离开房间的原因 DisconnectReason
```typescript
/**
 * 用户离开房间的原因
 */
export declare enum DisconnectReason {
	/** 错误 */
	Error = -1,
	/** 主动离开 */
	Self = 1,
	/** 被踢离开 */
	Kicked = 2,
	/** 被顶号 */
	Replace = 3,
	/** 心跳超时离开 */
	Timeout = 4,
	/** 房间销毁离开 */
	Destroy = 5
}
```

#### 会议类型 MeetingType
```typescript
/**
 * 会议类型
 */
export enum MeetingType {
    /** 即时会议 */
    Instant = 1,
    /** 预约会议 */
    Appointment = 2
}
```

#### 入会静音状态 EntryMutePolicy
```typescript
/**
 * 入会静音状态
 */
export enum EntryMutePolicy {
    /** 开启入会静音(所有人入会默认静音) */
    Silent = 1,
    /** 不限制，跟随客户端初始音频状态 */
    UnRestrict = 2,
    /** 超6人静音(超过6人后入会静音) */
    SilentAfter6 = 3,
}
```

#### 登录sdk的token信息 MeetingToken
```typescript
/**
 * 登录sdk的token信息
 */
export interface MeetingToken {
    /** 应用ID */
    app_id: string;
    /** 用户ID */
    user_id: string;
    /** 过期时间 */
    exp_at: number;
    /** 客户端密钥 */
    client_key: string;
    /** sdk接口前缀 */
    client_api: string;
}
```

#### 用户类型 UserType
```typescript
/**
 * 用户类型
 */
export enum UserType {
    /** 普通用户 */
    Normal = 1,
    /** SIP用户 */
    SIP = 2,
    /** H323用户 */
    H323 = 3,
}
```

#### sdk构造参数 SdkInitParams
```typescript
/**
 * sdk构造参数
 */
export interface SdkInitParams {
    /** 日志等级 */
    logLevel?: LogLevel;
    /** 日志目标 */
    logTarget?: LogTarget;
    /**
     * 语言（如 `zh-CN`、`en`），进程级全局配置，会同时设置底层 SRTC（0.3.0 起）。
     * 影响：请求会议服务端 / SRTC 服务端时的 `Accept-Language` 头（服务端业务错误文案的语言）、自动播放提示框的内置文案。
     * SDK 自身的报错（206xxx，以及透传的 106xxx）固定为英文，不受此参数影响。
     * 不传则跟随 `navigator.language`，取不到时为 `zh`。
     */
    language?: string;
    /**
     * 自动播放提示框文案覆盖，进程级全局配置（0.3.0 起）。
     * 未覆盖的字段按 `language` 取内置中 / 英文案。类型见 SRTC 的 AutoPlayDialogText。
     */
    autoPlayDialogText?: AutoPlayDialogText;
    /**
     * 播放远端声音被浏览器自动播放策略拦截时，是否弹 SDK 自带的「点击播放」弹窗，默认 true（0.7.0 起）。
     * 设为 false 时不弹窗，改抛房间事件 `TRACK_AUTOPLAY_FAIL`，由业务自己引导用户点击后重新播放；
     * 作用于 `toggleRemoteAudioMute` / `startPlayRemoteAudio`（调用时 opt 显式传了 disableAutoPlayDialog 的以 opt 为准）
     * 与同传译音（被拦时跳过该句）
     */
    autoPlayDialog?: boolean;
}
```

#### 创建/修改会议参数 MeetingCreateReq
```typescript
/**
 * 创建/修改会议参数
 */
export interface MeetingCreateReq {
    /** 房间号 */
    room_no?: string;
    /** 会议标题 */
    title: string;
    /** 会议说明 */
    content?: string;
    /** 会议限制类型(默认无限制) */
    attend_type?: AttendType,
    /** 参会人员用户id */
    conferee?: string[];
    /** 入会密码 */
    password?: string;
    /** 会议类型 1:即时会议(默认) 2：预约会议 */
    meeting_type?: MeetingType;
    /** 开始时间(时间戳秒) */
    plan_time?: number;
    /** 会议时长(单位分钟) */
    plan_dur?: number;
    /** 入会静音选项 */
    entry_mute_policy?: EntryMutePolicy;
    /** 水印是否关闭 */
    watermark_disabled?: boolean;
    /** 截屏是否禁止 */
    screenshot_disabled?: boolean;
    /** 房间禁聊天 */
    chat_disabled?: boolean;
    /** 扩展字段 */
    extend_info?: string;
    /** 会议模式(默认普通模式) */
    meeting_mode: MeetingMode,
    /** 布局 */
    layout_data?: LayoutData
    /** 是否开启录制 */
    auto_record?: boolean
}
```

#### 加入会议参数 MeetingEnterReq
```typescript
/**
 * 加入会议参数
 */
export interface MeetingEnterReq {
    /** 房间号 */
    room_no: string;
    /** 入会密码 */
    password?: string;
    /** 会中昵称 */
    nickname: string;
    /** 会中头像 */
    avatar?: string;
    /** 扩展字段 */
    extend_info?: string;
}
```

#### 流媒体供应商 StreamVendor
```typescript
/**
 * 流媒体供应商（getStreamVendor() 返回值、enterRoom 返回的 stream_vendor）
 */
export enum StreamVendor {
    /** ook流媒体（已退役） */
    Ook = "ook",
    /** seastart流媒体：SDK 按显示尺寸自动切换大小流 */
    Seastart = "seastart",
    /** 网宿cdn：要小流须显式订阅 camera_small */
    WangsuCDN = "wangsucdn"
}
```

#### 房间信息
```typescript
/**
 * 房间信息
 */
export interface RoomInfo {
    /** 会议ID */
    id: string;
    /** 房间号 */
    room_no: string;
    /** 会议标题 */
    title: string;
    /** 会议说明 */
    content: string;
    /** 会议类型，1即时会议, 2预约会议 */
    meeting_type: MeetingType;
    /** 开始时间，unix时间戳(秒) */
    begin_time: number;
    /** 结束时间，unix时间戳(秒) */
    end_time: number;
    /** 入会静音选项，1 入会默认静音，2 跟随客户端初始音频状态，3 超过6人后入会静音 */
    entry_mute_policy: EntryMutePolicy;
    /** 关水印设置，false不限, true关水印 */
    watermark_disabled: boolean;
    /** 禁截屏设置，false不限, true禁截屏 */
    screenshot_disabled: boolean;
    /** 禁聊设置，false不限, true禁聊 */
    chat_disabled: boolean;
    /** 静音设置，false不限, true静音 */
    mic_disabled: boolean;
    /** 禁画设置，false不限, true禁画 */
    camera_disabled: boolean;
    /** 禁自我解除静音，false不限, true禁解除 */
    self_unmute_mic_disabled: boolean;
    /** 禁自我解除禁画，false不限, true禁解除 */
    self_unmute_camera_disabled: boolean;
    /** 房间锁定状态，false不限, true锁定 */
    locked: boolean;
    /** 共享状态，0无, 1屏幕, 2白板 */
    share_state: ShareState;
    /** 共享者ID */
    share_uid: string;
    /** 创建者ID */
    creator: string;
    /** 主持人ID */
    host_uid: string;
    /** 联席主持ID列表 */
    co_hosts: string[];
    /** 自定义扩展，json串表示的键值对 */
    extend_info: string;
    /** 会议转写（字幕）是否开启；旧版服务端无此字段（0.3.6 起） */
    asr_enabled?: boolean;
    /** 同声传译是否开启；旧版服务端无此字段（0.3.9 起） */
    interp_enabled?: boolean;
    /** 播译音时说话人原声压低到的音量（0~1，0 为静音）（0.3.9 起） */
    interp_duck_volume?: number;
    /** 设过同传语言的成员：uid → 语言。SDK 入会后从服务端取全量、按 USER_INTERP_LANG_CHANGED 增量维护（0.3.9 起） */
    interp_langs?: Record<string, string>;
    /** 没设同传语言的成员按此语言算，默认 zh（0.3.9 起） */
    interp_default_lang?: string;
}
```

#### 用户信息 UserInfo
```typescript
/**
 * 用户信息
 */
export interface UserInfo {
    /** 用户id */
    uid: string;
    /** 会中昵称 */
    name: string;
    /** 设备类型 */
    device_type: DeviceType;
    /** 设备ID */
    device_id: string;
    /** 客户端sdk版本号 */
    version: string;
    /** 进入时间 */
    join_at: number;

    /** 会中角色，0普通, 1主持, 2联席主持 */
    role: Role;
    /** 会中头像 */
    avatar: string;
    /** 麦克风状态，1开, 2关 */
    mic_state: MicState;
    /** 摄像头状态，1开, 2关 */
    camera_state: CameraState;
    /** 共享状态，0无, 1屏幕, 2白板 */
    share_state: ShareState;
    /** 是否被踢出，false正常, true被踢 */
    is_kickout: boolean;
    /** 禁聊设置，false不限, true禁聊 */
    chat_disabled: boolean;
    /** 自定义扩展，json串表示的键值对 */
    extend_info: string;
}
```

#### 当前会议  Room
```typescript
/**
 * 当前会议
 */
export interface Room {
    /**
     * 当前会议id
     * @internal
     */
    meetingId: string;
    /**
     * 当前会议信息
     */
    info: RoomInfo;
    /**
     * 当前会议中用户
     */
    users: Record<string, UserInfo>;
}
```

#### 会议信息
```typescript
export interface MeetingInfo {
    /** 会议ID */
    id: string;
    /** 会议标题 */
    title: string;
    /** 房间号 */
    room_no: string;
    /** 会议限制类型 */
    attend_type: AttendType;
    /** 会议类型 */
    meeting_type: MeetingType;
    /** 会议模式 */
    meeting_mode: MeetingMode;
    /** 是否开启录制 */
    auto_record: boolean
    /** 布局数据 */
    layout_data: LayoutData;
    /** 会议状态 */
    meeting_status: MeetingStatus;
    /** 参会人员用户id */
    conferee: string[];
    /** 会议计划时间 */
    plan_time: number;
    /** 会议时长(秒) */
    plan_dur: number;
    /** 会议开始时间 */
    begin_time: number;
    /** 会议结束时间 */
    end_time: number;
    /** 会议创建时间 */
    created_at: number;
    /** 会议创建者 */
    creator: string;
    /** 会议主持人 */
    /** 本人的外部角色配置（服务端配了自定义角色且本人有角色时才有，0.6.0 起） */
    role_config?: RoleConfig;
}
```

#### 外部角色配置 RoleConfig（0.6.0 起）

服务端配置了自定义角色时，入会和会议详情里会带上本人角色的这一段配置，用 `getRoleConfig()` 读取。含义见[核心概念 · 自定义角色](/zh/meeting/key-concepts#自定义角色)。

```typescript
/** 流名：camera 摄像头、mic 声音、screen 屏幕共享、extra_screen 常驻桌面画面 */
export type RoleStream = 'camera' | 'mic' | 'screen' | 'extra_screen';

/** 单路流的发布规则 */
export interface RolePublishRule {
    /** 入会后自动打开 */
    auto?: boolean;
    /** 必须发：打不开就不让入会，中途停发就退出会议 */
    required?: boolean;
    /** 发前处理（处理项名字） */
    process?: string[];
}

/** 处理项参数：type 决定用哪个插件，其余字段为插件参数 */
export interface RoleProcessorSpec {
    /** anonymize 人像打码 / voice_changer 变声 / denoise 降噪 */
    type: 'anonymize' | 'voice_changer' | 'denoise';
    /** 其余插件参数，如 style、target、level、preset、pitch、formant、engine */
    [key: string]: unknown;
}

export interface RoleConfig {
    /** 本人角色值 */
    role: number;
    /** 本人角色名 */
    name?: string;
    /** 能看到的按钮（白名单），如 member、cloud_record、manage */
    perms?: string[];
    /** 入会发流规则 */
    publish?: Partial<Record<RoleStream, RolePublishRule>>;
    /** 本人预览的处理项名字 */
    preview?: string[];
    /** 收流规则：对方角色值（或 device 表示设备）→ 流名 → 收到后的处理项名字，空数组表示原样；没写的不收 */
    subscribe?: Record<string, Partial<Record<RoleStream, string[]>>>;
    /** 本人规则引用到的处理项 */
    processors?: Record<string, RoleProcessorSpec>;
    /** 各角色值 → 名称 */
    role_names?: Record<string, string>;
}
```

#### 分页参数
```typescript
export interface PageParam {
    /** 当前页码 */
    page: number;
    /** 每页条数 */
    'per-page': number;
}
```

#### 分页数据
```typescript
export interface MetaRes {
    totalCount: number;
    pageCount: number;
    currentPage: number;
    perPage: number;
}
```

#### 参会记录
```typescript
export interface ParticipantInfo {
    /** id */
    id: string;
    /** 参会成员用户id */
    user_id: string;
    /** 参会成员昵称 */
    nickname: string;
    /** 进入时间 */
    enter_at: number;
    /** 离开时间 */
    exit_at: number;
}
```

#### 入会设备类型
```typescript
export enum AgentType {
    /** SIP */
    SIP = 2,
    /** H323 */
    H323 = 3,
    /** GB28181 */
    GB28181 = 4,
    /** RTSP拉流 */
    RTSP = 5,
    /** RTMP拉流 */
    RTMP = 6,
    /** 文件播放 */
    FilePlay = 7,
    /** 腾讯会议 */
    TencentMeet = 8,
    /** AI */
    AI = 9,
}
```

#### 入会设备状态
```typescript
export enum AgentStatus {
    /** 空闲 */
    Idle = 1,
    /** 忙碌 */
    Busy = 2,
    /** 离线 */
    Offline = 3,
}
```

#### 入会设备信息
```typescript
export interface AgentInfo {
    /** 设备ID */
    id: string;
    /** 设备名称 */
    name: string;
    /** 设备类型 */
    type: AgentType;
    /** 设备状态 */
    status: AgentStatus;
    /** 设备标识 */
    contact: string;
    /** 备注 */
    remark: string;
}
```

#### 布局类型
```typescript
export enum LayoutType {
    /** 自动布局 */
    Auto = 'auto',
    /** 全屏 */
    Full = 'full',
    /** 二等分 */
    Grids2 = 'grids_2', 
    /** 品字形 */
    Grids3 = 'grids_3',
    /** 四宫格 */
    Grids4 = 'grids_4',
    /** 五宫格 */
    Grids5 = 'grids_5',
    /** 六宫格 */
    Grids6 = 'grids_6',
    /** 八宫格 */
    Grids8 = 'grids_8',
    /** 九宫格 */
    Grids9 = 'grids_9',
    /** 十宫格 */
    Grids10 = 'grids_10',
    /** 十二宫格 */
    Grids12 = 'grids_12',
    /** 十六宫格 */
    Grids16 = 'grids_16',
    /** 二十宫格 */
    Grids20 = 'grids_20',
    /** 二十五宫格 */
    Grids25 = 'grids_25',
    /** 右侧小窗口 */
    Right4 = 'right_4',
    /** 顶部小窗口 */
    Top4 = 'top_4',
    /** 下L型布局 */
    Br7 = 'br_7',
    /** 上L型布局 */
    Tl7 = 'tl_7',
    /** 左右布局 */
    Tb8 = 'tb_8',
}
```

#### 布局相关
```typescript

/** 水印 */
export interface Watermark {
    /** 类型 0默认, 1无, 2单排, 3多排 */
	type: number;
    /** 指定内容, 空表示自动(会议标题) */
	text: string;
    /** 字体大小, 0表示默认 */
	size?: number;
    /** 字体颜色, 空表示默认 */
	color?: string;
    /** 轮廓颜色, 空表示默认值 */
	ol_color?: string;
    /** 轮廓线宽, 0表示默认值 */
	ol_width?: number;
}

/** 标签 */
export interface Tag {
    /** 字母或组合: L左, R右, T上, B下 */
	type: string;
    /** 指定内容, 空表示自动(会中名称) */
	text: string;
    /** 字体大小, 0表示默认 */
	size?: number;
    /** 字体颜色, 空表示默认 */
	color?: string;
    /** 背景颜色, 空表示默认 */
	bg_color?: string;
}

/** 宫格 */
export interface Cell {
    /** 格子序号, 排序规则按HTML中标签的顺序 */
	idx: number;
    /** 是否优先绑定会议内的共享流 */
	bind_share: boolean;
    /**
     * 是否为语音激励格, 该格自动显示当前正在说话的成员, 不传等于 false。
     * 只对固定布局生效(auto 下忽略); 一个布局最多一格; 不能与 bind_share 标在同一格; 该格无需指定 uid(所在逻辑块 uids 可留空)
     * 需服务端 rtc-backend v1.14.0 / MCU 1.4.0 及以上, 自 0.4.0 起提供
     */
	bind_speaker?: boolean;
    /** 标签 */
	tag: Tag;
}

/** 逻辑块 */
export interface DivList {
    /** 宫格列表, 空表示剩余格子共用此处的用户 */
	cells: Cell[];
    /** 用户ID列表, 空表示大轮询在线剩余用户, 多个表示小轮询 */
	uids: string[];
}

/** 布局数据 */
export interface LayoutData {
    /** 布局类型 */
	layout: LayoutType;
    /** 轮询间隔 0表示不轮询 */
	polling_dur?: number;
    /** 水印 */
	watermark?: Watermark;
    /**
     * 说话人边框高亮, 开启后正在说话的成员所在格子画一圈高亮边框, 随说话人自动切换, 不传等于 false。
     * 所有布局(含 auto)都生效, 可与语音激励格(bind_speaker)同时使用; 需服务端 rtc-backend v1.14.0 / MCU 1.4.0 及以上, 自 0.4.0 起提供
     */
	speaker_border?: boolean;
    /** 标签 */
	tag?: Tag;
    /** 逻辑块列表 */
	div_list?: DivList[];
}


```

#### mcu录制相关
```typescript
/**
 * 开启录制请求参数
 */
export interface McuStartReq {
    /** 1录像模式 2合流模式 3录像+合流 */
	task_type: McuTaskType;
    /** 录制文件标题 */
	title: string;
    /** 操作人 */
	user_name: string;
    /** 布局  */
	layout_data: LayoutData;
}

/**
 * 录制配置信息
 */
export interface McuRecordConfig {
    /** app_id */
	app_id: string;
    /** 布局类型 */
	layout: LayoutType;
    /** 水印类型 */
	watermark_type: number;
    /** 水印文本 */
	watermark_text: string;
    /** 标签类型 */
	window_tag_type: string;
    /** 标签文本 */
	window_tag_text: string;
    /** 创建时间 */
	created_at: number;
    /** 更新时间 */
	updated_at: number;
}

/**
 * 录制文件(一次录制任务的一个分片)
 *
 * 一次录制会产出多个文件：按时长切段、或中断后续录都会多出一片，按 seq 排序即播放顺序。
 */
export interface McuRecordFile {
    /** 录制文件ID，单独取播放地址/删除时用 */
	record_id: string;
    /** 所属录制任务ID */
	task_id: string;
    /** 会议id */
	channel: string;
    /** 分片序号，从1开始 */
	seq: number;
    /** 文件大小(字节) */
	vod_size: number;
    /** 本片时长(秒) */
	duration: number;
    /** 本片开始时间(秒级时间戳) */
	began_at: number;
    /** 本片结束时间(秒级时间戳) */
	ended_at: number;
    /** 相对任务开始的偏移(毫秒)，做多片连播的进度轴用 */
	offset_ms: number;
    /** 分片原因 0未知 1按时长切段 2中断后续录(与上一片间有空洞) */
	reason: number;
    /** 预签名播放地址，有效期2小时 */
	addr: string;
    /** 记录创建时间(秒级时间戳) */
	created_at: number;
}

/**
 * 录制任务详情
 */
export interface McuRecordDetail {
    /** 任务id */
	task_id: string;
    /** 操作人ID */
	op_uid: string;
    /** 操作人 */
	op_name: string;
    /** 会议id */
	channel: string;
    /** 会议标题 */
	title: string;
    /** 房间号 */
	room_no: string;
    /** 任务状态 */
	task_status: McuTaskStatus;
    /** 任务状态描述 */
	err_desc: string;
    /** 录制开始时间(秒级时间戳)，0表示底层任务还没跑起来 */
	began_at: number;
    /** 录制结束时间(秒级时间戳)，0表示未结束 */
	ended_at: number;
    /** 录制文件数 */
	record_count: number;
    /** 全部录制文件的总时长(秒) */
	total_duration: number;
    /** 全部录制文件的总字节 */
	total_size: number;
    /** 录制文件列表 */
	records: McuRecordFile[] | null;
    /**
     * 录制开始时间(秒级时间戳)
     * @deprecated 两级模型改造前的老字段，与 began_at 等价，请改用 began_at
     */
	mcu_at: number;
    /**
     * 录制总时长(秒)
     * @deprecated 两级模型改造前的老字段，与 total_duration 等价，请改用 total_duration
     */
	mcu_dur: number;
    /** 标签 */
	tags: string;
    /** 创建时间 */
	created_at: number;
    /** 更新时间 */
	updated_at: number;
    /** 服务器当前时间(秒)，用于前端本地时间不准时辅助计算录制时长 */
	now: number;
}

/**
 * mcu任务类型
 */

export enum McuTaskType {
    /** 录像模式 */
    Record = 1,
    /** 合流模式 */
    Mix = 2,
    /** 录像+合流 */
    MixAndRecord = 3,
}

/**
 * mcu任务状态，取值与服务端 task_status 一致
 * 注意：0.2.0 及以前的定义有误（Exception = 2、Normal = 3），0.3.0 起成员名不变、值已改正；
 * 直接写数字 2 / 3 判断的代码需自查
 */
export enum McuTaskStatus {
    /** 待开始（临时过渡状态，已下发指令、底层任务尚未跑起来） */
    WaitStart = 0,
    /** 进行中 */
    Running = 1,
    /** 待结束（临时过渡状态，已下发停止指令、底层尚未确认结束） */
    WaitEnd = 2,
    /** 异常结束，原因见 err_desc */
    Exception = 3,
    /** 正常结束 */
    Normal = 4,
}
```


#### 会议转写与纪要（0.3.6 起）
`aiSummary()` 返回 `MeetingAiSummary[]`，`aiTranscript()` 返回 `MeetingAiTranscript[]`。中途关闭再开启转写会产生多场，两者的场次划分一致。
```typescript
/** 纪要状态 */
export enum AiSummaryStatus {
    /** 排队中 */
    Queued = 0,
    /** 生成中 */
    Generating = 1,
    /** 已完成 */
    Done = 2,
    /** 失败 */
    Failed = 3,
}

/** 会议纪要（一场转写对应一份） */
export interface AiSummary {
    /** 纪要id */
    summary_id: string;
    /** 转写场次id */
    session_id: string;
    /** 纪要模板id */
    template_id: string;
    /** 纪要状态 */
    status: AiSummaryStatus;
    /** 纪要正文，Markdown 格式 */
    content: string;
    /** 生成所用模型 */
    model: string;
    /** 失败原因（状态为失败时）；重新生成失败时 content 仍保留上一次成功的内容 */
    error: string;
    /** 完成时间，unix时间戳(秒) */
    finished_at: number;
    /** 创建时间，unix时间戳(秒) */
    created_at: number;
    /** 最后变更时间，unix时间戳(秒) */
    updated_at: number;
}

/** 会议的一场转写及其纪要 */
export interface MeetingAiSummary {
    /** 转写场次id */
    session_id: string;
    /** 转写开始时间，unix时间戳(秒) */
    started_at: number;
    /** 转写结束时间，unix时间戳(秒)，进行中为0 */
    ended_at: number;
    /** 场次状态，1转写中, 2已结束 */
    status: number;
    /** 转写句子数 */
    sentence_count: number;
    /** 纪要状态，-1未生成, 其余同 AiSummaryStatus */
    summary_status: number;
    /** 最新纪要，尚未生成时为 null */
    summary: AiSummary | null;
}

/** 转写的一句定稿原文 */
export interface AsrSentence {
    /** 句子id，与 ASR_TRANSLATION 事件的 sentence_id 对应 */
    sentence_id: string;
    /** 转写场次id */
    session_id: string;
    /** 说话人用户id */
    uid: string;
    /** 说话人会中昵称 */
    name: string;
    /** 原文 */
    sentence: string;
    /** 句首时刻，相对场次开始(started_at)的毫秒 */
    begin_ms: number;
    /** 句尾时刻，相对场次开始(started_at)的毫秒 */
    end_ms: number;
    /** 译文，未开启实时翻译时为空 */
    trans_text: string;
    /** 译文语言，如 en */
    trans_lang: string;
    /** 产生时间，unix时间戳(秒) */
    created_at: number;
}

/** 会议的一场转写及其原文 */
export interface MeetingAiTranscript {
    /** 转写场次id */
    session_id: string;
    /** 转写开始时间，unix时间戳(秒) */
    started_at: number;
    /** 转写结束时间，unix时间戳(秒)，进行中为0 */
    ended_at: number;
    /** 场次状态，1转写中, 2已结束 */
    status: number;
    /** 定稿句子，按 begin_ms 升序 */
    sentences: AsrSentence[];
}
```

#### 同声传译相关（0.3.9 起）
`getInterpLangs()` 的返回值。事件数据 `RoomInterpStateChangeEventData`、`UserInterpLangChangeEventData` 见[事件](/zh/meeting/web/events)。
```typescript
/** 会议的同声传译状态与成员语言表 */
export interface InterpLangs {
    /** 同声传译是否开启 */
    enabled: boolean;
    /** 播译音时说话人原声压低到的音量（0~1），未开启时为 0 */
    duck_volume: number;
    /** 没设语言的成员按此语言算，如 zh */
    default_lang: string;
    /** 设过语言的成员：uid → 语言 */
    langs: Record<string, string>;
    /** 转写开启时本场实际生效的实时翻译语言，空串表示不翻译 / 没在转写（0.6.3 起） */
    translate_lang: string;
    /** 应用 AI 设置的默认翻译语言，未开启默认翻译为空串；旧版服务端为空串（0.6.3 起） */
    app_translate_lang: string;
}

/** 实时翻译「不翻译」的约定值：adminAsrStart / adminAsrSetTranslateLang 传它表示本场明确不翻译，即使应用开了默认翻译（0.6.3 起） */
export const TRANSLATE_LANG_NONE = 'none';
```

#### 会前网络检测相关（0.3.8 起）
`networkCheck()` 的参数是 `MeetingNetworkCheckOptions`，返回 SRTC 层的 `NetworkCheckResult`。结果类型 `NetworkCheckResult`、`NetworkCheckItem`、`NetworkCheckSubResult` 等与 SRTC 同一套，会议包直接透传导出，定义与 SRTC 原因码见 [SRTC · 会前网络检测相关](/zh/rtc/web/types#会前网络检测相关)。小程序包导出同样的类型。
```typescript
/** 会议层网络检测参数（与 SRTC 层 networkCheck 同名同参，已登录时都可以不传） */
export interface MeetingNetworkCheckOptions {
    /** 应用 ID。已登录时可不传（取登录信息）；未登录时与 serverUrl 一起传，或只传 token */
    appId?: string;
    /**
     * 服务地址，已登录时可不传。以下三种写法都可以：
     * - 会议 token 里的 client_api（如 https://meet.example.com/meeting/client）：可推出会议接口与 SRTC 接口；
     * - SRTC token 里的 client_api（如 https://meet.example.com/client/）；
     * - 服务根地址（如 https://meet.example.com）。
     * 后两种只能确定 SRTC 接口：未登录时拿不到会议接口地址，meeting_api 记 skipped（server_info_unavailable）
     */
    serverUrl?: string;
    /**
     * 会议登录 token（即 login 用的 token；SRTC token 也可以）。未登录时可只传它，SDK 从中取应用 ID 与服务地址；
     * 同时传了 appId / serverUrl 时以显式传入的为准。检测不会用 token 鉴权，过期 token 也可以
     */
    token?: string;
    /** 单项超时 ms，默认 3000 */
    timeoutMs?: number;
    /** 进度回调：每完成一项回调一次（按固定顺序 permission → connectivity → mtu → dns → server） */
    onItem?: (item: NetworkCheckItem) => void;
}

/** 会议层 server 项（id 为 server）的 data：SRTC 层的 api / signal / media，外加 meeting_api */
export interface MeetingNetworkCheckServerData extends NetworkCheckServerData {
    /**
     * 会议接口是否可达：任何 HTTP 响应都算可达，网络错误 / 超时算不通（reason: meeting_api_unreachable）；
     * 未登录且只给了 SRTC 地址、拿不到会议接口地址时记 skipped（reason: server_info_unavailable）
     */
    meeting_api: NetworkCheckSubResult;
}
```

会议层新增的原因码：

| `reason` | 出现在 | 含义 | `message` |
| --- | --- | --- | --- |
| `meeting_api_unreachable` | server、`data.meeting_api` | 会议接口调不通：网络不通、服务地址不对 | 无法连接会议服务器，请检查网络或服务器地址 |
| `server_info_unavailable` | `data.meeting_api`（skipped） | 未登录且只给了 SRTC 地址 / 服务根地址，推不出会议接口地址 | —— |

`server` 已因 SRTC 子检查失败时，`reason` / `message` 保留 SRTC 的，`meeting_api` 不通只体现在 `data.meeting_api` 里。
