---
title: "媒体轨道接口"
description: "Windows SMeeting SDK 本地 / 远端 / 自定义媒体轨道 C++ 接口参考"
---

本地麦克风、摄像头、屏幕共享对象通过 [ISMeetingEngine](/zh/meeting/windows/api-reference/smeeting-engine) 获取；远端、自定义轨道和本地录制对象通过 [ISMeetingChannel](/zh/meeting/windows/api-reference/smeeting-channel) 获取。

---

## 本地媒体流接口

自 `1.0.0-alpha.10` 起，以下三个接口从 `ISMeetingChannel` 移到 `ISMeetingEngine`，整个进程各一个对象：

+ 登录前、入会前就能获取和打开，可用于设备检测和预览
+ 日志路径等引擎配置要在获取之前设置
+ 离开会议时，SDK 会关闭麦克风、摄像头和屏幕采集，入会失败时也可能关闭；要继续预览请重新打开。对象本身仍可使用，直到引擎释放

### 获取本地麦克风对象
```cpp
virtual StatusCode getLocalMic(IMEETLocalMic**) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| （输出） | IMEETLocalMic** | 输出的本地麦克风对象指针 |

**返回值**

`StatusCode` - 错误码

### 获取本地摄像头对象
```cpp
virtual StatusCode getLocalCamera(IMEETLocalCamera**) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| （输出） | IMEETLocalCamera** | 输出的本地摄像头对象指针 |

**返回值**

`StatusCode` - 错误码

### 获取本地屏幕共享对象
```cpp
virtual StatusCode getLocalScreen(IMEETLocalScreen**) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| （输出） | IMEETLocalScreen** | 输出的本地屏幕共享对象指针 |

**返回值**

`StatusCode` - 错误码

---

## 远端媒体流接口

### 获取远端视频对象
```cpp
virtual StatusCode getRemoteVideo(std::string uid, std::string track_desc, IMEETRemoteVideo**) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| uid | std::string | 用户 ID |
| track_desc | std::string | 轨道描述 |
| （输出） | IMEETRemoteVideo** | 输出的远端视频对象指针 |

**返回值**

`StatusCode` - 错误码

### 获取远端音频对象
```cpp
virtual StatusCode getRemoteAudio(std::string uid, IMEETRemoteAudio**) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| uid | std::string | 用户 ID |
| （输出） | IMEETRemoteAudio** | 输出的远端音频对象指针 |

**返回值**

`StatusCode` - 错误码

### 获取 MCU 视频对象
```cpp
virtual StatusCode getMcuVideo(IMEETRemoteVideo**) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| （输出） | IMEETRemoteVideo** | 输出的 MCU 视频对象指针 |

**返回值**

`StatusCode` - 错误码

---

## 自定义轨道接口

### 获取自定义视频轨道
```cpp
virtual StatusCode getCustomVideo(CustomPublishTrack* push, IMeetCustomVideoTrack**) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| push | CustomPublishTrack* | 自定义轨道配置 |
| （输出） | IMeetCustomVideoTrack** | 输出的自定义视频轨道对象指针 |

**返回值**

`StatusCode` - 错误码

### 获取自定义音频轨道
```cpp
virtual StatusCode getCustomAudio(CustomPublishTrack* push, IMeetCustomAudioTrack**) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| push | CustomPublishTrack* | 自定义轨道配置 |
| （输出） | IMeetCustomAudioTrack** | 输出的自定义音频轨道对象指针 |

**返回值**

`StatusCode` - 错误码

### 设置自定义接收回调
```cpp
virtual StatusCode setCustomRecvBack(RTC_Custom_FrameEvent e, void* ext) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| e | RTC_Custom_FrameEvent | 帧事件回调函数 |
| ext | void* | 扩展数据 |

**返回值**

`StatusCode` - 错误码

---

## IMeetCustomVideoTrack 接口

由 `getCustomVideo` 返回。

### 获取自定义轨道信息
```cpp
virtual StatusCode getTrackInfo(CustomPublishTrack**) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| （输出） | CustomPublishTrack** | 输出的自定义轨道配置 |

**返回值**

`StatusCode` - 错误码

### 推送视频帧
```cpp
virtual StatusCode pushVideoFrame(int stmtype, unsigned char* buf, int buf_len, int frmtype, long ts) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| stmtype | int | 流类型 |
| buf | unsigned char* | 视频帧数据 |
| buf_len | int | 数据长度 |
| frmtype | int | 帧类型 |
| ts | long | 时间戳 |

**返回值**

`StatusCode` - 错误码

### 取消发布
```cpp
virtual StatusCode unpublish() = 0;
```

**返回值**

`StatusCode` - 错误码

---

## IMeetCustomAudioTrack 接口

由 `getCustomAudio` 返回。

### 获取自定义轨道信息
```cpp
virtual StatusCode getTrackInfo(CustomPublishTrack**) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| （输出） | CustomPublishTrack** | 输出的自定义轨道配置 |

