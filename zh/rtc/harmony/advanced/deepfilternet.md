---
title: "AI 降噪（DeepFilterNet）"
description: "用可选插件 srtc_deepfilternet 给 HarmonyOS 麦克风开启 AI 降噪：HAR 引入、创建与挂载、强度调节与开关、设备不支持与算力不足的处理，以及鸿蒙 16kHz 采集的重采样说明"
---

### 概述

`srtc_deepfilternet` 是 SRTC HarmonyOS SDK 的**可选插件**（自 1.8.0 起），用于给麦克风降噪。1.9.0 起模型换成 [DPDFNet](https://github.com/ceva-ip/DPDFNet)（插件名、类名沿用 DeepFilterNet，接口不变），与 Web / Android / iOS 的 DeepFilterNet 插件使用同一份算法、模型和参数，各端听感一致。

它挂在麦克风的发送前处理位置：WebRTC 自带的回声消除 / 自动增益**之后**、Opus 编码**之前**，对端听到的就是降噪后的声音。处理在 native 实时音频线程上执行，不占用 JS 线程。

不用 AI 降噪的 App 不需要引入。

---

### 引入 HAR

在 SRTC 本身的两个 HAR（见[集成方式](/zh/rtc/harmony/integration)）之外再下载插件：

```bash
curl -O https://repo.open.seastart.cn/repository/vcs-releases/srtc-deepfilternet-harmony-1.11.0.har
```

SHA-256：`5f7b9e87a74ebe40dd2fbc7a5f7c6635ec90d967eef6fd3ac202404e69a961e4`。放进 `entry/libs/` 并改名为 `srtc_deepfilternet-1.11.0.har`，在模块级 `oh-package.json5` 声明：

```json5
{
  "dependencies": {
    "srtc": "file:./libs/srtc-1.11.0.har",
    "@ohos/webrtc": "file:./libs/ohos_webrtc-1.1.1-rc.4.1.har",
    "srtc_deepfilternet": "file:./libs/srtc_deepfilternet-1.11.0.har"
  }
}
```

插件把 `srtc` 写成 `peerDependencies`，工程级已声明的 `srtc` / `@ohos/webrtc` 即可满足，无需再加。插件版本号与 SRTC 相同，升级 SRTC 时一起换。模型已打包在插件里，不需要另外拷贝资源。

---

### 使用

```typescript
import { SRTCEngine } from 'srtc';
import { DeepFilterNetProcessor } from 'srtc_deepfilternet';

const srtc = new SRTCEngine();

// 1. 不支持的设备（纯小核 CPU）直接隐藏降噪开关
if (DeepFilterNetProcessor.isSupported) {
  // 2. 创建：读插件内置模型并在后台线程加载，加载完成前音频原样通过
  const denoiser = await DeepFilterNetProcessor.create(context, 50);
  // 3. 运行中算力不足时插件自动暂停降噪，并回调一次
  denoiser.onOverload = () => {
    showToast('设备性能不足，降噪已暂停');
  };
  // 4. 挂上即生效（入会前后都可以设，发布麦克风后开始处理）
  srtc.audioCaptureProcessor = denoiser;
}
```

| 接口 | 说明 |
|---|---|
| `DeepFilterNetProcessor.isSupported` | 设备是否支持；不支持时 `create` 抛 `108032` |
| `create(context, level = 50, model?)` | `level` 为降噪强度 0–100（越大压制越强，与 Web 默认值一致）；`model` 传自定义模型（`dpdfnet2_48khz_hr.akm` 的完整字节；1.8.x 用的 `DeepFilterNet3_onnx.tar.gz` 不再支持），缺省用内置 |
| `setSuppressionLevel(level)` | 运行时调整强度，不需要重建 |
| `setEnabled(enabled)` | 开关：关闭时音频原样通过、处理器仍挂着；重新开启会清除过载暂停状态 |
| `onOverload` | 设备算力跟不上时自动停止降噪、发送原声，并回调一次（JS 线程）；`setEnabled(true)` 可重新开启 |
| `stats()` | 诊断：实际采样率、已降噪 / 直通的帧数、每帧耗时 |
| `destroy()` | 彻底释放模型；之后该实例不能再用 |

摘掉降噪：

```typescript
srtc.audioCaptureProcessor = undefined;
```

<Note>
**与 Swift 的差别：** Swift 版 SDK 对处理器是弱引用、要业务自己持有；鸿蒙版 SDK 强持有处理器，摘掉要显式赋 `undefined`。底层处理器是进程级的，同一时刻只挂一个，入会、离会、换频道都不用重挂。
</Note>

---

### 自带降噪会被关掉

插件声明了 `audioProcessing = { noiseSuppression: false }`：挂着它时，SDK 在**此后打开麦克风**时关掉 WebRTC 自带的降噪，避免两道降噪叠加让人声发闷。已经在采集的麦克风要关了再开才会按新声明生效，所以推荐在入会前、开麦前设置 `audioCaptureProcessor`。

---

### 采样率

降噪模型只处理 48kHz，而鸿蒙的采集采样率由系统决定——实测 nova 12 Pro 上通话音源是 **16kHz 单声道**。插件在内部把 8k / 16k / 24k 重采样到 48k 处理后再降回原采样率，其他采样率（44.1k、32k）直通并打一条日志。实际采样率可以用 `stats().sampleRate` 或 hilog（tag `SRTC-DFN`）确认：

```bash
hdc shell hilog | grep -a SRTC-DFN
# APM 格式 16000 Hz × 1 声道（重采样倍数 3）
# 运行统计：已降噪 3000 帧、直通 0 帧，近 3 秒平均 6.70ms/帧（48k 帧），采样率 16000
```

开启后本端声音增加约 80ms 延迟。

---

### 自定义采集处理器

`audioCaptureProcessor` 接收任何实现 [`AudioProcessor`](/zh/rtc/harmony/types#音频处理) 的对象。鸿蒙上麦克风处理在 native 实时线程执行，ArkTS 跑不到那个线程上，所以 `AudioProcessor` 只负责「挂上 / 摘下」：在 `attachToCapture()` 里由你自己的 native 模块调用 `@ohos/webrtc` 导出的 C 接口 `OhosWebrtc_SetAudioCaptureProcessor` 注册处理回调（头文件在 `ohos_webrtc` HAR 的 `include/ohos_webrtc_audio_processor.h`），在 `detachFromCapture()` 里传 `NULL` 注销。声明 `audioProcessing` 可以让 SDK 关掉对应的 WebRTC 自带处理。

---

### 相关阅读

+ [变声](/zh/rtc/harmony/advanced/voice-changer)（与降噪同时使用时要串联）
+ [虚拟背景与人像打码](/zh/rtc/harmony/advanced/virtual-background)
+ [音频路由](/zh/rtc/harmony/advanced/audio-routing)
+ [SRTCEngine 接口](/zh/rtc/harmony/api-reference/SRTCEngine)
