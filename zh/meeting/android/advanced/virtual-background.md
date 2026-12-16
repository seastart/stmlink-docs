---
title: "虚拟背景与人像打码"
description: "在会议里给摄像头开启虚拟背景（背景虚化 / 背景替换）或人像打码：引入 SRTC 可选插件 cn.seastart.rtc:visionkit，用 MeetingEngine.setVideoCaptureProcessor 挂载，配置一次后开关摄像头、切换、重连都不用补；以及从 2.0.x 的会议层虚拟背景接口迁移"
---

会议层通过 `MeetingEngine.setVideoCaptureProcessor` 挂载摄像头采集处理器，自 `2.1.0` 起提供。最常见的用法是挂 SRTC 的视觉插件 `cn.seastart.rtc:visionkit` 提供的虚拟背景与人像打码：人像分割后做背景虚化、背景替换，或给人像打马赛克，与 Web、iOS 端使用同一份算法和模型。

插件是独立的可选依赖，不用这些功能的 App 不需要引入。插件自身的接口、错误码与调优参数见 SRTC 文档 [虚拟背景与人像打码](/zh/rtc/android/advanced/virtual-background)，本页只讲会议层怎么接。

<Warning>
**从 2.0.x 升级**：`MeetingEngine` 上的 `installVirtualBackground` 等 8 个虚拟背景接口已在 `2.1.0` 删除，升级后编译失败。迁移见下文 [从 2.0.x 迁移](#从-2-0-x-迁移)。
</Warning>

<Warning>
**升级到 visionkit `0.2.0`**：虚拟背景和人像打码需要授权码，没有授权码时画面右下角有「SeaStart 未授权」水印，见 [功能授权](/zh/rtc/feature-license)。暂时拿不到授权码的 App 可先留在 `0.1.0`。
</Warning>

## 1. 添加依赖

```groovy
dependencies {
    implementation 'cn.seastart.meeting:meeting:2.1.3'
    implementation 'cn.seastart.rtc:visionkit:0.2.0'
}
```

- 需 Meeting `2.1.0` 及以上。visionkit `0.2.0` 要求 RTC `2.1.2` 及以上，Gradle 会自动把会议 SDK 带入的 RTC 升到该版本，不需要升级会议 SDK。工程里用 `force` 或 `strictly` 固定过 RTC 版本的，请改为 `2.1.2`。
- 人像分割模型（`selfie_segmenter_fixed.onnx`）需要应用自带（例如放进 `assets`），装载时读出字节传入。模型文件请向 SeaStart 技术支持获取。

## 2. 开启与关闭

```kotlin
import cn.seastart.rtc.visionkit.VirtualBackgroundProcessor

private val vb = VirtualBackgroundProcessor(license = "SKL1.xxxx")

fun enableVirtualBackground(context: Context, meetingEngine: MeetingEngine) {
    // 1. 装载模型：返回 0 表示成功，模型为空时返回 102029
    val model = context.assets.open("selfie_segmenter_fixed.onnx").readBytes()
    if (vb.install(model) != 0) return
    // 2. 设置效果：虚化、换背景、打码三者互斥，后调用的生效
    vb.setBlur(5)                     // 或 vb.setImage(bitmap)、vb.setAnonymize()
    // 3. 打开总开关：未装载时返回 102028
    vb.setEnabled(true)
    // 4. 挂到会议层：init 前后、入会前后都可以，配置一次即可
    meetingEngine.setVideoCaptureProcessor(vb)
}

fun disableVirtualBackground(meetingEngine: MeetingEngine) {
    meetingEngine.setVideoCaptureProcessor(null)   // 摘掉处理器，画面回到摄像头原始画面
}
```

运行时切换效果或临时关闭，直接调插件，不需要重新挂载：

```kotlin
vb.setImage(bitmap)    // 换成背景图（按 cover 裁剪不拉伸）
vb.setAnonymize()      // 换成人像打码
vb.setEnabled(false)   // 临时关闭：零开销直通，处理器仍挂着
```

## 3. 会议层的行为

- **配置一次一直生效**：挂上后，每次开摄像头（会前预览、会中发布）、切换摄像头、断线重连都自动生效，不需要业务重新下发。效果配置保存在插件对象里，不会因为摄像头重建而丢失。
- **设置会一直保留**：`release()` 后设置仍保留，重新初始化时自动挂上；不再需要时传 `null`。
- **SDK 持有强引用**：替换或传 `null` 清除时，旧处理器会在采集帧线程上收到 `releaseOnProcessThread()` 释放 GPU 资源；插件对象本身可以继续使用，重新挂上即可。
- 虚拟背景是本地预处理，与会议状态无关：入会前、入会后都能设，也不受主持人关摄像头等会控动作影响。
- 只处理摄像头画面，不处理屏幕共享。本地预览与其他成员看到的是同一份处理后的画面。

## 人像打码与授权

打码的样式、强度、保密规则见 SRTC 文档 [人像打码](/zh/rtc/android/advanced/virtual-background#人像打码)，授权码的获取与状态码见 [功能授权](/zh/rtc/feature-license)。

<Warning>
打码没有开启成功时，画面是原始画面。不能露出本人的场景，请在**打开摄像头之前**完成 `install`、`setAnonymize`、`setEnabled(true)` 和 `setVideoCaptureProcessor`，并检查 `install` 与 `setEnabled` 都返回 `0`；否则不要打开摄像头。
</Warning>

## 从 2.0.x 迁移

1. 加依赖 `cn.seastart.rtc:visionkit:0.2.0`
2. 按下表把 `MeetingEngine` 上的调用改到插件对象上，方法一一对应
3. 调用 `meetingEngine.setVideoCaptureProcessor(vb)` 挂上

| 2.0.x（`MeetingEngine` 上） | 2.1.0 起（`VirtualBackgroundProcessor` 上） |
| --- | --- |
| `installVirtualBackground(model)` | `install(model)`，然后 `setVideoCaptureProcessor(vb)` 挂上 |
| `uninstallVirtualBackground()` | `uninstall()`，或直接 `setVideoCaptureProcessor(null)` |
| `enabledVirtualBackground(enabled)` | `setEnabled(enabled)` |
| `setVirtualBackgroundBlur(level)` | `setBlur(level)` |
| `setVirtualBackgroundImage(bitmap)` | `setImage(bitmap)` |
| `setVirtualBackgroundInferenceInterval(n)` | `setInferenceInterval(n)` |
| `setVirtualBackgroundMaskSync(on)` | `setMaskSync(on)` |
| `isVirtualBackgroundEnabled()` | `isEnabled()` |

插件方法返回的错误码与旧接口一致（`102028`、`102029`）；旧接口在 SDK 未就绪时返回的 `MeetingErrorCode.INVALID_STATE` 不再出现，插件不依赖 SDK 是否初始化。以前会议层在切换摄像头、重连后自动补发配置的逻辑已不需要，配置在插件对象里不会丢。

## 4. 自定义处理器

`setVideoCaptureProcessor` 接受任何实现 RTC `VideoCaptureProcessor` 接口的处理器，美颜、水印都可以挂，接口约定见 SRTC 文档 [自己实现处理器](/zh/rtc/android/advanced/virtual-background#6-自己实现处理器)。同一时刻只能挂一个处理器。
