---
title: "虚拟背景与人像打码"
description: "iOS SRTC 音视频 SDK 的虚拟背景与人像打码：人像分割后做背景虚化、背景替换或给人像打马赛克；本页交代授权码怎么设置、打码场景下确认生效后再开摄像头、与美颜的先后顺序、低端机保帧率的两个参数、真机实测的单帧耗时与 CPU 占用，以及必须补上的 onnxruntime 依赖"
---

<Warning>
**本 SDK 已停止维护。** Objective-C 版 `RTCEngineKit` 自 2026-12-19 起不再新增功能、不再修复问题，本页仅供存量工程参考。新接入与现有工程请迁移到 [SRTC Swift SDK](/zh/rtc/swift/integration)（同时支持 iOS 与 macOS）。
</Warning>
虚拟背景在摄像头采集链路上做人像分割，把人像之外的区域替换成虚化或指定图片；人像打码则反过来，给人像打上马赛克或高斯模糊。两项可能需要购买授权，请联系 SeaStart，设置方法见 [授权](#授权)；它与美颜的授权密钥不是同一个。

<Note>
虚拟背景与美颜作用于同一条共享摄像头采集链路，设置对全部频道实例同时生效。

两者同时开启时顺序固定为**美颜在前、虚拟背景在后**：人像分割的输入是美颜后的图，边缘才与最终画面一致。
</Note>

<Warning>
虚拟背景依赖 `onnxruntime`，SDK 内部只保留其未定义符号，由接入 App 在链接期解决。使用 CocoaPods 集成时依赖由 podspec 带入，需要在 `Podfile` 里指定下载来源；最低系统要求为 iOS 16.0，详见 [集成方式](/zh/rtc/ios/integration)。
</Warning>

<Warning>
**升级到 `3.4.0`**：虚拟背景和人像打码需要授权码，没有授权码时画面右下角有「SeaStart 未授权」水印，见 [授权](#授权)。暂不升级请固定在 `3.3.0`。
</Warning>

### step 1：**装载虚拟背景组件**

建议在需要用到虚拟背景前装载，例如进入会议页面时。`modelPath` 传 `nil` 使用 SDK 内置的人像分割模型。

```objectivec
/// 装载虚拟背景组件
/// @param modelPath 人像分割模型文件路径，传 nil 使用内置模型
RTCEngineError error = [[RTCEngineKit sharedEngine] installVirtualBackground:nil];
```

返回值说明：

| **返回值** | **说明** |
| --- | --- |
| RTCEngineErrorOK | 装载成功 |
| RTCEngineErrorVirtualBackgroundAlreadyInstalled（`103027`） | 组件已装载，本次指令被丢弃 |
| RTCEngineErrorVirtualBackgroundModelNotFound（`103029`） | 模型文件不存在或无效，检查 `modelPath` |
| RTCEngineErrorVirtualBackgroundSessionFailed（`103030`） | 推理会话创建失败，属于运行环境问题 |

<Note>
以上专用错误码自 `3.2.0` 起返回；`3.1.x` 中这三种情况分别返回 `RTCEngineErrorConflict`、`RTCEngineErrorNotFound`、`RTCEngineErrorSystemError`，升级时需改写对应分支，详见[更新日志](/zh/rtc/ios/changelog)。
</Note>

### step 2：**设置背景效果**

背景虚化、背景替换与[人像打码](#人像打码)**互斥，后调用的生效**。这些接口在装载前调用也会被记住，装载完成后自动生效，因此不必关心与 `installVirtualBackground:` 的先后顺序。

```objectivec
/// 设置背景虚化
/// @param level 虚化等级，取值范围 1-10，默认 5（超出范围会被收敛到边界值）
[[RTCEngineKit sharedEngine] setVirtualBackgroundBlur:5];

/// 设置背景替换
/// @param image 背景图片，按 cover 裁剪不拉伸；传 nil 表示取消替换回到虚化
[[RTCEngineKit sharedEngine] setVirtualBackgroundImage:[UIImage imageNamed:@"background"]];
```

### step 3：**开启或关闭虚拟背景**

装载后默认**不开启**，需要显式打开。关闭后是零开销直通，不再跑推理。

```objectivec
/// 虚拟背景功能开关
/// @param enabled YES-开启 NO-关闭
[[RTCEngineKit sharedEngine] enabledVirtualBackground:YES];

/// 获取虚拟背景开启状态
BOOL enabled = [[RTCEngineKit sharedEngine] isVirtualBackgroundEnabled];
```

组件未装载时开启会返回 `RTCEngineErrorVirtualBackgroundNotInstalled`（`103028`，`3.1.x` 中为 `RTCEngineErrorConflict`）。关闭时会清掉帧间状态，下次开启从首帧重新收敛，不会闪出过期蒙版。

### step 4：**低端机保帧率（可选）**

默认每帧都跑一次人像分割。低端机上可以调大推理间隔，用蒙版复用换帧率；此时再按需打开蒙版对齐消除拖影。

```objectivec
/// 设置分割推理间隔
/// @param interval 分割每 N 帧跑一次（合成仍每帧跑），默认 1
[[RTCEngineKit sharedEngine] setVirtualBackgroundInferenceInterval:2];

/// 设置蒙版对齐
/// @param enabled YES-开启 NO-关闭，默认 NO
[[RTCEngineKit sharedEngine] setVirtualBackgroundMaskSync:YES];
```

| **参数** | **默认值** | **说明** |
| --- | :---: | --- |
| inferenceInterval | `1` | 每 N 帧跑一次分割，小于 1 按 1 处理。调大可降低推理开销，代价是快速运动时蒙版跟随变慢 |
| maskSync | `NO` | 开启后非推理帧不重新合成，画面与蒙版永远同一时刻，消除挥手时的错位拖影，代价是画面更新率降到蒙版率 |

<Note>
`inferenceInterval` 为 `1` 时，`setVirtualBackgroundMaskSync:` 开与不开没有任何区别——它只在调大推理间隔后才起作用。
</Note>

### 性能开销

自 `3.1.1` 起人像分割固定走 CPU 推理，不再启用 CoreML。该模型只有 256×256，算子无法被 CoreML 完整承接，每帧在 CPU 与 CoreML 之间反复搬运数据的开销超过省下的算力，实测是负优化。

iPhone XS Max / iOS 18.7.9 实测（720p@25fps 采集，300 帧均值，`inferenceInterval` 为默认 `1`）：

| **指标** | **3.1.0** | **3.1.1** |
| --- | :---: | :---: |
| 单帧总耗时 | 53.17 ms | 20.61 ms |
| 其中人像分割推理 | 41.66 ms | 6.06 ms |
| `installVirtualBackground:` 耗时 | 1271 ms | 130 ms |
| 进程 CPU 占用 | 172% | 63% |
| 内存占用 | 83 MB | 58.6 MB |

`3.1.0` 上单帧 53 ms 已超出 25 fps 的 40 ms 预算，会把编码器拖到丢帧；`3.1.1` 在该机型上默认每帧跑分割即可满足 25 fps，`inferenceInterval` 通常不需要调大，更低端机型仍建议按上一节实测后再决定。

### step 5：**卸载虚拟背景组件**

不再使用时卸载，释放推理会话与相关缓冲。

```objectivec
/// 卸载虚拟背景组件
[[RTCEngineKit sharedEngine] uninstallVirtualBackground];
```

引擎销毁时会自动卸载，无需重复调用。

### 人像打码

给画面中的人打上马赛克或高斯模糊，背景保持清晰，用于匿名评审、保护出镜人身份等场景。自 `3.4.0` 起提供，同样需要装载并开启：

```objectivec
/// 设置人像打码
/// @param style 打码样式
/// @param level 打码强度，取值范围 1-10，建议 5
/// @param target 打码范围
[[RTCEngineKit sharedEngine] setVirtualBackgroundAnonymize:RTCAnonymizeStyleMosaic level:5 target:RTCAnonymizeTargetPerson];
```

| **参数** | **取值** | **说明** |
| --- | --- | --- |
| style | `RTCAnonymizeStyleMosaic` / `RTCAnonymizeStyleBlur` | 马赛克或高斯模糊 |
| level | 1 ~ 10 | 打码强度，越大色块越大、越模糊。低于 3 时仍可能辨认出本人 |
| target | `RTCAnonymizeTargetPerson` / `RTCAnonymizeTargetFrame` | 只打人像（轮廓外扩一圈），或整个画面 |

为了不露出本人，打码模式下：

+ **还没识别出人像时打整个画面**：刚开启、或人像识别停顿约 1 秒以上时，自动改为整画面打码，恢复后再回到只打人像。
+ **处理不了的帧直接丢弃**，不会退回原始画面。
+ **装载失败时输出黑色画面**，直到重新装载成功、改用虚化或背景图，或关闭开关。

<Warning>
**没有装载、或还没有开启时，画面是原始画面。** 打码场景请等下面的步骤全部成功后，再打开摄像头和发布：

```objectivec
/// 返回 NO 时打码没有生效，不要打开摄像头
- (BOOL)enableAnonymize {
    RTCEngineError error = [[RTCEngineKit sharedEngine] installVirtualBackground:nil];
    if (error != RTCEngineErrorOK && error != RTCEngineErrorVirtualBackgroundAlreadyInstalled) {
        return NO;
    }
    [[RTCEngineKit sharedEngine] setVirtualBackgroundAnonymize:RTCAnonymizeStyleMosaic level:5 target:RTCAnonymizeTargetPerson];
    return [[RTCEngineKit sharedEngine] enabledVirtualBackground:YES] == RTCEngineErrorOK;
}
```

关闭开关、卸载组件会回到原始画面；`setVirtualBackgroundBlur:`、`setVirtualBackgroundImage:` 会退出打码。
</Warning>

### 授权

虚拟背景和人像打码可能需要购买授权，请联系 SeaStart 获取授权码，再按下面的方式传入：

```objectivec
/// 设置授权码，装载前后都可以调用；传 nil 清除
[[RTCEngineKit sharedEngine] setVirtualBackgroundLicense:@"SKL1.xxxx"];

/// 查询授权状态，0 为有效；未装载时为 1
NSInteger status = [[RTCEngineKit sharedEngine] virtualBackgroundLicenseStatus:@"vb"];   // 或 @"anon"
```

SDK 自动使用当前连接的 SRTC 服务器地址校验，入会前设置的，入会后自动重新校验。

### 与美颜同时使用

两者相互独立装载、独立开关，可以只开其中一个。同时开启时处理顺序固定为美颜在前、虚拟背景在后。

```objectivec
/// 美颜：需要授权密钥
[[RTCEngineKit sharedEngine] installRenderModule:g_auth_package authDataSize:sizeof(g_auth_package) logLevel:RTCEngineLogLevelError];
/// 虚拟背景：使用 SKL1. 开头的授权码
[[RTCEngineKit sharedEngine] setVirtualBackgroundLicense:@"SKL1.xxxx"];
[[RTCEngineKit sharedEngine] installVirtualBackground:nil];
[[RTCEngineKit sharedEngine] enabledVirtualBackground:YES];
```

美颜或虚拟背景任一开启时，本地预览显示的是处理后的画面；两者都关闭时本地预览回到摄像头原始画面。美颜相关接口见 [视频美颜](/zh/rtc/ios/advanced/beauty)。
