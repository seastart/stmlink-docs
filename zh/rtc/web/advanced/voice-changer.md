---
title: "变声插件"
description: "用 @seastart/srtc-plugin-voicechanger 给麦克风实时变声、隐藏说话人原声：安装与挂载、低沉 / 明亮预设、音高与共振峰范围、随机参数、与降噪串联的顺序、出错静音，以及初始化失败时不要发布麦克风。匿名评审、保护发言人身份等场景读"
---

### 概述

`@seastart/srtc-plugin-voicechanger` 在浏览器本地实时改变说话人的音高与共振峰，用于**隐藏原声、同时保持语音清晰**的场景，如匿名评审、保护发言人身份。它实现了 SDK 的 `AudioTrackProcessor` 接口，挂到麦克风轨道即生效，参数与 Android、Swift 端同名同义。

要求 `@seastart/srtc-web-sdk` `0.7.11` 及以上。变声可能需要购买授权，请联系 SeaStart。

---

### 安装

```bash
npm i @seastart/srtc-web-sdk@latest @seastart/srtc-plugin-voicechanger
```

wasm 已内联在插件里，不需要托管静态资源。站点配置了内容安全策略（CSP）时，需放行 `blob:` 脚本。

---

### 使用

```typescript
import { SRTC } from "@seastart/srtc-web-sdk";
import { VoiceChangerProcessor, VOICE_PRESETS } from "@seastart/srtc-plugin-voicechanger";

const srtc = new SRTC();
const mic = srtc.createLocalMicTrack();
await mic.startCapture();

const vc = new VoiceChangerProcessor({
  ...VOICE_PRESETS.deep,      // 低沉（默认）
  license: "SKL1.xxxx",
  onError: (err) => console.error("变声出错，已静音", err),
});

try {
  await mic.setProcessor(vc);
  await srtc.publishLocalTrack(mic);
} catch (e) {
  // 初始化失败：不发布，提示用户重试
  mic.stopCapture();
  throw e;
}
```

SDK `0.7.13` 起，`setProcessor` 初始化期间发送静音；抛错时处理器保持挂载、继续发送静音，不会发出原声，`removeProcessor()` 才会恢复原声。

<Warning>
SDK `0.7.12` 及更早版本：`setProcessor` 抛错时麦克风轨道**仍是原声**。需要隐藏原声的业务必须等它成功后再发布，失败时提示用户并停止采集，或升级到 `0.7.13`。
</Warning>

运行时调整，不需要重新挂载：

```typescript
vc.setParams(VOICE_PRESETS.bright);                  // 换成明亮
vc.setParams({ pitch: -5, formant: 0.85 });          // 自定义，可只传一项
vc.setParams(VoiceChangerProcessor.randomParams());  // 随机一组
vc.setEnabled(false);                                // 直通原声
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
| `VOICE_PRESETS.deep` 低沉 | `-4` | `0.88` |
| `VOICE_PRESETS.bright` 明亮 | `3` | `1.12` |

`VoiceChangerProcessor.randomParams()` 随机生成一组：音高偏移 3~5 半音、共振峰同方向偏移 10%~15%。固定参数更容易被反推还原，对匿名要求高时建议**每场通话随机一组**。只调音高、不调共振峰时说话人仍容易被认出，两项要一起改。

---

### 接口

| 选项 / 方法 | 说明 |
| --- | --- |
| `new VoiceChangerProcessor(options)` | 选项：`pitch`、`formant`、`enabled`（默认 `true`）、`license`、`onError`。授权码只能在这里传入 |
| `setParams(params)` | 运行时调整音高、共振峰，可只传一项 |
| `getParams()` | 当前参数 |
| `setEnabled(on)` | `false` 时直通**原声**，`true` 恢复变声 |
| `latencyMs` | 变声引入的延迟（毫秒），初始化后有效，48kHz 下约 21ms |
| `licenseStatus` | 授权状态，初始化后有效，`0` 为有效，其它取值请联系 SeaStart |
| `onError(err)` | 运行中出错时回调，此时输出已静音 |

---

### 与降噪串联

先降噪、再变声。顺序反过来噪声会被一起变调，降噪也认不准人声：

```typescript
import { RnnoiseProcessor } from "@seastart/srtc-plugin-rnnoise";

await mic.setProcessor([
  new RnnoiseProcessor({ basePath: "/rnnoise/" }),
  vc,   // 变声放最后
]);
```

---

### 出错与切换设备

+ **运行中出错时输出静音**，不会退回原声，同时回调 `onError`。
+ **切换麦克风、设备拔出后自动换回默认设备、重新采集时**，SDK 用新设备重建处理器，期间发送静音，就绪后切到变声后的声音，已发布的轨道不需要先停止发布（需 SDK `0.7.13` 及以上）。重建失败保持静音，并抛频道事件 `TRACK_PROCESSOR_ERROR`（data 为 `{ track, error }`），业务可提示用户、关闭麦克风或重新 `setProcessor`：

```typescript
srtc.on(ChannelEventType.TRACK_PROCESSOR_ERROR, (evt) => {
  if (evt.data.track === mic) {
    // 轨道仍在发静音，不会漏出原声；按业务决定关麦或重试
  }
});
await mic.changeDeviceId(deviceId);  // 已发布也可直接切换
```

SDK `0.7.12` 及更早版本重建完成前、重建失败时轨道是原声，需要隐藏原声的业务须先停止发布、换好并确认挂载成功后再发布，建议升级到 `0.7.13`。

---

### 接收端变声

变声也可以挂在**远端音频轨**上，由接收方在本机决定听到什么（v0.7.12 起）。典型场景是远程评标：专家发原声，投标人这一端听变声，监督人这一端听原声。处理发生在进入本地混音之前，只作用于这一个远端用户：

```typescript
const remote = channel.getRemoteTrack(expertUid, trackId);   // 订阅前即可取到
await remote.setProcessor(new VoiceChangerProcessor({ ...VOICE_PRESETS.deep, license: "SKL1.xxxx" }));
await channel.subscribeRemoteAudioTrack(expertUid, trackId); // 第一帧起就是变声后的声音

await remote.removeProcessor();                               // 显式卸载才恢复原声
```

+ **不会漏出原声**：变声就绪前、初始化失败、运行中出错时一律静音。`setProcessor` 初始化失败直接抛错；重新订阅、断线重连后重建失败或运行中出错，抛频道事件 `TRACK_PROCESSOR_ERROR`，data 为 `{ track, error }`
+ 用混音播放时，要变声的人先在混音过滤器里排除，挂好处理器后再单独订阅他的声音，避免处理器就绪前原声先进混音
+ 页面还没有过用户点击等交互时，浏览器可能暂停音频处理，此时输出静音（不漏原声），有交互后自动恢复
+ 只改本机听到的声音：服务器、云端录制、语音转写、其他人收到的仍是原声
+ 老版 Chrome / Edge（内核低于 129）外放时可能有回声，建议戴耳机

---

### 注意事项

- 挂在麦克风上时变声在本机完成，对端、云端录制、语音转写拿到的都是**变声后的声音**，转写准确率可能下降，请按实际场景测试。
- 变声只改变音色，不改变语气、用词和口音。
- 需在 HTTPS（或 localhost）环境运行。
- 在会议层（SMeeting Web SDK）中使用见 [会议里的变声](/zh/meeting/web/advanced/voice-changer)。
