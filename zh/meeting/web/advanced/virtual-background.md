---
title: "虚拟背景与人像打码"
description: "在 Web 会议里给摄像头开启虚拟背景（背景虚化 / 背景替换）或人像打码：安装 @seastart/srtc-plugin-visionkit，用 setVideoProcessor 交给会议层，开摄像头自动挂载、关摄像头自动卸载；以及打码场景下确认生效后再发布的安全开摄像头写法"
---

### 概述

会议层通过 `setVideoProcessor` 设置摄像头视频处理器，自 `0.4.1` 起提供。最常见的用法是挂 SRTC 的视觉插件 `@seastart/srtc-plugin-visionkit` 提供的虚拟背景与人像打码：人像分割后做背景虚化、背景替换，或给人像打马赛克，与 Android、iOS 端使用同一份算法和模型。

插件的安装、静态资源托管、选项与运行时方法见 SRTC 文档 [虚拟背景与人像打码插件](/zh/rtc/web/advanced/virtual-background)，本页只讲会议层怎么接。仅 Web 端提供，小程序不支持。

<Warning>
虚拟背景和人像打码是收费功能，需要授权码，通过插件的 `license` 选项传入。未授权时功能照常工作，画面右下角有「SeaStart 未授权」水印，见 [功能授权](/zh/rtc/feature-license)。
</Warning>

---

### 安装

```bash
npm install @seastart/smeeting-web-sdk@latest @seastart/srtc-web-sdk@latest @seastart/srtc-plugin-visionkit@latest --save
```

插件 `0.2.0` 要求 SRTC Web `0.7.11` 及以上，已有工程升级时请确认 lock 文件里的 `@seastart/srtc-web-sdk` 已更新。

插件运行时要加载人像分割模型和推理运行时文件，需先按 [托管静态资源](/zh/rtc/web/advanced/virtual-background#托管静态资源) 把它们放到你的站点上。

---

### 使用

```typescript
import { SMeeting } from "@seastart/smeeting-web-sdk";
import { VisionKitProcessor } from "@seastart/srtc-plugin-visionkit";

const vk = new VisionKitProcessor({
  model: "/visionkit/selfie_segmenter_fixed.onnx",                  // 上一步托管的模型
  ort: { wasmPaths: new URL("/visionkit/ort/", location.href).href }, // 必须是绝对地址
  background: { type: "blur", level: 5 },
  license: "SKL1.xxxx",
});

// 入会前后都可以调用；摄像头已开时立即生效
await meeting.setVideoProcessor(vk);

// 之后每次开摄像头都会自动挂上虚拟背景，不需要再处理
await meeting.requestOpenCamera(container);
```

运行时切换效果，直接调插件，不需要重新设置：

```typescript
await vk.setBackground({ type: "image", source: "/bg.jpg" }); // 背景替换
await vk.setBackground({ type: "blur", level: 8 });           // 背景虚化，level 1~10
await vk.setBackground({ type: "anonymize" });                // 人像打码
```

关闭虚拟背景：

```typescript
await meeting.setVideoProcessor(undefined);
```

---

### 确认打码生效后再发布

打码的样式、强度与「未识别出人像时打整个画面」等规则见 SRTC 文档 [人像打码](/zh/rtc/web/advanced/virtual-background#人像打码)。

直接开摄像头时，处理器挂载失败**不影响开摄像头**：画面会以**原始画面**发布，SDK 只在控制台记录警告。不能露出本人的场景，请每次都按「只预览 → 挂打码 → 发布」的顺序开摄像头：

```typescript
async function openCameraWithAnonymize(container: HTMLElement, deviceId?: string) {
  // 1. 只采集和本地预览，不发布
  await meeting.requestOpenCamera(container, deviceId, undefined, false, undefined, false);
  try {
    // 2. 摄像头已开时，挂载失败会直接抛错（vk 的 background 已设为 anonymize）
    await meeting.setVideoProcessor(vk);
  } catch (e) {
    await meeting.closeCamera();   // 没挂上，不要发布
    throw e;
  }
  // 3. 发布同一条轨道，不会重新采集
  await meeting.requestOpenCamera(container);
}
```

<Warning>
切换摄像头时 SDK 在后台重建处理器，重建完成前或重建失败时发出的是原始画面。打码场景不要直接调 `switchCamera`，改为先 `closeCamera()`，再用上面的函数打开新设备。
</Warning>

---

### 会议层的行为

+ **SDK 记住设置**：会议里的摄像头轨每次打开都会新建，所以由 SDK 保存处理器，每次开摄像头在采集之后、预览和发布之前自动挂上，关摄像头和离会时卸下。离会后设置仍保留，下次入会开摄像头继续生效。
+ **同一个实例可以反复使用**：关摄像头时处理器会被释放、下次开摄像头重新初始化，运行中调过的参数（如换背景）由处理器自己保留，不需要业务每次新建。切换摄像头时自动用新画面重建。
+ **开摄像头时挂载失败不影响开摄像头**（例如模型加载失败），摄像头照常以原始画面打开，SDK 只在控制台记录警告；摄像头已开着时调用 `setVideoProcessor`，失败会直接抛错，需要确认挂载结果时可以这样调用。人像打码请按 [上一节](#确认打码生效后再发布) 的顺序开摄像头。
+ **只作用于摄像头**（`requestOpenCamera` 打开的画面），不影响高拍仪与屏幕共享。
+ 传数组时按顺序串联多个处理器，规则见 SRTC 文档 [音视频处理器](/zh/rtc/web/advanced/audio-processor#多处理器串联)。
+ 会议 SDK `0.4.1` 即可使用插件 `0.2.0`，不需要等新版，只需把 SRTC Web 更新到 `0.7.11` 及以上。
