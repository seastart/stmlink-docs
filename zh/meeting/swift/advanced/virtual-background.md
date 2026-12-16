---
title: "虚拟背景与人像打码"
description: "Swift SMeeting 会议 SDK 的虚拟背景与人像打码：引入 SRTC 可选插件 SRTCVisionKit 后挂进 meeting.defaultVideoProcessors，iOS 与 macOS 都可用；本页交代依赖怎么声明、设置授权码、打码场景下确认生效后再开摄像头、为什么关开摄像头不用自己补，以及从 1.15.x 迁移"
---

虚拟背景在摄像头采集链路上做人像分割，把人像之外的区域替换成虚化或指定图片；人像打码则反过来，给人像打上马赛克或高斯模糊。两项都是收费功能，需要授权码，见 [功能授权](/zh/rtc/feature-license)。

`1.16.0` 起会议层**不再提供虚拟背景专用接口**：虚拟背景是音视频层 SRTC 的可选插件 `SRTCVisionKit`，业务自己引入后，把它挂进会议层的 `meeting.defaultVideoProcessors` 即可。**iOS 与 macOS 都可用**（`1.7.0` ～ `1.15.x` 仅 iOS）。不用虚拟背景的 App 不需要引入插件。

<Note>
状态是**整机一份**（用 `SRTCVirtualBackground.shared`），设置同时作用于全部会议与频道。同时加入多个房间时，不存在「只给某一个房间开虚拟背景」的用法。

挂进 `meeting.defaultVideoProcessors` 后，`requestOpenCamera()` 每次新建的摄像头轨道都会自动带上，所以会中**关掉摄像头再打开不需要自己补**；切换摄像头时 SDK 会通知插件清掉帧间状态，同样不用处理。
</Note>

<Warning>
**从 1.15.x 升级**：`SMeetingEngine` 上的 `installVirtualBackground` 等虚拟背景接口已删除，升级后编译失败。迁移见文末 [从 1.15.x 迁移](#从-1-15-x-迁移)。
</Warning>

<Warning>
**升级到 `1.20.0`**：虚拟背景和人像打码需要授权码，没有授权码时画面右下角有「SeaStart 未授权」水印，见 [功能授权](/zh/rtc/feature-license)。暂不升级请把依赖用 `exact` 固定在 SMeeting `1.19.0`、SRTC `1.14.0`。
</Warning>

---

### step 1：**声明依赖**

`SRTCVisionKit` 是音视频层 `srtc-swift-sdk` 的产品，而 SwiftPM 不允许使用传递依赖的产品，所以除了 SMeeting 之外要**再声明一次 `srtc-swift-sdk`**，版本与 SMeeting 内部锁定的 SRTC 一致：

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
            .product(name: "SRTCVisionKit", package: "srtc-swift-sdk"),
        ]
    ),
]
```

推理运行时与人像分割模型都已打包在插件里，不需要额外拷贝资源。做 iOS 全屏屏幕共享时已经声明过的那条 `srtc-swift-sdk` 依赖可以共用，不要重复声明。SMeeting 各版本锁定的 SRTC 版本见 [更新日志](/zh/meeting/swift/changelog)。

---

### step 2：**装载并挂到会议层**

建议在需要用到虚拟背景前装载，例如进入会议页面时。`modelPath` 传 `nil` 使用插件内置的人像分割模型。

```swift
import SMeeting
import SRTCVisionKit

let vb = SRTCVirtualBackground.shared
vb.setLicense("SKL1.xxxx")                        // 装载前后都可以设置

/// 装载会加载模型并建立推理会话，耗时百毫秒级 —— 不要在主线程或采集线程调
Task.detached(priority: .userInitiated) {
    do {
        try vb.install()                          // modelPath 传 nil 用内置模型
    } catch {
        print("虚拟背景装载失败:", error.localizedDescription)
    }
}

/// 挂进会议层的默认处理器管线：此后开摄像头自动带上；未开启时零开销直通，可以一直挂着
meeting.defaultVideoProcessors = [vb]
```

`defaultVideoProcessors` 只影响**此后新建**的摄像头轨道。挂上时摄像头已经开着的，还要把它追加到当前轨道上：

```swift
meeting.cameraTrack?.videoProcessors.append(vb)
```

抛出的错误（来自音视频层的 `SRTCError`）：

| **错误** | **说明** |
| --- | --- |
| `virtualBackgroundAlreadyInstalled` | 组件已装载，本次指令被丢弃 |
| `virtualBackgroundModelNotFound(String)` | 模型文件不存在，检查 `modelPath` |
| `virtualBackgroundSessionFailed(String)` | 推理会话创建失败，属于运行环境问题 |

---

### step 3：**设置效果并开启**

背景虚化、背景替换与人像打码**互斥，后调用的生效**；在装载前调用也会被记住，装载完成后自动生效。装载后默认**不开启**，需要显式打开，关闭后是零开销直通。

```swift
/// 背景虚化，level 取值 1~10，默认 5（超出范围会被收敛到边界值）
vb.setBlur(level: 5)

