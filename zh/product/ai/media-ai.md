---
title: "音视频 AI 处理"
sidebarTitle: "降噪、虚拟背景与变声"
description: "终端本地运行的音视频 AI 处理：AI 降噪（RNNoise、DPDFNet）、虚拟背景（背景虚化 / 替换）、人像打码、变声、美颜，各自在哪些端、哪个 SDK 提供，一张能力 × 端的支持表，附各端接入文档链接；网页会议客户端现成的「AI 降噪」开关与部署默认值。回答客户「某端能不能降噪 / 换背景」时查这页"
---

降噪、虚拟背景、人像打码、变声、美颜都在**终端本地**运行：处理发生在采集之后、发送之前，不经过服务器，
也不需要配置服务端的 AI 服务。对方看到、听到的就是处理后的效果，录制里也是。

---

## 能做什么

| 能力 | 效果 | 说明 |
| --- | --- | --- |
| **AI 降噪 · RNNoise** | 去掉键盘声、风扇声、环境嘈杂 | 轻量，比浏览器自带降噪对非稳态噪声抑制更强 |
| **AI 降噪 · DPDFNet** | 同上，降噪质量更高 | 可在运行时调节降噪强度；计算量与资源体积比 RNNoise 大，设备算力不足时自动停止降噪、发送原声并通知 App。插件和类名沿用 DeepFilterNet |
| **虚拟背景** | 人像分割后背景虚化，或替换成指定图片 | 可能需要购买授权，请联系 SeaStart；提供低端机保帧率的参数 |
| **人像打码** | 给画面中的人打马赛克或高斯模糊，可只打人像或整个画面 | 可能需要购买授权，请联系 SeaStart；没识别出人像时自动打整个画面 |
| **变声** | 改变音高与音色，隐藏说话人原声，语音仍清晰 | 可能需要购买授权，请联系 SeaStart；有低沉、明亮预设，也可自定义或随机 |
| **美颜** | 磨皮、美白、红润、锐化等基础美颜 | 选配能力，各端支持情况见下表；需要在其它端使用请联系 SeaStart |

---

## 各端支持情况

表中 ✅ 可点进对应的接入文档；空白格表示该端暂无现成的接入文档，有需求请联系 SeaStart。

### SRTC 音视频 SDK

