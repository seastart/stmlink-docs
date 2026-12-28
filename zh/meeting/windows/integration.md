---
title: "集成"
description: "Windows SMeeting 会议 SDK 的下载地址、环境要求、工程配置与运行时依赖部署，含 C++ / C / C#（SMeetingNet 封装）三种接入方式。"
---

Windows 端三种接入方式共用**同一个包、同一套运行时依赖**：C++ 直接调用原生接口；C 用 `SMeeting_C.h`
里的 `SMeetingEngine_*` 函数；C# 走包内的 `SMeetingNet` 封装，它把 `SMeeting.h` 的 C++ 接口
（[ISMeetingEngine](/zh/meeting/windows/api-reference/smeeting-engine) /
[ISMeetingChannel](/zh/meeting/windows/api-reference/smeeting-channel) / 媒体对象）暴露为
`SMeetingNet` 命名空间下惯用的 `class` / `event` / `IDisposable`，不需要自己写回调 vtable。
按语言选对应标签：

### 环境要求

<Tabs>
<Tab title="C++">

<Warning>
**SDK 提供 x86（Win32 / 32 位）与 x64（64 位）两个包，必须与你的工程目标平台一致。**
用 x86 包链接 64 位工程（或反过来）会在链接期报
「模块计算机类型 x86 与目标计算机类型 x64 冲突」。
</Warning>

+ 目标平台：Windows x86（Win32 / 32 位）或 x64（64 位）—— **按工程的目标平台选对应的包**
+ 语言：C++；C 接口改用 `SMeeting_C.h` 里的 `SMeetingEngine_*` 函数，头文件 / 导入库 / 部署方式与 C++ 完全相同，见 [C 快速开始](/zh/meeting/windows/quickstart-c)
+ 运行时：目标机器需安装 Microsoft Visual C++ 2015–2022 运行库（[x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)、[x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)），位数与程序一致。SDK 包内不含完整的运行库

</Tab>
<Tab title="C#">

<Warning>
**`SMeetingNet.dll` 是 C++/CLI 混合模式程序集，不是纯托管 DLL**：它内部直接链接原生 `SMeeting.dll`，
**位数必须与所用原生包一致**。位数不匹配会在运行期抛 `BadImageFormatException`，而不是编译报错。
</Warning>

+ 目标框架：**.NET Framework 4.7.2 及以上**（封装程序集以 4.7.2 为目标，可直接运行在 4.8 运行时上）
+ 目标平台：**与原生包一致** —— x86 程序用 x86 包的 `meeting_dll/net/SMeetingNet.dll` + `meeting_dll/bin`；
  x64 程序用 x64 包的同名文件。工程请**显式把平台设为 x86 / x64，不要用 `Any CPU`**
+ 语言：C#（其他 .NET 语言亦可）
+ 运行时：目标机器需安装 Microsoft Visual C++ 2015–2022 运行库（[x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)、[x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)），位数与程序一致

</Tab>
</Tabs>

---

### 下载 SDK

三种接入方式在**同一个包**里，下载地址一致：

