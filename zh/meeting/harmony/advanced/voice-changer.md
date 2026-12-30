---
title: "变声"
description: "在 HarmonyOS 会议里给麦克风实时变声、隐藏说话人原声：引入 SRTC 可选插件 srtc_voicechanger、赋给 meeting.audioCaptureProcessor、与 AI 降噪串联，以及挂载失败时不要开麦"
---

### 概述

会议层通过 [`meeting.audioCaptureProcessor`](/zh/meeting/harmony/api-reference/SMeetingEngine) 挂载麦克风处理器，变声用 SRTC 的可选插件 `srtc_voicechanger`，需 SMeeting `1.18.0`（SRTC `1.11.0`）及以上。插件的预设、参数、接口与出错处理见 SRTC 文档[变声](/zh/rtc/harmony/advanced/voice-changer)，本页只讲会议层怎么接。

变声可能需要购买授权，请联系 SeaStart。

---

### 引入

在会议 SDK 的三个 HAR（见[集成方式](/zh/meeting/harmony/integration)）之外，再引入 `srtc-voicechanger-harmony-1.11.0.har`（放进 `libs/` 改名为 `srtc_voicechanger-1.11.0.har`，在模块级 `oh-package.json5` 声明 `"srtc_voicechanger": "file:./libs/srtc_voicechanger-1.11.0.har"`）。

---

### 使用

```typescript
import { VoiceChangerProcessor, VoiceParams } from 'srtc_voicechanger';

const vc = new VoiceChangerProcessor(VoiceParams.deep, true, 'SKL1.xxxx');
meeting.audioCaptureProcessor = vc;          // 入会前后都可以设置

meeting.audioCaptureProcessor = undefined;   // 卸载，恢复原声
```

<Warning>
需要隐藏原声的业务，请在打开麦克风**之前**挂好变声。挂载失败时赋值会抛出 `SRTCError`，此时发出的是**原声**，要捕获这个错误、不要开麦。
</Warning>

---

### 与 AI 降噪一起用

同一时刻只能挂一个处理器，用 `srtc` 的 `AudioProcessorChain` 串联，先降噪、再变声：

```typescript
import { AudioProcessorChain } from 'srtc';

meeting.audioCaptureProcessor = new AudioProcessorChain([denoiser, vc]);
```

---

### 会议层的行为

+ **全局生效**：挂一次对之后的会议都有效，开关麦克风不需要重挂。
+ 变声出错时输出静音，不会退回原声。
+ 其他成员、云端录制、语音转写拿到的都是变声后的声音。
