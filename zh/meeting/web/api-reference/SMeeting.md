---
title: "SMeeting"
description: "Web 会议 SDK 的主入口类，绝大多数会议操作都从这里发起"
---

SMeeting是绝大多数操作的入口。

```typescript

    /**
     * 房间事件通知回调（单个）。离会不会自动置空；需要多处监听请用 on
     */
    onNotifyRoomEvent?: ((event: RoomEvent) => void);
    /**
     * 会议外消息事件通知回调（单个）。登出 / 离会都不会自动置空；需要多处监听请用 onIm
     */
    onNotifyImEvent?: ((event: ImEvent) => void);
    /**
     * 监听房间事件（可多处监听，与 onNotifyRoomEvent 互不影响）（0.7.0 起）。
     * 先调 onNotifyRoomEvent，再按注册顺序调用监听器（同类型的在前，'*' 通配的在后）；
     * 单个监听器抛错只记日志；离会不会自动移除，不再需要时用返回的取消函数或 off 解绑
     * @param type 事件类型（RoomEventType.XXX），'*' 表示全部房间事件
     * @param listener 监听函数，参数为 { type, data }，data 类型按事件类型推导
     * @returns 取消监听的函数
     */
    on<K extends keyof WebRoomEventDataMap>(type: K, listener: (event: RoomEventOf<K, WebRoomEventDataMap>) => void): () => void;
    on(type: '*', listener: (event: AnyRoomEvent<WebRoomEventDataMap>) => void): () => void;
    /**
     * 监听一次房间事件，触发后自动移除，语义同 on（0.7.0 起）
     * @returns 取消监听的函数（触发前可提前取消）
     */
    once<K extends keyof WebRoomEventDataMap>(type: K, listener: (event: RoomEventOf<K, WebRoomEventDataMap>) => void): () => void;
    once(type: '*', listener: (event: AnyRoomEvent<WebRoomEventDataMap>) => void): () => void;
    /**
     * 移除房间事件监听（该类型下该函数的全部登记），'*' 只移除通配登记（0.7.0 起）
     */
    off<K extends keyof WebRoomEventDataMap>(type: K, listener: (event: RoomEventOf<K, WebRoomEventDataMap>) => void): void;
    off(type: '*', listener: (event: AnyRoomEvent<WebRoomEventDataMap>) => void): void;
    /**
     * 监听会议外消息（IM）事件（可多处监听，与 onNotifyImEvent 互不影响）（0.7.0 起）。
     * IM 事件与房间事件有同名类型，所以单独一组方法；其余规则同 on
     * @param type 事件类型（CommonImEventType.XXX），'*' 表示全部 IM 事件
     * @returns 取消监听的函数
     */
    onIm<K extends keyof ImEventDataMap>(type: K, listener: (event: ImEventOf<K>) => void): () => void;
    onIm(type: '*', listener: (event: AnyImEvent) => void): () => void;
    /**
     * 监听一次 IM 事件，触发后自动移除（0.7.0 起）
     */
    onceIm<K extends keyof ImEventDataMap>(type: K, listener: (event: ImEventOf<K>) => void): () => void;
    onceIm(type: '*', listener: (event: AnyImEvent) => void): () => void;
    /**
     * 移除 IM 事件监听（0.7.0 起）
     */
    offIm<K extends keyof ImEventDataMap>(type: K, listener: (event: ImEventOf<K>) => void): void;
    offIm(type: '*', listener: (event: AnyImEvent) => void): void;
    /**
     * sdk编译信息
     * @returns
     */
    buildInfo(): BuildInfo;
    /**
     * 登录sdk
     * @param token
     */
    login(token: string): Promise<void>;
    /**
     * 退出sdk
     * @param token
     */
    logout(): Promise<void>;
    /**
     * 会前网络检测：入会前调用，不需要入会；已登录时不用传参（0.3.8 起）
     * 检测由 SRTC 层完成并透传，会议层在 server 项里多一个子检查 meeting_api（会议接口是否可达）
     * @param options 未登录时传 appId + serverUrl，或传 token；见下方「会前网络检测」
     * @returns 检测结果，固定 5 项、固定顺序
     */
    networkCheck(options?: MeetingNetworkCheckOptions): Promise<NetworkCheckResult>;
    /**
     * 取消正在进行的网络检测，networkCheck 随即以 SRTC 层的 106026（Cancelled）结束；没有检测在跑时无操作（0.3.8 起）
     */
    cancelNetworkCheck(): void;
    /**
     * 创建会议
     * @returns 房间号
     */
    createRoom(req: MeetingCreateReq): Promise<string>;
    /**
     * 会前修改会议
     * @param meeting_id 会议id
     * @param req 修改会议参数
     */
    updateRoom(meeting_id: string, req: Partial<MeetingCreateReq>): Promise<void>;
    /**
     * 进入会议
     * @param req 加入会议参数
     */
    enterRoom(req: MeetingEnterReq): Promise<void>;
    /**
     * 本人的外部角色配置（服务端配了自定义角色、且本人有角色时才有），入会后可读（0.6.0 起）。
     * 规定本人入会发什么流、收谁的哪路流、收到后做什么处理、能看到哪些按钮，由业务层按它执行，见「核心概念 · 自定义角色」
     * @returns 未入会或服务端没下发时返回 undefined
     */
    getRoleConfig(): RoleConfig | undefined;
    /**
     * 本次会议的流媒体供应商（与 enterRoom 返回的 stream_vendor 相同），入会后可读（0.7.0 起）。
     * seastart 下 SDK 按显示尺寸自动切换大小流，其它供应商要小流须显式订阅 camera_small
     * @returns 未入会或服务端没下发时返回 undefined
     */
    getStreamVendor(): StreamVendor | undefined;
    /**
     * 需要参加的会议
     * @param req 分页参数
     */
    attendeeRoom(req: PageParam): Promise<{
        data: MeetingInfo[];
        _meta: MetaRes;
    }>;
    /**
    * 历史会议
    * @param req 分页参数
    */
    attendedRoom(req: PageParam): Promise<{
        data: MeetingInfo[];
        _meta: MetaRes;
    }>;
    /**
     * 会议详情
     * @param meeting_id 会议id
     */
    detailRoom(meeting_id: string): Promise<MeetingInfo>;
    /**
     * 取消会议
     * @param meeting_id 会议id
     */
    cancelRoom(meeting_id: string): Promise<void>;
    /**
     * 会议参会记录
     * @param meeting_id 会议id
     * @param pageParam 分页参数
     */
    roomParticipant(meeting_id: string, page: number, perPage: number): Promise<{
        data: ParticipantInfo[];
        _meta: MetaRes;
    }>;
    /**
     * 退出会议。完成后发 ROOM_EXITED；onNotifyRoomEvent 回调与 on() 注册的监听器都不会因离会被移除，下次入会继续生效
     */
    exitRoom(): Promise<void>;
    /**
     * 获取会议信息
     * @returns
     */
    getRoomInfo(): RoomInfo | null;
    /**
     * 获取白板地址（进入会议后可读，见「白板共享」）
     * @returns
     */
    getWhiteBoard(): string | undefined;
    /**
     * 获取某用户信息
     * @returns
     */
    getUserInfo(uid: string): UserInfo;
    /**
     * 获取会议内用户信息列表
     * @returns
     */
    getUsersInfo(map: true): Record<string, UserInfo>;
    getUsersInfo(map: false): UserInfo[];
    /**
     * 拒绝主持人打开麦克风的请求
     * @param adminUid 主持人id（哪个主持人请求打开）
     */
    rejectOpenMic(adminUid?: string): Promise<void>;
    /**
     * 拒绝主持人打开摄像头的请求
     * @param adminUid 主持人id（哪个主持人请求打开）
     */
    rejectOpenCamera(adminUid?: string): Promise<void>;
    /**
     * 关闭摄像头
     */
    closeCamera(): Promise<any>;
    /**
     * 关闭麦克风
     */
    closeMic(): Promise<any>;
    /**
     * 更新会中昵称
     * @param name
     */
    updateName(name: string): Promise<void>;
    /**
     * 发送聊天消息，可单发和群发
     * 发文件时先用 presignedPutObject(PresignedPutObjectType.Chat, ...) 上传，再把 {key, name, size} 的 JSON 字符串作为 msg 发出，
     * 详见「聊天与文件消息」/zh/meeting/web/advanced/chat
     * @param msg 消息内容，文件 / 图片 / 语音类消息为 JSON 字符串
     * @param msgType 消息类型，默认 ChatMsgType.Text
     * @param targetId 消息接收者 为空时表示全房间接收
     */
    sendRoomChatMessage(msg: string, msgType?: ChatMsgType, targetId?: string): Promise<void>;
    /**
     * 聊天历史消息（分页）
     * @param meeting_id 会议ID
     * @param page 页码
     * @param perPage 每页数量
     */
    roomChatMsgList(meeting_id: string, page: number, perPage: number): Promise<{
        data: ChatMsgInfo[];
        _meta: MetaRes;
    }>;
    /**
     * 资源-预签名上传：换一个带签名的上传地址（2 小时有效），拿到后自己 PUT 文件二进制上去
     * @param type 资源类别，聊天文件传 PresignedPutObjectType.Chat
     * @param meetingId 会议ID
     * @param ext 扩展名，不带点
     * @returns url 上传地址；key 资源Key（发消息 / 换下载地址用）；ext 扩展名
     */
    presignedPutObject(type: PresignedPutObjectType, meetingId: string, ext: string): Promise<{
        url: string;
        key: string;
        ext: string;
    }>;
    /**
     * 资源-预签名下载：换一个带签名的下载地址（2 小时有效）
     * @param resKey 资源Key（聊天文件传消息里的 key）
     * @param id 资源ID（服务端目前不支持，请传 resKey）
     */
    presignedGetObject(resKey?: string, id?: string): Promise<{
        url: string;
    }>;
    /**
     * 发送自定义消息，可单发和群发
     * @param content 消息内容
     * @param targetId 消息接收者 为空时表示全房间接收
     */
    sendRoomCustomMessage(content: string, targetId?: string): Promise<void>;
    /**
     * 举手
     * @param code 举手类型
     */
    requestHandup(code: HandupType): Promise<void>;
    /**
     * 取消举手
     * @param code 取消举手类型
     */
    cancelHandup(code: HandupType): Promise<void>;
    /**
     * 待处理的举手申请快照（0.7.0 起）。只有主持人 / 联席主持人会收到举手消息，普通成员的列表通常为空；
     * 本人从主持人 / 联席主持人降为普通成员时清空。
     * SDK 按 USER_HANDUP 等事件累积：成员举手加入（同一成员同一类型只留一条）；成员取消举手、
     * 主持人处理（任一主持人处理即移除）、成员回应开麦 / 开摄像头请求、房间放开自行开麦 / 开摄像头 / 共享时移除对应类型；
     * 成员离会移除其全部举手；离会、重新入会清空。列表变化时发 HANDUP_LIST_CHANGED。
     * 已知限制：服务端没有举手列表接口，中途成为主持人之前的举手、断线重连期间错过的举手事件都无法补回
     * @returns 不可变数组（按举手先后排序），内容不变时返回同一引用
     */
    getHandupList(): ReadonlyArray<Readonly<HandupInfo>>;
    /**
     * 结束会议（解散）。请求成功后立即清会议状态并发 ROOM_EXITED；SDK 不主动离开频道，
     * 频道与本地轨道由服务端随后断开（通常 1~2 秒内）才停止，这次断开不再发 DISCONNECTED
     */
    adminDestroyRoom(): Promise<void>;
    /**
     * 更新房间摄像头使用权限禁用状态
     * @param selfUnmuteCameraDisabled 是否禁用自我解除
     * @param cameraDisabled 是否禁用摄像头
     */
    adminUpdateRoomCameraState(selfUnmuteCameraDisabled: boolean, cameraDisabled: boolean): Promise<void>;
    /**
     * 更新房间摄像头允许自我解除
     * @param selfUnmuteCameraDisabled 是否禁用自我解除
     */
    adminUpdateRoomSelfUnmuteCameraDisabled(selfUnmuteCameraDisabled: boolean): Promise<void>;
    /**
     * 更新房间麦克风使用权限禁用状态(全体禁音和全体解除禁音)
     * @param selfUnmuteMicDisabled 是否禁用自我解除
     * @param micDisabled 是否禁用麦克风
     */
    adminUpdateRoomMicState(selfUnmuteMicDisabled: boolean, micDisabled: boolean): Promise<void>;
    /**
     * 更新房间麦克风允许自我解除
     * @param selfUnmuteMicDisabled 是否禁用自我解除
     */
    adminUpdateRoomSelfUnmuteMicDisabled(selfUnmuteMicDisabled: boolean): Promise<void>;
    /**
     * 更新房间聊天使用权限禁用状态
     * @param chatDisabled 是否禁用聊天
     */
    adminUpdateRoomChatDisabled(chatDisabled: boolean): Promise<void>;
    /**
     * 更新房间截屏禁用状态
     * @param screenshotDisabled 是否禁用截屏
     */
    adminUpdateRoomScreenshotDisabled(screenshotDisabled: boolean): Promise<void>;
    /**
     * 更新房间水印禁用状态
     * @param watermarkDisabled 水印禁用状态  false开启水印, true关闭水印
     */
    adminUpdateRoomWatermarkDisabled(watermarkDisabled: boolean): Promise<void>;
    /**
     * 更新房间锁定状态
     * @param locked 是否锁定  false解锁, true锁定
     */
    adminUpdateRoomLocked(locked: boolean): Promise<void>;
    /**
     * 停止房间共享
     */
    adminStopRoomShare(): Promise<void>;
    /**
     * 更新用户名称
     * @param targetId 用户id
     * @param nickname 用户昵称
     */
    adminUpdateUserName(targetId: string, nickname: string): Promise<void>;
    /**
     * 更新用户角色
     * @param targetId 用户id
     * @param role 目标角色 Role.Member(0) / Role.CoHost(2)；Role.Host(1) 由会议的主持人决定，不能在这里设
     */
    adminUpdateUserRole(targetId: string, role: Role): Promise<void>;
    /**
     * 更新远端用户聊天禁用状态
     * @param targetId 用户id
     * @param chatDisabled 是否禁止聊天
     */
    adminUpdateUserChatDisabled(targetId: string, chatDisabled: boolean): Promise<void>;
    /**
     * 主动转移主持人
     * @param targetId 用户id
     */
    adminMoveHost(targetId: string): Promise<void>;
    /**
     * 请求远端用户打开摄像头
     * @param targetId 用户id
     */
    adminRequestUserOpenCamera(targetId: string): Promise<void>;
    /**
     * 关闭远端用户摄像头
     * @param targetId 用户id
     */
    adminCloseUserCamera(targetId: string): Promise<void>;
    /**
     * 请求远端用户打开麦克风
     *  @param targetId 用户id
     */
    adminRequestUserOpenMic(targetId: string): Promise<void>;
    /**
     * 关闭远端用户麦克风
     * @param targetId 用户id
     */
    adminCloseUserMic(targetId: string): Promise<void>;
    /**
     * 将远端用户踢出房间
     * @param targetId 用户id
     * @param joinDisabled 是否禁止再入会
     */
    adminKickUserOut(targetId: string, joinDisabled: boolean): Promise<void>;
    /**
     * 主持人确认举手请求，同意或拒绝
     *  @param targetId 用户id
     *  @param approve 是否同意
     *  @param code 举手类型
     */
    adminConfirmHandup(targetId: string, approve: boolean, code: HandupType): Promise<void>;
    /**
     * 主持人邀请设备入会
     * @param agents 邀请的设备
     * @param no 房间号
    */
    adminInviteAgent(agents: {
        type: AgentType;
        contact: string;
    }[], no: string): Promise<void>;
    /**
     * 修改参会人员
     * @param conferee 参会人员
    */
    adminUpdateConferee(conferee: string[]): Promise<void>;
    /**
     * 修改合成会议的布局
     */
    adminUpdateLayout(layoutData: LayoutData): Promise<void>;
    /**
     * 设备列表
     * @param type 设备类型
     * @param name 名称
     * @param page 页码
     * @param perPage 每页数量
     */
    agentList(type: AgentType[], name: string, page: number, perPage: number): Promise<{
        data: AgentInfo[];
        _meta: MetaRes;
    }>;
    /**
     * 开始录制
     * @param req 录制参数
     */
    mcuStart(req: McuStartReq): Promise<void>;
    /**
     * 停止录制
     */
    mcuStop(): Promise<void>;
    /**
     * 获取录制配置
     */
    mcuRecordConfig(): Promise<McuRecordConfig>;
    /**
     * 获取录制详情
     */
    mcuRecordDetail(): Promise<McuRecordDetail>;

    enterRoom(req: MeetingEnterReq): Promise<void>;
    /**
     * 打开摄像头
     *
     * publish 为 false 时只采集、只在 container 里预览（设备检测、设置页预览）：不请求会控、不发布、
     * 不发摄像头状态事件，会前会中都可用。之后再以 publish: true 调用会把这条轨「转正」——
     * 请求会控并发布同一条轨，不重新采集；摄像头已作为会议摄像头打开时以 publish: false 调用，
     * 直接返回正在用的轨（只追加预览容器）。关闭统一用 closeCamera；只想移除自己加的预览容器用
     * track.removePlayView(container)。会前打开的摄像头入会后再次调用会补发布。
     * @param container 预览容器；不传（undefined / null）则只采集 + 发布、不渲染，由业务拿返回的轨道自行渲染
     *   （publish 为 false 且不传容器时只采集）（0.7.0 起可不传）
     * @param deviceId 摄像头设备id
     * @param preset 摄像头预设值
     * @param byAdmin 是否主持人操作
     * @param adminUid 主持人id（哪个主持人请求打开）
     * @param publish 是否作为会议摄像头打开并发布，默认 true；false 只采集预览（0.3.5 起）
     */
    requestOpenCamera(container?: HTMLElement | null, deviceId?: string, preset?: CameraPreset, byAdmin?: boolean, adminUid?: string, publish?: boolean): Promise<LocalCameraTrack>;
    /**
     * 切换摄像头
     * @param deviceId 摄像头设备id，手机端不传自动切换前后置摄像头，桌面端可指定摄像头
     */
    switchCamera(deviceId?: string): Promise<void>;
    /**
     * 设置摄像头视频处理器（如虚拟背景插件 `@seastart/srtc-plugin-visionkit` 的 `VisionKitProcessor`），
     * 传 `undefined` 清除。传数组时按顺序串联。自 0.4.1 起提供，仅 Web 端。
     *
     * 入会前后都可以调用：摄像头已开时立即挂上（替换旧处理器，已发布时对端无感切换），之后每次开摄像头
     * 自动挂上、关摄像头时卸下，离会后设置仍保留；切换摄像头时自动用新画面重建。同一个实例可以反复使用。
     * 只作用于摄像头，不影响高拍仪与屏幕共享。挂载失败不会发出原始画面：开摄像头时失败则
     * requestOpenCamera 抛错、摄像头不打开；摄像头已开时设置 / 更换处理器失败，关闭摄像头并抛错（0.6.2 起，
     * 此前第一次设置失败只抛错、摄像头保持原状）；切换摄像头、设备拔出自动换默认设备等换源后重建失败，
     * 同样关闭摄像头并抛房间事件 TRACK_PROCESSOR_ERROR。两种关闭都会照常发摄像头关闭事件。
     * 挂载、更换处理器和切换摄像头期间只发送黑帧，就绪后切到处理后的画面（0.6.2 起）。
     * 传 { fallbackToRaw: true } 时以上失败都不关摄像头，而是自动卸下处理器、改发原始画面（设置时失败仍会抛错告知）。
     * 用法见「虚拟背景」进阶实践页。
     * @param processor 视频处理器；`undefined` 表示清除
     * @param options.fallbackToRaw 挂载失败时改发原始画面，默认 false（0.5.0 起）。人像打码不要开启
     */
    setVideoProcessor(processor?: VideoTrackProcessor | VideoTrackProcessor[], options?: { fallbackToRaw?: boolean }): Promise<void>;
    /**
     * 打开麦克风
     *
     * publish 为 false 时只采集（设备检测、会中试音）：不请求会控、不发布、不发麦克风状态事件，
     * 会前会中都可用，用返回轨道的 getVolume() 读音量；setAudioProcessor 设置的处理器同样会挂上。
     * 之后再以 publish: true 调用会把这条轨「转正」（请求会控并发布同一条轨，不重新采集）；
     * 麦克风已作为会议麦克风打开时以 publish: false 调用直接返回正在用的轨。关闭统一用 closeMic。
     * 会前打开的麦克风入会后再次调用会补发布。
     * @param deviceId 麦克风设备id
     * @param preset 麦克风预设值
     * @param byAdmin 是否主持人操作
     * @param adminUid 主持人id（哪个主持人请求打开）
     * @param publish 是否作为会议麦克风打开并发布，默认 true；false 只采集（0.3.5 起）
     * @returns 本地麦克风轨道（0.3.5 起）
     */
    requestOpenMic(deviceId?: string, preset?: MicPreset, byAdmin?: boolean, adminUid?: string, publish?: boolean): Promise<LocalMicTrack>;
    /**
     * 切换麦克风
     * @param deviceId 麦克风设备id
     */
    switchMic(deviceId: string): Promise<void>;
    /**
     * 设置麦克风音频处理器（如 AI 降噪插件 `@seastart/srtc-plugin-deepfilternet` 的 `DeepFilterNetProcessor`），
     * 传 `undefined` 清除。传数组时按顺序串联。自 0.3.4 起提供，仅 Web 端。
     *
     * 入会前后都可以调用：麦克风已开时立即挂上（替换旧处理器），之后每次开麦自动挂上、关麦时卸下，
     * 离会后设置仍保留。处理器在关麦时会被 destroy、开麦时重新 init，同一个实例可以反复使用。
     * 挂载失败不会发出原声：开麦时失败则 requestOpenMic 抛错、麦克风不打开；麦克风已开时设置 / 更换处理器失败，
     * 关闭麦克风并抛错（0.6.2 起，此前第一次设置失败只抛错、麦克风保持原状）；切换麦克风、设备拔出自动换默认设备等
     * 换源后重建失败，同样关闭麦克风并抛房间事件 TRACK_PROCESSOR_ERROR。两种关闭都会照常发麦克风关闭事件。
     * 挂载、更换处理器和切换麦克风期间只发送静音（0.6.2 起）。
     * 传 { fallbackToRaw: true } 时以上失败都不关麦克风，而是自动卸下处理器、改发原声（设置时失败仍会抛错告知）。
     * 用法见「AI 降噪」「变声」进阶实践页。
     * @param processor 音频处理器；`undefined` 表示清除
     * @param options.fallbackToRaw 挂载失败时改发原声，默认 false（0.5.0 起）。只做 AI 降噪时建议开启，变声不要开启
     */
    setAudioProcessor(processor?: AudioTrackProcessor | AudioTrackProcessor[], options?: { fallbackToRaw?: boolean }): Promise<void>;
    /**
     * 打开共享
     * @param shareType 共享类型
     * @param preset 共享预设
     * @param audioPreset 共享音频预设
     * @param container 预览容器；不传（undefined / null）则只采集 + 发布、不渲染
     * @param byAdmin 是否响应主持人的共享请求（收到 ADMIN_REQUEST_OPEN_SHARE 后同意时传 true）
     * @param adminUid 主持人id（哪个主持人请求打开，即事件 data.op_uid）
     */
    requestShare(shareType?: ShareType, preset?: ScreenPreset, audioPreset?: ScreenAudioPreset, container?: HTMLElement | null, byAdmin?: boolean, adminUid?: string): Promise<void>;
    /**
     * 停止共享
     */
    stopShare(): Promise<void>;
    /**
     * 开始播放远端用户视频
     * @param container 播放容器
     * @param uid 远程用户id
     * @param trackDesc 视频轨道描述
     * @returns
     */
    startPlayRemoteVideo(container: HTMLElement, uid: string, trackDesc: TrackDesc): Promise<RemoteVideoTrack>;
    /**
     * 停止播放远端用户视频
     * @param container 播放容器
     * @param uid 远端用户id
     * @param trackDesc 视频轨道描述
     */
    stopPlayRemoteVideo(container: HTMLElement, uid: string, trackDesc: TrackDesc): Promise<void>;
    /**
     * 订阅远端流
     * @param uid 远端用户id
     * @param trackDesc 视频轨道描述
     * @returns
     */
    subscribeRemoteVideoTrack(uid: string, trackDesc: TrackDesc): Promise<RemoteVideoTrack>;
    /**
     * 取消订阅远端流
     * @param uid 远端用户id
     * @param trackDesc 视频轨道描述
     */
    unsubscribeRemoteVideoTrack(uid: string, trackDesc: TrackDesc): Promise<void>;
    /**
     * 切换远程音频的静音/取消静音状态(可以指定设备)
     * @param mute 是否静音
     * @param opt 扬声器配置
     */
    toggleRemoteAudioMute(mute: boolean, opt?: AudioOutputOptions): Promise<void>;
    /**
     * 设置远端声音过滤器：返回 true 的那一路声音不订阅、不进混音（如按角色不收某些人的声音）（0.6.0 起，仅 Web 端）。
     * 下次 toggleRemoteAudioMute 起生效，应在入会后、打开扬声器前设置。过滤器在每路声音出现时调用；
     * 之后条件变化（如已给这个人挂好变声处理器）时调 setRemoteProcessor，挂好后会自动订阅并进混音
     * @param filter 过滤器，传 undefined 取消过滤
     */
    setRemoteAudioFilter(filter?: (uid: string, track: RemoteAudioTrack) => boolean): void;
    /**
     * 给远端某一路流挂接收端处理器（如人像打码、变声），只影响本机看到 / 听到的内容（0.6.0 起，仅 Web 端）。
     * 可在订阅前调用；处理器就绪前、失败时一律黑帧 / 静音，不会退回原画原声。声音（TrackDesc.MIC）挂好后自动订阅并进混音。
     * 处理器的行为见 SRTC Web「人像打码 · 接收端打码」「变声 · 接收端变声」
     * @param uid 远端用户 id
     * @param trackDesc 轨道描述
     * @param processors 处理器（多个按顺序串联）
     */
    setRemoteProcessor(uid: string, trackDesc: TrackDesc, processors: VideoTrackProcessor[] | AudioTrackProcessor[]): Promise<void>;
    /**
     * 远端某一路流当前是否挂着接收端处理器（0.6.0 起，仅 Web 端）
     * @param uid 远端用户 id
     * @param trackDesc 轨道描述
     */
    hasRemoteProcessor(uid: string, trackDesc: TrackDesc): boolean;
    /**
     * 订阅远端混音流（会中除自己以外所有人的声音混成一路），不播放，可用于本地录制等需要会议声音的场景。
     * 混音流会中只有一份，已在播放时返回同一条轨、不重复订阅；取到后不要自行退订（0.3.7 起）
     */
    subscribeRemoteAudioMixTrack(): Promise<RemoteAudioMixTrack>;
    /**
     * 开始播放远端合成视频
     * @param container 播放容器
     * @returns
     */
    startPlayRemoteVideoMcu(container: HTMLElement): Promise<RemoteVideoTrack>;
    /**
     * 停止播放远端合成视频
     * @param container 播放容器
     */
    stopPlayRemoteVideoMcu(container: HTMLElement): Promise<void>;
    /**
     * 获取web运行环境信息，如是否支持webrtc等
     * @returns
     */
    getEnvInfo(): EnvWebInfo;
    /**
     * 获取设备列表
     * @param kind
     * @param requestPermissions
     * @returns
     */
    getDevices(kind?: MediaDeviceKind, requestPermissions?: boolean): Promise<MediaDeviceInfo[]>;
    /**
     * 摄像头是否作为会议摄像头打开（requestOpenCamera 默认 publish: true）。
     * publish: false 只预览时摄像头在采集、本方法返回 false，用来决定关预览时要不要 closeCamera（0.3.5 起）
     */
    isCameraOpened(): boolean;
    /**
     * 麦克风是否作为会议麦克风打开（requestOpenMic 默认 publish: true），含义同 isCameraOpened（0.3.5 起）
     */
    isMicOpened(): boolean;
    /**
     * 获取本地麦克风轨道，可读采集音量 getVolume() 或取底层 MediaStreamTrack；未开麦时为 undefined
     */
    getLocalMicTrack(): LocalMicTrack | undefined;
    /**
     * 获取本地摄像头轨道（含 publish: false 只预览的情况）；未开摄像头时为 undefined（0.3.7 起）
     */
    getLocalCameraTrack(): LocalCameraTrack | undefined;
    /**
     * 获取本地屏幕共享轨道；未在共享屏幕时为 undefined（0.3.7 起）
     */
    getLocalScreenTrack(): LocalScreenTrack | undefined;
    /**
     * 当前会议是否开启了转写（字幕）（0.3.6 起）
     */
    isAsrEnabled(): boolean;
    /**
     * 主持人开启会议转写。开启后所有成员收到 ROOM_ASR_STATE_CHANGED，字幕通过 ASR_RESULT / ASR_TRANSLATION 下发（0.3.6 起）
     * @param translateLang 实时翻译目标语言（如 en / zh）；传 TRANSLATE_LANG_NONE（'none'）表示本场明确不翻译（0.6.3 起）；
     *                      不传按应用 AI 设置：应用开了默认翻译就翻成默认语言（见 getAppTranslateLang），否则只转写
     * @returns 本次转写的场次 id
     */
    adminAsrStart(translateLang?: string): Promise<{ session_id: string }>;
    /**
     * 主持人 / 联席主持人在转写进行中切换实时翻译语言，转写不中断，之后的句子按新语言翻译。
     * 所有成员随后收到 ROOM_ASR_TRANS_LANG_CHANGED；转写没开时报错（0.6.3 起，需 SMeeting 服务端 v1.16.0 + SRTC 服务端 v1.20.0）
     * @param translateLang 语言码（如 en / zh / ja）；TRANSLATE_LANG_NONE 表示不翻译；空串表示按应用 AI 设置
     * @returns 实际生效的语言，空串表示不翻译
     */
    adminAsrSetTranslateLang(translateLang: string): Promise<{ lang: string }>;
    /**
     * 转写开启时本场实际生效的实时翻译目标语言（如 en），空串表示不翻译或没在转写。
     * 同传开启时按每人的「我的语言」翻译，这个值暂不生效（0.6.3 起）
     */
    getAsrTransLang(): string;
    /**
     * 应用 AI 设置的默认翻译语言（adminAsrStart 不传语言时按它翻译），未开启默认翻译返回空串。
     * 可用来让语言下拉框的默认项与实际行为一致；旧版服务端恒为空串（0.6.3 起）
     */
    getAppTranslateLang(): string;
    /**
     * 主持人关闭会议转写。应用开启纪要时随后自动生成本场纪要，完成后触发 AI_SUMMARY_READY（0.3.6 起）
     */
    adminAsrStop(): Promise<void>;
    /**
     * 查询会议的转写场次及纪要（会后也可查），按开始时间升序（0.3.6 起）
     * @param meetingId 会议 id，不传则取当前会议
     */
    aiSummary(meetingId?: string): Promise<MeetingAiSummary[]>;
    /**
     * 查询会议的转写原文（会后也可查），按场次组织，每场句子按 begin_ms 升序（0.3.6 起）
     * @param meetingId 会议 id，不传则取当前会议
     * @param sessionId 转写场次 id，不传则取全部场次
     */
    aiTranscript(meetingId?: string, sessionId?: string): Promise<MeetingAiTranscript[]>;
    /**
     * 主持人（重新）生成某场转写的纪要，完成后触发 AI_SUMMARY_READY（0.3.6 起）
     * @param sessionId 转写场次 id，取自 aiSummary 返回
     * @param meetingId 会议 id，不传则取当前会议
     * @param templateId 纪要模板 id，不传用应用设置的模板
     */
    adminAiSummaryGenerate(sessionId: string, meetingId?: string, templateId?: string): Promise<void>;
    /**
     * 当前会议是否开启了同声传译（0.3.9 起）
     */
    isInterpEnabled(): boolean;
    /**
     * 主持人 / 联席主持人开启同声传译，转写没开时自动先开。开启后所有成员收到 ROOM_INTERP_STATE_CHANGED，
     * 译文与译音通过 ASR_TRANSLATION（lang、audio_url）下发，内置播放器自动播放「我的语言」的译音（0.3.9 起）
     * @returns 转写场次 id，以及播译音时说话人原声压低到的音量（0~1）
     */
    startInterp(): Promise<{ session_id: string, duck_volume: number }>;
    /**
     * 主持人 / 联席主持人关闭同声传译，转写照常进行（0.3.9 起）
     */
    stopInterp(): Promise<void>;
    /**
     * 设置我的同传语言：决定我说话按哪种语言识别、别人的话翻译成哪种语言给我听。
     * 同传没开时也可设置，开启后生效；所有成员随后收到 USER_INTERP_LANG_CHANGED（0.3.9 起）
     * @param lang 语言码，如 zh / en（zh-CN 这类带地区的按 zh 处理）；空串表示恢复默认语言
     */
    setMyInterpLang(lang: string): Promise<void>;
    /**
     * 我的同传语言，没设过的按会议默认语言（默认 zh）；不在会中返回空串（0.3.9 起）
     */
    getMyInterpLang(): string;
    /**
     * 某成员生效的同传语言，没设过的按会议默认语言（默认 zh）（0.3.9 起）
     * @param uid 成员用户 id
     */
    getUserInterpLang(uid: string): string;
    /**
     * 从服务端刷新并返回同传状态与成员语言表。入会后 SDK 已自动取过一次、之后按消息增量维护，一般不用主动调（0.3.9 起）
     */
    getInterpLangs(): Promise<InterpLangs>;
    /**
     * 只听原声：开启后不播任何同传译音（正在播的立即停止），字幕不受影响。用户偏好，离会后保留（0.3.9 起）
     * @param listenOriginal true 只听原声，false 收听我的语言的译音
     */
    setInterpListenOriginal(listenOriginal: boolean): void;
    /**
     * 是否只听原声（0.3.9 起）
     */
    isInterpListenOriginal(): boolean;
```