| 能力 | Web | Android | iOS（Objective-C，已停止维护） | Swift | 鸿蒙 | Windows | 微信小程序 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AI 降噪 · RNNoise | [✅](/zh/rtc/web/advanced/rnnoise) | | | | | | |
| AI 降噪 · DPDFNet | [✅](/zh/rtc/web/advanced/deepfilternet) | [✅](/zh/rtc/android/advanced/deepfilternet) | | [✅](/zh/rtc/swift/advanced/deepfilternet) | [✅](/zh/rtc/harmony/advanced/deepfilternet) | [✅](/zh/rtc/windows/api-reference/IRTCLocalMicTrack#ai-降噪) | |
| AI 降噪（SDK 内置模式） | | | | | | [✅](/zh/rtc/windows/api-reference/IRTCChannelSetting) 降噪模式可选 AI / AI + 声学 | |
| 虚拟背景、人像打码 | [✅](/zh/rtc/web/advanced/virtual-background) | [✅](/zh/rtc/android/advanced/virtual-background) | [✅](/zh/rtc/ios/advanced/virtual-background) | [✅](/zh/rtc/swift/advanced/virtual-background) | [✅](/zh/rtc/harmony/advanced/virtual-background) | [✅](/zh/rtc/windows/api-reference/IRTCLocalCameraTrack#虚拟背景) | |
| 变声 | [✅](/zh/rtc/web/advanced/voice-changer) | [✅](/zh/rtc/android/advanced/voice-changer) | | [✅](/zh/rtc/swift/advanced/voice-changer) | [✅](/zh/rtc/harmony/advanced/voice-changer) | [✅](/zh/rtc/windows/api-reference/IRTCLocalMicTrack#变声) | |
| 美颜 | | | [✅](/zh/rtc/ios/advanced/beauty) | | | | [✅](/zh/rtc/wechat-miniprogram/api-reference/streaming) 微信推流组件自带 |

### SMeeting 会议 SDK

| 能力 | Web | Android | iOS（Objective-C，已停止维护） | Swift | 鸿蒙 | Windows |
| --- | --- | --- | --- | --- | --- | --- |
| AI 降噪 · DPDFNet | [✅](/zh/meeting/web/advanced/deepfilternet) | [✅](/zh/meeting/android/advanced/deepfilternet) | | [✅](/zh/meeting/swift/advanced/deepfilternet) | [✅](/zh/meeting/harmony/advanced/deepfilternet) | [✅](/zh/meeting/windows/api-reference/smeeting-media#ai-降噪) |
| AI 降噪（SDK 内置模式） | | | | | | [✅](/zh/meeting/windows/api-reference/smeeting-settings) 降噪模式 |
| 虚拟背景、人像打码 | [✅](/zh/meeting/web/advanced/virtual-background) | [✅](/zh/meeting/android/advanced/virtual-background) | [✅](/zh/meeting/ios/advanced/virtual-background) | [✅](/zh/meeting/swift/advanced/virtual-background) | [✅](/zh/meeting/harmony/advanced/virtual-background) | [✅](/zh/meeting/windows/api-reference/smeeting-media#虚拟背景) |
| 变声 | [✅](/zh/meeting/web/advanced/voice-changer) | [✅](/zh/meeting/android/advanced/voice-changer) | | [✅](/zh/meeting/swift/advanced/voice-changer) | [✅](/zh/meeting/harmony/advanced/voice-changer) | [✅](/zh/meeting/windows/api-reference/smeeting-media#变声) |

<Note>
Web 端的降噪、虚拟背景与人像打码、变声以独立 npm 插件提供（`@seastart/srtc-plugin-rnnoise`、`@seastart/srtc-plugin-deepfilternet`、`@seastart/srtc-plugin-visionkit`、`@seastart/srtc-plugin-voicechanger`），除变声外，模型和 wasm 文件需要随网站一起托管，见各自页面。Android、Swift、鸿蒙的这些能力同样是可选插件，不用的 App 不需要引入。
Windows 随 SDK 发布包提供（SRTC 0.2.1-alpha.15、SMeeting 1.0.0-alpha.10 起），需要一起分发的文件见[集成页](/zh/rtc/windows/integration)；C# 封装的支持范围见[更新日志](/zh/rtc/windows/changelog)。
挂处理器的通用机制见 [音频处理器](/zh/rtc/web/advanced/audio-processor)。
</Note>

---

## 按角色决定谁看到原画、听到原声

上面的打码和变声在**发送端**处理，所有人看到、听到的都一样。Web 端还可以在**接收端**处理：发言人发的是原画原声，
每个接收方在自己本机决定要不要打码、变声。例如远程评标时，投标人看到打码画面、听到变声，监督人看到原画、听到原声。

+ 只改变本机看到、听到的内容，云录制、语音转写和其他人收到的仍是原画原声
+ 处理没就绪或出错时显示黑帧、输出静音，不会露出原画原声
+ 目前仅 Web 端支持，做法见[接收端打码](/zh/rtc/web/advanced/virtual-background#接收端打码)、[接收端变声](/zh/rtc/web/advanced/voice-changer#接收端变声)

---

## 网页会议客户端的 AI 降噪

网页会议客户端（1.9.0+）已经内置了 AI 降噪，不用开发：会前在 **设置 → 音频**、会中在**麦克风菜单**里打开「AI 降噪」，再选强度：

| 强度 | 用的模型 | 适合 |
| --- | --- | --- |
| **标准** | RNNoise | 轻量，过滤键盘、风扇、空调等常见噪声 |
| **增强** | DeepFilterNet 插件 | 效果更好；首次使用要下载模型，更耗 CPU，适合配置较好的电脑 |

+ 默认关闭，此时用浏览器自带的降噪
+ 模型加载失败时自动退回浏览器自带降噪，并提示一次，不影响开会
+ 对「旁边有人说话」这类人声干扰没用，嘈杂的开放办公区仍建议戴耳机

**部署默认值**：会议服务（1.10.0+）配置 `app.ai_denoise_default` 决定用户没选过时的默认档位，取值 `off`（默认，关闭）/ `standard`（标准）/ `enhanced`（增强），
随登录下发给客户端。它只是默认值，用户自己选过的以用户的选择为准。云桌面虚拟麦克风这类底噪大的环境，建议设为 `standard`。

<Note>
部署时 nginx 需要以 `application/wasm` 类型返回 `.wasm` 文件，否则降噪模型加载失败、退回浏览器自带降噪。
</Note>

---

## 选型建议

+ **只要降噪**：Web 先用 RNNoise（资源小）；对降噪效果要求高、终端性能够的，用 DPDFNet
+ **降噪不要叠两层**：插件自己做降噪时，SDK 会关掉浏览器自带的降噪，避免人声发闷
+ **虚拟背景**：低端手机上开启后注意帧率，可调大人像分割的推理间隔换帧率，参数见各端页面
+ **匿名评审等需要隐藏身份的场景**：人像打码与变声一起用。两者都要先确认生效再发布，写法见各端页面；开启变声后，录制和转写用的也是变声后的声音
