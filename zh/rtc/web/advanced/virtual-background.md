---
title: "虚拟背景插件"
description: "使用 @seastart/srtc-plugin-visionkit 给摄像头开启虚拟背景（背景虚化 / 背景替换）：安装、托管模型与 onnxruntime 静态资源、setProcessor 挂载与运行时切换效果、低端机参数，以及试用版的使用限制"
---

### 概述

`@seastart/srtc-plugin-visionkit` 是 SRTC 的视觉插件，当前提供**虚拟背景**：对摄像头画面做人像分割（onnxruntime-web 推理），再用 WebGL2 合成背景虚化或背景替换。它实现了 SDK 的 `VideoTrackProcessor` 接口，挂到摄像头轨道上即生效，与 Android、iOS 端使用同一份算法和模型。

SDK 本体不依赖本插件，不用虚拟背景的业务不会多打包任何东西。要求 `@seastart/srtc-web-sdk` `0.7.10` 及以上。

<Warning>
当前插件依赖的 `@seastart/visionkit-web` 为**试用版**：只在 `localhost` / `127.0.0.1` 下可以初始化，输出画面带「SeaStart 试用版」水印，**2027-01-30 到期**。用于正式域名、去除水印需要正式授权，请联系 SeaStart。
</Warning>

---

### 安装

```bash
npm i @seastart/srtc-web-sdk @seastart/srtc-plugin-visionkit
```

算法包 `@seastart/visionkit-web` 与推理运行时 `onnxruntime-web` 会作为依赖自动安装。

---

### 托管静态资源

插件运行时要加载两类静态资源，需拷到你的站点上：

| 资源 | 来源 | 说明 |
| --- | --- | --- |
| `selfie_segmenter_fixed.onnx` | `node_modules/@seastart/visionkit-web/dist/` | 人像分割模型，通过选项 `model` 传它的 URL |
| `*.wasm` / `*.mjs` | `node_modules/onnxruntime-web/dist/` | 推理运行时，通过选项 `ort.wasmPaths` 指向其所在目录 |

```bash
mkdir -p public/visionkit/ort
cp node_modules/@seastart/visionkit-web/dist/selfie_segmenter_fixed.onnx public/visionkit/
cp node_modules/onnxruntime-web/dist/*.wasm node_modules/onnxruntime-web/dist/*.mjs public/visionkit/ort/
```

<Warning>
`ort.wasmPaths` 必须传**按页面解析的绝对地址**，如 `new URL("/visionkit/ort/", location.href).href`。传相对路径会按 SDK 打包后的脚本地址解析，必然 404。
</Warning>

Chromium 100 以下的老内核（如统信 UOS 部分版本自带的浏览器）需要额外部署旧版运行时，可用 `VisionKitProcessor.isLegacyEngineNeeded()` 判断，部署方式见 `@seastart/visionkit-web` 包内的 README。

---

### 使用

```typescript
import { SRTC } from "@seastart/srtc-web-sdk";
import { VisionKitProcessor } from "@seastart/srtc-plugin-visionkit";

const srtc = new SRTC();

// 1. 创建并采集摄像头
const camera = srtc.createLocalCameraTrack();
await camera.startCapture();

// 2. 创建处理器（只建一个即可，之后重新采集、切换摄像头都由 SDK 自动重建）
const vk = new VisionKitProcessor({
  model: "/visionkit/selfie_segmenter_fixed.onnx",
  ort: { wasmPaths: new URL("/visionkit/ort/", location.href).href },
  background: { type: "blur", level: 5 },
});

// 3. 挂到摄像头轨道：首次挂载会加载模型，约 1 秒
await camera.setProcessor(vk);
camera.addPlayView(previewEl);          // 预览与推流都是处理后的画面

// 4. 发布
await srtc.publishLocalTrack(camera);
```

运行时切换效果，不需要重新挂载：

```typescript
await vk.setBackground({ type: "image", source: "/bg.jpg" }); // 背景替换
await vk.setBackground({ type: "blur", level: 8 });           // 背景虚化，level 1~10
await vk.setBackground({ type: "none" });                     // 直通（不处理）
```

关闭虚拟背景，还原摄像头原始画面（已发布时对端无感切换）：

```typescript
await camera.removeProcessor();
```

---

### 生命周期

+ **跟着采集走**：停止采集（含离开频道时自动停止）、切换摄像头时，SDK 会释放处理器内部的推理引擎，但保持挂载；下次 `startCapture` 再用新画面重新初始化。摄像头关着时不占算力，也不需要重新调用 `setProcessor`。需 `@seastart/srtc-web-sdk` `0.7.10` 及以上。
+ **配置会保留**：运行中调过的参数（`setBackground` 等）保存在处理器上，引擎重建后自动恢复，同一个实例可以反复使用。
+ 已发布的轨道也可以挂载或卸载，SDK 免重协商地切换，对端无感知。

---

### 选项

| 选项 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `model` | `string \| ArrayBuffer` | 必填 | 人像分割模型的 URL 或字节 |
| `ort.wasmPaths` | `string` | — | 推理运行时所在目录，须为绝对地址 |
| `background` | `BackgroundConfig` | `{ type: "none" }` | 初始效果：`none` / `blur`（`level` 1~10）/ `image`（`source`） |
| `outputFrameRate` | `number` | `30` | 输出帧率上限，低端机建议 `15` |
| `inferenceIntervalMs` | `number` | `0` | 两次推理之间的最小间隔（毫秒），低端机可设 `66` |
| `maskSync` | `boolean` | `false` | 蒙版对齐：消除运动拖影，代价是帧率降到蒙版帧率 |
| `onEvent` | `(code, message) => void` | — | 兼容性事件（运行时降级、自愈等），建议接入业务日志 |

---

### 运行时方法

| 方法 / 属性 | 说明 |
| --- | --- |
| `setBackground(bg)` | 切换效果，返回 `Promise` |
| `setOutputFrameRate(fps)` | 输出帧率上限 |
| `setInferenceIntervalMs(ms)` | 两次推理之间的最小间隔 |
| `setMaskSync(on)` | 蒙版对齐 |
| `setMaskEdge(lo, hi)` | 蒙版边缘阈值（0~1）：调低更保人像，调高边缘更干净 |
| `setTemporalAlpha(alpha)` | 时域平滑系数（0~1），越大越稳但拖影越重 |
| `setMaskRefine(opt)` | 蒙版后处理参数（去噪、填洞、羽化） |
| `stats` | 推理耗时、渲染帧率等运行统计；未采集时为 `undefined` |
| `engineInfo` | 实际生效的引擎信息（是否旧版运行时、推理线程数等）；未采集时为 `undefined` |
| `VisionKitProcessor.isLegacyEngineNeeded()` | 静态方法，当前浏览器内核是否需要旧版运行时 |

---

### 注意事项

- 仅支持视频轨道，通常挂在摄像头轨道上；也可以挂到屏幕共享或自定义视频轨道。
- 需在 HTTPS（或 localhost）环境运行，浏览器需支持 WebGL2。
- 低端设备先用默认参数实测，帧率不够再调低 `outputFrameRate`、调大 `inferenceIntervalMs`。
- 可与其他视频处理器串联，详见[音视频处理器](/zh/rtc/web/advanced/audio-processor#多处理器串联)。
- 在会议层（SMeeting Web SDK）中使用时不用直接操作摄像头轨道，见 SMeeting 的[虚拟背景](/zh/meeting/web/advanced/virtual-background)。
