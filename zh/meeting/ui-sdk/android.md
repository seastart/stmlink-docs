---
title: "Android UI SDK 极简对接"
description: "STM Link 安卓会议应用的源码 meeting-android-demo（Kotlin + XML，Gradle 双模块），含登录、首页、预约 / 即时会议、等候室、会中全套界面，基于 SMeeting Android SDK。要拿现成安卓会议界面改品牌、裁功能或整体嵌进自己的 App 时读这页：怎么编译运行、服务器地址怎么配、代码怎么组织、常见改法。"
---

[meeting-android-demo](https://github.com/seastart/meeting-android-demo) 是安卓会议应用 STM Link 的完整源码：登录注册、首页（加入 / 即时 / 预约会议、无线投屏、历史会议）、通讯录、设置、等候室、会中界面都已做好，
会议能力来自 [SMeeting Android SDK](/zh/meeting/android/integration)。你可以改品牌、删减功能后作为自己的安卓会议端，或者把其中的界面模块整体嵌进已有 App。

先确认这是你要的方式：

| 你的诉求 | 该看哪里 |
| --- | --- |
| 要一套完整的安卓会议端，在现成界面上改 | 本页 |
| 界面也不想要，业务系统只想拉起我们部署好的会议页 | [服务端极简对接](/zh/meeting/ui-sdk/server-integration) |
| 完全自己画界面 | [SMeeting Android SDK](/zh/meeting/android/integration) |

技术栈：Kotlin、XML 布局 + ViewBinding、MVVM（`*Contract` / `*Model` / `*ViewModel`）、EventBus、Retrofit + OkHttp、MMKV；界面支持中 / 英双语（跟随系统语言）。

---

### 快速运行

#### 环境要求

+ Android Studio（自带 JDK 17 即可）；命令行构建需 JDK 17（Android Gradle Plugin 8.0.2 + Gradle 8.0）
+ 编译 SDK 33，最低支持 Android 7.0（minSdk 24）
+ 能访问 Google / Maven Central 与我们的 Maven 仓 `https://maven.open.seastart.cn/repository/maven-vcs/`（已写在 `settings.gradle`）
+ 一套已部署的 SMeeting 服务（私有化部署或我们提供的环境）

#### 获取源码

```bash
git clone https://github.com/seastart/meeting-android-demo.git
```

用 Android Studio 打开根目录，等 Gradle 同步完成。工程有两个模块：

| 模块 | 作用 |
| --- | --- |
| `:app` | 壳工程，只有 `MyApplication`、启动页 `MainActivity` 和应用图标 |
| `:StmLink` | 全部页面与业务（Android Library），包名 `cn.seastart.stmlink` |

#### 配置签名

`app/build.gradle` 的 debug、release 都引用了根目录的 `STM_Link-demo.jks`，这是我们自己的签名文件，**不随源码提供**，
不处理直接编译会报找不到 keystore。二选一：

+ 换成你自己的签名：改 `signingConfigs.config` 的 `storeFile`、`keyAlias`，密码写进根目录 `local.properties`（不入库）：

```properties
SIGNING_STORE_PASSWORD=你的 keystore 密码
SIGNING_KEY_PASSWORD=你的 key 密码
```

+ 只想先跑起来：删掉 `buildTypes.debug` 里的 `signingConfig signingConfigs.config` 一行，debug 包改用 Android Studio 的默认调试签名

#### 配置服务器地址

默认连我们的演示环境，那里没有你的账号。改成你自己的服务有两种方式：

+ **在 App 里改**：登录页**长按底部版本号**，或登录后「我的 → 设置 → 服务器地址」，填 `https://域名` 或 `https://IP:端口`，不要带路径
+ **改默认值**：`StmLink/src/main/java/cn/seastart/stmlink/http/ConstantHttp.kt` 的 `DEFAULT_URL`

地址只填到域名 / 端口，各类接口路径由 `http/ServerAddress.kt` 统一拼：会议服务的接口在 `{地址}/meeting/stm/api/v1/`，网络检测用 `{地址}/client/`，
邀请链接是 `{地址}/meeting/stm/link/?room_no=会议号`。

<Note>
私有化环境常用 IP 直连、证书由部署时生成的私有 CA 签发。为此演示应用在 `res/xml/network_security_config.xml` 里内置信任了这个 CA（`app`、`StmLink` 两个模块各一份，需保持一致）。
你的正式产品若用公网可信证书，建议删掉这条，只信任系统证书。
</Note>

#### 登录账号

登录页支持「账号 + 密码」和「手机号 + 验证码」，账号来自会议服务的用户体系，常见来源：

+ 运营管理后台的通讯录里新建或导入的用户
+ 你的后端调[批量同步用户](/zh/meeting/ui-sdk/server-integration#批量同步用户)推过来的用户（要能密码登录需同时传 `password_hash` / `salt`）
+ 登录页的「注册」入口（需服务端开启自助注册）

验证码登录与注册都要服务端配置了短信通道才能用。

#### 编译与安装

```bash
./gradlew :app:assembleDebug        # 产物在 app/build/outputs/apk/debug/
./gradlew :app:installDebug         # 直接装到已连接的设备
./gradlew :app:assembleRelease      # 正式包（开启 R8 混淆，须配好签名）
```

APK 文件名形如 `STM_Link-v<版本>-<时间>.apk`。改包名、应用名、图标、版本号在 `app/build.gradle` 的 `applicationId` / `versionName` 与 `app/src/main/res` 下。

---

### 功能一览

#### 会议外

| 页面 | 功能 |
| --- | --- |
| 登录 / 注册 | 账号密码登录、验证码登录、注册、服务协议与隐私政策；未登录也能做网络检测 |
| 首页「会议」 | 加入会议、即时会议、预约会议（会议名称、时间、时长、模式、密码、邀请成员等）、无线投屏（输入大屏投屏码后入会并共享屏幕）、待参加的会议列表、历史会议 |
| 会议详情 | 查看、编辑、取消预约的会议，复制 / 分享邀请 |
| 通讯录 | 按部门浏览、搜索成员，查看资料、修改备注 |
| 我的 | 个人资料、设置（视频分辨率、编码码率、服务器地址、网络检测）、关于我们、隐私、退出登录 |
| 来电 | 被呼叫时弹出接听 / 挂断；服务端发起的强制入会直接入会 |

#### 会中

| 区域 | 功能 |
| --- | --- |
| 顶栏 | 切换前后摄像头、音频路由（听筒 / 扬声器 / 耳机）、会议锁定状态、会议号与时长、离开 / 结束会议 |
| 画面区 | 单人大画面、多人宫格（可翻页）、屏幕共享画面、电子白板、合成会议的合成画面；质量监测浮窗 |
| 底栏 | 静音、关闭视频、共享屏幕、参会成员、「更多」 |
| 更多 | 聊天、云录制、邀请设备、呼叫成员、签到、分组讨论（讨论组内可申请帮助）、会议设置、镜像 |
| 成员 | 会中成员与等候室列表；主持人可全体静音、请求开麦 / 开摄像头、设联席主持人、移出成员、放行等候室；举手申请与审批 |
| 聊天 | 文字与文件消息 |

开了等候室或「主持人入会前禁止加入」的会议，入会时先进等待页，被放行或主持人到场后自动入会。

---

### 代码结构

`StmLink/src/main/java/cn/seastart/stmlink/` 下按业务分包：

```text
stmlink/
├── SeaStarClient.kt / SeaStarClientImpl.kt  # 对外入口：SSC_Init 初始化、SSC_StartHomeActivity 进首页
├── MeetingEngineHelper.kt     # SMeeting SDK 的创建、登录、释放，全局单例
├── MeetingCallbackFactory.kt  # SDK 回调分发
├── activity/                  # 所有 Activity（页面容器，内容由各业务包的 Fragment 提供）
├── authorize/                 # 登录、注册；SdkLoginHelper 串起「应用登录 → SDK 登录 → IM 登录」
├── home/                      # 首页三个 tab：meet 会议、contact 通讯录、mine 我的
├── preMeetingRoom/            # 加入 / 即时 / 预约会议、无线投屏
├── meetDetail/  history/      # 会议详情、历史会议
├── contactDetail/  inviteMember/  callMember/  callAgent/   # 联系人详情、邀请成员、呼叫成员、邀请设备
├── waitingRoom/               # 入会前的等待页（等候室 / 等待主持人）
├── meeting/                   # 会中
│   ├── room/                  # 会中主页：MeetingRoomFragment 及单人 / 多人 / 共享 / 白板 / 合成画面
│   ├── member/  chat/         # 成员列表、聊天
│   ├── requestApproval/       # 举手申请与审批
│   ├── waitingRoomMember/     # 主持人看到的等候室成员
│   ├── breakoutRoom/  checkIn/ # 分组讨论、签到
│   ├── forceJoin/             # 强制入会
│   └── impl/                  # SDK 事件的空实现基类，按需覆写
├── meetingSet/                # 会中「会议设置」
├── set/                       # 设置：分辨率、码率、服务器地址、网络检测
├── http/                      # 会议服务接口（Retrofit）；ServerAddress 是服务器地址的唯一入口
├── base/  ui/  utils/         # 基类、自定义控件、工具
└── webPage/  privacy/  aboutUs/
```

每个业务包一般按 `*Contract`、`*Model`（调 SDK 或 HTTP）、`*ViewModel`（`LiveData` 状态）、`*Fragment`、`*EventBean`（EventBus 事件）组织。
会议能力统一经 `MeetingEngineHelper.instance.engine` 调用，SDK 接口见 [SMeeting Android SDK 接口文档](/zh/meeting/android/api-reference/MeetingEngine)。

---

### 常见二开

#### 整体嵌进自己的 App

把 `StmLink` 目录拷进你的工程，`settings.gradle` 加 `include ':StmLink'`，并把仓库配置里的我们的 Maven 仓与 `jitpack.io` 一并加上（`StmLink` 的部分三方依赖来自 JitPack），然后：

```groovy
dependencies {
    implementation project(path: ':StmLink')
}
```

在 `Application` 里初始化，在需要的地方进入会议首页（未登录会先到登录页）：

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        SeaStarClient.instance.SSC_Init(this)
        // 会中页面依赖 Activity 生命周期监听，照抄 app 模块的 MyLifecycleCallback
        registerActivityLifecycleCallbacks(MyLifecycleCallback())
    }
}

