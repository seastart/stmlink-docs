---
title: "虚拟背景与人像打码插件"
description: "使用 @seastart/srtc-plugin-visionkit 给摄像头开启虚拟背景（背景虚化 / 背景替换）或人像打码：安装、托管模型与 onnxruntime 静态资源、setProcessor 挂载与切换效果、授权码、低端机参数，以及打码场景下保证不露出原始画面的发布顺序"
---

### 概述

`@seastart/srtc-plugin-visionkit` 是 SRTC 的视觉插件，提供**虚拟背景**和**人像打码**：对摄像头画面做人像分割（onnxruntime-web 推理），再用 WebGL2 合成背景虚化、背景替换或人像打码。它实现了 SDK 的 `VideoTrackProcessor` 接口，挂到摄像头轨道上即生效，与 Android、iOS 端使用同一份算法和模型。

SDK 本体不依赖本插件，不用这些功能的业务不会多打包任何东西。插件 `0.2.0` 要求 `@seastart/srtc-web-sdk` `0.7.11` 及以上。

<Warning>
虚拟背景和人像打码可能需要购买授权，请联系 SeaStart，设置方法见 [授权](#授权)。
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
  license: "SKL1.xxxx",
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
await vk.setBackground({ type: "anonymize" });                // 人像打码
await vk.setBackground({ type: "none" });                     // 直通（不处理）
```

关闭虚拟背景，还原摄像头原始画面（已发布时对端无感切换）：

```typescript
await camera.removeProcessor();
```

---

### 人像打码

给画面中的人打上马赛克或高斯模糊，背景保持清晰，用于匿名评审、保护出镜人身份等场景。自插件 `0.2.0` 起提供：

```typescript
await vk.setBackground({
  type: "anonymize",
  style: "mosaic",
  level: 5,
  target: "person",
});
```

| 字段 | 取值 | 默认 | 说明 |
| --- | --- | --- | --- |
| `style` | `"mosaic"` / `"blur"` | `"mosaic"` | 马赛克或高斯模糊 |
| `level` | 1 ~ 10 | `5` | 打码强度，越大色块越大、越模糊。低于 3 时仍可能辨认出本人 |
| `target` | `"person"` / `"frame"` | `"person"` | 只打人像（轮廓外扩一圈），或整个画面 |

预览、对端和录制看到的都是打码后的画面。为了不露出本人，打码模式下：

+ **还没识别出人像时打整个画面**：刚开启、或人像识别停顿约 1 秒以上时，自动改为整画面打码，恢复后再回到只打人像。
+ **挂载失败时也不会发出原始画面**（需 SDK `0.7.13` 及以上）：`setProcessor` 初始化期间发送黑帧；失败（模型加载失败、浏览器不支持 WebGL2 等）时抛错，处理器保持挂载、继续发送黑帧。此时不要发布，或停止采集；`removeProcessor()` 会回到原始画面。

```typescript
await camera.startCapture();
try {
  await camera.setProcessor(vk);            // vk 的 background 已设为 anonymize
  await srtc.publishLocalTrack(camera);     // 确认打码生效后再发布
} catch (e) {
  camera.stopCapture();                     // 失败：不发布，提示用户重试
  throw e;
}
```

+ **切换摄像头、设备拔出不会漏出原画**（需 SDK `0.7.13` 及以上）：挂着处理器时切换摄像头、切前后置、设备拔出后自动换回默认设备，SDK 用新画面重建处理器，期间发送黑帧，就绪后切到打码后的画面，已发布的轨道不需要先停止发布。重建失败保持黑帧，并抛频道事件 `TRACK_PROCESSOR_ERROR`（data 为 `{ track, error }`），业务可提示用户、关闭摄像头或重新 `setProcessor`：

```typescript
srtc.on(ChannelEventType.TRACK_PROCESSOR_ERROR, (evt) => {
  if (evt.data.track === camera) {
    // 轨道仍在发黑帧，不会露出原画；按业务决定关闭摄像头或重试
  }
});
await camera.changeDeviceId(deviceId);      // 已发布也可直接切换
```

<Warning>
SDK `0.7.12` 及更早版本：挂载失败时轨道是原始画面，切换摄像头、重新采集时重建完成前也是原始画面，打码场景须先停止发布再切换。打码场景请升级到 `0.7.13`。

`setBackground({ type: "none" })` 和 `removeProcessor()` 会回到原始画面，已发布时对端能立即看到。
</Warning>

---

### 接收端打码

打码也可以挂在**远端视频轨**上，由接收方在本机决定看到什么（v0.7.12 起，同一个插件不用改）。典型场景是远程评标：专家发原画，投标人这一端看到的是打码画面，监督人这一端看原画。推荐订阅前先挂上，第一帧起就是打码后的画面：

```typescript
const remote = channel.getRemoteTrack(expertUid, trackId);  // 订阅前即可取到
const vk = new VisionKitProcessor({
  model: "/visionkit/selfie_segmenter_fixed.onnx",
  ort: { wasmPaths: new URL("/visionkit/ort/", location.href).href },
  background: { type: "anonymize", style: "blur", target: "person", level: 5 },
  license: "SKL1.xxxx",
});
await remote.setProcessor(vk);                               // 订阅前调用只记下处理器，收到画面后自动初始化
await channel.subscribeRemoteVideoTrack(expertUid, trackId);
remote.addPlayView(el);                                      // 渲染、画中画、本地合成录制都是打码后的画面

await remote.removeProcessor();                              // 显式卸载才恢复原画
```

+ **不会露出原画**：打码画面就绪前、初始化失败、运行中出错时一律显示黑帧。`setProcessor` 初始化失败直接抛错；重新订阅、断线重连后重建失败或运行中出错，抛频道事件 `TRACK_PROCESSOR_ERROR`，data 为 `{ track, error }`
+ 重新订阅、断线重连自动用新轨道重建；取消订阅、离会时释放资源，处理器保持挂载
+ 只改本机看到的画面：服务器、云端录制、其他人收到的仍是原画
+ 远端用户重新发布摄像头会得到新的轨道对象（`USER_TRACK_ADD`），需要重新挂
+ 每路远端画面各跑一份人像识别，算力随路数增加，低端电脑注意控制同时打码的路数

---

### 授权

虚拟背景和人像打码可能需要购买授权，请联系 SeaStart 获取授权码，再按下面的方式传入：

```typescript
const vk = new VisionKitProcessor({ /* ... */ license: "SKL1.xxxx" });

vk.setLicense("SKL1.yyyy");     // 也可以运行时设置或更换
vk.licenseStatus("vb");         // 0 有效；其它取值请联系 SeaStart
vk.licenseStatus("anon");
```

插件自动使用 SDK 当前连接的 SRTC 服务器地址校验，入会前挂上的，入会后自动重新校验。

从 `0.1.x` 升级：`0.1.x` 只能在 `localhost` 下试用，`0.2.0` 起正式域名可用；没有授权码时画面带水印，请先联系 SeaStart 获取授权码再上线。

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
| `background` | `BackgroundConfig` | `{ type: "none" }` | 初始效果：`none` / `blur`（`level` 1~10）/ `image`（`source`）/ `anonymize`（见 [人像打码](#人像打码)） |
| `license` | `string` | — | 授权码，见 [授权](#授权) |
| `outputFrameRate` | `number` | `30` | 输出帧率上限，低端机建议 `15` |
| `inferenceIntervalMs` | `number` | `0` | 两次推理之间的最小间隔（毫秒），低端机可设 `66` |
| `maskSync` | `boolean` | `false` | 蒙版对齐：消除运动拖影，代价是帧率降到蒙版帧率 |
| `onEvent` | `(code, message) => void` | — | 兼容性事件（运行时降级、自愈等），建议接入业务日志 |

---

### 运行时方法

| 方法 / 属性 | 说明 |
| --- | --- |
| `setBackground(bg)` | 切换效果，返回 `Promise` |
| `setLicense(license)` | 设置或更换授权码 |
| `licenseStatus(feature)` | 授权状态，`feature` 为 `"vb"` 或 `"anon"`，未采集时返回 `1` |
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
- 在会议层（SMeeting Web SDK）中使用时不用直接操作摄像头轨道，见 SMeeting 的[虚拟背景与人像打码](/zh/meeting/web/advanced/virtual-background)。
