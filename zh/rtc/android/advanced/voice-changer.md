---
title: "变声"
description: "用可选插件 cn.seastart.rtc:voicechanger 给麦克风实时变声、隐藏说话人原声：依赖引入、低沉 / 明亮预设、音高与共振峰范围、随机参数、用 AudioCaptureProcessorChain 与 AI 降噪串联、出错静音，以及创建失败时不要打开麦克风"
---

`cn.seastart.rtc:voicechanger` 在本机实时改变说话人的音高与共振峰，用于**隐藏原声、同时保持语音清晰**的场景，如匿名评审、保护发言人身份。它实现了 SDK 的 [`AudioCaptureProcessor`](/zh/rtc/android/types#audiocaptureprocessor) 接口，通过 `RTCEngine.setAudioCaptureProcessor` 挂载即生效，参数与 Web、Swift 端同名同义。

变声是收费功能，需要授权码；未授权时照常变声，但每 30 秒有一声提示音，见 [功能授权](/zh/rtc/feature-license)。

## 1. 添加依赖

```groovy
dependencies {
    implementation 'cn.seastart.rtc:rtc:2.1.2'
    implementation 'cn.seastart.rtc:voicechanger:0.1.0'
}
```

- 插件要求 RTC `2.1.2` 及以上，支持 `arm64-v8a` 和 `armeabi-v7a`，最低 Android 7.0（API 24）。
- 不需要额外的模型或资源文件。

## 2. 开启与关闭

```kotlin
import cn.seastart.rtc.voicechanger.VoiceChangerNotSupportedException
import cn.seastart.rtc.voicechanger.VoiceChangerProcessor
import cn.seastart.rtc.voicechanger.VoiceParams

private var voiceChanger: VoiceChangerProcessor? = null

/** 返回 false 时变声没有生效，不要打开麦克风 */
fun enableVoiceChanger(rtcEngine: RTCEngine): Boolean {
    return try {
        val vc = VoiceChangerProcessor(VoiceParams.DEEP, license = "SKL1.xxxx")
        rtcEngine.setAudioCaptureProcessor(vc)   // 入会前后都可以；Engine 级生效，作用于所有频道
        voiceChanger = vc
        true
    } catch (e: VoiceChangerNotSupportedException) {
        false                                    // 设备不支持：e.code == 102032
    }
}

fun disableVoiceChanger(rtcEngine: RTCEngine) {
    rtcEngine.setAudioCaptureProcessor(null)     // 卸载，恢复原声
    voiceChanger = null
}
```

<Warning>
没有挂上变声时，麦克风发出的是**原声**。需要隐藏原声的业务请先挂好变声再开始采集和发布；`enableVoiceChanger` 失败时提示用户，不要打开麦克风。
</Warning>

运行时调整，不需要重新挂载：

```kotlin
voiceChanger?.setParams(VoiceParams.BRIGHT)     // 换成明亮
voiceChanger?.setParams(-5f, 0.85f)             // 自定义音高、共振峰
voiceChanger?.setParams(VoiceParams.random())   // 随机一组
voiceChanger?.setEnabled(false)                 // 直通原声，处理器仍挂着
```

## 3. 参数

| 参数 | 范围 | 默认 | 说明 |
| --- | --- | --- | --- |
| `pitch` | -12 ~ 12 | `-4` | 音高，单位半音。负数更低沉，正数更尖细 |
| `formant` | 0.75 ~ 1.35 | `0.88` | 共振峰倍率。小于 1 更沉，大于 1 更尖 |

超出范围的值收敛到边界。预设：

| 预设 | `pitch` | `formant` |
| --- | --- | --- |
| `VoiceParams.DEEP` 低沉 | `-4` | `0.88` |
| `VoiceParams.BRIGHT` 明亮 | `3` | `1.12` |

`VoiceParams.random()` 随机生成一组：音高偏移 3~5 半音、共振峰同方向偏移 10%~15%。固定参数更容易被反推还原，对匿名要求高时建议**每场通话随机一组**。只调音高、不调共振峰时说话人仍容易被认出，两项要一起改。

## 4. 接口

| 接口 | 说明 |
| --- | --- |
| `VoiceChangerProcessor.isSupported(): Boolean` | 静态方法，当前设备是否支持，可先用它决定是否显示变声开关 |
| `VoiceChangerProcessor(params = VoiceParams.DEEP, enabled = true, license = null)` | 创建插件。设备不支持时抛 `VoiceChangerNotSupportedException`（`code` 为 `102032`）。授权码只能在这里传入 |
| `setParams(params)` / `setParams(pitch, formant)` | 运行时调整参数 |
| `getParams(): VoiceParams` | 当前参数 |
| `setEnabled(value: Boolean)` / `isEnabled` | 开关变声。`false` 时直通**原声** |
| `latencyMs: Float` | 变声引入的延迟（毫秒），开始采集后有效，48kHz 下约 21ms |
| `licenseStatus: Int` | 授权状态，开始采集后有效，取值见 [状态码](/zh/rtc/feature-license#状态码) |

## 5. 与 AI 降噪串联

`setAudioCaptureProcessor` 同一时刻只能挂一个处理器，同时使用降噪和变声时，用 SDK 自带的 [`AudioCaptureProcessorChain`](/zh/rtc/android/types#audiocaptureprocessorchain) 串起来。**先降噪、再变声**，顺序反过来噪声会被一起变调，降噪也认不准人声：

```kotlin
import cn.seastart.rtc.audio.AudioCaptureProcessorChain

rtcEngine.setAudioCaptureProcessor(AudioCaptureProcessorChain(denoiser, voiceChanger))
```

- 要临时关掉其中一个，调用它自己的 `setEnabled(false)`。
- 替换或清除处理链时，链上的处理器会**全部被释放**、不能再用；要换组合就新建处理器，再组一条新链。

## 6. 出错静音

变声插件出错时输出**静音**，不会退回原声：

| 情况 | 输出 |
| --- | --- |
| 内部处理出错 | 静音 |
| 采集格式不支持（非单声道，或采样率不在 8000–96000Hz） | 静音 |
| `setEnabled(false)`、卸载处理器 | 原声（业务主动关闭） |

对端反映「听不到声音」时，先在 logcat 中过滤 `VoiceChanger` 查看是否有出错记录。

## 7. 注意事项

- 变声在本机完成，对端、云端录制、语音转写拿到的都是**变声后的声音**，转写准确率可能下降，请按实际场景测试。
- 变声只改变音色，不改变语气、用词和口音。
- 只处理麦克风，不处理屏幕共享的声音和自定义音频。
- 处理器被替换或传 `null` 清除后即被释放，重新开启需要新建一个。
- 挂载、卸载不会重建麦克风采集，声音没有空档。
- 在会议层（SMeeting Android SDK）中使用见 [会议里的变声](/zh/meeting/android/advanced/voice-changer)。
