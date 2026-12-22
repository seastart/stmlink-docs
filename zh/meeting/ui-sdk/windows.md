---
title: "Windows UI SDK 极简对接"
description: "Windows 会议客户端源码 meeting-windows-demo（C++ / Qt 5 / MSVC，Visual Studio 工程），含登录、首页、预约 / 即时会议、会中全套界面，基于 SMeeting Windows SDK。要拿现成 Windows 会议界面改品牌、裁功能后自己发布时读这页：编译环境、运行时依赖、服务器地址怎么配、代码怎么组织、常见改法。"
---

[meeting-windows-demo](https://github.com/seastart/meeting-windows-demo) 是一个完整的 Windows 会议客户端源码：登录注册、首页（预约 / 加入 / 即时会议、会议列表、通讯录）、会中界面都已做好，
会议能力来自 [SMeeting Windows SDK](/zh/meeting/windows/integration)。你可以改品牌、删减功能后作为自己的 Windows 会议端发布。

先确认这是你要的方式：

| 你的诉求 | 该看哪里 |
| --- | --- |
| 要一套完整的 Windows 会议端，在现成界面上改 | 本页 |
| 界面也不想要，业务系统只想拉起我们部署好的会议页 | [服务端极简对接](/zh/meeting/ui-sdk/server-integration) |
| 完全自己画界面（C++ / C / C#） | [SMeeting Windows SDK](/zh/meeting/windows/integration) |

技术栈：C++、Qt 5 Widgets、MSVC；无边框窗口用 QWindowKit，白板等网页内容用 QCefView（CEF）；界面支持中 / 英双语（跟随系统语言）。

![会中界面](images/555421_1736990585079-5f917ad7-dd41-465f-b1b0-5e1efe1ec6a0.png)

---

### 快速运行

#### 环境要求

+ Windows 10 / 11
+ Visual Studio 2019 及以上，安装「使用 C++ 的桌面开发」，工具集 v142（用更新的 VS 打开时按提示重定向工具集即可）
+ Qt 5.15.2 的 **msvc2019 32 位**版本，需要 multimedia、winextras 模块
+ Qt VS Tools 插件：在插件里登记上面的 Qt，**名字填 `msvc_qt_15_2`**（工程按这个名字找 Qt），或者在工程属性的 Qt 设置里改成你登记的名字
+ 一套已部署的 SMeeting 服务（私有化部署或我们提供的环境）

<Warning>
工程只配置了 **Release | Win32**（32 位）。SDK、Qt、各第三方库都必须用 32 位版本，混用 x64 会在链接或启动时失败。
</Warning>

#### 获取源码

```bash
git clone https://github.com/seastart/meeting-windows-demo.git
```

C++ 客户端在 `CPP/MSVC-QT/`，用 Visual Studio 打开 `CPP/MSVC-QT/smeeting-windows-demo.sln`。
（`CSharp/` 下另有一个 WinForms 小示例，只演示 C# 封装 `SMeetingNet` 的登录、入会和 3×3 宫格，不是完整客户端；C# 接入以 [C# 快速开始](/zh/meeting/windows/quickstart-csharp) 为准。）

#### 编译与运行时依赖

仓里已带编译所需的头文件与导入库（`SMeetingSdk/include`、`SMeetingSdk/lib/SMeeting.lib`，以及 QWindowKit、QCefView 的 `.lib`），
选 `Release | Win32` 直接生成即可，产物是 `CPP/out/stmlink.exe`。

运行所需的 DLL 不在仓里，要放到 `stmlink.exe` 同目录：

| 依赖 | 来源 |
| --- | --- |
| SMeeting SDK 运行时（`SMeeting.dll`、`srtc.dll` 及 `plugin/` 等） | SMeeting Windows SDK **x86 包**的 `meeting_dll/bin/` 全部内容，下载与部署要求见 [集成](/zh/meeting/windows/integration#下载-sdk) |
| Qt 运行时 | 对 `stmlink.exe` 执行 Qt 自带的 `windeployqt` |
| `QWKCore.dll`、`QWKWidgets.dll` | 用同一套 Qt 编译 [QWindowKit](https://github.com/stdware/qwindowkit) 得到 |
| `QCefView.dll` 及 CEF 运行时 | 用同一套 Qt 编译 [QCefView](https://github.com/CefView/QCefView) 得到 |

拿不到第三方运行时或编不过时，联系我们获取整套运行目录。

<Warning>
`SMeetingSdk/` 下的头文件与 `SMeeting.lib` 跟随 SDK 主线更新，必须和 `bin` 里的 DLL 是**同一版本**。
启动时报「无法定位程序输入点」，就是两边版本不一致：用 SDK 包里的 `include/`、`lib/` 覆盖 `SMeetingSdk/` 后重新编译，或向我们索取与源码匹配的运行时包。
</Warning>

#### 配置服务器地址

默认连我们的演示环境，那里没有你的账号。改成你自己的服务有两种方式：

+ **改默认值**：`CPP/MSVC-QT/NetWork/HttpNetwork.h` 的 `DEFHOST`，填 `https://域名` 或 `https://IP:端口`，不要带路径
+ **运行时改**：在程序窗口按 `Ctrl+F2` 打开调试面板，修改服务器地址。地址保存在「我的文档\<程序名>\setting.ini」的 `Host` 项，也可以直接改这个文件

地址只填到域名 / 端口，会议服务的接口前缀 `/meeting/stm` 由 `HttpNetwork::DemoRoot()` 统一拼上。

#### 登录账号

登录页支持「账号 + 密码」和「手机号 + 验证码」，账号来自会议服务的用户体系，常见来源：

+ 运营管理后台的通讯录里新建或导入的用户
+ 你的后端调[批量同步用户](/zh/meeting/ui-sdk/server-integration#批量同步用户)推过来的用户（要能密码登录需同时传 `password_hash` / `salt`）
+ 登录页的「注册新账号」（需服务端开启自助注册）

验证码登录与注册都要服务端配置了短信通道才能用。

<Note>
程序启动时会向会议服务检查客户端新版本（`Tools/AutoUpdate2`），发布自己的版本时按需改掉或去掉。
</Note>

---

### 功能一览

#### 首页

![首页](images/299698_1736990171509-d9c591c2-6a39-4c2d-a2f1-7f72d7fdf906.png)

+ **会议操作**：预约会议（可上传会议资料、邀请成员）、加入会议、即时会议
+ **会议列表**：待参加的会议，查看详情、编辑、取消、入会
+ **通讯录**：按部门浏览、搜索成员
+ **个人**：修改昵称、设置（音视频设备与预览）、网络检测、关于、退出登录

![会议列表](images/569215_1736990308491-accf3890-c16d-409c-9120-1bdc1fed553d.png)

![通讯录](images/265695_1736990436632-b5e34a9e-e622-4b21-a852-44da6c40e103.png)

#### 会中

| 区域 | 功能 |
| --- | --- |
| 顶栏 | 锁定会议、质量监测、会议号、设置布局 |
| 画面区 | 宫格视图（默认 / 全屏 / 二等分 / 四、五、六、八、十、十二、十六宫格）与大小画面视图（右侧 / 顶部小窗口、上 / 下 L 型），可翻页；他人共享时显示共享画面 |
| 底栏 | 扬声器、麦克风、视频（含设备选择）、共享屏幕或白板（可批注）、录制（云录制 / 本地录制）、成员、邀请、聊天、分组讨论、签到、离开 / 结束会议 |
| 成员 | 会中成员与等候室列表；主持人可全体静音、请求开麦开摄像头、设联席主持人、移出、设置成员权限、放行等候室；举手申请与审批 |
| 聊天 | 文字与文件消息 |
| 录制 | 云录制布局、水印、成员标注设置；本地录制保存为 mp4 |
| 设置 | 音视频设备、虚拟背景、会议与录制相关设置 |
| 邀请 | 邀请成员、邀请设备（SIP / H.323 终端等）入会 |

![布局切换](images/349898_1736990629898-3f37942e-d99c-4bba-ae68-fea68736bd79.png)

![成员控制](images/389780_1736990655323-47a06377-c71a-4152-8eb9-fcce5f06ae94.png)

![聊天](images/865365_1736990750526-71141b3c-7d16-42c8-a911-80f82186cbfc.png)

![录制设置](images/783313_1736990840900-211e0b65-7ca8-4258-a28c-e04521199232.png)

![成员与设备邀请](images/829876_1736994609639-f7129db6-64e5-4b89-b5cf-f2eeeb8e5786.png)

---

### 代码结构

```text
CPP/MSVC-QT/
├── main.cpp                # 入口：单实例检查、加载翻译、检查更新、初始化 CEF 与样式
├── MainControl.*           # 主控制器：登录 / 首页 / 会中窗口的切换与全局事件
├── MainWidget.*            # 主窗口
├── SMeetingSdk/            # SDK 头文件与导入库；SMeetControl 封装全部 SDK 调用，QtRenderView 负责视频渲染
├── NetWork/                # 会议服务接口；HttpNetwork 管服务器地址与请求
├── Global/                 # 全局配置（GlobalDataClass，读写 setting.ini）
├── DataModel/              # 数据结构
├── BaseWindows/            # 无边框窗口基类与 QWindowKit
├── View/
│   ├── Login/              # 登录、注册
│   ├── Home/               # 首页：Home 会议操作、MeetingList 会议列表、PhoneList 通讯录、Invite 预约会议、History 历史会议、NetworkCheck 网络检测
│   ├── Room/               # 会中
│   │   ├── RoomMain/       # 会中主窗口与布局（Layout/Grid 宫格、OneMore 大小画面、Auto 自动）
│   │   ├── Tool/           # 工具栏、布局选择、等候室提示、录制、水印
│   │   ├── Member/         # 成员列表与权限
│   │   ├── Chat/           # 聊天
│   │   ├── Share/          # 屏幕共享、白板（WebView）、屏幕批注（ScreenBoard）
│   │   ├── Mcu/            # 云录制布局与水印
│   │   ├── Invite/         # 会中邀请成员 / 设备
│   │   ├── Fz/             # 分组讨论
│   │   ├── SignIn/         # 签到
│   │   └── Setting/        # 会中设置与质量监测
│   ├── Common/             # 通用控件；Setting/ 是会中会外共用的设置面板
│   └── Test/               # 调试面板（Ctrl+F2）
├── Tools/                  # 工具、日志（log4qt）、自动更新
├── res/                    # 图片与 QSS 样式
├── i18n/                   # 翻译：app_zh_CN.ts / app_en.ts
└── third-party/QCefView/
```

各 `View` 子目录一般是「`*Control` 管逻辑 + `MainView/` / `SubView/` 下的 `Wid*` 窗口管界面」。会议能力统一经 `SMeetControl` 调用，SDK 接口见 [ISMeetingEngine](/zh/meeting/windows/api-reference/smeeting-engine)。

---

### 常见二开

#### 改品牌与样式

图片与 QSS 样式在 `res/`（`res/Images`、`res/Qss`），程序名在工程属性的「目标文件名」（当前 `stmlink`），图标是 `favicon.ico` / `logo.rc`。

#### 改文案与多语言

界面文案以中文写在代码与 `.ui` 里，英文在 `i18n/app_en.ts`。改完文案用 Qt 的 `lupdate` 更新 `.ts`、Qt Linguist 补译文、`lrelease` 生成 `.qm`（`.qm` 编进资源 `i18n/i18n.qrc`）。
系统语言为中文时显示中文，其余显示英文。

#### 接自己的登录

demo 的登录走会议服务的账号体系：`View/Login/LoginControl` 登录拿到应用 token，再换取会议 token 登录 SDK。
要改成你自己的登录，保证最终能拿到 SMeeting token 调 SDK 登录即可，token 的签发方式见 [Token 鉴权](/zh/meeting/token)。

#### 裁剪功能

会中工具栏按钮在 `View/Room/RoomMain/MainView/WidRoom` 与「更多」菜单 `View/Common/Setting/WidMoreTool`，去掉入口按钮后再删对应的 `View/Room/` 子目录即可。
白板等网页内容由 `View/Room/Share/WebView/` 经 QCefView 加载，保留白板就要随程序分发 CEF 运行时。
