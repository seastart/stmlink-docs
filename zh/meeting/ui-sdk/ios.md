---
title: "iOS UI SDK 极简对接"
description: "已停止维护：基于 Objective-C 版 MeetingKit 的 iOS 会议示例源码 meeting-iOS-demo，自 2026-12-19 起不再更新。本页只给存量工程的最少运行说明；新接入请改用 SMeeting Swift SDK 或服务端极简对接。"
---

<Warning>
**iOS 带 UI 的示例已停止维护。** 它基于 Objective-C 版 `MeetingKit`，随该 SDK 自 2026-12-19 起不再新增功能、不再修复问题，本页仅供存量工程参考。
</Warning>

### 现在该用什么

苹果平台唯一在维护的会议 SDK 是 [SMeeting Swift SDK](/zh/meeting/swift/integration)（Swift Package，同时支持 iOS 与 macOS），目前**没有**对外提供的带界面源码，需要自己画界面：

| 你的诉求 | 该看哪里 |
| --- | --- |
| 在 iOS / macOS App 里做会议功能 | [SMeeting Swift SDK 快速开始](/zh/meeting/swift/quickstart) |
| 从 Objective-C 版迁移 | [Swift SDK 集成](/zh/meeting/swift/integration)（两套 API 不同，不能混用，也不要在同一工程里同时引入） |
| 不想自己做界面，业务系统只拉起我们部署好的会议页 | [服务端极简对接](/zh/meeting/ui-sdk/server-integration) |

---

### 存量工程运行说明

[meeting-iOS-demo](https://github.com/seastart/meeting-iOS-demo) 是 Objective-C 写的会议 App：登录注册、首页会议列表、加入 / 即时 / 预约会议、等候室、会中界面（成员管理、聊天、屏幕共享、云录制、虚拟背景等），界面支持简体中文、繁体中文与英文。

| 登录 | 首页 | 会中 |
| --- | --- | --- |
| ![登录](images/575796_1736992186065-cd369eb8-8399-4824-8d33-a6a07704a6f1.png) | ![首页](images/449513_1736934945587-e3c0abcb-b5b0-4368-b192-e920a572ee36.png) | ![会中](images/171180_1736993893112-9a82acbf-c8ce-4b46-86f6-622701c3f815.png) |

#### 环境要求

+ Xcode、CocoaPods
+ iOS 16.0 及以上（`RTCEngineKit` 自 3.1.0 起的下限）
+ 一套已部署的 SMeeting 服务

#### 引入 SDK

示例的 `MeetingExample.xcworkspace` 默认引用同级目录的 `MeetingKit` 源码工程，这份源码不对外提供。外部使用时改为从分发仓安装：

1. 在 `Podfile` 的 `meetingPods` 里启用 `MeetingKit` 并指定版本，`RTCEngineKit` 一并升到它要求的版本：

```ruby
def meetingPods
  pod 'RTCEngineKit', :git => "https://github.com/seastart/rtc-ios-cocoapods.git", :tag => '3.4.0'
  pod 'MeetingKit', :git => "https://github.com/seastart/meeting-ios-cocoapods.git", :tag => '2.8.0'
end
```

2. 执行 `pod install`
3. 打开 `MeetingExample.xcworkspace`，移除找不到的 `MeetingKit.xcodeproj` 引用，以及 `MeetingExample`、`MeetingBroadcastUpload` 两个 target「Frameworks」里对 `MeetingKit.framework` 的直接引用（改由 CocoaPods 链接）
4. 两个 target 的「Signing & Capabilities」换成你自己的 Team 与 Bundle ID；屏幕共享扩展要求两个 target 配同一个 App Group，配置方法见 [屏幕共享](/zh/meeting/ios/advanced/screen-recording)

各版本变化见 [iOS 更新日志](/zh/meeting/ios/changelog)。

#### 服务器地址与账号

默认连我们的演示环境。在 App 的「设置 → 服务器」填 `https://域名` 或 `https://IP:端口`（不带路径），或改 `MeetingExample/Common/Constants/FWConstants.m` 的 `FWSERVICEURI`。

登录用会议服务的账号：运营管理后台通讯录里的用户，或你的后端调[批量同步用户](/zh/meeting/ui-sdk/server-integration#批量同步用户)推过来的用户（要能密码登录需同时传 `password_hash` / `salt`）。
