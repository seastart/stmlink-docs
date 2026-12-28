---
title: "枚举类型"
description: "Windows SRTC 音视频 SDK 枚举值定义"
---

### 数据编码类型 StreamCodec
| 参数名称 | 参数类型 | 值定义 |
| --- | --- | --- |
| AAC | int | 0xf |
| OPUS | int | 0x5355504F |
| H264 | int | 0x1b |
| H265 | int | 0x24 |


### 流媒体类型 StreamModelEnum
| 参数名称 | 参数类型 | 值定义 |
| --- | --- | --- |
| NoStream | int | 0 |
| Normal | int | 1 |
| Just_For_SendRecv | int | 2 |
| MutilsTreams | int | 3 |


### 渲染类型 ViewEnumType
| 参数名称 | 参数类型 | 值定义 |
| --- | --- | --- |
| Hwnd | int | 0 - 通过 HWND 窗口句柄渲染 |
| CallBack | int | 1 - 通过数据回调渲染（推荐） |


### 本地录制状态 LocalRecordStatusEnum
| 参数名称 | 参数类型 | 值定义 |
| --- | --- | --- |
| none | int | 0 - 没有录制 |
| begin | int | 1 - 准备录制 |
| record | int | 2 - 正在录制 |
| beginStop | int | 3 - 准备停止录制 |
| stop | int | 4 - 停止录制 |
| cancel | int | 5 - 取消录制 |
| beginCreateMp4 | int | 6 - 开始创建 MP4 |
| CreateMp4Finish | int | 7 - 创建 MP4 完成 |
| fail | int | 200 - 异常（查看 msg 获取错误信息） |


### 变声预设 VoiceChangerPreset
| 参数名称 | 参数类型 | 值定义 |
| --- | --- | --- |
| Deep | int | 0 - 低沉（默认），音高 -4 半音，共振峰 0.88 |
| Bright | int | 1 - 明亮，音高 +3 半音，共振峰 1.12 |


### 变声授权状态 VoiceLicenseStatus
| 参数名称 | 参数类型 | 值定义 |
| --- | --- | --- |
| Valid | int | 0 - 有效 |
| None | int | 1 - 未设置授权码 |
| Invalid | int | 2 - 授权码格式错误或校验失败 |
| BindingMismatch | int | 3 - 授权码与当前服务器或程序不匹配 |
| Expired | int | 4 - 演示授权已过期 |
| UpdateExpired | int | 5 - 当前版本晚于授权的免费升级截止日 |
| FeatureNotLicensed | int | 6 - 授权码不含该功能 |


### 虚拟背景授权状态 VirtualBackgroundLicenseStatus
| 参数名称 | 参数类型 | 值定义 |
| --- | --- | --- |
| Valid | int | 0 - 有效 |
| None | int | 1 - 未设置授权码 |
| Invalid | int | 2 - 授权码格式错误或校验失败 |
| BindingMismatch | int | 3 - 授权码与当前服务器或程序不匹配 |
| Expired | int | 4 - 演示授权已过期 |
| UpdateExpired | int | 5 - 当前版本晚于授权的免费升级截止日 |
| FeatureNotLicensed | int | 6 - 授权码不含该功能 |


### 打码样式 VirtualBackgroundAnonymizeStyle
| 参数名称 | 参数类型 | 值定义 |
| --- | --- | --- |
| Mosaic | int | 0 - 马赛克 |
| Blur | int | 1 - 高斯模糊 |


### 打码范围 VirtualBackgroundAnonymizeTarget
| 参数名称 | 参数类型 | 值定义 |
| --- | --- | --- |
| Person | int | 0 - 只打码人像，保留背景 |
| Frame | int | 1 - 整个画面打码 |