---

### 会前网络检测

`networkCheck` 在**入会前**调用，不需要入会，也不使用 token 鉴权（0.3.8 起，需 `@seastart/srtc-web-sdk` 0.7.6 及以上，npm 安装时会自动带上）。

五项检测（网络权限、网络连接、MTU、域名解析、服务器连接）全部由 SRTC 层完成，结果原样透传，与 [SRTC · networkCheck](/zh/rtc/web/api-reference/SRTC#networkcheck) 同一套类型、同样的平台限制（Web 端 `permission`、`mtu`、`dns` 固定为 `unsupported`）。会议层只在服务器连接项（`server`）里多加一个子检查 `meeting_api`：会议接口是否可达。参数与类型见 [会前网络检测相关](/zh/meeting/web/types#会前网络检测相关)。

```typescript
import { SMeeting } from '@seastart/smeeting-web-sdk';

const smeeting = new SMeeting({});
// 已登录：不用传 appId / serverUrl，SDK 取登录信息
// 未登录：传 token（login 用的会议 token），或 appId + serverUrl（会议 token 里的 client_api）
const result = await smeeting.networkCheck({
  token: meetingToken,
  onItem: (item) => console.log(item.id, item.status, item.message),
});
if (result.status === 'fail') {
  const bad = result.items.find((i) => i.status === 'fail');
  showTip(bad?.message); // message 是可直接展示给用户的中文说明
}
```

+ **整次耗时**：会议接口探测与 SRTC 检测并行，不额外增加时长；单项超时默认 3 秒（`timeoutMs` 可调）。`permission` 到 `dns` 四项随 SRTC 的进度逐项回调，`server` 项等会议接口探测也结束后才回调
+ **`meeting_api` 的判定**：向会议接口发一个不带签名的请求，收到任何 HTTP 响应都算可达；网络错误或超时算不通，此时 `server` 项记 `fail`、`reason` 为 `meeting_api_unreachable`，总状态随之重算。`server` 已因 SRTC 子检查（SDK 接口、信令、媒体）失败时，保留 SRTC 的 `reason` 与 `message`
+ **服务地址**：`serverUrl` 写会议 token 里的 `client_api`（如 `https://meet.example.com/meeting/client`）最完整；也可以写 SRTC token 的 `client_api` 或服务根地址，但这两种推不出会议接口地址，未登录时 `meeting_api` 记 `skipped`（`server_info_unavailable`）。优先级：显式参数 > `token` > 登录信息
+ **错误码**：同一个实例同时只能跑一个检测，进行中再次调用抛 `106005`；被 `cancelNetworkCheck()` 取消时抛 `106026`；`token` 解不出来时抛 `106031`——这三个是透传的 SRTC 层码，与直接调 SRTC 时一致。未登录且没传 `appId` / `serverUrl`（也没传 `token`）时抛会议层的 `206001`（`NotLoggedIn`）

---

### 同声传译

同声传译（0.3.9 起，需 `@seastart/srtc-web-sdk` 0.7.7 及以上，npm 安装时会自动带上）依附在会议转写上：主持人开启后，每句话定稿后由服务端翻译成在会成员的各种语言并合成语音，每个成员听到的是自己「我的语言」的译音。服务端要先在管理后台「AI 能力 → AI 服务与方案」给应用配好方案（大模型必配，语音合成不配时只有译文字幕、没有译音）。

```typescript
import { CommonRoomEventType } from '@seastart/smeeting-web-sdk';

// 每个成员：设置自己的语言（同传没开时也可以先设）
await smeeting.setMyInterpLang('en');

// 主持人：开启 / 关闭
await smeeting.startInterp();
await smeeting.stopInterp();

smeeting.onNotifyRoomEvent = (evt) => {
  switch (evt.type) {
    case CommonRoomEventType.ROOM_INTERP_STATE_CHANGED:
      // { enabled, duck_volume, err_desc }：刷新同传开关的界面状态
      break;
    case CommonRoomEventType.ASR_TRANSLATION:
      // 同传开启时同一句按在会成员的语言各来一条，字幕只取我的语言那条
      if (evt.data.lang === smeeting.getMyInterpLang()) {
        showSubtitle(evt.data.uid, evt.data.trans_text);
      }
      break;
  }
};

// 用户选择「只听原声」：不播译音，字幕不受影响
smeeting.setInterpListenOriginal(true);
```

+ **译音自动播放**：Web SDK 内置同传播放器，不需要业务处理 `audio_url`。只播放「语言等于我的语言、有译音、没选只听原声、不是我自己说的」句子；所有说话人共用一个队列依次播放，不会两段译音叠在一起；等待中超过 4 句时丢弃最旧的
+ **原声压低**：播放某人的译音期间，把这个人的原声压到 `duck_volume`（来自 AI 方案，默认 0.2，`0` 为静音），播完恢复；只影响本端听到的声音
+ **立即停止的情况**：关闭同传、切到只听原声、修改我的语言、离会时，当前译音立即停止、队列清空、原声恢复；说话人离会时丢掉他排队中的句子
+ **字幕与译音的关系**：译音是在译文基础上合成的，字幕照常走 `ASR_TRANSLATION`；同一句在有人用其他语言时会收到多条 `ASR_TRANSLATION`，按 `lang` 过滤
+ **断线重连**：重连后 SDK 自动从服务端刷新同传开关与成员语言表，有变化的补发 `ROOM_INTERP_STATE_CHANGED` / `USER_INTERP_LANG_CHANGED`
+ **入会时的状态**：`isInterpEnabled()`、`getRoomInfo()` 的 `interp_enabled` / `interp_duck_volume` / `interp_langs` / `interp_default_lang`，见 [类型定义 · 房间信息](/zh/meeting/web/types#房间信息)
+ **只有字幕、听不到译音**：先确认 AI 方案配了语音合成；再确认部署时的反向代理放行了 `/aiapi/interp-audio/` 路径（译音从这个路径下载，网页跨域读取），见 [内外网与多线路](/zh/product/deploy/networks#部署时要准备什么)

<Warning>
同传开启时每句会下发多条不同 `lang` 的译文，不认识 `lang` 字段的旧版客户端会把它们都当字幕显示。会议的各端（Web、App、桌面端）都升级到支持同传的版本后再开放这个功能。
</Warning>