| 版本 | 架构 | 下载地址 |
| --- | --- | --- |
| 1.0.0-alpha.11 | x86（32 位） | [meeting-win-sdk-1.0.0-alpha.11.zip](https://repo.open.seastart.cn/repository/vcs-releases/meeting-win-sdk-1.0.0-alpha.11.zip) |
| 1.0.0-alpha.11 | x64（64 位） | [meeting-win-sdk-x64-1.0.0-alpha.11.zip](https://repo.open.seastart.cn/repository/vcs-releases/meeting-win-sdk-x64-1.0.0-alpha.11.zip) |

每个版本一个包，文件名带完整版本号，取其他版本替换版本号即可。x64 包是在版本号**前面**多一段 `-x64`：

```text
https://repo.open.seastart.cn/repository/vcs-releases/meeting-win-sdk-<版本号>.zip
https://repo.open.seastart.cn/repository/vcs-releases/meeting-win-sdk-x64-<版本号>.zip
```

<Note>
`meeting-win-sdk-2.0.zip` / `meeting-win-sdk-x64-2.0.zip` 是 1.0.0-alpha.9 及以前使用的固定文件名，已停止更新。按版本号命名的包从 1.0.0-alpha.10 开始提供。
</Note>

<Note>
会议 SDK 包里**已经包含底层音视频库**（`srtc.dll` 等），不需要再单独下载 SRTC 的 Windows SDK。
</Note>

---

### 目录结构

解压后得到（两个包的结构完全一样，内部根目录都是 `meeting_dll/`）：

```text
meeting_dll/
├── include/              # 头文件（C++ / C）
│   ├── SMeeting.h
│   ├── SMeeting_def.h
│   └── SMeeting_C.h
├── lib/
│   └── SMeeting.lib      # 导入库，链接时用（C++ / C）
├── net/
│   └── SMeetingNet.dll   # C# 封装程序集（C# 用，见下方「工程配置」）
├── models/               # 模型文件，用到时随程序分发
│   ├── selfie_segmenter_fixed.onnx   # 虚拟背景、人像打码
│   ├── face_detection.onnx
│   └── face_landmark.onnx
└── bin/                  # 运行时依赖，全部需要随程序分发
    ├── SMeeting.dll      # 会议 SDK 主体
    ├── srtc.dll          # 底层音视频库
    ├── visionkit.dll                   # 虚拟背景、人像打码
    ├── onnxruntime.dll                 # 模型推理
    ├── onnxruntime_providers_shared.dll
    ├── audiokit.dll                    # AI 降噪
    ├── dpdfnet2_48khz_hr.akm           # AI 降噪模型
    ├── akvoice.dll                     # 变声
    ├── ...               # 媒体、编解码、网络等依赖库
    └── plugin/           # 插件（保持子目录结构）
```

<Warning>
两个包解压后目录名相同，**不要解压到同一个目录互相覆盖**，也不要跨架构混用 `lib` / `bin` / `net`
（x86 的 `SMeeting.lib` / `SMeeting.dll` / `SMeetingNet.dll` 与 x64 的不是同一套二进制）。
</Warning>

<Note>
包内的文件清单（数量和名称）会随版本调整，不要按文件名逐个挑选。
</Note>

---

### 工程配置

<Tabs>
<Tab title="C++">

<Steps>
<Step title="添加头文件目录">
把 `meeting_dll/include` 加入工程的附加包含目录，代码中引入：

```cpp
#include <SMeeting.h>
#include <SMeeting_def.h>
```

用 C 接口时再额外引入 `SMeeting_C.h`。
</Step>

<Step title="链接导入库">
把 `meeting_dll/lib` 加入附加库目录，并链接 `SMeeting.lib`。
</Step>

<Step title="部署运行时依赖">
把 `meeting_dll/bin` 目录下的**全部内容**拷贝到可执行文件所在目录：

```text
你的程序目录/
├── YourApp.exe
├── SMeeting.dll
├── srtc.dll
├── ...              ← bin 下其余文件
├── selfie_segmenter_fixed.onnx   ← 来自 models，用到虚拟背景或人像打码时拷贝
└── plugin/          ← 保持子目录结构不变
    └── *.dll
```

1.0.0-alpha.10 新增的文件：

| 文件 | 用途 | 缺少时 |
| --- | --- | --- |
| `visionkit.dll`、`onnxruntime.dll` | 虚拟背景、人像打码 | **`srtc.dll` 无法加载，程序起不来**。不用这两个功能也必须带上 |
| `onnxruntime_providers_shared.dll` | `onnxruntime.dll` 的配套文件 | 请与 `onnxruntime.dll` 一起分发 |
| `audiokit.dll`、`dpdfnet2_48khz_hr.akm` | AI 降噪 | AI 降噪不可用，其他功能正常 |
| `akvoice.dll` | 变声 | 开启变声后麦克风静音，其他功能正常 |
| `meeting_dll/models/` 下的 `selfie_segmenter_fixed.onnx` | 虚拟背景、人像打码的模型 | 虚拟背景和人像打码不可用，其他功能正常 |

<Note>
从 1.0.0-alpha.10 升级时，AI 降噪的模型文件由 `DeepFilterNet3_onnx.tar.gz` 换成 `dpdfnet2_48khz_hr.akm`，
`audiokit.dll` 和模型文件要一起替换，新旧不能混用。旧模型文件可以删除。
</Note>

`models/` 不在 `bin` 里。用到虚拟背景或人像打码时，把 `selfie_segmenter_fixed.onnx` 拷贝到可执行文件同目录，或在调用接口时传入模型路径，见[虚拟背景](/zh/meeting/windows/api-reference/smeeting-media#虚拟背景)。AI 降噪和变声最低要求 Windows 10。

<Warning>
两个容易遗漏的点：

+ **DLL 的位数必须与 `YourApp.exe` 一致**：32 位程序配 x86 包的 `bin`，64 位程序配 x64 包的 `bin`
+ **`plugin/` 必须保持为子目录**，不能把里面的 DLL 平铺到根目录
</Warning>

<Warning>
**1.0.0-alpha.6 起 `bin` 的文件清单有变化**：不再包含 `DenModule.dll`、`pthreadGC2.dll`、
`pthreadVC2.dll`、`rtp.dll`、`zlib.dll`，新增 `zlib1.dll`。

这些是底层音视频库的依赖调整。请用新包 `bin` **整包覆盖**你的分发目录，不要按文件名增量拷贝，
以免残留已不再需要的旧 DLL。
</Warning>
</Step>
</Steps>

<Note>
`bin` 目录的内容会随版本调整，所以推荐**整体拷贝**而不是按文件名逐个挑选 —— 逐个挑选在升级
SDK 时很容易漏掉新增的依赖库。
</Note>

</Tab>
<Tab title="C#">

<Steps>
<Step title="引用 SMeetingNet.dll">
在 C# 工程里添加对 `meeting_dll\net\SMeetingNet.dll` 的程序集引用：

```xml
<Reference Include="SMeetingNet">
  <HintPath>...\meeting_dll\net\SMeetingNet.dll</HintPath>
  <SpecificVersion>false</SpecificVersion>
  <Private>true</Private>
</Reference>
```

`Private`（复制本地）设为 `true`，生成的 exe 目录里就会带上 `SMeetingNet.dll`。

<Warning>
把工程的「目标平台」显式设为 `x86` 或 `x64`，**不要用 `Any CPU`** —— `SMeetingNet.dll` 是混合模式
程序集，位数是固定的。
</Warning>
</Step>

<Step title="部署原生运行时依赖">
把 `meeting_dll/net/SMeetingNet.dll` **以及** `meeting_dll/bin` 下的**全部内容**一起拷到可执行文件所在目录：

```text
你的程序目录/
├── YourApp.exe
├── SMeetingNet.dll  ← meeting_dll/net 下的封装
├── SMeeting.dll     ← meeting_dll/bin 下的原生主体
├── srtc.dll
├── ...              ← bin 下其余文件
└── plugin/          ← 保持子目录结构不变
```

<Warning>
`net` 与 `bin` 是**两层目录**，程序运行需要两者都在 exe 目录下。缺 `bin` 里的原生 DLL 会在
加载 / 入会时报错（`DllNotFoundException` 或加载失败）。
</Warning>
</Step>
</Steps>

<Note>
`SMeetingNet.dll` 只是薄封装，真正的实现仍在 `SMeeting.dll` 里；原生依赖的部署要点与 C++ 一致（包括 1.0.0-alpha.10 新增的文件），
参见上方 C++ 标签的「部署运行时依赖」。
</Note>

</Tab>
</Tabs>

---

### 下一步

+ [C++ 快速开始](/zh/meeting/windows/quickstart) —— 登录、创建会议、进入会议
+ [C# 快速开始](/zh/meeting/windows/quickstart-csharp) —— 用 SMeetingNet 走一遍同样的流程
+ [C 快速开始](/zh/meeting/windows/quickstart-c) —— C 接口（`SMeetingEngine_*`）集成
+ [核心概念](/zh/meeting/key-concepts) —— 房间、会议、成员与角色
+ [Token 与鉴权](/zh/meeting/token) —— token 由你的后端签发