**返回值**

`StatusCode` - 错误码

### 推送音频帧
```cpp
virtual StatusCode pushAudioFrame(int stmtype, unsigned char* buf, int buf_len, long ts) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| stmtype | int | 流类型 |
| buf | unsigned char* | 音频帧数据 |
| buf_len | int | 数据长度 |
| ts | long | 时间戳 |

**返回值**

`StatusCode` - 错误码

### 取消发布
```cpp
virtual StatusCode unpublish() = 0;
```

**返回值**

`StatusCode` - 错误码

---

## 本地录制接口

### 获取本地录制对象
```cpp
virtual StatusCode getLocalRecord(IMEETRecord** e) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| e | IMEETRecord** | 录制对象指针 |

**返回值**

`StatusCode` - 错误码

> 从 `1.0.0-alpha.5` 开始不再需要传入会议 ID，使用当前 channel 自己的会议 ID。

---

## 打开设备与推流

自 `1.0.0-alpha.10` 起，打开设备和推流分成两步，麦克风、摄像头、屏幕共享的规则相同：

| 方法 | 作用 | 不在会议中能否调用 | 结果 |
| --- | --- | --- | --- |
| `openMic` / `openCamera` / `openScreen` | 打开设备，只采集和预览，其他人看不到、听不到 | 能 | 返回值 |
| `requestPushMic` / `requestPushCamera` / `requestPushScreen` | 开始推流，设备没打开时先打开 | 不能 | 异步回调 |
| `confirmPushMic` / `confirmPushCamera` / `confirmPushScreen` | 回应主持人的请求，同意后开始推流 | 不能 | 异步回调 |
| `unPushMic` / `unPushCamera` / `unPushScreen` | 停止推流，设备继续采集 | 不能 | 返回值 |
| `closeMic` / `closeCamera` / `stopShare` | 关闭设备，同时停止推流 | 能 | 返回值 |

---

## IMEETLocalMic 接口

### 打开与关闭麦克风
```cpp
virtual StatusCode openMic(std::string name = "") = 0;
virtual StatusCode closeMic() = 0;
```

`name` 为麦克风名称，空串使用默认设备。打开后会触发引擎回调 `onLocalSpeakers`，可显示音量。

### 切换麦克风
```cpp
virtual StatusCode switchMic(std::string name) = 0;
```

### 开始与停止推流
```cpp
virtual StatusCode requestPushMic(Callback back = NULL) = 0;
virtual StatusCode unPushMic() = 0;
```

会议不允许自行开麦时，`requestPushMic` 的回调返回 `MeetingStatusReject`。

### 回应主持人的开麦请求
```cpp
virtual StatusCode confirmPushMic(bool approve, std::string uid, Callback function = NULL) = 0;
```

收到 `onAdminRequestOpenMic` 后调用。`uid` 传回调里的主持人 UID，`approve` 为 `true` 时同意并开始推流，为 `false` 时拒绝。

### AI 降噪
```cpp
virtual StatusCode enableAiDenoise(std::string modelPath = "", int level = 50) = 0;
virtual StatusCode setAiDenoiseLevel(int level) = 0;
virtual StatusCode resumeAiDenoise() = 0;
virtual StatusCode disableAiDenoise() = 0;
```

| 参数 | 说明 |
| --- | --- |
| modelPath | 模型文件路径，空串使用 `srtc.dll` 同目录的 `dpdfnet2_48khz_hr.akm` |
| level | 降噪强度 0～100，默认 50 |

自 `1.0.0-alpha.10` 起提供，最低 Windows 10，依赖 `audiokit.dll`。入会前后都能设置，切换麦克风、重连后继续生效。

+ 加载模型约需 1 秒，不要在界面线程调用；开启后本端声音增加约 80ms 延迟
+ 返回 `NotSupport`：缺少 `audiokit.dll`，或 CPU 性能不足；返回 `InvalidArgs`：模型读取失败
+ CPU 跟不上时 SDK 会自动暂停降噪并回调 `onAiDenoiseOverload`，用 `resumeAiDenoise` 恢复

### 变声
```cpp
virtual StatusCode enableVoiceChanger(bool enabled) = 0;
virtual bool isVoiceChangerEnabled() = 0;
virtual StatusCode setVoiceChangerPreset(VoiceChangerPreset preset) = 0;
virtual StatusCode setVoiceChangerParams(float pitch, float formant) = 0;
virtual StatusCode getVoiceChangerParams(float* pitch, float* formant) = 0;
virtual StatusCode setVoiceChangerRandomParams(float* pitch, float* formant) = 0;
virtual float getVoiceChangerLatencyMs() = 0;
virtual StatusCode setVoiceChangerLicense(const char* license) = 0;
virtual int getVoiceChangerLicenseStatus() = 0;
```

