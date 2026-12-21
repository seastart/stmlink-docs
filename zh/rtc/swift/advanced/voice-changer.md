---
title: "变声"
description: "用可选插件 SRTCVoiceChanger 给麦克风实时变声、隐藏说话人原声，iOS 与 macOS 都可用：集成、低沉 / 明亮预设、音高与共振峰范围、随机参数、用 AudioProcessorChain 与 AI 降噪串联、出错静音，以及处理器必须由业务持有"
---

### 概述

`SRTCVoiceChanger` 在本机实时改变说话人的音高与共振峰，用于**隐藏原声、同时保持语音清晰**的场景，如匿名评审、保护发言人身份。它实现了 SDK 的 `AudioProcessor` 接口，挂到 `SRTCEngine.audioCaptureProcessor` 上即生效，参数与 Web、Android 端同名同义。

插件是 `srtc-swift-sdk` 包里的**可选产品**，自 `1.15.0` 起提供，iOS 与 macOS 都可用。

变声可能需要购买授权，请联系 SeaStart。

---

### 集成

在依赖 `SRTC` 的同一个 App target 上再加 `SRTCVoiceChanger` 产品：

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/seastart/srtc-swift-sdk.git", from: "1.15.0")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "SRTC", package: "srtc-swift-sdk"),
            .product(name: "SRTCVoiceChanger", package: "srtc-swift-sdk")
        ]
    )
]
```

Xcode 工程在 `File > Add Package Dependencies...` 里勾选 `SRTCVoiceChanger` 即可，不需要额外的资源文件。不要把它加到屏幕共享的 Broadcast Upload Extension 上。

---

### 使用

```swift
import SRTC
import SRTCVoiceChanger

final class CallService {
    let srtc = SRTCEngine()
    /// 必须由业务持有：SDK 对处理器是弱引用
    private var voiceChanger: VoiceChangerProcessor?

    func enableVoiceChanger() {
        let vc = VoiceChangerProcessor(.deep, license: "SKL1.xxxx")
        voiceChanger = vc
        srtc.audioCaptureProcessor = vc    // 入会前后都可以设置，作用于所有频道
    }

    func disableVoiceChanger() {
        srtc.audioCaptureProcessor = nil   // 卸载，恢复原声
        voiceChanger = nil
    }
}
```

<Warning>
**业务必须一直持有处理器。** 实例被释放后不会报错，麦克风发出的就是**原声**。需要隐藏原声的业务，请先挂好变声再打开麦克风。
</Warning>

运行时调整，不需要重新挂载：

```swift
voiceChanger?.setParams(.bright)                                // 换成明亮
voiceChanger?.setParams(pitch: -5, formant: 0.85)               // 自定义，可只传一项
voiceChanger?.setParams(VoiceChangerProcessor.randomParams())   // 随机一组
voiceChanger?.setEnabled(false)                                 // 直通原声，处理器仍挂着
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
| `init(_ params: VoiceParams = .deep, enabled: Bool = true, license: String? = nil)` | 创建插件。授权码只能在这里传入 |
| `setParams(_:)` / `setParams(pitch:formant:)` | 运行时调整参数 |
| `var params: VoiceParams` | 当前参数，只读 |
| `setEnabled(_:)` / `var isEnabled: Bool` | 开关变声。`false` 时直通**原声** |
| `var latencyMs: Double` | 变声引入的延迟（毫秒），开始采集后有效，48kHz 下约 21ms |
| `var licenseStatus: VoiceLicenseStatus` | 授权状态，开始采集后有效：`valid`、`none`、`invalid`、`bindingMismatch`、`expired`、`updateExpired`、`featureNotLicensed`。`valid` 为有效，其它取值请联系 SeaStart |

---

### 与 AI 降噪串联

`audioCaptureProcessor` 同一时刻只能挂一个处理器，同时使用降噪和变声时，用 SDK 自带的 [`AudioProcessorChain`](/zh/rtc/swift/types#audioprocessorchain) 串起来。**先降噪、再变声**，顺序反过来噪声会被一起变调，降噪也认不准人声：

```swift
let chain = AudioProcessorChain([denoiser, voiceChanger])
self.audioChain = chain              // 业务持有链；链会持有里面的处理器
srtc.audioCaptureProcessor = chain
```

---

### 出错静音

变声插件出错、或遇到不支持的采样率（支持 8000–96000Hz）时输出**静音**，不会退回原声。蓝牙耳机通话模式把采集降到 8kHz / 16kHz 时变声照常工作。`setEnabled(false)`、卸载处理器属于业务主动关闭，输出原声。

---

### 注意事项

+ 变声在本机完成，对端、云端录制、语音转写拿到的都是**变声后的声音**，转写准确率可能下降，请按实际场景测试。
+ 变声只改变音色，不改变语气、用词和口音。
+ 只变麦克风的声音。macOS 共享的电脑声音（屏幕音频）与自定义音频（`pushAudioBuffer`）在变声之后才混入，保持原样（自 1.16.3 起）。
+ 在会议层（SMeeting Swift SDK）中使用见 [会议里的变声](/zh/meeting/swift/advanced/voice-changer)。
