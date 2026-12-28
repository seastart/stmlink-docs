---
title: "IRTCLocalMicTrack"
description: "本地麦克风推流对象：更新采集参数、开始与停止采集"
---

## 函数说明
本地音频流推流对象，用 [IRTCEngine::getLocalMicTrack](./IRTCEngine.md#获取麦克风轨道对象) 获取。
加入频道前即可打开。退出频道不会自动停止采集。



## 继承关系
[IRTCTrack](./IRTCTrack.md) -> [IRTCLocalAudioTrack](./IRTCLocalAudioTrack.md) ->IRTCLocalMicTrack







## 函数方法
### 更新采集参数
```cpp
virtual StatusCode updateOptions(RTCMicCaptureOptions* cap) = 0;
```

**参数**

| cap | 音频轨道采集对象[查看](../types.md#音频轨道采集信息（RTCMicCaptureOptions）) |
| --- | --- |


注意：

1，更新后，推荐更新推流信息否则会使用之前的推流参数

2，已经打开采集后，无需调用再次打开



### 开始采集
```cpp
virtual StatusCode startCapture(RTCMicCaptureOptions* cap = nullptr) = 0;
```

**参数**

| cap | 音频轨道采集对象[查看](../types.md#音频轨道采集信息（RTCMicCaptureOptions）) |
| --- | --- |




### 停止采集
```cpp
virtual StatusCode stopCapture() = 0;
```




## AI 降噪

用 DPDFNet 模型去除环境噪声（0.2.1-alpha.16 起）。对整个进程的麦克风生效，最低 Windows 10。
依赖发布包里的 `audiokit.dll` 和 `dpdfnet2_48khz_hr.akm`。

### 开启 AI 降噪
```cpp
virtual StatusCode enableAiDenoise(const char* modelPath, int level) = 0;
```

**参数**

| modelPath | 模型文件路径（UTF-8）。传 nullptr 使用 `srtc.dll` 同目录的 `dpdfnet2_48khz_hr.akm` |
| --- | --- |
| level | 降噪强度 0 ~ 100，建议 50 |


注：加载模型约需 1 秒，不要在界面线程调用。开启后本端声音增加约 80ms 延迟。

+ 返回 `NotSupport`：缺少 `audiokit.dll`、位数不匹配，或 CPU 性能不足
+ 返回 `InvalidArgs`：强度越界，或模型读取失败




### 调整降噪强度
```cpp
virtual StatusCode setAiDenoiseLevel(int level) = 0;
```

**参数**

| level | 降噪强度 0 ~ 100 |
| --- | --- |


注：立即生效。未开启时返回 `InvalidOperation`。




### 恢复 AI 降噪
```cpp
virtual StatusCode resumeAiDenoise() = 0;
```

注：CPU 过载时 SDK 会自动暂停降噪，并回调 [onAiDenoiseOverload](./IRTCEngineEvent.md#ai-降噪过载回调)。
调用本接口恢复。未开启时返回 `InvalidOperation`。




### 关闭 AI 降噪
```cpp
virtual void disableAiDenoise() = 0;
```




## 变声

实时改变说话人的声音，对端、云端录制和语音转写拿到的都是变声后的声音。
对整个进程的麦克风生效，最低 Windows 10，依赖发布包里的 `akvoice.dll`。

变声可能需要购买授权，请联系 SeaStart。

<Warning>
变声出错时麦克风会静音，不会送出原声。要恢复原声，调用 `enableVoiceChanger(false)`。
</Warning>

### 开关变声
```cpp
virtual StatusCode enableVoiceChanger(bool enabled) = 0;
virtual bool isVoiceChangerEnabled() = 0;
```

**参数**

| enabled | true 开启，false 关闭并恢复原声 |
| --- | --- |


注：缺少 `akvoice.dll` 时返回 `NotSupport`，此时开关仍为开启、麦克风静音。补齐文件后再次传 true 重试。




### 设置变声参数
```cpp
virtual StatusCode setVoiceChangerParams(float pitch, float formant) = 0;
virtual StatusCode getVoiceChangerParams(float* pitch, float* formant) = 0;
```

**参数**

| pitch | 音高，单位半音，-12 ~ 12 |
| --- | --- |
| formant | 共振峰倍率，0.75 ~ 1.35 |


注：超出范围的值按边界处理。




### 使用变声预设
```cpp
virtual StatusCode setVoiceChangerPreset(VoiceChangerPreset preset) = 0;
```

**参数**

| preset | 预设，默认 `Deep`，[VoiceChangerPreset](../enums.md#变声预设-voicechangerpreset) |
| --- | --- |




### 随机变声参数
```cpp
virtual StatusCode setVoiceChangerRandomParams(float* pitch, float* formant) = 0;
```

**参数**

| pitch | 出参，本次随机到的音高 |
| --- | --- |
| formant | 出参，本次随机到的共振峰倍率 |


注：音高在 ±3 ~ 5 半音内随机，共振峰同方向变化 10% ~ 15%。适合让每个人、每场会议的声音都不同。




### 获取变声延迟
```cpp
virtual float getVoiceChangerLatencyMs() = 0;
```

注：返回变声增加的延迟（毫秒），约 21。开始处理声音之前返回 0。




### 设置变声授权
```cpp
virtual StatusCode setVoiceChangerLicense(const char* license) = 0;
virtual int getVoiceChangerLicenseStatus() = 0;
```

**参数**

| license | 授权码，向 SeaStart 获取 |
| --- | --- |


注：没有有效授权时照常变声，但会叠加提示音（第 2 秒起，每 30 秒一声）。
授权状态取值见 [VoiceLicenseStatus](../enums.md#变声授权状态-voicelicensestatus)，`0` 为有效；开始处理声音之前返回 `1`。