// 进入会议首页
SeaStarClient.instance.SSC_StartHomeActivity(context)
```

也可以跳过首页，直接打开某个页面：`PreMeetingActivity.startJoinMeetingPage(context)`（加入会议）、`startCreateImmediateMeetingPage`、`startCreateScheduleMeetingPage`、
`HistoryActivity.startHistoryListPage(context)` 等，入口都是各 Activity 伴生对象里的 `start*` 方法。

#### 接自己的登录

demo 的登录走会议服务的账号体系：`authorize/login` 调会议服务登录拿到应用 token，再由 `SdkLoginHelper` 换取会议 token 并登录 SDK 和 IM。
要改成你自己的登录，保证最终能拿到 SMeeting token 调 SDK 登录即可，token 的签发方式见 [Token 鉴权](/zh/meeting/token)。

#### 改品牌与文案

文案在 `StmLink/src/main/res/values/strings.xml`（中文）与 `values-en/strings.xml`（英文），两份 key 一一对应；颜色、图片在同目录的 `values/colors.xml`、`drawable*`、`mipmap*` 下。
应用名与图标在 `app/src/main/res`。

#### 裁剪功能

不需要的功能，在入口处删掉按钮即可：首页入口在 `home/meet/MeetFragment.kt`，会中底栏在 `include_meeting_room_bottom_toolbar.xml`，「更多」菜单在 `layout_popup_more.xml`，
点击逻辑在 `meeting/room/MeetingRoomFragment.kt`。对应业务包不再被引用后可整体删除。

#### 升级 SDK

SDK 版本写在根目录 `gradle.properties` 的 `SDK_VERSION_NAME`（当前为 `2.0.48`）。升级前先看 [更新日志](/zh/meeting/android/changelog) 里标了「不兼容」的条目，按迁移说明改代码。
