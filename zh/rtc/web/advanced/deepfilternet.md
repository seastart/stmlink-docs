---
title: "AI 降噪插件（DeepFilterNet）"
description: "使用 @seastart/srtc-plugin-deepfilternet 为麦克风轨道开启可调强度的 AI 降噪"
---

### 概述

`@seastart/srtc-plugin-deepfilternet` 是 Web 端的 AI 降噪插件（AudioWorklet + WebAssembly）。`0.2.0` 起模型换成 [DPDFNet](https://github.com/ceva-ip/DPDFNet)，人声更完整、噪声更干净；包名、类名和接口沿用 DeepFilterNet，不用改代码。它实现了 SDK 的 [`TrackProcessor`](/zh/rtc/web/advanced/audio-processor) 接口。相比 [RNNoise 插件](/zh/rtc/web/advanced/rnnoise)，它的降噪质量更高，并支持**运行时可调的降噪强度**与**旁路开关**；代价是计算量与资源体积更大。

---

### 安装

```bash
npm i @seastart/srtc-web-sdk @seastart/srtc-plugin-deepfilternet
```

---

### 托管静态资源

插件依赖两个静态资源（wasm + 模型，合计约 11MB），需自托管：

- `v3/audiokit_denoise.wasm`
- `v3/dpdfnet2_48khz_hr.akm`

<Warning>
`v3` 这层目录是固定相对路径，拷贝时**必须保留**，并用 `assetBasePath` 指向它的上一级目录。

**从 0.1.x 升级到 0.2.0 必须重新拷贝静态资源**：旧的 `v2/` 目录不再使用，只升级 npm 包会加载失败。
</Warning>

资源不随源码入库，安装后由包内脚本拉取，再拷到你的静态目录（保留 `v3/` 目录）：

```bash
# 拉取资源到包的 assets/（发布到 npm 的版本已内置，此步仅作兜底）
npm run fetch-assets --prefix node_modules/@seastart/srtc-plugin-deepfilternet

# 拷贝到你的静态目录
cp -r node_modules/@seastart/srtc-plugin-deepfilternet/assets/v3 public/deepfilternet/v3
```

> Vite 项目也可用 `vite-plugin-static-copy` 在构建时自动拷贝。

---

### 使用

```typescript
import { SRTC } from "@seastart/srtc-web-sdk";
import { DeepFilterNetProcessor } from "@seastart/srtc-plugin-deepfilternet";

const srtc = new SRTC();

// 1. 创建并采集麦克风
const mic = srtc.createLocalMicTrack();
await mic.startCapture({ deviceId });

// 2. 开启降噪（assetBasePath 指向上一步托管资源的目录）
const processor = new DeepFilterNetProcessor({
  assetBasePath: "/deepfilternet/",
  suppressionLevel: 50,
});
await mic.setProcessor(processor);

// 3. 发布
await srtc.publishLocalTrack(mic);
```

运行时调整降噪强度（无需重建音频流）或旁路：

```typescript
processor.setSuppressionLevel(80); // 0–100
processor.setEnabled(false);       // 旁路（输出原始音频）
processor.setEnabled(true);        // 恢复降噪
```

关闭降噪，还原原始麦克风轨道：

```typescript
await mic.removeProcessor();
```

---

### 选项

| 选项 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `suppressionLevel` | `number` | `50` | 降噪强度 0–100，值越大压制越强；可运行时调整 |
| `assetBasePath` | `string` | `"/"` | 自托管资源根目录（其下需有 `v3/`） |
| `cdnUrl` | `string` | — | 高级：直接覆盖资源根 URL，优先级高于 `assetBasePath` |

---

### 运行时方法

| 方法 | 说明 |
| --- | --- |
| `setSuppressionLevel(level: number)` | 调整降噪强度 0–100，无需重建音频流 |
| `setEnabled(enabled: boolean)` | 旁路（`false` 输出原始音频）/ 恢复降噪（`true`） |

---

### 与 RNNoise 插件的取舍

| | 本插件 | RNNoise 插件 |
| --- | --- | --- |
| 降噪效果 | 更高 | 强 |
| 可调强度 | 支持（运行时） | 不支持 |
| 额外开销 | 较高，资源约 11MB | 较低，wasm ~125KB |
| 延迟 | 约 60ms | 约 10ms |

> 对降噪质量要求高、设备性能允许的场景，使用本插件；对低端设备或更看重轻量与低延迟的场景，使用 [RNNoise 插件](/zh/rtc/web/advanced/rnnoise)。

---

### 注意事项

- 仅支持音频轨道。
- 挂载时 SDK 会自动关闭浏览器自带降噪（需要重新采集一次麦克风，声音会短暂中断），卸载后恢复，避免两道降噪叠加让人声发闷；回声消除、自动增益不受影响。详见[声明对浏览器 3A 的要求](/zh/rtc/web/advanced/audio-processor)。需 `@seastart/srtc-web-sdk` 0.7.3 及以上。
- 需在 HTTPS（或 localhost）环境运行；`AudioContext` 可能需用户手势后才能 `resume`。
- 采样率固定 48kHz。
- 浏览器需支持 WebAssembly SIMD：Chrome / Edge 91、Safari 16.4、Firefox 89 及以上。
- `.akm` 是普通二进制文件，服务器按 `application/octet-stream` 返回即可；`.wasm` 建议按 `application/wasm` 返回。
- 计算量高于 RNNoise，请在目标设备实测 CPU 占用与端到端延迟。
- 切换麦克风设备（`changeDeviceId`）或重新 `startCapture` 后，降噪会自动恢复，无需重新调用 `setProcessor`。
- 可与其他处理器串联，详见[音视频处理器](/zh/rtc/web/advanced/audio-processor#多处理器串联)。
- 许可：AI 降噪模型 DPDFNet 采用 Apache-2.0 许可，许可文本随插件一起提供。
