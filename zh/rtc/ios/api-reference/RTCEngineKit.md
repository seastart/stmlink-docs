---
title: "RTCEngineKit"
description: "进程级引擎单例：初始化与销毁、频道实例的创建与查询、即时通讯、摄像头采集预览、音频路由、屏幕采集进程接入、网络测速、会前网络检测与美颜渲染"
---

<Warning>
**本 SDK 已停止维护。** Objective-C 版 `RTCEngineKit` 自 2026-12-19 起不再新增功能、不再修复问题，本页仅供存量工程参考。新接入与现有工程请迁移到 [SRTC Swift SDK](/zh/rtc/swift/integration)（同时支持 iOS 与 macOS）。
</Warning>
`RTCEngineKit` 是一个进程内只存在一个实例的单例对象，只承载**账号级与共享硬件级**能力：摄像头采集与预览、音频路由、ReplayKit 屏幕采集、美颜渲染、网络测速、会前网络检测、即时通讯，以及频道实例的生命周期管理。

频道内的加入与离开、成员数据、码流发布与订阅、音频发送等能力由 [RTCEngineChannel](/zh/rtc/ios/api-reference/RTCEngineChannel) 承载，通过 `createChannelWithDelegate:` 创建。同一进程可以同时存在多个频道实例，实例之间的成员数据、码流统计与渲染互不干扰。

<Warning>
自 `3.0.0` 起，频道相关接口已从本类移出。`joinChannelWithToken:`、`leaveChannel:`、`publishLocalVideo:`、`startRemoteView:trackId:view:` 等接口请改用 [RTCEngineChannel](/zh/rtc/ios/api-reference/RTCEngineChannel)。
</Warning>

## 创建实例和事件回调
### delegate
`id<RTCEngineDelegate> delegate`

设置进程级引擎事件回调

您可以通过 [RTCEngineDelegate](/zh/rtc/ios/api-reference/RTCEngineDelegate) 获得音频路由变更、网络测速与应用性能三类进程级事件通知。频道内的事件请实现 [RTCEngineChannelDelegate](/zh/rtc/ios/api-reference/RTCEngineChannelDelegate)。

### imDelegate
`id<RTCEngineIMDelegate> imDelegate`

设置即时通讯事件回调，详情请参考 [RTCEngineIMDelegate](/zh/rtc/ios/api-reference/RTCEngineIMDelegate)。

### sharedEngine()
`+ (RTCEngineKit *)sharedEngine`

创建 RTCEngineKit 实例（单例模式）。

### sharedEngineWithConfig:appGroup:delegate:()
`+ (instancetype)sharedEngineWithConfig:(RTCEngineConfig *)engineConfig appGroup:(NSString *)appGroup delegate:(nullable id <RTCEngineDelegate>)delegate`

创建 RTCEngineKit 实例并同时完成初始化（单例模式）。

该接口等价于先调用 `sharedEngine()` 再调用 `initializeWithConfig:appGroup:delegate:()`，适合在业务层希望一步完成创建与初始化的场景。

**参数**

