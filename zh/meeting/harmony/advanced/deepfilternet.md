---
title: "AI 降噪（DeepFilterNet）"
description: "SMeeting HarmonyOS 会议里开启 AI 降噪：引入 SRTC 可选插件 srtc_deepfilternet、挂到 meeting.audioCaptureProcessor、开关与强度、设备不支持与算力不足时的处理"
---

### 概述

AI 降噪是 SRTC 的**可选插件** `srtc_deepfilternet`（SRTC 1.8.0 起；1.9.0 起模型换成 DPDFNet，与各端同一份模型和参数）。会议层只提供同名透传 [`meeting.audioCaptureProcessor`](/zh/meeting/harmony/api-reference/SMeetingEngine)（SMeeting 1.15.0 起），不依赖插件本身。插件的完整接口、采样率说明与诊断见 SRTC 的 [AI 降噪](/zh/rtc/harmony/advanced/deepfilternet)。

---

### 引入

在会议 SDK 的三个 HAR（见[集成方式](/zh/meeting/harmony/integration)）之外，再引入 `srtc-deepfilternet-harmony-1.11.0.har`（放进 `libs/` 改名为 `srtc_deepfilternet-1.11.0.har`，在模块级 `oh-package.json5` 声明 `"srtc_deepfilternet": "file:./libs/srtc_deepfilternet-1.11.0.har"`）。

---

### 使用

推荐**入会前、开麦前**挂上：插件会让 SDK 在开麦时关掉 WebRTC 自带降噪，已经在采集的麦克风要关了再开才按新设置生效。

```typescript
import { DeepFilterNetProcessor } from 'srtc_deepfilternet';

let denoiser: DeepFilterNetProcessor | undefined = undefined;

async function attachDenoise(): Promise<void> {
  if (!DeepFilterNetProcessor.isSupported) {
    return;                                   // 纯小核设备，隐藏降噪开关
  }
  if (denoiser === undefined) {
    denoiser = await DeepFilterNetProcessor.create(context, 50);   // 模型后台加载，期间音频原样通过
    denoiser.onOverload = () => {
      console.warn('设备算力不足，本次会议降噪已自动暂停');
    };
  }
  denoiser.setEnabled(true);                  // 清掉上次的过载暂停
  meeting.audioCaptureProcessor = denoiser;
}

await attachDenoise();
await meeting.enterRoom(req);
```

关闭：`meeting.audioCaptureProcessor = undefined`（或 `denoiser.setEnabled(false)` 临时旁路）。处理器是进程级的，挂一次跨会议有效，不需要每次入会重建。

<Note>
鸿蒙的采集采样率由系统决定（常见 16kHz），插件内部会重采样到 48kHz 再降噪，不需要业务处理。降噪在 native 实时音频线程执行，不占用 JS 线程。
</Note>

---

### 相关阅读

+ [变声](/zh/meeting/harmony/advanced/voice-changer)（与降噪同时使用时要串联）
+ [SRTC AI 降噪](/zh/rtc/harmony/advanced/deepfilternet)
+ [虚拟背景与人像打码](/zh/meeting/harmony/advanced/virtual-background)
