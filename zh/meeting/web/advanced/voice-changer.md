---
title: "变声"
description: "在 Web 会议里给麦克风实时变声、隐藏说话人原声：安装 @seastart/srtc-plugin-voicechanger，用 setAudioProcessor 交给会议层；以及先以 publish: false 采集、确认变声挂上后再发布的安全开麦写法"
---

### 概述

会议层通过 `setAudioProcessor` 设置麦克风处理器，变声用 SRTC 的插件 `@seastart/srtc-plugin-voicechanger`。插件的预设、参数、接口见 SRTC 文档 [变声插件](/zh/rtc/web/advanced/voice-changer)，本页只讲会议层怎么接。仅 Web 端提供，小程序不支持。

变声是收费功能，需要授权码，见 [功能授权](/zh/rtc/feature-license)。

---

### 安装

```bash
npm install @seastart/smeeting-web-sdk@latest @seastart/srtc-web-sdk@latest @seastart/srtc-plugin-voicechanger --save
```

插件要求 SRTC Web `0.7.11` 及以上，已有工程升级时请确认 lock 文件里的 `@seastart/srtc-web-sdk` 已更新。

---

### 使用

```typescript
import { VoiceChangerProcessor, VOICE_PRESETS } from "@seastart/srtc-plugin-voicechanger";

const vc = new VoiceChangerProcessor({ ...VOICE_PRESETS.deep, license: "SKL1.xxxx" });

// 入会前后都可以调用；之后每次开麦自动挂上，关麦和离会时卸下
await meeting.setAudioProcessor(vc);

vc.setParams(VOICE_PRESETS.bright);           // 运行时调整，直接调插件
await meeting.setAudioProcessor(undefined);   // 关闭变声，恢复原声
```

与降噪一起用时传数组，变声放最后：

```typescript
await meeting.setAudioProcessor([denoiser, vc]);
```

---

### 确认变声生效后再发布

直接开麦时，处理器挂载失败**不影响开麦**：麦克风会以**原声**发布，SDK 只在控制台记录警告。需要隐藏原声的业务，请每次都按「只采集 → 挂变声 → 发布」的顺序开麦：

```typescript
async function openMicWithVoiceChanger(deviceId?: string) {
  // 1. 只采集，不发布
  await meeting.requestOpenMic(deviceId, undefined, false, undefined, false);
  try {
    // 2. 麦克风已开时，挂载失败会直接抛错
    await meeting.setAudioProcessor(vc);
  } catch (e) {
    await meeting.closeMic();   // 没挂上，不要发布
    throw e;
  }
  // 3. 发布同一条轨道，不会重新采集
  await meeting.requestOpenMic();
}
```

切换麦克风时 SDK 在后台重建处理器，重建完成前或重建失败时发出的是原声。需要隐藏原声时不要直接调 `switchMic`，改为先 `closeMic()`，再用上面的函数打开新设备。

运行中变声出错时输出静音，不会退回原声。
