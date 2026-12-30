---
title: "虚拟背景与人像打码"
description: "用可选插件 srtc_visionkit 给 HarmonyOS 摄像头加背景虚化、背景替换、人像打码：HAR 引入、装载、挂到 defaultVideoProcessors、开关与效果切换，以及处理器跑在 JS 线程上的性能注意事项"
---

### 概述

`srtc_visionkit` 是 SRTC HarmonyOS SDK 的**可选插件**（自 1.8.0 起），提供人像分割及其上的三种效果：

| 效果 | 接口 | 说明 |
|---|---|---|
| 背景虚化 | `setBlur(level)` | 等级 1–10，默认 5 |
| 背景替换 | `setBackgroundImage(rgba, w, h)` / `setBackgroundPixelMap(pixelMap)` | 按 cover 裁剪，不拉伸 |
| 人像打码 | `setAnonymize(style, level, target)` | 马赛克或高斯模糊，只打人像或整个画面 |

三者互斥，后设置的生效。分割模型与 iOS / Android / Web 的同名插件一致，插件里已内置，不需要另外拷贝资源。

插件实现 SRTC 的 [`VideoProcessor`](/zh/rtc/harmony/types#视频处理) 接口，挂到 `SRTCEngine.defaultVideoProcessors` 上，之后每次开摄像头都会带上它；**未开启时原样直通**（不回读画面、不跑推理），可以一直挂着。

<Note>
虚化 / 换背景与人像打码可能需要购买授权，请联系 SeaStart。未设置授权码或授权无效时插件照常工作，只在画面右下角叠「SeaStart 未授权」水印，见下面的[能力授权](#能力授权)。
</Note>

---

### 引入 HAR

除了 SRTC 本身的两个 HAR（见[集成方式](/zh/rtc/harmony/integration)），再下载插件和它依赖的 visionkit 内核：

```bash
curl -O https://repo.open.seastart.cn/repository/vcs-releases/srtc-visionkit-harmony-1.11.0.har
curl -O https://repo.open.seastart.cn/repository/vcs-releases/visionkit-harmony-0.2.0.har
```

| 文件 | SHA-256 |
|---|---|
| `srtc-visionkit-harmony-1.11.0.har` | `1a155f031b4abf3f3cca43a588390a3e0997a046cffb84bd62797206b3b55062` |
| `visionkit-harmony-0.2.0.har` | `e8b71523cb94ff0d1fa3c1d3728e931d3fb20195cb4138f31a7937896834bbc0` |

放进 `entry/libs/`（插件改名为 `srtc_visionkit-1.11.0.har`、内核改名为 `visionkit-0.2.0.har`），然后在模块级 `oh-package.json5` 声明：

```json5
{
  "dependencies": {
    "srtc": "file:./libs/srtc-1.11.0.har",
    "@ohos/webrtc": "file:./libs/ohos_webrtc-1.1.1-rc.4.1.har",
    "srtc_visionkit": "file:./libs/srtc_visionkit-1.11.0.har",
    "@seastart/visionkit": "file:./libs/visionkit-0.2.0.har"
  }
}
```

工程级 `oh-package.json5` 里同样要声明 `srtc`、`@ohos/webrtc` 与 `@seastart/visionkit`（插件把后两者写成 `peerDependencies`）：

```json5
{
  "dependencies": {
    "srtc": "file:./entry/libs/srtc-1.11.0.har",
    "@ohos/webrtc": "file:./entry/libs/ohos_webrtc-1.1.1-rc.4.1.har",
    "@seastart/visionkit": "file:./entry/libs/visionkit-0.2.0.har"
  }
}
```

插件与 visionkit 内核**只有 arm64-v8a**。插件版本号与 SRTC 相同，升级 SRTC 时一起换。

---

### 使用

```typescript
import { SRTCEngine } from 'srtc';
import { SRTCVirtualBackground } from 'srtc_visionkit';

const srtc = new SRTCEngine();
const vb = SRTCVirtualBackground.shared;

// 1. 装载：读插件内置模型、建推理会话（百毫秒级），context 用 UIAbility 的 Context
await vb.install(context);

// 2. 挂进默认处理器：此后新建的摄像头轨道自动带上，未开启时零开销直通
srtc.defaultVideoProcessors = [vb];

// 3. 选效果并开启
vb.setBlur(5);
vb.setEnabled(true);

// 之后照常开摄像头
const camera = srtc.createLocalCameraTrack();
await camera.startCapture();
```

切换效果、开关随时可调，即时生效：

```typescript
vb.setBackgroundPixelMap(pixelMap);   // 换背景（RGBA_8888 / BGRA_8888）
vb.setAnonymize();                    // 人像打码，默认马赛克、强度 5、只打人像
vb.setEnabled(false);                 // 关闭：原样直通，推理会话保留，再开立即生效
vb.uninstall();                       // 离开页面释放推理会话（已设置的效果会保留）
```

<Warning>
**处理管线在开摄像头时决定接不接。** 摄像头轨道在 `startCapture()` 那一刻看 `videoProcessors` 是否为空：非空才走「相机 → 处理器 → 发送」的管线。所以要在开摄像头**之前**设置 `defaultVideoProcessors`（推荐一直挂着，用 `setEnabled` 控制效果）；摄像头已经开着时才挂上，要关了再开才生效。`install` 早晚都可以，装好即生效。
</Warning>

本地预览不用另做处理：`SRTCVideoView` 渲染的就是处理后的画面，与对端看到的一致（镜像只作用于本地预览）。

---

### 参数

| 属性 / 方法 | 说明 |
|---|---|
| `isInstalled` / `isEnabled` | 装载状态 / 开关状态 |
| `effect` | 当前效果：`{ type: 'blur' \| 'image' \| 'anonymize', level, style?, target? }` |
| `inferenceInterval` | 每 N 帧跑一次分割，合成每帧都做，默认 1；低端机可调到 2–3 |
| `inferenceIntervalMs` | 两次推理之间的最小间隔（毫秒），默认 0；与 `inferenceInterval` 同时生效 |
| `maskSync` | 蒙版对齐，默认关；调大推理间隔时开启可消除运动时的错位拖影 |
| `maxProcessSize` | 处理尺寸上限（长边像素），默认 960，超出先在 GPU 上缩小再处理 |
| `droppedFrameCount` | 处理失败而丢弃的帧数。失败时**丢帧而不是送出原画面**，避免真实背景闪出去 |
| `averageProcessMs` / `lastInferenceMs()` | 每帧处理总耗时（指数平均）/ 最近一次推理耗时，排查性能用 |

`install(context, model?, preferNnrt = true)`：`model` 传自定义的分割模型内容（`.ms`），缺省用内置模型；`preferNnrt` 优先用 NPU 加速，失败自动回退 CPU。

错误码：重复装载 `108027`，未装载就开启 `108028`，读不到模型 `108029`，推理会话建立失败 `108030`，见[错误码](/zh/rtc/harmony/error-codes)。

---

### 能力授权

```typescript
vb.setLicense('SKL1.xxx.yyy', 'https://your-srtc-host');   // install 前后都可调，传空串清除
vb.licenseStatus('vb');     // 虚化 + 换背景：0 有效、1 未设置、2 格式错、3 绑定不符、4 过期、5 超出升级期、6 能力未授权
vb.licenseStatus('anon');   // 人像打码
```

第二个参数是 SRTC 服务器地址（与 Token 里的 `client_api` 同口径），用于绑定校验；Swift 版由 SDK 自动取，鸿蒙需要传入。

---

### 性能

<Warning>
**HarmonyOS 上处理器跑在 JS 线程（通常就是 UI 线程）。** 底层 `@ohos/webrtc` 只在 JS 线程回调采集帧，处理耗时直接占用界面的帧预算。nova 12 Pro 实测（960×540）：开启虚化后每帧约 35ms（GPU 回读约 11ms，分割 + 合成约 24ms），15fps 采集时 UI 线程约一半时间在处理视频。未开启时直通，几乎没有开销。
</Warning>

建议：

+ 只在用户明确开启时 `setEnabled(true)`，不用时关掉；
+ 低端机调大 `inferenceInterval`（2–3）并开 `maskSync`，或设 `inferenceIntervalMs = 66`；
+ 摄像头预设选 720p 及以下（处理前会按 `maxProcessSize` 缩放，采集更大只会多回读）。

---

### 相关阅读

+ [AI 降噪](/zh/rtc/harmony/advanced/deepfilternet)
+ [自定义视频轨道与视频处理](/zh/rtc/harmony/advanced/custom-track)
+ [音视频轨道](/zh/rtc/harmony/api-reference/media-tracks)
