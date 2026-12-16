---
title: "变声"
description: "在 Web 会议里给麦克风实时变声、隐藏说话人原声：安装 @seastart/srtc-plugin-voicechanger，用 setAudioProcessor 交给会议层；以及变声挂载失败、切换麦克风时 SDK 如何保证不发出原声"
---

### 概述

会议层通过 `setAudioProcessor` 设置麦克风处理器，变声用 SRTC 的插件 `@seastart/srtc-plugin-voicechanger`。插件的预设、参数、接口见 SRTC 文档 [变声插件](/zh/rtc/web/advanced/voice-changer)，本页只讲会议层怎么接。仅 Web 端提供，小程序不支持。

变声可能需要购买授权，请联系 SeaStart。授权码通过插件的 `license` 选项传入。

---

### 安装

```bash
npm install @seastart/smeeting-web-sdk@latest @seastart/srtc-web-sdk@latest @seastart/srtc-plugin-voicechanger --save
```

插件要求 SRTC Web `0.7.11` 及以上，已有工程升级时请确认 lock 文件里的 `@seastart/srtc-web-sdk` 已更新。

---

### 使用

```typescript
import { VoiceChangerProcessor, VOICE_PRESETS } from "@seastart/srtc-plugin-voicechanger";

const vc = new VoiceChangerProcessor({ ...VOICE_PRESETS.deep, license: "SKL1.xxxx" });

// 入会前后都可以调用；之后每次开麦自动挂上，关麦和离会时卸下
await meeting.setAudioProcessor(vc);

vc.setParams(VOICE_PRESETS.bright);           // 运行时调整，直接调插件
await meeting.setAudioProcessor(undefined);   // 关闭变声，恢复原声
```

与降噪一起用时传数组，变声放最后：

```typescript
await meeting.setAudioProcessor([denoiser, vc]);
```

---

### 变声失败时不会发出原声

会议 SDK `0.5.0` 起，设置了音频处理器就必须挂载成功才会发布：

+ **开麦时挂载失败**：`requestOpenMic` 抛错，麦克风不打开。
+ **切换麦克风、更换处理器时**：SDK 先暂停发布，处理器挂好后再恢复；挂载失败则关闭麦克风并抛错。

所以先设置变声、再开麦即可，业务只需处理抛错：

```typescript
await meeting.setAudioProcessor(vc);
try {
  await meeting.requestOpenMic();
} catch (e) {
  // 变声没挂上，麦克风没有打开，提示用户重试
}
```

<Warning>
麦克风已经以原声开着时，第一次调用 `setAudioProcessor` 失败只会抛错，麦克风保持原状、继续发布原声。需要隐藏原声时请先设置变声再开麦，也不要传 `fallbackToRaw`。

`0.4.1` 及更早版本没有以上保护，挂载失败和切换麦克风时都会发出原声，请升级到 `0.5.0`。
</Warning>

运行中变声出错时输出静音，不会退回原声。
