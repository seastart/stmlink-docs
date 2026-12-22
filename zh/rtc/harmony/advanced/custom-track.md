---
title: "自定义视频轨道与视频处理"
description: "HarmonyOS 上不经摄像头、由业务自己推帧的自定义视频轨道（截图推流、云录制推界面画面），以及给摄像头挂视频处理器（美颜、滤镜等自研效果）的方式、帧格式与 JS 线程性能约束"
---

### 概述

自 1.8.0 起（依赖 `@ohos/webrtc` 1.1.1-rc.4 的注入视频源），SRTC HarmonyOS SDK 支持两件此前做不到的事：

+ **自定义视频轨道**：不打开任何采集设备，由业务调用 `pushFrame` / `pushRgba` / `pushPixelMap` 推帧，与摄像头帧走同一条编码发送链路。典型用途是把某个界面截图后推出去（会议的视图录制就是这么做的）。
+ **视频处理器**：给摄像头轨道挂上 [`VideoProcessor`](/zh/rtc/harmony/types#视频处理)，每一帧先经过处理器再渲染、发送。虚拟背景插件 `srtc_visionkit` 就是一个处理器。

<Note>
**没有自定义音频轨道。** `@ohos/webrtc` 的音频源只有音量控制，没有推 PCM 的接口，`createLocalCustomAudioTrack` / `pushAudioBuffer` 在鸿蒙上不提供。
</Note>

---

### 自定义视频轨道

```typescript
import { SRTCEngine, LocalVideoTrack } from 'srtc';
import { componentSnapshot } from '@kit.ArkUI';

// 1. 创建：返回时已经处于「采集中」，不需要 startCapture
const track: LocalVideoTrack = srtc.createLocalCustomVideoTrack('custom');
// 2. 可选：声明输出上限，超出时 SDK 缩放 / 裁剪 / 丢帧
track.setOutputFormat(1280, 720, 5);
// 3. 发布
await channel.publishLocalVideoTrack(track);

// 4. 持续推帧，例如每 200ms 截一次某个组件
setInterval(async () => {
  const pm = await componentSnapshot.get('board');
  track.pushPixelMap(pm);   // PixelMap 归调用方，推完自己 release
  pm.release();
}, 200);

// 5. 结束
await channel.unpublishLocalVideoTrack(track);
await track.stopCapture();   // 释放注入源
```

| 接口 | 说明 |
|---|---|
| `createLocalCustomVideoTrack(desc = 'custom', trackId?)` | `trackId` 用于「同一路发布身份先后换采集源」：网宿 CDN 的流名由轨道 ID 决定，云录制只拉开录时那一路流，ID 一变就判定推流中断。同一时刻只能发布其中一条 |
| `pushPixelMap(pixelMap, rotation?, timestampNs?)` | 推一张 PixelMap，支持 `RGBA_8888` / `BGRA_8888` |
| `pushRgba(data, width, height, stride?, rotation?, timestampNs?)` | 推 RGBA8888 像素，`stride` 缺省 `width * 4` |
| `pushFrame(frame)` | 推一个 [`VideoFrame`](/zh/rtc/harmony/types#视频处理)（用 `VideoFrame.fromI420` / `fromRgba` / `fromNv` 构造），推完由 SDK 释放 |
| `setOutputFormat(width, height, fps)` | 输出上限；不调用则按推入的尺寸、帧率原样编码 |

推帧在 JS 线程上同步执行，`pushRgba` 内部做一次 RGBA → I420 转换（native，1280×720 约几毫秒）。推帧前 `track.videoProcessors` 非空时会先过一遍处理器。非自定义轨道、或已经 `stopCapture()` 的轨道上推帧会被静默丢弃。

---

### 视频处理器

```typescript
import { VideoFrame, VideoProcessor, I420Data, VideoRotation } from 'srtc';

class GrayFilter implements VideoProcessor {
  processVideoFrame(frame: VideoFrame): VideoFrame | null {
    const i420: I420Data | undefined = frame.toI420();   // 纹理帧会做一次 GPU 回读
    if (i420 === undefined) {
      return frame;                                      // 原样返回 = 零拷贝直通
    }
    new Uint8Array(i420.dataU).fill(128);                // 把色度清掉
    new Uint8Array(i420.dataV).fill(128);
    return VideoFrame.fromI420(i420, frame.rotation, frame.timestampNs);
  }

  videoSourceDidChange(): void {
    // 切前后摄时调用，清掉帧间状态
  }
}

srtc.defaultVideoProcessors = [new GrayFilter()];   // 之后新建的摄像头轨道都带上
```

规则（与 Swift 同语义）：

+ 多个处理器按数组顺序串联，任一个返回 `null` 则丢弃该帧；
+ **不处理时原样返回入参**，SDK 识别出来后零拷贝直通，几乎没有开销；
+ 处理器返回的新帧由 SDK 在发送后释放；处理器自己中途造的临时帧（如 `cropAndScale` 的结果）要自己 `release()`；
+ 采集回调给的帧只在本次调用内有效，不要存起来跨异步使用；
+ 处理器抛出的异常会被 SDK 吞掉并记一条日志，本帧按直通处理，不会中断采集。

<Warning>
**处理器在开摄像头时决定接不接，并且跑在 JS 线程上。**

+ 摄像头轨道在 `startCapture()` 那一刻看 `videoProcessors`（建轨时从 `defaultVideoProcessors` 复制）是否为空，非空才建处理管线；已经开着的摄像头之后再挂处理器，要 `restartCapture`（已发布的需先取消发布）才生效。处理器内部用开关控制「生效与否」可以避免这个问题。
+ 底层只在 JS 线程（通常就是 UI 线程）回调采集帧，处理耗时直接吃界面的帧预算：15fps 采集时每帧处理 30ms，UI 线程约一半时间在处理视频。重活尽量放进 native，并先用 `cropAndScale` 在 GPU 上缩小再 `toI420`。
</Warning>

本地预览渲染的是处理后的帧，与对端看到的一致；变焦、切换摄像头作用在原始相机上，不受影响。

---

### 相关阅读

+ [虚拟背景与人像打码](/zh/rtc/harmony/advanced/virtual-background)
+ [音视频轨道](/zh/rtc/harmony/api-reference/media-tracks)
+ [类型定义](/zh/rtc/harmony/types)
