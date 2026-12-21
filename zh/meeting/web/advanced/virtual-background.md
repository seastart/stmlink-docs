---
title: "虚拟背景与人像打码"
description: "在 Web 会议里给摄像头开启虚拟背景（背景虚化 / 背景替换）或人像打码：安装 @seastart/srtc-plugin-visionkit，用 setVideoProcessor 交给会议层，开摄像头自动挂载、关摄像头自动卸载；以及打码挂载失败、切换摄像头时 SDK 如何保证不露出原始画面"
---

### 概述

会议层通过 `setVideoProcessor` 设置摄像头视频处理器，自 `0.4.1` 起提供。最常见的用法是挂 SRTC 的视觉插件 `@seastart/srtc-plugin-visionkit` 提供的虚拟背景与人像打码：人像分割后做背景虚化、背景替换，或给人像打马赛克，与 Android、iOS 端使用同一份算法和模型。

插件的安装、静态资源托管、选项与运行时方法见 SRTC 文档 [虚拟背景与人像打码插件](/zh/rtc/web/advanced/virtual-background)，本页只讲会议层怎么接。仅 Web 端提供，小程序不支持。

<Warning>
虚拟背景和人像打码可能需要购买授权，请联系 SeaStart。授权码通过插件的 `license` 选项传入。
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

### 打码失败时不会露出原始画面

打码的样式、强度与「未识别出人像时打整个画面」等规则见 SRTC 文档 [人像打码](/zh/rtc/web/advanced/virtual-background#人像打码)。

会议 SDK `0.5.0` 起，设置了视频处理器就必须挂载成功才会发布：

+ **开摄像头时挂载失败**（例如模型加载失败）：`requestOpenCamera` 抛错，摄像头不打开。
+ **摄像头开着时设置、更换处理器**：挂载期间只发送黑帧，挂好后切到处理后的画面；失败则关闭摄像头并抛错（`0.6.2` 起）。
+ **切换摄像头、设备拔出后自动换默认设备时**：切换期间只发送黑帧，处理器在新设备上就绪后自动恢复打码画面，对端不会再看到摄像头关闭再打开（`0.6.2` 起）；重建失败则关闭摄像头（照常发摄像头关闭事件），再抛房间事件 `TRACK_PROCESSOR_ERROR`，data 的 `device_closed` 为 `true`，见 [事件参考](/zh/meeting/web/events)。

所以先设置处理器、再开摄像头即可，业务只需处理抛错：

```typescript
await meeting.setVideoProcessor(vk);            // vk 的 background 已设为 anonymize
try {
  await meeting.requestOpenCamera(container);
} catch (e) {
  // 打码没挂上，摄像头没有打开，提示用户重试
}
```

<Warning>
打码场景不要传 `fallbackToRaw`。

`0.6.1` 及更早版本：摄像头已经以原始画面开着时，第一次调用 `setVideoProcessor` 失败只会抛错，摄像头继续发布原始画面；`0.4.1` 挂载失败和切换摄像头时都会发出原始画面。打码场景请升级到 `0.6.2`。
</Warning>

---

### 会议层的行为

+ **SDK 记住设置**：会议里的摄像头轨每次打开都会新建，所以由 SDK 保存处理器，每次开摄像头在采集之后、预览和发布之前自动挂上，关摄像头和离会时卸下。离会后设置仍保留，下次入会开摄像头继续生效。
+ **同一个实例可以反复使用**：关摄像头时处理器会被释放、下次开摄像头重新初始化，运行中调过的参数（如换背景）由处理器自己保留，不需要业务每次新建。切换摄像头时自动用新画面重建。
+ **只做虚拟背景、不想因挂载失败开不了摄像头**：传 `setVideoProcessor(vk, { fallbackToRaw: true })`（`0.5.0` 起）。开摄像头时挂载失败照常以原始画面打开并在控制台记录警告；切换摄像头后重建失败则自动卸下处理器、改发原始画面，并抛房间事件 `TRACK_PROCESSOR_ERROR`（`fallback_to_raw` 为 `true`，`0.6.2` 起）。人像打码不要使用这个选项。
+ **只作用于摄像头**（`requestOpenCamera` 打开的画面），不影响高拍仪与屏幕共享。
+ 传数组时按顺序串联多个处理器，规则见 SRTC 文档 [音视频处理器](/zh/rtc/web/advanced/audio-processor#多处理器串联)。
+ 插件 `0.2.0` 需要 SRTC Web `0.7.11` 及以上，会议 SDK `0.5.0` 已依赖该版本。
