---
title: "虚拟背景与人像打码"
description: "SMeeting HarmonyOS 会议里使用虚拟背景（背景虚化、背景替换、人像打码）：引入 SRTC 可选插件 srtc_visionkit、挂到 meeting.defaultVideoProcessors、与开摄像头的先后顺序，以及 JS 线程性能注意事项"
---

### 概述

虚拟背景是 SRTC 的**可选插件** `srtc_visionkit`（SRTC 1.8.0 起），会议层不依赖、也不转发它的接口：业务自己引入插件，把 `SRTCVirtualBackground.shared` 挂到会议引擎的 [`defaultVideoProcessors`](/zh/meeting/harmony/api-reference/SMeetingEngine)（SMeeting 1.15.0 起）上，之后每次打开摄像头都会带上它。做法与 Swift 版会议 SDK 一致。

插件提供背景虚化、背景替换、人像打码三种效果，接口、参数、能力授权的完整说明见 SRTC 的[虚拟背景与人像打码](/zh/rtc/harmony/advanced/virtual-background)。

---

### 引入

在会议 SDK 的三个 HAR（见[集成方式](/zh/meeting/harmony/integration)）之外，再按 SRTC 文档引入 `srtc-visionkit-harmony-1.11.0.har` 与 `visionkit-harmony-0.2.0.har`，并在工程级 `oh-package.json5` 声明 `@seastart/visionkit`。

---

### 使用

```typescript
import { SMeetingEngine } from 'smeeting';
import { VideoProcessor } from 'srtc';
import { SRTCVirtualBackground } from 'srtc_visionkit';

const vb = SRTCVirtualBackground.shared;

// 1. 引擎创建后、开摄像头之前挂上（未开启时零开销直通，可以一直挂着）
const processors: VideoProcessor[] = [vb];
meeting.defaultVideoProcessors = processors;

// 2. 用户选择效果时装载并开启
await vb.install(context);   // 只需一次；重复装载抛 108027
vb.setBlur(5);               // 或 setBackgroundPixelMap(pm) / setAnonymize()
vb.setEnabled(true);

// 3. 关闭效果
vb.setEnabled(false);

// 4. 离开会议页时释放推理会话（效果配置保留）
vb.uninstall();
```

<Warning>
**先挂处理器，再开摄像头。** 处理管线在摄像头开启（`requestOpenCamera`）时决定接不接。推荐在创建会议引擎后就设置 `defaultVideoProcessors`，用 `setEnabled` 控制效果；如果摄像头已经开着才第一次挂上，要关掉摄像头再打开才生效。`install` 早晚都可以，装好即生效。
</Warning>

本地预览（`SRTCVideoView` / `SMeetingRemoteVideoView` 渲染的本端画面）与对端看到的都是处理后的画面。

---

### 性能

鸿蒙上视频处理器跑在 JS 线程（通常就是 UI 线程）：nova 12 Pro 实测开启虚化后每帧约 35ms，15fps 时 UI 线程约一半时间在处理视频，界面复杂的会议页可能出现卡顿。低端机建议调大 `vb.inferenceInterval`（2–3）并开 `vb.maskSync`，不用时及时 `setEnabled(false)`。

---

### 相关阅读

+ [SRTC 虚拟背景与人像打码](/zh/rtc/harmony/advanced/virtual-background)
+ [AI 降噪](/zh/meeting/harmony/advanced/deepfilternet)
+ [媒体控制](/zh/meeting/harmony/advanced/media-control)
