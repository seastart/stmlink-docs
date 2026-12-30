---
title: "变声"
description: "用可选插件 srtc_voicechanger 给 HarmonyOS 麦克风实时变声、隐藏说话人原声：HAR 引入、低沉 / 明亮预设、音高与共振峰范围、随机参数、用 AudioProcessorChain 与 AI 降噪串联、授权状态，以及出错静音与挂载失败的处理"
---

### 概述

`srtc_voicechanger` 在本机实时改变说话人的音高与共振峰，用于**隐藏原声、同时保持语音清晰**的场景，如匿名评审、保护发言人身份。它是 SRTC HarmonyOS SDK 的**可选插件**，自 `1.11.0` 起提供，参数与 Web、Android、Swift 端同名同义。

处理在 native 实时音频线程上执行，不占用 JS 线程，也不需要模型文件。

变声可能需要购买授权，请联系 SeaStart。

---

### 引入 HAR

在 SRTC 本身的两个 HAR（见[集成方式](/zh/rtc/harmony/integration)）之外再下载插件：

```bash
curl -O https://repo.open.seastart.cn/repository/vcs-releases/srtc-voicechanger-harmony-1.11.0.har
```

SHA-256：`86291faaae0526721367e18de282ca96041a6034b03e58c1a69aa26213bf9c7d`。放进 `entry/libs/` 并改名为 `srtc_voicechanger-1.11.0.har`，在模块级 `oh-package.json5` 声明：

```json5
{
  "dependencies": {
    "srtc": "file:./libs/srtc-1.11.0.har",
    "@ohos/webrtc": "file:./libs/ohos_webrtc-1.1.1-rc.4.1.har",
    "srtc_voicechanger": "file:./libs/srtc_voicechanger-1.11.0.har"
  }
}
```

插件把 `srtc` 写成 `peerDependencies`，工程级已声明的 `srtc` / `@ohos/webrtc` 即可满足，无需再加。插件版本号与 SRTC 相同，升级 SRTC 时一起换。

---

### 使用

```typescript
import { SRTCEngine } from 'srtc';
import { VoiceChangerProcessor, VoiceParams } from 'srtc_voicechanger';

const srtc = new SRTCEngine();
const vc = new VoiceChangerProcessor(VoiceParams.deep, true, 'SKL1.xxxx');

// 入会前后都可以设置，作用于所有频道
srtc.audioCaptureProcessor = vc;

// 卸载，恢复原声
srtc.audioCaptureProcessor = undefined;
```

<Warning>
**先挂好变声，再打开麦克风。** 挂载失败时，给 `audioCaptureProcessor` 赋值会抛出 `SRTCError`，此时麦克风**没有变声**。需要隐藏原声的业务要捕获这个错误，不要继续发布麦克风。
</Warning>

运行时调整，不需要重新挂载：

```typescript
vc.setParams(VoiceParams.bright);                 // 换成明亮
vc.setParams({ pitch: -5, formant: 0.85 });       // 自定义，可只传一项
vc.setParams(VoiceChangerProcessor.randomParams()); // 随机一组
vc.setEnabled(false);                             // 直通原声，处理器仍挂着
```

---

### 参数

| 参数 | 范围 | 默认 | 说明 |
| --- | --- | --- | --- |
| `pitch` | -12 ~ 12 | `-4` | 音高，单位半音。负数更低沉，正数更尖细 |
| `formant` | 0.75 ~ 1.35 | `0.88` | 共振峰倍率。小于 1 更沉，大于 1 更尖 |

超出范围的值收敛到边界。预设：

| 预设 | `pitch` | `formant` |
| --- | --- | --- |
| `VoiceParams.deep` 低沉 | `-4` | `0.88` |
| `VoiceParams.bright` 明亮 | `3` | `1.12` |

`VoiceChangerProcessor.randomParams()` 随机生成一组：音高偏移 3~5 半音、共振峰同方向偏移 10%~15%。固定参数更容易被反推还原，对匿名要求高时建议**每场通话随机一组**。只调音高、不调共振峰时说话人仍容易被认出，两项要一起改。

---

### 接口

| 接口 | 说明 |
| --- | --- |
| `new VoiceChangerProcessor(params = VoiceParams.deep, enabled = true, license = '')` | 创建插件。授权码只能在这里传入 |
| `setParams({ pitch?, formant? })` | 运行时调整参数，只改给出的项 |
| `params` | 当前参数，只读 |
| `setEnabled(enabled)` / `isEnabled` | 开关变声。`false` 时直通**原声** |
| `latencyMs` | 变声引入的延迟（毫秒），开始采集后有效：48kHz 约 21ms，16kHz 约 32ms |
| `licenseStatus` | 授权状态 `VoiceLicenseStatus`，开始采集后有效：`valid`、`none`、`invalid`、`bindingMismatch`、`expired`、`updateExpired`、`featureNotLicensed`。`valid` 为有效，其它取值请联系 SeaStart |
| `stats()` | 诊断：是否挂上、实际采样率、延迟，以及已变声 / 直通 / 静音的 10ms 帧数 |

没有有效授权时照常变声，但声音里会定时叠加提示音。

---

### 与 AI 降噪串联

`audioCaptureProcessor` 同一时刻只能挂一个处理器，同时使用降噪和变声时，用 SDK 自带的 [`AudioProcessorChain`](/zh/rtc/harmony/types#audioprocessorchain) 串起来。**先降噪、再变声**，顺序反过来噪声会被一起变调，降噪也认不准人声：

```typescript
import { AudioProcessorChain } from 'srtc';
import { DeepFilterNetProcessor } from 'srtc_deepfilternet';

const denoiser = await DeepFilterNetProcessor.create(context, 50);
srtc.audioCaptureProcessor = new AudioProcessorChain([denoiser, vc]);
```

降噪因算力不足自动暂停时，变声不受影响。

---

### 出错静音

变声插件出错、或遇到不支持的采样率（支持 8000–96000Hz）时输出**静音**，不会退回原声。`setEnabled(false)`、卸载处理器属于业务主动关闭，输出原声。

---

### 注意事项

+ 变声在本机完成，对端、云端录制、语音转写拿到的都是**变声后的声音**，转写准确率可能下降，请按实际场景测试。
+ 变声只改变音色，不改变语气、用词和口音。
+ 底层处理是进程级的，只有挂在 `audioCaptureProcessor` 上的那个实例生效；SDK 强持有处理器，卸载要显式赋 `undefined`。
+ 在会议层（SMeeting HarmonyOS SDK）中使用见[会议里的变声](/zh/meeting/harmony/advanced/voice-changer)。
