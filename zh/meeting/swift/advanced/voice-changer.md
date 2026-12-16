---
title: "变声"
description: "在会议里给麦克风实时变声、隐藏说话人原声：加 srtc-swift-sdk 的 SRTCVoiceChanger 产品，赋给 SMeetingEngine.audioCaptureProcessor，与 AI 降噪串联，以及处理器必须由业务持有"
---

### 概述

会议层通过 `SMeetingEngine.audioCaptureProcessor` 挂载麦克风采集处理器，变声用 SRTC 的可选插件 `SRTCVoiceChanger`，需 SMeeting `1.20.0` 及以上，iOS 与 macOS 都可用。插件的预设、参数、接口与出错处理见 SRTC 文档 [变声](/zh/rtc/swift/advanced/voice-changer)，本页只讲会议层怎么接。

变声是收费功能，需要授权码，见 [功能授权](/zh/rtc/feature-license)。

---

### 集成

插件在 `srtc-swift-sdk` 分发仓里，需要再声明一条依赖，版本用 `exact:` 锁到与 SMeeting 配套的 SRTC 版本：

```swift
dependencies: [
    .package(url: "https://github.com/seastart/smeeting-swift-sdk.git", from: "1.20.0"),
    // 版本必须与 SMeeting 内部锁定的 SRTC 版本一致
    .package(url: "https://github.com/seastart/srtc-swift-sdk.git", exact: "1.15.0"),
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "SMeeting", package: "smeeting-swift-sdk"),
            .product(name: "SRTCVoiceChanger", package: "srtc-swift-sdk"),
        ]
    ),
]
```

已经为屏幕共享、虚拟背景或 AI 降噪声明过 `srtc-swift-sdk` 的，共用那一条即可。屏幕共享扩展 target 不要挂这个产品。

---

### 使用

```swift
import SMeeting
import SRTCVoiceChanger

final class MeetingService {
    let meeting = SMeetingEngine()
    /// SDK 对处理器是弱引用，必须由业务持有
    private var voiceChanger: VoiceChangerProcessor?

    func enableVoiceChanger() {
        let vc = VoiceChangerProcessor(.deep, license: "SKL1.xxxx")
        voiceChanger = vc
        meeting.audioCaptureProcessor = vc    // 入会前后都可以设置
    }

    func disableVoiceChanger() {
        meeting.audioCaptureProcessor = nil   // 卸载，恢复原声
        voiceChanger = nil
    }
}
```

<Warning>
处理器被释放后不会报错，麦克风发出的就是**原声**。需要隐藏原声的业务，请在打开麦克风之前挂好变声，并一直持有实例。
</Warning>

---

### 与 AI 降噪一起用

同一时刻只能挂一个处理器，用 `SRTC` 模块的 `AudioProcessorChain` 串联，先降噪、再变声：

```swift
import SRTC

let chain = AudioProcessorChain([denoiser, voiceChanger])
self.audioChain = chain                  // 业务持有链
meeting.audioCaptureProcessor = chain
```

---

### 会议层的行为

+ **全局生效**：挂一次对之后的会议都有效，开关麦克风不需要重挂。
+ 变声出错时输出静音，不会退回原声。
+ 其他成员、云端录制、语音转写拿到的都是变声后的声音。