| 参数 | 说明 |
| --- | --- |
| preset | 预设，见 [VoiceChangerPreset](/zh/meeting/windows/api-reference/smeeting-types#voicechangerpreset) |
| pitch | 音高，单位半音，-12～12，负数更低沉 |
| formant | 共振峰倍率，0.75～1.35，小于 1 更低沉 |
| license | 授权码，传 `nullptr` 或空串清除 |

自 `1.0.0-alpha.10` 起提供，最低 Windows 10，依赖 `akvoice.dll`。其他成员、云端录制、语音转写拿到的都是变声后的声音。与 AI 降噪同时开启时，先降噪、再变声。

+ 参数随时可调，超出范围按边界处理。`setVoiceChangerRandomParams` 随机一组参数并立即生效，两个指针返回选中的值
+ `getVoiceChangerLatencyMs` 返回变声增加的延迟（毫秒），开始处理声音之前返回 0

变声可能需要购买授权，请联系 SeaStart。没有有效授权时照常变声，但会叠加提示音：第 2 秒起，每 30 秒一声。授权状态见 [VoiceLicenseStatus](/zh/meeting/windows/api-reference/smeeting-types#voicelicensestatus)。

<Warning>
变声出错时麦克风会静音，不会发出原声。缺少 `akvoice.dll` 时 `enableVoiceChanger(true)` 返回 `NotSupport`，麦克风同样静音；要恢复原声，调用 `enableVoiceChanger(false)`。
</Warning>

---

## IMEETLocalCamera 接口

继承自 `IMEETVideo`。

### 打开与关闭摄像头
```cpp
virtual StatusCode openCamera(std::string name = "", int w = 0, int h = 0) = 0;
virtual StatusCode closeCamera() = 0;
```

`name` 为摄像头名称，空串使用默认设备；`w`、`h` 为采集分辨率，传 0 自动选择。

### 切换摄像头
```cpp
virtual StatusCode switchCamera(std::string name, int w = 0, int h = 0) = 0;
```

### 开始与停止推流
```cpp
virtual StatusCode requestPushCamera(Callback back = NULL) = 0;
virtual StatusCode unPushCamera() = 0;
```

会议不允许自行开摄像头时，`requestPushCamera` 的回调返回 `MeetingStatusReject`。

### 回应主持人的开摄像头请求
```cpp
virtual StatusCode confirmPushCamera(bool approve, std::string uid, Callback function = nullptr) = 0;
```

收到 `onAdminRequestOpenCamera` 后调用。`uid` 传回调里的主持人 UID，`approve` 为 `true` 时同意并开始推流，为 `false` 时拒绝。

### 虚拟背景
```cpp
virtual StatusCode enableVirtualBackground(bool enabled, int level = 5, std::string modelPath = "") = 0;
virtual bool isVirtualBackgroundEnabled() = 0;
virtual StatusCode setVirtualBackgroundBlur(int level) = 0;
virtual StatusCode setVirtualBackgroundImage(std::string imagePath) = 0;
virtual void uninstallVirtualBackground() = 0;
```

| 参数 | 说明 |
| --- | --- |
| level | 虚化强度 1～10，默认 5 |
| modelPath | 模型文件 `selfie_segmenter_fixed.onnx` 的路径，空串使用可执行文件同目录下的 |
| imagePath | 背景图路径，支持 jpg / png |

自 `1.0.0-alpha.10` 起提供，x86 和 x64 都支持。预览和其他成员看到的是同一份处理后的画面，入会前也能用。

+ `enableVirtualBackground(true)` 开启背景虚化，`setVirtualBackgroundImage` 换成背景图。两者互斥，后调用的生效
+ `setVirtualBackgroundImage` 会自动开启虚拟背景。只用背景图时，模型文件要放在可执行文件同目录
+ `enableVirtualBackground(false)` 恢复原始画面，`uninstallVirtualBackground` 释放模型，同时关闭人像打码
+ 摄像头已打开时首次开启，画面可能闪一下
+ 返回 `NotSupport`：缺少依赖文件或模型文件，见[集成](/zh/meeting/windows/integration)

### 人像打码
```cpp
virtual StatusCode setVirtualBackgroundAnonymize(bool enabled,
    VirtualBackgroundAnonymizeStyle style = VirtualBackgroundAnonymizeStyle::Mosaic, int level = 5,
    VirtualBackgroundAnonymizeTarget target = VirtualBackgroundAnonymizeTarget::Person,
    std::string modelPath = "") = 0;
virtual bool isVirtualBackgroundAnonymizeEnabled() = 0;
```

| 参数 | 说明 |
| --- | --- |
| enabled | true 开启，false 关闭并恢复原来的背景效果 |
| style | 马赛克或高斯模糊，见 [VirtualBackgroundAnonymizeStyle](/zh/meeting/windows/api-reference/smeeting-types#virtualbackgroundanonymizestyle) |
| level | 强度 1～10，默认 5。低于 3 时可能辨认出本人 |
| target | 只打码人像或整个画面，见 [VirtualBackgroundAnonymizeTarget](/zh/meeting/windows/api-reference/smeeting-types#virtualbackgroundanonymizetarget) |
| modelPath | 同虚拟背景 |

自 `1.0.0-alpha.10` 起提供。打码不受虚拟背景开关影响，开启期间覆盖虚化和背景图。开启后如果处理失败，会送出上一帧打码画面或灰色画面，不会送出原始画面。

<Warning>
返回值不是 `OK` 时打码没有生效，画面是原始画面，**不要推流**。不能露出本人的场景，请在打开摄像头之前开启打码并检查返回值。
</Warning>

### 虚拟背景与打码的授权
```cpp
virtual StatusCode setVirtualBackgroundLicense(const char* license) = 0;
virtual int getVirtualBackgroundLicenseStatus(const char* feature) = 0;
```

虚拟背景和人像打码可能需要购买授权，请联系 SeaStart 获取授权码。没有有效授权时画面右下角有「SeaStart 未授权」水印，效果本身不受影响。

`feature` 传 `"vb"`（虚拟背景）或 `"anon"`（人像打码），返回值见 [VirtualBackgroundLicenseStatus](/zh/meeting/windows/api-reference/smeeting-types#virtualbackgroundlicensestatus)。

---

## IMEETLocalScreen 接口

继承自 `IMEETVideo`，但屏幕共享没有本地预览，`addPlayView` 返回 `MeetingCapabilityUnsupported`。

以下接口的 `tp` 和 `data` 含义相同：

| 参数 | 说明 |
| --- | --- |
| tp | 传 `1`，显示器和窗口共享都用 1 |
| data | 显示器传 `"x,y,width,height"`，如 `"0,0,1920,1080"`；窗口传 `"hwnd:句柄"`，如 `"hwnd:123321"` |

### 打开与停止屏幕采集
```cpp
virtual StatusCode openScreen(int tp, std::string data) = 0;
virtual StatusCode stopShare() = 0;
```

### 开始与停止推流
```cpp
virtual StatusCode requestPushScreen(int tp, std::string data, Callback back = NULL) = 0;
virtual StatusCode unPushScreen() = 0;
```

<Warning>
`stopShare` 只停止本地采集，不会通知其他成员。会中结束共享时，先调用 `unPushScreen()`，再调用 `stopShare()`。
</Warning>

### 回应共享请求
```cpp
virtual StatusCode confirmPushScreen(int tp, std::string data, std::string uid, Callback back = NULL) = 0;
```

同意主持人的共享请求并开始推流，`uid` 为发起请求的主持人 UID。

### 添加屏幕音频
```cpp
virtual StatusCode addScreenAudio(bool) = 0;
```

### 更新流输出
```cpp
virtual StatusCode updateStreamOutput(int w, int h) = 0;
```

---

## IMEETRemoteVideo 接口

继承自 `IMEETVideo`。

### 加载远端视频
```cpp
virtual StatusCode loadRemoteVideo() = 0;
```

### 卸载远端视频
```cpp
virtual StatusCode unLoadRemoteVideo() = 0;
```

---

## IMEETRemoteAudio 接口

### 打开扬声器
```cpp
virtual StatusCode openSpeaker() = 0;
```

### 关闭扬声器
```cpp
virtual StatusCode closeSpeaker() = 0;
```

### 切换扬声器
```cpp
virtual StatusCode switchSpeaker(std::string name) = 0;
```

---

## IMEETRecord 接口

### 设置录制文件名
```cpp
virtual StatusCode setRecordFileName(std::string filepath) = 0;
```

### 设置水印
```cpp
virtual StatusCode setWaterMask(std::string mask) = 0;
```

### 开始录制
```cpp
virtual StatusCode startRecord() = 0;
```

### 设置录制窗口
```cpp
virtual StatusCode setRecordHwnd(void*, int, int, int, int) = 0;
```

### 设置录制布局成员视图
```cpp
virtual StatusCode setRecordLayoutMemberView(std::string json) = 0;
```

### 暂停录制
```cpp
virtual StatusCode pauseRecord() = 0;
```

### 停止录制
```cpp
virtual StatusCode stopRecord() = 0;
```

---

## IMEETVideo 接口

### 添加播放视图
```cpp
virtual StatusCode addPlayView(IRTCView* v) = 0;
```

### 移除播放视图
```cpp
virtual StatusCode removePlayView(IRTCView* v) = 0;
```

### 移除所有播放视图
```cpp
virtual StatusCode removeAllPlayView() = 0;
```
