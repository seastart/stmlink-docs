---
title: "变声"
description: "在会议里给麦克风实时变声、隐藏说话人原声：引入 cn.seastart.rtc:voicechanger 插件，用 MeetingEngine.setAudioCaptureProcessor 挂载，与 AI 降噪串联，以及创建失败时不要打开麦克风"
---

会议层通过 `MeetingEngine.setAudioCaptureProcessor` 挂载麦克风采集处理器，变声用 SRTC 的插件 `cn.seastart.rtc:voicechanger`。插件的预设、参数、接口与出错处理见 SRTC 文档 [变声](/zh/rtc/android/advanced/voice-changer)，本页只讲会议层怎么接。

变声是收费功能，需要授权码，见 [功能授权](/zh/rtc/feature-license)。

## 1. 添加依赖

```groovy
dependencies {
    implementation 'cn.seastart.meeting:meeting:2.1.3'
    implementation 'cn.seastart.rtc:voicechanger:0.1.0'
}
```

会议 SDK 不需要升级：插件要求 RTC `2.1.2` 及以上，Gradle 会自动把会议 SDK 带入的 RTC 升到该版本。工程里用 `force` 或 `strictly` 固定过 RTC 版本的，请改为 `2.1.2`。

## 2. 开启与关闭

```kotlin
import cn.seastart.rtc.voicechanger.VoiceChangerNotSupportedException
import cn.seastart.rtc.voicechanger.VoiceChangerProcessor
import cn.seastart.rtc.voicechanger.VoiceParams

private var voiceChanger: VoiceChangerProcessor? = null

/** 返回 false 时变声没有生效，不要打开麦克风 */
fun enableVoiceChanger(meetingEngine: MeetingEngine): Boolean {
    return try {
        val vc = VoiceChangerProcessor(VoiceParams.DEEP, license = "SKL1.xxxx")
        meetingEngine.setAudioCaptureProcessor(vc)
        voiceChanger = vc
        true
    } catch (e: VoiceChangerNotSupportedException) {
        false                                          // 设备不支持：e.code == 102032
    }
}

fun disableVoiceChanger(meetingEngine: MeetingEngine) {
    meetingEngine.setAudioCaptureProcessor(null)       // 卸载，恢复原声
    voiceChanger = null
}
```

<Warning>
没有挂上变声时，麦克风发出的是**原声**。需要隐藏原声的业务请在打开麦克风之前挂好变声；失败时提示用户，不要打开麦克风。
</Warning>

## 3. 与 AI 降噪一起用

同一时刻只能挂一个处理器，用 `AudioCaptureProcessorChain` 串联，先降噪、再变声：

```kotlin
import cn.seastart.rtc.audio.AudioCaptureProcessorChain

meetingEngine.setAudioCaptureProcessor(AudioCaptureProcessorChain(denoiser, voiceChanger))
```

## 4. 会议层的行为

- **设置会一直保留**：挂上后对之后的所有会议生效，开关麦克风、断线重连都不用重新设置。不再需要时传 `null`。
- **替换或清除时旧处理器会被释放**，处理链上的成员也一起释放；重新开启需要新建。
- 其他成员、云端录制、语音转写拿到的都是变声后的声音。
