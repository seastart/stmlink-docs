---
title: "虚拟背景"
description: "在 Web 会议里给摄像头开启虚拟背景（背景虚化 / 背景替换）：安装 @seastart/srtc-plugin-visionkit，用 setVideoProcessor 交给会议层，开摄像头自动挂载、关摄像头自动卸载；以及插件试用版的使用限制"
---

### 概述

会议层通过 `setVideoProcessor` 设置摄像头视频处理器，自 `0.4.1` 起提供。最常见的用法是挂 SRTC 的视觉插件 `@seastart/srtc-plugin-visionkit` 提供的虚拟背景：人像分割后做背景虚化或背景替换，与 Android、iOS 端使用同一份算法和模型。

插件的安装、静态资源托管、选项与运行时方法见 SRTC 文档 [虚拟背景插件](/zh/rtc/web/advanced/virtual-background)，本页只讲会议层怎么接。仅 Web 端提供，小程序不支持。

<Warning>
当前插件依赖的 `@seastart/visionkit-web` 为**试用版**：只在 `localhost` / `127.0.0.1` 下可以初始化，输出画面带「SeaStart 试用版」水印，**2027-01-30 到期**。用于正式域名、去除水印需要正式授权，请联系 SeaStart。
</Warning>

---

### 安装

```bash
npm install @seastart/smeeting-web-sdk@latest @seastart/srtc-plugin-visionkit --save
```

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
```

关闭虚拟背景：

```typescript
await meeting.setVideoProcessor(undefined);
```

---

### 会议层的行为

+ **SDK 记住设置**：会议里的摄像头轨每次打开都会新建，所以由 SDK 保存处理器，每次开摄像头在采集之后、预览和发布之前自动挂上（不会先露出一帧原始画面），关摄像头和离会时卸下。离会后设置仍保留，下次入会开摄像头继续生效。
+ **同一个实例可以反复使用**：关摄像头时处理器会被释放、下次开摄像头重新初始化，运行中调过的参数（如换背景）由处理器自己保留，不需要业务每次新建。切换摄像头时自动用新画面重建。
+ **开摄像头时挂载失败不影响开摄像头**（例如模型加载失败），摄像头照常以原始画面打开，SDK 只在控制台记录警告；摄像头已开着时调用 `setVideoProcessor`，失败会直接抛错，需要确认挂载结果时可以这样调用。
+ **只作用于摄像头**（`requestOpenCamera` 打开的画面），不影响高拍仪与屏幕共享。
+ 传数组时按顺序串联多个处理器，规则见 SRTC 文档 [音视频处理器](/zh/rtc/web/advanced/audio-processor#多处理器串联)。
+ 依赖 SRTC Web `0.7.10` 及以上，`0.4.1` 已经依赖该版本。
