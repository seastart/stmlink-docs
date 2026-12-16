---
title: "功能授权（虚拟背景 / 人像打码 / 变声）"
sidebarTitle: "功能授权"
description: "虚拟背景、人像打码、变声三项收费功能的授权码（SKL1.）说明：绑定什么、怎么设置、未授权时的水印与提示音、授权状态码 0~6、永久授权的免费升级截止日与演示授权。画面出现「SeaStart 未授权」水印、变声有提示音，或升级视觉插件前读"
---

### 哪些功能需要授权

虚拟背景、人像打码、变声是三个独立的收费项，各对应授权码里的一项能力，可以任意组合购买：

| 功能 | 能力名 | 支持的端 |
| --- | --- | --- |
| 虚拟背景（背景虚化 / 背景替换） | `vb` | [Web](/zh/rtc/web/advanced/virtual-background)、[Android](/zh/rtc/android/advanced/virtual-background)、[Swift](/zh/rtc/swift/advanced/virtual-background)、[iOS（Objective-C）](/zh/rtc/ios/advanced/virtual-background) |
| 人像打码 | `anon` | 同上，与虚拟背景是同一个插件 |
| 变声 | `voice` | [Web](/zh/rtc/web/advanced/voice-changer)、[Android](/zh/rtc/android/advanced/voice-changer)、[Swift](/zh/rtc/swift/advanced/voice-changer) |

AI 降噪等其它功能**不需要**授权码。SMeeting 会议 SDK 使用同一批插件，授权规则相同。

---

### 获取授权码

授权码是一串以 `SKL1.` 开头的文本，请联系 SeaStart 获取。申请时提供要绑定的内容：

| 绑定项 | 适用 |
| --- | --- |
| SRTC 服务器地址 | 各端通用，用同一套服务的所有客户端都命中 |
| 网页域名 | Web |
| 应用包名，可同时限定签名证书 | Android |
| Bundle ID | iOS、macOS |
| 程序文件名（exe） | Windows 桌面程序 |

一个授权码可以写多项绑定，**任意一项匹配即可**。通常绑定 SRTC 服务器地址最省事，一个码各端通用。

---

### 设置授权码

在创建插件时传入，各端写法：

<CodeGroup>

```typescript Web
const vk = new VisionKitProcessor({ /* 其它选项 */ license: "SKL1.xxxx" });  // 虚拟背景、人像打码
const vc = new VoiceChangerProcessor({ license: "SKL1.xxxx" });              // 变声
```

```kotlin Android
val vb = VirtualBackgroundProcessor(license = "SKL1.xxxx")   // 虚拟背景、人像打码
val vc = VoiceChangerProcessor(license = "SKL1.xxxx")        // 变声
```

```swift Swift
SRTCVirtualBackground.shared.setLicense("SKL1.xxxx")         // 虚拟背景、人像打码
let vc = VoiceChangerProcessor(license: "SKL1.xxxx")         // 变声
```

```objectivec Objective-C
// 虚拟背景、人像打码；会议层用 [MeetingKit sharedInstance] 的同名方法
[[RTCEngineKit sharedEngine] setVirtualBackgroundLicense:@"SKL1.xxxx"];
```

</CodeGroup>

+ **离线校验，不联网**，内网和私有化环境可直接使用。
+ 插件自动取 SDK 当前连接的 SRTC 服务器地址，不需要业务传。入会前还没有服务器地址，只绑定了服务器地址的授权码此时会显示为「绑定不符」，**入会后自动重新校验**，不用重新挂载。
+ 网页在 `localhost` / `127.0.0.1` 下调试时不检查绑定，前提是授权码本身有效。

---

### 未授权时的表现

没有设置授权码或授权码无效时，**功能照常工作**，不会报错、也不会中断通话，只是多出提示：

| 功能 | 表现 |
| --- | --- |
| 虚拟背景、人像打码 | 画面右下角出现「SeaStart 未授权」水印，预览、对端和录制里都有 |
| 变声 | 输出里叠加提示音，每 30 秒一声 |

人像打码的遮挡和变声的效果不受授权影响：未授权时不会露出原始画面或原声。关闭对应功能后，水印或提示音也随之消失。

---

### 状态码

各端插件都提供查询方法，返回同一组取值：

| 取值 | 含义 | 处理建议 |
| --- | --- | --- |
| `0` | 有效 | — |
| `1` | 未设置授权码 | 传入授权码；插件还没开始处理时也返回它 |
| `2` | 授权码格式或签名无效 | 检查是否复制完整、有没有混入空格或换行 |
| `3` | 绑定不符 | 核对服务器地址、域名、包名 / Bundle ID；入会前查询到它属正常，入会后再查一次 |
| `4` | 演示授权已到期 | 联系 SeaStart 换正式授权 |
| `5` | 插件版本晚于授权的免费升级截止日 | 续期，或继续使用截止日之前发布的版本 |
| `6` | 授权码有效，但不含当前功能 | 联系 SeaStart 增加该项能力 |

| 端 | 虚拟背景 / 人像打码 | 变声 |
| --- | --- | --- |
| Web | `vk.licenseStatus("vb")`、`vk.licenseStatus("anon")` | `vc.licenseStatus` |
| Android | `vb.licenseStatus("vb")`、`vb.licenseStatus("anon")` | `vc.licenseStatus` |
| Swift | `SRTCVirtualBackground.shared.licenseStatus("vb")` 等 | `vc.licenseStatus`（枚举，`rawValue` 为上表取值） |
| Objective-C | `virtualBackgroundLicenseStatus:@"vb"` 等 | — |

建议入会并开启功能后查一次，把非 `0` 的结果记到业务日志。

---

### 有效期与升级

+ **正式授权永久有效**，其中包含一个**免费升级截止日**：截止日之前发布的插件版本可以一直使用；之后发布的新版需要续期，旧版不受影响。
+ **演示授权**有到期时间，到期后按未授权处理。
