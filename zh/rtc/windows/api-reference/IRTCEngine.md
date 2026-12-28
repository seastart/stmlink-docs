---
title: "IRTCEngine"
description: "Windows 音视频 SDK 的核心接口：创建与释放实例、频道创建与退出、网络测速、设备枚举、日志上传"
---



## IRTCEngine
### 创建IRTCEngine
```cpp
RTCENGINE_API StatusCode RTCENGINE_CALL RTCEngine_Init(IRTCEngine** rtc, RTCEngineOptions* opt);
```

**参数**

| rtc | IRTCEngine 对象类，失败时为 nullptr |
| --- | --- |
| opt | 引擎初始化参数，[RTCEngineOptions](../types.md#引擎初始化参数（RTCEngineOptions）)。**传 nullptr 表示完全不写 SDK 日志** |


注：日志开关和日志路径原先在 `IRTCSetting` 上（`enable_stream_log` / `sdk_log_path`），现已移到这里 —— 
它们在引擎自身初始化阶段就被消费，那时还没有任何频道对象。


### 释放IRTCEngine
```cpp
RTCENGINE_API void RTCENGINE_CALL RTCEngine_Free(IRTCEngine** rtc);
```

**参数**

| rtc | IRTCEngine 对象类 |
| --- | --- |




### 获取版本号信息
```cpp
RTCENGINE_API StatusCode RTCENGINE_CALL RTCEngine_Version(const char*v1);
```

**参数**

| v1 | sdk版本号 |
| --- | --- |


注：需要传入的时候需要外面分配内存，至少100长度

### 获取错误码描述
```cpp
RTCENGINE_API void RTCENGINE_CALL RTCEngine_GetStatusMsg(StatusCode code, char* msg);
```

**参数**

| code | 错误码 |
| --- | --- |
| msg | 错误码描述信息 |


注：`msg` 需要传参时由外部分配内存，至少 256 字节（旧版为 100）。内容为 **UTF-8**，带结尾 `\0`，语言由
[`RTCEngine_SetLanguage()`](#设置语言) 决定，**默认英文**（不要用文案做分支判断，用错误码）。
服务端业务错误码返回 `Server error: code=N`，其它未知错误码返回 `Unknown error: code=N`。

### 设置语言
```cpp
RTCENGINE_API void RTCENGINE_CALL RTCEngine_SetLanguage(const char* lang);
```

**参数**

| lang | 语言标签（BCP 47），如 `zh-CN`、`en`。传 `nullptr` 或非 `zh*` 的值等于英文 |
| --- | --- |


注：进程级设置，随时可调。影响 srtc 自己的错误文案，并转发给底层 `RTC_SetLanguage`
（后续后端请求会带上 `Accept-Language`）。**不调用时为英文**；旧版本固定返回中文，
依赖中文文案的调用方升级后需显式设置。

### 获取最后一次错误信息
```cpp
RTCENGINE_API void RTCENGINE_CALL RTCEngine_GetLastErrorMessage(char* msg);
```

**参数**

| msg | 出参，错误信息。需要传参时由外部分配内存，至少 256 字节（旧版为 100） |
| --- | --- |


注：把**上一次 srtc 接口**返回的错误码对应的文案写入缓冲区（UTF-8，带结尾 `\0`，语言同
[`RTCEngine_SetLanguage()`](#设置语言)，默认英文）。接口返回的是服务端业务错误码时，优先给出服务端返回的文案。
该错误码在每次接口返回时更新，成功时清空，请在同步调用失败后立即读取。
多线程下读的是进程内最后一次错误码，可能被其它线程覆盖。



## 基础函数
### 设置消息回调
```cpp
virtual StatusCode setEventHandler(IRTCEngineEvent* e) = 0;
```

**参数**

| e | 消息事件回调纯虚函数实体类，相关回调[点击查看](./IRTCEngineEvent.md) |
| --- | --- |



## 频道相关函数

支持同时加入多个频道。每个频道对应一个 [IRTCChannel](./IRTCChannel.md) 对象，频道级的接口和回调都在那个对象上，
不再像旧版一样在 `IRTCEngine` 上用 `channelId` 首参来区分。

**关于 channelId**

+ `channelId` 就是 token 中 `channel` 字段的值，由 SDK 内部解析，通过 `IRTCChannel::getChannelId()` 取得
+ `channelId` 只用于 `leaveChannel` 和 `getChannelIds`，其余接口都直接调频道对象

### 创建频道对象
```cpp
virtual StatusCode createChannel(const char* token, IRTCChannel** ch) = 0;
```

**参数**

| token | 加入频道所需要的token |
| --- | --- |
| ch | 出参，频道对象。失败时为 nullptr |


注：**只创建对象，不进入频道**。拿到对象后设置好配置和事件回调，再调用 [IRTCChannel::join()](./IRTCChannel.md#进入频道)。
重复创建同一频道返回 `Conflict`；token 解析不出频道返回 `SdkTokenInvalid`。


### 离开频道
```cpp
virtual void leaveChannel(const char* channelId) = 0;
```

**参数**

| channelId | 要离开的频道id |
| --- | --- |


### 离开所有频道
```cpp
virtual void leaveAllChannel() = 0;
```


### 获取已加入的频道列表
```cpp
virtual StatusCode getChannelIds(char** s, int* c) = 0;
```

**参数**

| s | 已加入的 channelId json array，例如 ["ch_a","ch_b"] |
| --- | --- |
| c | json array 长度 |



## 流媒体相关函数
### 网络测速
```cpp
	virtual StatusCode probeNetwork(int time, int upindex, int downindex) = 0;
```

**参数**

| time | 需要测速的时间，建议是10的倍数 |
| --- | --- |
| upindex | 测速上行（单位KB），0 为不进行此项测速 |
| downindex | 测速下行（单位KB），0 为不进行此项测速 |


注：测速结果将在[回调](./IRTCEngineEvent.md#网络探测结果回调)内返回





### 获取摄像头信息
```cpp
virtual StatusCode getEnumVideo(char** devices, int* iSize) = 0;
```

**参数**

| Devices | 摄像头信息json, [摄像头信息](../types.md#摄像头枚举信息) |
| --- | --- |
| iSize | 摄像头信息json 长度 |




### 获取屏幕信息
```cpp
virtual StatusCode getEnumScreen(char** devices, int* iSize) = 0;
```

**参数**

| Devices | 屏幕信息json, [共享屏幕信息](../types.md#共享屏幕枚举信息) |
| --- | --- |
| iSize | 屏幕信息json 长度 |




### 获取麦克风信息
```cpp
virtual StatusCode getEnumAudio(char** devices, int* iSize) = 0;
```

**参数**

| Devices | 麦克风信息json, [麦克风信息](../types.md#麦克风/扬声器枚举信息) |
| --- | --- |
| iSize | 麦克风信息json 长度 |




### 获取扬声器信息
```cpp
virtual StatusCode getEnumSpeaker(char** devices, int* iSize) = 0;
```

**参数**

| Devices | 扬声器信息json, [扬声器信息](../types.md#麦克风/扬声器枚举信息) |
| --- | --- |
| iSize | 扬声器信息json 长度 |




### 设置扬声器设备
```cpp
virtual StatusCode setAudioOutputDevice(const char* deviceName) = 0;
```

**参数**

| deviceName | 扬声器设备名称，来自[获取扬声器信息](#获取扬声器信息)。空串或 `default` 为系统默认设备 |
| --- | --- |


注：对整个进程生效，加入频道前后都可调用。找不到设备返回 `DeviceNoFind`。




### 开关扬声器
```cpp
virtual StatusCode enableAudioOutput(bool enable) = 0;
```

**参数**

| enable | true 播放远端声音，false 静音。默认开启 |
| --- | --- |


注：对整个进程生效。只想关掉某一个成员的声音，用 [IRTCRemoteAudioTrack](./IRTCRemoteAudioTrack.md)。




## 本地设备函数

摄像头、屏幕、麦克风属于引擎，不属于某个频道：

+ 加入频道前就能打开、预览；加入后把同一个对象交给 [IRTCChannel::publish](./IRTCChannel.md#推送视频轨道) 发布
+ 轨道对象由 SDK 管理，不需要释放，在释放引擎前一直有效
+ 退出频道只停止发布，**不会关闭设备**。不再使用时请自己调用 `stopCapture()`

### 获取摄像头轨道对象
```cpp
virtual StatusCode getLocalCameraTrack(const char* trackKey, IRTCLocalCameraTrack** tk) = 0;
```

**参数**

| trackKey | 轨道标识，由使用者自定，也是默认推流的 desc |
| --- | --- |
| tk | 出参，[摄像头轨道对象](./IRTCLocalCameraTrack.md) |


注：只支持一路摄像头。再次获取时请传同一个 `trackKey`，传不同的值返回 `NotSupport`。




### 获取屏幕共享轨道对象
```cpp
virtual StatusCode getLocalScreenTrack(const char* trackKey, IRTCLocalScreenTrack** tk) = 0;
```

**参数**

| trackKey | 轨道标识，由使用者自定，也是默认推流的 desc |
| --- | --- |
| tk | 出参，[屏幕轨道对象](./IRTCLocalScreenTrack.md) |


注：只支持一路屏幕共享，`trackKey` 的规则同摄像头。




### 获取麦克风轨道对象
```cpp
virtual StatusCode getLocalMicTrack(IRTCLocalMicTrack** tk) = 0;
```

**参数**

| tk | 出参，[麦克风轨道对象](./IRTCLocalMicTrack.md) |
| --- | --- |


注：调用后开始回调本地音量，见[本地音量回调](./IRTCEngineEvent.md#本地音量回调)。




## 会前网络检测

### 开始会前网络检测
```cpp
virtual StatusCode networkCheck(const RTCNetworkCheckOptions* opt, IRTCNetworkCheckEvent* e) = 0;
```

**参数**

| opt | 检测参数，[RTCNetworkCheckOptions](../types.md#会前网络检测参数（rtcnetworkcheckoptions）) |
| --- | --- |
| e | 检测回调，[IRTCNetworkCheckEvent](../types.md#会前网络检测回调（irtcnetworkcheckevent）) |


注：依次检测网络权限、网络连接、MTU、域名解析、服务器连接，全程约 5 秒，不需要加入频道。
接口立即返回，结果通过回调给出。缺少参数返回 `InvalidArgs`；已有检测在进行返回 `Conflict`。
服务端不支持会前网络检测时，服务器一项为失败（`api_unreachable`）。




### 取消会前网络检测
```cpp
virtual StatusCode cancelNetworkCheck() = 0;
```

注：取消后 `onNetworkCheckResult` 的 `code` 为 `UserCancelled`，未执行的项记为 `skipped`。






## 其他
### 添加上传日志
```cpp
virtual StatusCode addUploadLog(const char* type ,const char* msg) = 0;
```

**参数**

| type | 日志类型标识 |
| --- | --- |
| msg | 日志内容 |


添加后的日志会上传到日志服务器上。

