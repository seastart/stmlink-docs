---
title: "虚拟背景"
description: "用可选插件 cn.seastart.rtc:visionkit 给摄像头开启虚拟背景（背景虚化 / 背景替换），不需要授权密钥：依赖引入、用 RTCEngine.setVideoCaptureProcessor 挂载、低端机保帧率参数、从 2.0.x 的 RTCEngine 接口迁移，以及自己实现 VideoCaptureProcessor"
---

`cn.seastart.rtc:visionkit` 是 SRTC 的视觉插件，当前提供虚拟背景：在摄像头采集链路上做人像分割，把人像之外的区域替换成虚化或指定图片。它是自研组件，**不需要授权密钥**，与 Web、iOS 端使用同一份算法和模型。

插件实现了 SDK 的 [`VideoCaptureProcessor`](/zh/rtc/android/types#videocaptureprocessor) 接口，通过 `RTCEngine.setVideoCaptureProcessor` 挂载即生效。插件是独立的可选依赖，自 RTC `2.1.0` 起提供，不用虚拟背景的 App 不需要引入它，包里也就不会带上推理运行时。

<Warning>
**从 2.0.x 升级**：`RTCEngine` 上的 `installVirtualBackground` 等 8 个虚拟背景接口已在 `2.1.0` 删除，升级后编译失败。迁移见下文 [从 2.0.x 迁移](#从-2-0-x-迁移)。
</Warning>

## 1. 添加依赖

```groovy
dependencies {
    implementation 'cn.seastart.rtc:rtc:2.1.0'
    implementation 'cn.seastart.rtc:visionkit:0.1.0'
}
```

- 插件会传递依赖 `cn.seastart.rtc:rtc`，要求 RTC `2.1.0` 及以上。
- 人像分割模型（`selfie_segmenter_fixed.onnx`）**不在插件里**，需要应用自带（例如放进 `assets`），装载时读出字节传入。模型文件请向 SeaStart 技术支持获取。

## 2. 开启与关闭

```kotlin
import cn.seastart.rtc.visionkit.VirtualBackgroundProcessor

private val vb = VirtualBackgroundProcessor()

fun enableVirtualBackground(context: Context, rtcEngine: RTCEngine) {
    // 1. 装载模型：返回 0 表示成功，模型为空时返回 102029
    val model = context.assets.open("selfie_segmenter_fixed.onnx").readBytes()
    if (vb.install(model) != 0) return
    // 2. 设置效果：背景虚化与背景替换互斥，后调用的生效
    vb.setBlur(5)                     // 或 vb.setImage(bitmap)
    // 3. 打开总开关：未装载时返回 102028
    vb.setEnabled(true)
    // 4. 挂到引擎上，入会前后都可以；Engine 级生效，配置一次即可
    rtcEngine.setVideoCaptureProcessor(vb)
}

fun disableVirtualBackground(rtcEngine: RTCEngine) {
    rtcEngine.setVideoCaptureProcessor(null)   // 摘掉处理器，画面回到摄像头原始画面
}
```

运行时切换效果或临时关闭，直接调插件，不需要重新挂载：

```kotlin
vb.setImage(bitmap)    // 换成背景图（按 cover 裁剪不拉伸）
vb.setBlur(8)          // 换回虚化，强度 1~10
vb.setEnabled(false)   // 临时关闭：零开销直通，处理器仍挂着
```

处理器挂上后，**开关摄像头、切换前后摄像头、断线重连重新发布、`releaseSDK()` 后重新 `initSDK()` 都自动生效**，不需要再补发配置。

## 3. 接口

| 接口 | 说明 |
| --- | --- |
| `VirtualBackgroundProcessor()` | 创建插件，包路径 `cn.seastart.rtc.visionkit` |
| `install(modelData: ByteArray?): Int` | 装载人像分割模型。`0` 表示成功；模型为空返回 `102029`（`RtcErrorCode.VIRTUAL_BACKGROUND_MODEL_NOT_FOUND`）。同一个模型数组重复调用不会重建推理会话 |
| `uninstall()` | 卸载，同时关闭总开关并清空模型与背景配置；GPU 资源在采集帧线程上自动回收 |
| `setEnabled(enabled: Boolean): Int` | 总开关。关闭时零开销直通，不做推理与合成。未装载就开启返回 `102028`（`RtcErrorCode.VIRTUAL_BACKGROUND_NOT_INSTALLED`） |
| `isEnabled(): Boolean` | 当前开关状态 |
| `setBlur(level: Int)` | 背景虚化，强度 `1~10`，默认 `5`，越界按边界收敛。与 `setImage` 互斥，后调用的生效 |
| `setImage(image: Bitmap?)` | 背景替换，按 cover 裁剪不拉伸；传 `null` 取消换图，回到原始画面（不会回到虚化）。与 `setBlur` 互斥，后调用的生效 |
| `setInferenceInterval(interval: Int)` | 每 N 帧跑一次人像分割，默认 `1`，小于 1 按 1 处理 |
| `setMaskSync(on: Boolean)` | 蒙版对齐，默认 `false` |

所有 `set` / `install` 接口都可以在任意线程调用，只改配置，在下一帧生效。

## 4. 低端机保帧率

默认每帧都跑一次人像分割。低端机上可以调大推理间隔，用蒙版复用换帧率；此时再按需打开蒙版对齐，消除快速挥手时的错位拖影（代价是画面更新率降到蒙版率）：

```kotlin
vb.setInferenceInterval(2)
vb.setMaskSync(true)
```

推理间隔为 `1` 时，蒙版对齐开与不开没有区别。这两个参数建议由应用按机型下发，不暴露给终端用户。

## 5. 注意事项

- 只处理摄像头画面，不处理屏幕共享与自定义视频轨道。本地预览与对端看到的是同一份处理后的画面。
- `setVideoCaptureProcessor` 全局只有一个处理器，作用于所有频道；`releaseSDK()` 不会清除它，不需要时请传 `null`。
- 背景图 `Bitmap` 由插件持有使用，使用期间不要主动 `recycle()`。

## 从 2.0.x 迁移

1. 加依赖 `cn.seastart.rtc:visionkit:0.1.0`
2. 按下表把 `RTCEngine` 上的调用改到插件对象上，方法一一对应
3. 调用 `rtcEngine.setVideoCaptureProcessor(vb)` 挂上（以前不需要这一步）

| 2.0.x（`RTCEngine` 上） | 2.1.0 起（`VirtualBackgroundProcessor` 上） |
| --- | --- |
| `installVirtualBackground(model)` | `install(model)`，然后 `setVideoCaptureProcessor(vb)` 挂上 |
| `uninstallVirtualBackground()` | `uninstall()`，或直接 `setVideoCaptureProcessor(null)` |
| `enabledVirtualBackground(enabled)` | `setEnabled(enabled)` |
| `setVirtualBackgroundBlur(level)` | `setBlur(level)` |
| `setVirtualBackgroundImage(bitmap)` | `setImage(bitmap)` |
| `setVirtualBackgroundInferenceInterval(n)` | `setInferenceInterval(n)` |
| `setVirtualBackgroundMaskSync(on)` | `setMaskSync(on)` |
| `isVirtualBackgroundEnabled()` | `isEnabled()` |

错误码不变：`102028`（未装载）、`102029`（模型为空或无效），见 [错误码](/zh/rtc/android/error-codes)。

## 6. 自己实现处理器

`VideoCaptureProcessor` 接口也可以用来接入自己的视觉效果（美颜、水印等）。处理器在 SDK 采集帧线程上逐帧处理 I420 画面，处理位置在本地预览与编码推流分叉之前。

```kotlin
class MyProcessor : VideoCaptureProcessor {
    override fun process(frame: VideoCaptureFrame): VideoCaptureFrame {
        // frame.data 是 I420、未旋转的原始方向；返回宽高、朝向一致的帧，不处理时原样返回
        // 在采集帧线程同步调用，耗时直接决定帧率；返回后缓冲会被复用，不要持有 frame.data
        return frame
    }

    override fun releaseOnProcessThread() {
        // 处理器被替换或清除后、以及 releaseSDK 时在采集帧线程上调用，释放 EGL 等线程绑定资源
        // 之后若再收到 process（如重新 initSDK），按需重建即可
    }
}

rtcEngine.setVideoCaptureProcessor(MyProcessor())
```

- `process` 抛出的异常会被 SDK 捕获并记录，该帧按原样发送。
- 同一时刻只能挂一个处理器；要叠加多个效果，在一个处理器里自己串起来。
- 接口细节见 [RTCEngine.setVideoCaptureProcessor](/zh/rtc/android/api-reference/RTCEngine#setvideocaptureprocessor-processor) 与 [类型定义](/zh/rtc/android/types#videocaptureprocessor)。