| engineConfig | 配置参数，用于日志等的相关配置，例如：日志等级等等信息，详情请参考 [RTCEngineConfig](/zh/rtc/ios/types#rtcengineconfig) |
| --- | --- |
| appGroup | Application Group Identifier |
| delegate | 用于指定回调代理，详情请参考 [RTCEngineDelegate](/zh/rtc/ios/api-reference/RTCEngineDelegate) |


### initializeWithConfig:appGroup:delegate:()
`- (RTCEngineError)initializeWithConfig:(RTCEngineConfig *)engineConfig appGroup:(NSString *)appGroup delegate:(nullable id <RTCEngineDelegate>)delegate`

初始化 RTCEngineKit 服务

RTC 的所有用户都需要初始化 RTCEngineKit 服务之后才可以使用相关的接口，包括创建频道实例、加入频道等。

**参数**

| engineConfig | 配置参数，用于日志等的相关配置，例如：日志等级等等信息，详情请参考 [RTCEngineConfig](/zh/rtc/ios/types#rtcengineconfig) |
| --- | --- |
| appGroup | Application Group Identifier |
| delegate | 用于指定回调代理，详情请参考 [RTCEngineDelegate](/zh/rtc/ios/api-reference/RTCEngineDelegate) |


### destroy()
`- (void)destroy`

销毁 RTCEngineKit 实例（单例模式）。

内部会先销毁全部存活的频道实例，等待其离开完成后再释放进程级资源，业务层无需逐个调用频道实例的 `destroy`。

### version()
`- (NSString *)version`

获取 RTCEngineKit 版本号。

### language
`@property (class, nonatomic, copy, nullable) NSString *language`

SDK 语言（`3.2.1` 起，类属性）

取值为 BCP 47 语言标签，如 `@"zh-CN"`、`@"en"`（`zh_CN` 这类写法会被规范化为 `zh-CN`）。传 `nil` 或空串表示跟随系统语言（`[NSLocale preferredLanguages].firstObject`）。

+ 只影响请求后端时的 `Accept-Language` 请求头：后端据此返回对应语言的业务错误文案，见 [lastServerErrorMessage](#lastservererrormessage)
+ SDK 自身产生的错误码与日志不随语言变化
+ 进程级生效，随时可设，对之后的请求生效；建议在加入频道、启用即时通讯之前设置

```objectivec
RTCEngineKit.language = @"en";
```

### currentLanguage
`@property (class, nonatomic, copy, readonly) NSString *currentLanguage`

当前实际生效的语言（`3.2.1` 起，只读类属性）

优先级为：`language` 已设置则为它，否则为系统首选语言，取不到时为 `@"zh"`。

### lastServerErrorMessage
`@property (class, nonatomic, copy, readonly, nullable) NSString *lastServerErrorMessage`

最近一次后端业务错误的服务端文案（`3.2.1` 起，只读类属性）

`joinChannelWithToken:`、`enableImWithToken:delegate:` 等接口只返回错误码。当返回值是 `1000`–`99999` 的后端业务码时，**立即**读取本属性即可拿到服务端返回的文案，语言随 [language](#language)；最近一次调用不是后端业务错误时为 `nil`。

```objectivec
RTCEngineError code = [channel joinChannelWithToken:token];
if (code >= 1000 && code <= 99999) {
    NSString *message = RTCEngineKit.lastServerErrorMessage; // 如「该会话不在线」/「Session is not online」
}
```

### decrypt:()
`+ (nullable NSString *)decrypt:(nullable NSString *)value`

解密字符串

**参数**

| value | 加密字符串 |
| --- | --- |


## 频道实例相关接口函数
### createChannelWithDelegate:()
`- (nullable RTCEngineChannel *)createChannelWithDelegate:(nullable id<RTCEngineChannelDelegate>)delegate`

创建频道实例

每次调用返回一个独立的 [RTCEngineChannel](/zh/rtc/ios/api-reference/RTCEngineChannel) 实例，可以多次调用以同时加入多个频道。频道实例由引擎持有，业务侧使用完毕后需调用其 `destroy` 归还，否则实例不会被释放。

引擎正在销毁时返回 `nil`。

**参数**

| delegate | 频道事件代理，详情请参考 [RTCEngineChannelDelegate](/zh/rtc/ios/api-reference/RTCEngineChannelDelegate) |
| --- | --- |


### getChannels()
`- (NSArray<RTCEngineChannel *> *)getChannels`

获取活跃频道列表

返回当前已经加入频道的实例列表。已创建但尚未加入、或者已经离开的实例不会出现在结果中。

## 即时通讯相关接口函数
### enableImWithToken:delegate:()
`- (RTCEngineError)enableImWithToken:(NSString *)token delegate:(nullable id<RTCEngineIMDelegate>)delegate`

启用即时通讯

RTC 的所有用户如需使用即时通讯业务，首先调后台接口获取启用即时通讯的鉴权令牌，然后调用该接口开启 SDK 即时通讯服务，方便开发者利用该服务实现，如会前呼叫、通知等业务功能。

即时通讯属于账号级能力，与加入了几个频道无关。

**参数**

| token | 鉴权令牌 |
| --- | --- |
| delegate | 用于指定回调代理，详情请参考 [RTCEngineIMDelegate](/zh/rtc/ios/api-reference/RTCEngineIMDelegate) |


### disableIm()
`- (void)disableIm`

停用即时通讯

当您不再需要即时通讯服务时，可通过该接口进行停用。

## 视频相关接口函数

<Note>
摄像头在 iOS 上是单路共享硬件，采集与预览属进程级能力，全部频道实例共用同一路采集数据。是否把该路数据推送到某个频道，由该频道实例的 `publishLocalVideo:` 单独控制。
</Note>

### startLocalPreview:view:()
`- (RTCEngineError)startLocalPreview:(BOOL)frontCamera view:(VIEW_CLASS *)view`

开启本地摄像头的预览画面

在加入频道之前调用此函数，SDK 只会开启摄像头，并一直等到频道实例加入频道之后才开始推流。在加入频道之后调用此函数，SDK 会开启摄像头并自动开始视频推流。

自`2.5.7`起，如果`frontCamera`指定的摄像头无法创建输入或启动后未输出有效视频帧，SDK 会自动尝试另一可用摄像头。业务层无需通过额外调用`switchCamera`恢复预览；实际采集方向可通过`currentCameraDirection`获取。

**参数**

| frontCamera | YES-前置摄像头 NO-后置摄像头 |
| --- | --- |
| view | 承载视频画面的控件 |

**返回值**

无摄像头权限时返回`RTCEngineErrorCameraNoAuthorized`（`3.2.0` 起，此前为`RTCEngineErrorDeviceNoAuthorized`）。


### updateLocalView:()
`- (RTCEngineError)updateLocalView:(VIEW_CLASS *)view`

更新本地摄像头的预览画面

无摄像头权限时返回`RTCEngineErrorCameraNoAuthorized`（`3.2.0` 起，此前为`RTCEngineErrorDeviceNoAuthorized`）。

### stopLocalPreview()
`- (RTCEngineError)stopLocalPreview`

停止摄像头预览

无摄像头权限时返回`RTCEngineErrorCameraNoAuthorized`（`3.2.0` 起，此前为`RTCEngineErrorDeviceNoAuthorized`）。

### switchCamera()
`- (RTCEngineError)switchCamera`

切换摄像头

SDK 仅在目标摄像头能够创建输入时执行切换。目标摄像头不可用时保持当前实际采集设备，不会切换到无效输入。

未开启摄像头采集时调用返回`RTCEngineErrorNotInitialized`（`3.2.0` 起，此前为`RTCEngineErrorForbidden`）。

### setLocalPreviewMirror:()
`- (RTCEngineError)setLocalPreviewMirror:(BOOL)mirror`

设置前置摄像头本地预览镜像偏好

仅作用于本地预览画面，不影响推流数据。前置摄像头按 `mirror` 取值设置镜像，后置摄像头始终不镜像；切换摄像头后 SDK 会自动应用对应策略。

**参数**

| mirror | YES-前置摄像头镜像 NO-前置摄像头不镜像 |
| --- | --- |


### currentCameraDirection()
`- (RTCEngineCameraDirection)currentCameraDirection`

获取当前摄像头方向

可通过该接口获取当前实际采集使用的摄像头方向。请求的摄像头不可用并发生自动回退时，该接口返回回退后设备的方向。返回值参考 [RTCEngineCameraDirection](/zh/rtc/ios/types#rtcenginecameradirection)。

### setCameraZoomRatio:()
`- (RTCEngineError)setCameraZoomRatio:(CGFloat)zoomRatio`

设置摄像头的缩放倍数

**参数**

| zoomRatio | 缩放系数，取值范围为：1.0~5.0 |
| --- | --- |


### setCameraFocusPosition:()
`- (RTCEngineError)setCameraFocusPosition:(CGPoint)position`

设置摄像头的对焦位置

**参数**

| position | 对焦位置 |
| --- | --- |


### setCameraExposureRatio:()
`- (RTCEngineError)setCameraExposureRatio:(CGFloat)exposureRatio`

设置摄像头的曝光系数

**参数**

| exposureRatio | 曝光系数，取值范围：-8.0~8.0 |
| --- | --- |


### enableCameraTorch:()
`- (RTCEngineError)enableCameraTorch:(BOOL)enabled`

设置闪光灯状态

**参数**

| enabled | YES-开启 NO-关闭 |
| --- | --- |


## 音频路由相关接口函数

<Note>
音频路由对应进程内唯一的 `AVAudioSession`，属共享设备能力，切换结果对全部频道实例同时生效。
</Note>

### switchAudioRoute:()
`- (RTCEngineError)switchAudioRoute:(RTCAudioRoute)audioRoute`

切换音频路由

可通过该接口显式请求切换扬声器、听筒、蓝牙耳机或有线耳机。显式选择扬声器或听筒后，SDK 会优先保留该选择；未显式选择内置路由时，自`2.5.8`起，音频会话重配后 SDK 会主动恢复可用外设，同时存在蓝牙和有线耳机时优先使用蓝牙耳机。

接口返回成功表示系统调用已受理，最终实际路由以 `currentAudioRoute` 和 `onAudioRouteChange:previousRoute:` 回调为准。

**参数**

| audioRoute | 音频路由枚举，详情请参考 [RTCAudioRoute](/zh/rtc/ios/types#rtcaudioroute) |
| --- | --- |


### currentAudioRoute()
`- (RTCAudioRoute)currentAudioRoute`

获取系统当前实际音频路由

可通过该接口获取系统当前实际使用的音频播放设备，如扬声器、听筒、蓝牙或有线耳机。

### headphoneDeviceAvailable()
`- (BOOL)headphoneDeviceAvailable`

判断是否存在有线耳机设备

### bluetoothDeviceAvailable()
`- (BOOL)bluetoothDeviceAvailable`

判断是否存在蓝牙耳机设备

## 共享屏幕相关接口函数

<Note>
ReplayKit 采集运行在独立的 Broadcast Upload Extension 进程，属进程级共享能力，采集数据按订阅关系分发给各个频道实例。单个频道是否推送共享流，由该频道实例的 `publishScreenRecord:` 控制。
</Note>

### broadcastStartedWithAppGroup:delegate:()
`- (void)broadcastStartedWithAppGroup:(NSString *)appGroup delegate:(id<RTCScreenDelegate>)delegate`

扩展程序开启屏幕共享，并绑定代理回调

此方法在扩展程序`SampleHandler`中使用，详情请参考[屏幕录制](/zh/rtc/ios/advanced/screen-recording)。

**参数**

| appGroup | Application Group Identifier |
| --- | --- |
| delegate | 用于指定回调代理，详情请参考[屏幕录制](/zh/rtc/ios/advanced/screen-recording) |


### sendSampleBuffer:withType:()
`- (void)sendSampleBuffer:(CMSampleBufferRef)sampleBuffer withType:(RPSampleBufferType)sampleBufferType`

扩展程序发送共享屏幕帧数据

此方法在扩展程序`SampleHandler`中使用。当前支持 `RPSampleBufferTypeVideo` 与 `RPSampleBufferTypeAudioApp` 类型的数据帧，`RPSampleBufferTypeAudioMic` 不支持，麦克风采集数据请在宿主 App 中处理。

**参数**

| sampleBuffer | 屏幕帧数据 |
| --- | --- |
| sampleBufferType | 屏幕帧数据类型，包括：应用视频、应用音频、麦克风音频 |


### stopScreenRecord()
`- (void)stopScreenRecord`

宿主程序关闭屏幕共享

此方法在宿主程序中使用，会断开扩展端连接以结束本次系统录屏，并停止进程内全部频道实例的共享推流。采集服务在会中保持监听，用户仍可再次通过系统面板拉起屏幕录制。仅需停止单个频道推流时，请调用该频道实例的 `publishScreenRecord:` 并传入 `NO`。

## 网络测速相关接口函数
### startSpeedTest:()
`- (RTCEngineError)startSpeedTest:(RTCSpeedTestParams *)params`

开始进行网速测试（加入频道前使用）

**参数**

| params | 测速参数，用于指定链路标识、服务器地址以及端口、监测时长等基本信息，详情请参考 [RTCSpeedTestParams](/zh/rtc/ios/types#rtcspeedtestparams) |
| --- | --- |


**注意**

+ 请在进入频道前进行网速测试，在频道中网速测试会影响正常的音视频传输效果，而且由于干扰过多，网速测试结果也不准确。
+ 同一时间只允许一项网速测试任务运行。

### stopSpeedTest()
`- (void)stopSpeedTest`

停止网络测速

## 会前网络检测相关接口函数

`3.3.0` 起提供。**入会前调用**，不需要初始化引擎，也不需要加入频道。按 `permission`（网络权限）→ `connectivity`（网络连接）→ `mtu`（最大传输单元）→ `dns`（域名解析）→ `server`（接口 / 信令 / 媒体服务器）固定顺序逐项检测，每完成一项回调一次 `onItem`，全部完成后回调 `completion`。全部正常时约 5 秒内完成，最长约 10 秒。检测项、状态与原因码的字符串取值与其它端 SDK 一致。

### networkCheck:onItem:completion:()
`- (RTCEngineError)networkCheck:(RTCNetworkCheckParams *)params onItem:(nullable RTCNetworkCheckItemBlock)onItem completion:(nullable RTCNetworkCheckCompletionBlock)completion`

开始会前网络检测

**参数**

| 参数 | 描述 |
| :--- | --- |
| params | 检测参数：`appId` + `serverUrl` 与 `token` 二选一，单项超时 `timeoutMs` 默认 3000 毫秒，详情请参考 [RTCNetworkCheckParams](/zh/rtc/ios/types#rtcnetworkcheckparams) |
| onItem | 单项完成回调（主线程），按 `permission` → `connectivity` → `mtu` → `dns` → `server` 的顺序每项回调一次，参数为 [RTCNetworkCheckItem](/zh/rtc/ios/types#rtcnetworkcheckitem) |
| completion | 检测完成回调（主线程），参数为 `(RTCNetworkCheckResult * _Nullable result, RTCEngineError errorCode)`：正常结束时 `errorCode` 为 `RTCEngineErrorOK`、`result` 非空，详情请参考 [RTCNetworkCheckResult](/zh/rtc/ios/types#rtcnetworkcheckresult)；被 `cancelNetworkCheck` 取消时 `result` 为 `nil`、`errorCode` 为 `RTCEngineErrorUserCancelled`（`103026`） |

**返回值**

| 返回值 | 说明 |
| :--- | --- |
| `RTCEngineErrorOK` | 检测已开始 |
| `RTCEngineErrorInvalidArgs`（`103031`） | `appId` / `serverUrl` 为空，且无法从 `token` 中解出 |
| `RTCEngineErrorConflict`（`103005`） | 已有检测在进行中，同一时刻只允许一个检测 |

**示例**

```objectivec
RTCNetworkCheckParams *params = [[RTCNetworkCheckParams alloc] init];
// 任意一个本应用的 RTC 令牌（频道令牌 / 即时通讯令牌）均可，过期的也行
params.token = token;

RTCEngineError code = [[RTCEngineKit sharedEngine] networkCheck:params onItem:^(RTCNetworkCheckItem *item) {
    // 主线程，每完成一项回调一次；message 可直接展示给用户
    NSLog(@"%@ %@ %@", item.itemId, item.status, item.message);
} completion:^(RTCNetworkCheckResult * _Nullable result, RTCEngineError errorCode) {
    if (errorCode == RTCEngineErrorUserCancelled) {
        return; // 被 cancelNetworkCheck 取消
    }
    if ([result.status isEqualToString:RTCNetworkCheckStatusFail]) {
        // 有检测项失败，按各项的 reason / message 提示用户
    }
}];
```

**注意**

+ 只传 `token` 时，SDK 从令牌中读取 `app_id` 与 `client_api`，不用它鉴权，因此**过期的令牌也可以**；`appId` + `serverUrl` 与 `token` 都传时以 `appId` + `serverUrl` 为准。
+ `server` 项中的接口检测需要服务端支持会前网络检测；服务端未升级时 `server` 记 `fail`（`api_unreachable`），`mtu` 与信令、媒体检测记 `skipped`（`server_info_unavailable`），不影响其它项。
+ 网络检测与 `startSpeedTest:` 相互独立：网络检测逐项判断网络能否正常入会，网速测试测量上下行带宽与丢包。

### cancelNetworkCheck()
`- (void)cancelNetworkCheck`

取消会前网络检测

取消后不再回调 `onItem`，`completion` 以 `RTCEngineErrorUserCancelled`（`103026`）结束；取消后可立即发起新的检测。

## 视频渲染接口函数

<Note>
视频渲染与美颜作用于共享摄像头采集链路，设置对全部频道实例同时生效。
</Note>

### installRenderModule:authDataSize:logLevel:()
`- (RTCEngineError)installRenderModule:(char *)authData authDataSize:(int)authDataSize logLevel:(RTCEngineLogLevel)logLevel`

装载视频渲染组件

RTC 所有用户在使用 SDK 提供的美颜、滤镜等视频处理功能时，首先需要调用此函数加载视频渲染资源以及初始化视频渲染实例。

**参数**

| authData | 密钥 |
| --- | --- |
| authDataSize | 密钥长度 |
| logLevel | 日志等级，详情请参考 [RTCEngineLogLevel](/zh/rtc/ios/types#rtcengineloglevel) |


### uninstallRenderModule()
`- (void)uninstallRenderModule`

卸载视频渲染组件

视频渲染组件不再使用时，需要调用此方法释放视频渲染资源。

### enabledBeauty:()
`- (RTCEngineError)enabledBeauty:(BOOL)enabled`

美颜功能开关

调用`installRenderModule:authDataSize:logLevel:()`方法加载视频渲染组件之后，可以通过该方法设置视频美颜功能的开关。

**参数**

| enabled | YES-开启美颜 NO-关闭美颜 |
| --- | --- |


### setBlurLevel:()
`- (void)setBlurLevel:(float)blurLevel`

设置磨皮等级

**参数**

| blurLevel | 磨皮等级，取值范围 0.0-1.0，默认0.5 |
| --- | --- |


### getBlurLevel()
`- (float)getBlurLevel`

获取当前磨皮等级

### setWhiteLevel:()
`- (void)setWhiteLevel:(float)whiteLevel`

设置美白等级

**参数**

| whiteLevel | 美白等级，取值范围 0.0-1.0，默认值0.3 |
| --- | --- |


### getWhiteLevel()
`- (float)getWhiteLevel`

获取当前美白等级

### setRedLevel:()
`- (void)setRedLevel:(float)redLevel`

设置红润等级

**参数**

| redLevel | 红润等级，取值范围 0.0-1.0，默认值0.3 |
| --- | --- |


### getRedLevel()
`- (float)getRedLevel`

获取当前红润等级

### setSharpenLevel:()
`- (void)setSharpenLevel:(float)sharpenLevel`

设置锐化等级

**参数**

| sharpenLevel | 锐化等级，取值范围 0.0-1.0，默认值0.3 |
| --- | --- |


### getSharpenLevel()
`- (float)getSharpenLevel`

获取当前锐化等级

### setFilterLevel:()
`- (void)setFilterLevel:(float)filterLevel`

设置滤镜等级

**参数**

| filterLevel | 滤镜等级，取值范围 0.0-1.0，默认值0.8 |
| --- | --- |


### getFilterLevel()
`- (float)getFilterLevel`

获取当前滤镜等级

### setFilterName:()
`- (void)setFilterName:(NSString *)filterName`

设置滤镜效果

**参数**

| filterName | 滤镜效果，默认值为 “origin” ，origin即为使用原图效果 |
| --- | --- |


### getFilterName()
`- (NSString *)getFilterName`

获取当前滤镜效果

## 虚拟背景接口函数

<Note>
虚拟背景与美颜作用于同一条共享摄像头采集链路，设置对全部频道实例同时生效。两者同时开启时顺序固定为美颜在前、虚拟背景在后。

虚拟背景与人像打码可能需要购买授权，请联系 SeaStart（`3.4.0` 起）；使用前请确认工程已满足 iOS 16.0 与 `onnxruntime` 依赖，详见 [集成方式](/zh/rtc/ios/integration)与[虚拟背景](/zh/rtc/ios/advanced/virtual-background)。
</Note>

### installVirtualBackground:()
`- (RTCEngineError)installVirtualBackground:(nullable NSString *)modelPath`

装载虚拟背景组件

使用背景虚化或背景替换前需要先调用此方法装载人像分割模型并创建推理会话。装载后默认不开启，由`enabledVirtualBackground:()`决定。

**参数**

| modelPath | 人像分割模型文件路径，传 nil 使用 SDK 内置模型 |
| --- | --- |


**返回值**

| RTCEngineErrorOK | 装载成功 |
| --- | --- |
| RTCEngineErrorVirtualBackgroundAlreadyInstalled | 组件已装载，本次指令被丢弃（`3.2.0` 起，此前为`RTCEngineErrorConflict`） |
| RTCEngineErrorVirtualBackgroundModelNotFound | 模型文件不存在或无效（`3.2.0` 起，此前为`RTCEngineErrorNotFound`） |
| RTCEngineErrorVirtualBackgroundSessionFailed | 推理会话创建失败（`3.2.0` 起，此前为`RTCEngineErrorSystemError`） |


### uninstallVirtualBackground()
`- (void)uninstallVirtualBackground`

卸载虚拟背景组件

虚拟背景不再使用时，调用此方法释放推理会话与相关缓冲。引擎销毁时会自动卸载。

### enabledVirtualBackground:()
`- (RTCEngineError)enabledVirtualBackground:(BOOL)enabled`

虚拟背景功能开关

组件未装载时开启返回`RTCEngineErrorVirtualBackgroundNotInstalled`（`3.2.0` 起，此前为`RTCEngineErrorConflict`）。关闭后为零开销直通，不再进行推理，并清除帧间状态，下次开启从首帧重新收敛。

**参数**

| enabled | YES-开启 NO-关闭 |
| --- | --- |


### setVirtualBackgroundBlur:()
`- (void)setVirtualBackgroundBlur:(NSInteger)level`

设置背景虚化

与`setVirtualBackgroundImage:()`互斥，后调用的生效。装载前调用也会被记住，装载完成后自动生效。

**参数**

| level | 虚化等级，取值范围 1-10，默认 5，超出范围收敛到边界值 |
| --- | --- |


### setVirtualBackgroundImage:()
`- (void)setVirtualBackgroundImage:(nullable UIImage *)image`

设置背景替换

与`setVirtualBackgroundBlur:()`互斥，后调用的生效。

**参数**

| image | 背景图片，按 cover 裁剪不拉伸；传 nil 表示取消替换回到背景虚化 |
| --- | --- |


### setVirtualBackgroundAnonymize:level:target:()
`- (void)setVirtualBackgroundAnonymize:(RTCAnonymizeStyle)style level:(NSInteger)level target:(RTCAnonymizeTarget)target`

设置人像打码（`3.4.0` 起）

与虚化、背景替换互斥，后调用的生效。装载前调用也会被记住。还没识别出人像时打整个画面；组件未装载或未开启时画面是原始画面，开启顺序见 [人像打码](/zh/rtc/ios/advanced/virtual-background#人像打码)。

**参数**

| style | 打码样式，见 [RTCAnonymizeStyle](/zh/rtc/ios/types#rtcanonymizestyle) |
| --- | --- |
| level | 打码强度，取值范围 1-10，超出范围收敛到边界值 |
| target | 打码范围，见 [RTCAnonymizeTarget](/zh/rtc/ios/types#rtcanonymizetarget) |


### setVirtualBackgroundLicense:()
`- (void)setVirtualBackgroundLicense:(nullable NSString *)license`

设置虚拟背景与人像打码的授权码（`3.4.0` 起）

装载前后都可以调用。未授权时功能照常工作，画面右下角有「SeaStart 未授权」水印。

**参数**

| license | `SKL1.` 开头的授权码，传 nil 清除 |
| --- | --- |


### virtualBackgroundLicenseStatus:()
`- (NSInteger)virtualBackgroundLicenseStatus:(NSString *)feature`

查询授权状态（`3.4.0` 起）

返回 `0` 表示有效，组件未装载时返回 `1`，全部取值见 [RTCVirtualBackgroundLicenseStatus](/zh/rtc/ios/types#rtcvirtualbackgroundlicensestatus)。

**参数**

| feature | `@"vb"` 虚拟背景，`@"anon"` 人像打码 |
| --- | --- |


### setVirtualBackgroundInferenceInterval:()
`- (void)setVirtualBackgroundInferenceInterval:(NSInteger)interval`

设置分割推理间隔

低端机保帧率使用，合成仍是每帧进行。

**参数**

| interval | 分割每 N 帧跑一次，默认 1，小于 1 按 1 处理 |
| --- | --- |


### setVirtualBackgroundMaskSync:()
`- (void)setVirtualBackgroundMaskSync:(BOOL)enabled`

设置蒙版对齐

开启后非推理帧不重新合成，画面与蒙版永远同一时刻，可消除挥手时的错位拖影，代价是画面更新率降到蒙版率。`interval`为 1 时开启与否没有区别。

**参数**

| enabled | YES-开启 NO-关闭，默认 NO |
| --- | --- |


### isVirtualBackgroundEnabled()
`- (BOOL)isVirtualBackgroundEnabled`

获取虚拟背景开启状态
