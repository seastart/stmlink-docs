---
title: "常见问题"
description: "iOS SMeeting 会议 SDK 集成与使用常见问题解答"
---

<Warning>
**本 SDK 已停止维护。** Objective-C 版 `MeetingKit` 自 2026-12-19 起不再新增功能、不再修复问题，本页仅供存量工程参考。新接入与现有工程请迁移到 [SMeeting Swift SDK](/zh/meeting/swift/integration)（同时支持 iOS 与 macOS）。
</Warning>
#### 集成组建后，Build失败问题
> 目前SDK最低支持 iOS 16.0 及以上（`2.1.0` 起，此前为 iOS 10.0），Xcode 14.0 及以上。请确保配置达到要求。另外 Bitcode 编译需要改为NO。
>

#### 网络授权后网络请求失败可能原因
> 需要在 info.plist 中加入如下配置：
>

```xml
<key>NSAppTransportSecurity</key>
<dict>
	<key>NSAllowsArbitraryLoads</key>
	<true/>
</dict>
```

#### 集成SDK打包上传苹果商店失败问题。
> 目前SDK只支持 arm64，请检查本地的工程配置，是否还有其他的支持，有的话请移除。
>

#### 手动集成时出现启动异常崩溃：dyld: Library not loaded: @rpath/xxxxx.framework/xxxxx
> 解决方案：需要在 General -> Frameworks, Libraries, and Embedded Content 中添加依赖关系，并将对应动态库 Embed 设置为 Embed & Sign
>

![](images/344416_1646648601308-e47d7e73-d5c2-499d-baf0-7c46925be1bb.png)