/// 或背景替换，按 cover 裁剪不拉伸；传 nil 表示取消替换回到虚化
vb.setBackgroundImage(SRTCNativeImage(named: "background"))

/// 或人像打码：默认马赛克、强度 5、只打人像
vb.setAnonymize()

/// 总开关；组件未装载时开启会抛 virtualBackgroundNotInstalled
try vb.setEnabled(true)
```

`SRTCNativeImage` 是平台原生图片类型的别名（iOS 上是 `UIImage`、macOS 上是 `NSImage`），来自 `SRTC` 模块。

<Note>
虚拟背景是本地预处理，与会议状态无关：**入会前、入会后都能设**，也不受主持人静音 / 关摄像头等权限动作影响。摄像头没开时设置同样会被记住，开了摄像头就能看到效果。
</Note>

<Warning>
**没有装载、正在装载、或还没有 `setEnabled(true)` 时，画面是原始画面。** 不能露出本人的场景，请等 `install()`、`setAnonymize()`、`setEnabled(true)` 全部成功并挂进 `defaultVideoProcessors` 后，再调用 `requestOpenCamera()`；任何一步抛错都不要打开摄像头。打码的参数与保密规则见音视频层的 [人像打码](/zh/rtc/swift/advanced/virtual-background#人像打码)。
</Warning>

---

### step 4：**低端机保帧率（可选）**

默认每帧都跑一次人像分割。低端机上可以调大推理间隔，用蒙版复用换帧率；此时再按需打开蒙版对齐消除拖影。

```swift
vb.inferenceInterval = 2      // 分割每 N 帧跑一次（合成仍每帧跑），默认 1
vb.maskSync = true            // 蒙版对齐，默认 false；推理间隔为 1 时开不开没有区别
```

参数含义与按时间节流的 `inferenceIntervalMs` 见音视频层的 [虚拟背景](/zh/rtc/swift/advanced/virtual-background) 第 5 步。

---

### step 5：**卸载**

不再使用时卸载，释放推理会话与相关缓冲。已设置的效果参数不会被清掉，下次装载后仍然生效。

```swift
vb.uninstall()
meeting.defaultVideoProcessors = []   // 需要时把它从管线摘掉
```

---

### 出错时丢帧，不会闪出真实背景

分割失败或输出缓冲池被耗尽时，插件**丢掉这一帧**，而不是把未处理的摄像头原始画面送出去——那会把真实背景闪给其它成员。代价是对端看到画面短暂卡顿。

丢帧计数与只读状态都在 `SRTCVirtualBackground.shared` 上（`droppedFrameCount`、`isInstalled`、`isEnabled`、`effect`、`blurLevel`），可用于把面板控件回填成插件的真实状态。

---

### 本地预览与推流的一致性

虚拟背景开启时，本地预览显示的就是处理后的画面，与其它成员看到的是同一份数据；关闭后本地预览回到摄像头原始画面。

更底层的用法（把虚拟背景挂到自定义视频轨道、自己接管采集时清帧间状态）见音视频层的 [虚拟背景](/zh/rtc/swift/advanced/virtual-background)。

---

### 从 1.15.x 迁移

1. 按 step 1 声明 `srtc-swift-sdk` 依赖并给 App target 加上 `SRTCVisionKit`，代码里 `import SRTCVisionKit`
2. 按下表把调用改到 `SRTCVirtualBackground.shared` 上
3. 把它挂进 `meeting.defaultVideoProcessors`（以前开启后自动作用于摄像头，不需要这一步）

| **1.15.x（`SMeetingEngine` 上）** | **1.16.0 起（`SRTCVirtualBackground.shared` 上）** |
| --- | --- |
| `installVirtualBackground(modelPath:)` | `install(modelPath:)` |
| `uninstallVirtualBackground()` | `uninstall()` |
| `enableVirtualBackground(_:)` | `setEnabled(_:)` |
| `isVirtualBackgroundEnabled` | `isEnabled` |
| `setVirtualBackgroundBlur(level:)` | `setBlur(level:)` |
| `setVirtualBackgroundImage(_:)` | `setBackgroundImage(_:)` |
| `setVirtualBackgroundInferenceInterval(_:)` | `inferenceInterval` 属性 |
| `setVirtualBackgroundMaskSync(_:)` | `maskSync` 属性 |
| `virtualBackground` | `SRTCVirtualBackground.shared` |

错误类型与取值不变。以前为 macOS 加的 `#if os(iOS)` 可以去掉。

---

### 相关页面

+ [集成方式](/zh/meeting/swift/integration) —— 系统要求与集成步骤
+ [SMeetingEngine](/zh/meeting/swift/api-reference/SMeetingEngine#defaultvideoprocessors) —— `defaultVideoProcessors` 的说明
+ [音视频层的虚拟背景](/zh/rtc/swift/advanced/virtual-background) —— 插件完整接口、诊断信息与自定义轨道用法
