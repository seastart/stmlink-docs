---
title: "虚拟背景与人像打码"
description: "Swift SRTC 音视频 SDK 的虚拟背景与人像打码：可选插件 SRTCVisionKit，iOS 与 macOS 都可用；本页交代如何引入插件、挂进 defaultVideoProcessors、设置授权码、打码场景下确认生效后再开摄像头、低端机保帧率的参数，以及从 1.10.x 的 SRTCEngine 接口迁移"
---

虚拟背景在摄像头采集链路上做人像分割，把人像之外的区域替换成虚化或指定图片；人像打码则反过来，给人像打上马赛克或高斯模糊。两项都是收费功能，需要授权码，见 [授权](#授权)。

`1.11.0` 起虚拟背景是**可选插件 `SRTCVisionKit`**（与 SDK 同一个包里的另一个产品），**iOS 与 macOS 都可用**。SRTC 本体不再包含它，不用虚拟背景的 App 不需要引入。插件与 Web、Android 端使用同一份算法和模型。

<Note>
插件提供一个 `VideoProcessor` 实现 `SRTCVirtualBackground`，状态是**整机一份**（用 `SRTCVirtualBackground.shared`）：一个推理会话几十 MB、装载上百毫秒，多个引擎实例、多条轨道共用同一份配置。

把它挂进 `srtc.defaultVideoProcessors` 后，**此后新建的摄像头轨道都会自动带上**。未开启时是零开销直通，可以一直挂着，用开关控制即可。

**切前后摄像头、切换摄像头设备后不用做任何事**：SDK 会通知插件清掉帧间状态并继续生效。
</Note>

<Warning>
**从 1.10.x 升级**：`SRTCEngine` 上的 `installVirtualBackground` 等虚拟背景接口已删除，升级后编译失败。改为引入 `SRTCVisionKit` 并挂进 `defaultVideoProcessors`，接口对照见文末 [从 1.10.x 迁移](#从-1-10-x-迁移)。
</Warning>

<Warning>
**升级到 `1.15.0`**：虚拟背景和人像打码需要授权码，没有授权码时画面右下角有「SeaStart 未授权」水印，见 [授权](#授权)。暂不升级请把依赖用 `exact` 固定在 `1.14.0`。
</Warning>

---

### step 1：**引入插件**

在 `Package.swift` 的 App target 中加上 `SRTCVisionKit` 产品（与 `SRTC` 同一个包，人像打码与授权码需 `1.15.0` 及以上）：

```swift
dependencies: [
    .package(url: "https://github.com/seastart/srtc-swift-sdk.git", from: "1.15.0")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "SRTC", package: "srtc-swift-sdk"),
            .product(name: "SRTCVisionKit", package: "srtc-swift-sdk")
        ]
    )
]
```

Xcode 工程在 `File > Add Package Dependencies...` 里多勾选一个 `SRTCVisionKit` 即可。推理运行时与人像分割模型都已打包在插件里，不需要额外声明依赖或拷贝资源。平台下限与 SDK 一致（iOS 16 / macOS 12.3）。

---

### step 2：**装载并挂到引擎上**

建议在需要用到虚拟背景前装载，例如进入会议页面时。`modelPath` 传 `nil` 使用插件内置的人像分割模型。

```swift
import SRTC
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

/// 挂进默认处理器管线：此后新建的摄像头轨道自动带上
srtc.defaultVideoProcessors = [vb]
```

`defaultVideoProcessors` 只影响**此后新建**的轨道。挂上时摄像头已经开着的，还要把它追加到那条轨道上：

```swift
cameraTrack.videoProcessors.append(vb)
```

抛出的错误（`SRTCError`）：

| **错误** | **说明** |
| --- | --- |
| `virtualBackgroundAlreadyInstalled` | 组件已装载，本次指令被丢弃 |
| `virtualBackgroundModelNotFound(String)` | 模型文件不存在，检查 `modelPath` |
| `virtualBackgroundSessionFailed(String)` | 推理会话创建失败，属于运行环境问题 |

---

### step 3：**设置背景效果**

背景虚化、背景替换与[人像打码](#人像打码)**互斥，后调用的生效**。这些接口在装载前调用也会被记住，装载完成后自动生效，因此不必关心与 `install()` 的先后顺序。

```swift
/// 设置背景虚化，level 取值 1~10，默认 5（超出范围会被收敛到边界值）
vb.setBlur(level: 5)

/// 设置背景替换，按 cover 裁剪不拉伸；传 nil 表示取消替换回到虚化
vb.setBackgroundImage(SRTCNativeImage(named: "background"))
```

`SRTCNativeImage` 是平台原生图片类型的别名（iOS 上是 `UIImage`、macOS 上是 `NSImage`），另有一个接收 `CGImage` 的重载。

---

### step 4：**开启或关闭虚拟背景**

装载后默认**不开启**，需要显式打开。关闭后是零开销直通：处理器原样放行，不跑推理也不做合成。

```swift
try vb.setEnabled(true)

/// 查询开启状态
let enabled = vb.isEnabled
```

组件未装载时开启会抛 `virtualBackgroundNotInstalled`。关闭时会清掉帧间状态，下次开启从首帧重新收敛，不会闪出过期蒙版。

---

### step 5：**低端机保帧率（可选）**

默认每帧都跑一次人像分割。低端机上可以调大推理间隔，用蒙版复用换帧率；此时再按需打开蒙版对齐消除拖影。

```swift
/// 分割每 N 帧跑一次（合成仍每帧跑），默认 1
vb.inferenceInterval = 2

/// 蒙版对齐，默认 false
vb.maskSync = true
```

| **属性** | **默认值** | **说明** |
| --- | :---: | --- |
| `inferenceInterval` | `1` | 每 N 帧跑一次分割，小于 1 按 1 处理。调大可降低推理开销，代价是快速运动时蒙版跟随变慢 |
| `inferenceIntervalMs` | `0` | 两次推理之间的最小间隔（毫秒），`0` 表示不额外限制。与 `inferenceInterval` 同时生效（都满足才推理） |
| `maskSync` | `false` | 开启后非推理帧不重新合成，画面与蒙版永远同一时刻，消除挥手时的错位拖影，代价是画面更新率降到蒙版率 |

<Note>
`inferenceInterval` 为 `1` 且 `inferenceIntervalMs` 为 `0` 时，`maskSync` 开与不开没有任何区别——那时每帧都拿当前帧推理并当场合成，本来就是对齐的。它只在调大推理间隔后才起作用。
</Note>

帧率不稳时按帧数节流管不住实际推理频率，可以改按时间节流：

```swift
vb.inferenceIntervalMs = 66   // 推理最快 ~15 次/秒
```

---

### step 6：**卸载虚拟背景组件**

不再使用时卸载，释放推理会话与相关缓冲。已设置的效果参数不会被清掉，下次装载后仍然生效。

```swift
vb.uninstall()
```

卸载后处理器仍挂在管线里，此时原样放行画面；要从管线摘掉，把它从 `defaultVideoProcessors`（以及已有轨道的 `videoProcessors`）里移除。

---

### 人像打码

给画面中的人打上马赛克或高斯模糊，背景保持清晰，用于匿名评审、保护出镜人身份等场景。自 `1.15.0` 起提供，同样需要装载并开启：

```swift
vb.setAnonymize()                                          // 默认：马赛克、强度 5、只打人像
vb.setAnonymize(style: .blur, level: 8, target: .frame)    // 高斯模糊，整个画面
```

| 参数 | 取值 | 默认 | 说明 |
| --- | --- | --- | --- |
| `style` | `.mosaic` / `.blur` | `.mosaic` | 马赛克或高斯模糊 |
| `level` | 1 ~ 10 | `5` | 打码强度，越大色块越大、越模糊。低于 3 时仍可能辨认出本人 |
| `target` | `.person` / `.frame` | `.person` | 只打人像（轮廓外扩一圈），或整个画面 |

为了不露出本人，打码模式下：

+ **还没识别出人像时打整个画面**：刚开启、或人像识别停顿约 1 秒以上时，自动改为整画面打码，恢复后再回到只打人像。
+ **处理不了的帧直接丢弃**，不会退回原始画面。
+ **装载失败时输出黑色画面**，直到重新装载成功、改用虚化或背景图，或关闭开关。

<Warning>
**没有装载、正在装载、或还没有 `setEnabled(true)` 时，画面是原始画面。** 打码场景请等下面的步骤全部成功后，再打开摄像头和发布：

```swift
/// 抛错时打码没有生效，不要打开摄像头
func enableAnonymize() async throws {
    try await Task.detached(priority: .userInitiated) {
        let vb = SRTCVirtualBackground.shared
        if !vb.isInstalled { try vb.install() }
        vb.setAnonymize()
        try vb.setEnabled(true)
    }.value
    srtc.defaultVideoProcessors = [SRTCVirtualBackground.shared]
}
```

`setEnabled(false)`、`uninstall()` 会回到原始画面；`setBlur`、`setBackgroundImage` 会退出打码。
</Warning>

---

### 授权

虚拟背景（`vb`）和人像打码（`anon`）分别授权，同一个授权码可以同时包含两项。授权码的获取、绑定规则与状态码见 [功能授权](/zh/rtc/feature-license)。

```swift
vb.setLicense("SKL1.xxxx")      // 装载前后都可以设置；传 nil 清除
vb.licenseStatus("vb")          // 0 有效；未装载时为 1
vb.licenseStatus("anon")
```

插件自动使用 SDK 当前连接的 SRTC 服务器地址校验，入会前设置的，入会后自动重新校验。

---

### 出错时丢帧，不会闪出真实背景

分割失败或输出缓冲池被耗尽时，插件**丢掉这一帧**，而不是把未处理的摄像头原始画面送出去——那会把真实背景闪给对端，对虚拟背景来说是隐私事故。代价是对端看到画面短暂卡顿。

丢帧计数可以直接读，持续增长说明分割一直失败、或者你的处理器链下游在跨帧扣留输出缓冲：

```swift
print(vb.droppedFrameCount)
```

`SRTCVirtualBackground` 还提供 `isInstalled`、`isEnabled`、`effect`、`blurLevel` 等只读状态，用于把 UI 与插件的真实状态对齐（例如面板重新打开时回填控件）。

---

### 屏幕共享与自定义视频轨道

`defaultVideoProcessors` 只作用于摄像头轨道。屏幕共享、自定义视频轨道默认**不过**虚拟背景——要给它们加效果，把这个实例放进那条轨道的 `videoProcessors` 即可：

```swift
customTrack.videoProcessors = [vb]
```

自己接管采集（`LocalVideoTrack` + 自定义采集器）时，采集链路重建后需要手动清一次帧间状态，否则时域平滑仍压着旧画面的蒙版：

```swift
vb.reset()      // 只清帧间状态，配置不受影响
```

摄像头轨道不需要这一步：切换摄像头时 SDK 会调用管线里各处理器的 `videoSourceDidChange()`，插件在其中自动清理。

---

### 本地预览与推流的一致性

虚拟背景开启时，本地预览显示的就是处理后的画面，与对端看到的是同一份数据（预览走 `track.addRenderer()`，渲染的是处理器之后的帧）；关闭后本地预览回到摄像头原始画面。

---

### 性能开销

算法实现与 Objective-C 版同源（同一份人像分割 + 蒙版后处理），单帧耗时量级可参考 [iOS SDK 的虚拟背景](/zh/rtc/ios/advanced/virtual-background#性能开销)实测数据。真机上先按默认参数（每帧分割）测一轮，超出帧预算再按 step 5 调大推理间隔。

---

### 从 1.10.x 迁移

`1.10.x` 及更早，虚拟背景内置在 `SRTC` 里、接口挂在 `SRTCEngine` 上，开启后自动作用于所有摄像头轨道。`1.11.0` 起改为插件，迁移分三步：

1. App target 加上 `SRTCVisionKit` 产品，代码里 `import SRTCVisionKit`
2. 按下表把调用改到 `SRTCVirtualBackground.shared` 上
3. 把它挂进 `srtc.defaultVideoProcessors`（以前不需要这一步）

| **1.10.x（`SRTCEngine` 上）** | **1.11.0 起（`SRTCVirtualBackground.shared` 上）** |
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
| 开启后自动作用于所有摄像头轨道 | 挂进 `srtc.defaultVideoProcessors`（或轨道的 `videoProcessors`） |

错误类型与取值不变，仍是 `SRTCError` 的四个 `virtualBackground*`。`1.7.0` ～ `1.10.x` 在 macOS 上没有虚拟背景，为此加的 `#if os(iOS)` 可以去掉。

---

### 相关页面

+ [集成方式](/zh/rtc/swift/integration) —— 系统要求与集成步骤
+ [错误码](/zh/rtc/swift/error-codes) —— `SRTCError` 的虚拟背景相关取值
+ [自定义推流](/zh/rtc/swift/advanced/custom-track) —— 自己接管采集时的处理器链
