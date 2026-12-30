---
title: "集成方式"
description: "SRTC HarmonyOS SDK 的环境要求、HAR 集成方式与权限配置"
---

SRTC HarmonyOS SDK 是一套 `HAR`（静态共享包）形态的原生音视频 SDK，对外模块名为 `srtc`，当前支持：

+ HarmonyOS 5.0.3（API 15）及以上（自 1.3.0 起；1.2.0 及以前为 API 12）
+ DevEco Studio 5.0.3 及以上（需带 API 15 的 SDK），工程 `compatibleSdkVersion` 不低于 `5.0.3(15)`
+ ArkTS（Stage 模型）
+ **仅 arm64-v8a**

<Warning>
**视频编码只有硬编，没有软编兜底，所以视频功能必须在真机上验证。**

SDK 的视频预设统一使用 H264，底层的 H264 / H265 编解码只走设备硬件编解码器。模拟器上建不出编码器，SDP 中不会出现任何 H264，视频通路直接不可用。

更需要注意的是：**在缺少 H264 硬编能力的真机上，SDK 不会报错，而是静默退回 VP8**。表现为"本机能看到画面，但和 Web / iOS / Android 端互通不上"。所以自测时不要以"看到画面"为准，要确认实际协商到的编码格式。
</Warning>

---

### 获取 HAR

SDK 以预编译 HAR 分发。自 1.8.0 起需要**两个** HAR（1.11.0 起底座换成新版本，升级时要一起换）：SDK 本体，以及它依赖的 WebRTC 底座 `@ohos/webrtc` 1.1.1-rc.4.1（我们编译的版本，OpenHarmony 中心仓上没有，随 SDK 一起放在制品仓）：

```bash
curl -O https://repo.open.seastart.cn/repository/vcs-releases/srtc-harmony-1.11.0.har
curl -O https://repo.open.seastart.cn/repository/vcs-releases/ohos-webrtc-harmony-1.1.1-rc.4.1.har
```

下载后可以核对 SHA-256：

| 文件 | SHA-256 |
|---|---|
| `srtc-harmony-1.11.0.har` | `6bca92eb96cc004f9985baa7c2f92a0cf4b1c5abcd12b1e30d5759bd2154a637` |
| `ohos-webrtc-harmony-1.1.1-rc.4.1.har` | `396ba8cd31b248509fd0f7d55737573ecef9c54e9debd077773bcb360c607d58` |

```bash
shasum -a 256 srtc-harmony-1.11.0.har ohos-webrtc-harmony-1.1.1-rc.4.1.har
```

把下载到的文件放进模块的 `libs/` 目录，去掉文件名里的 `-harmony`，WebRTC 底座用下划线：

```
your-project/
└── entry/
    ├── libs/
    │   ├── srtc-1.11.0.har
    │   └── ohos_webrtc-1.1.1-rc.4.1.har
    ├── oh-package.json5
    └── src/main/module.json5
```

虚拟背景、AI 降噪、变声是三个**可选插件**，各自是独立的 HAR，用到时再加，见[虚拟背景](/zh/rtc/harmony/advanced/virtual-background)、[AI 降噪](/zh/rtc/harmony/advanced/deepfilternet)与[变声](/zh/rtc/harmony/advanced/voice-changer)。

<Note>
HarmonyOS 的 ohpm 没有按 Git tag 解析版本的机制，SDK 通过 `file:` 路径直接引用具体的 HAR 文件。因此**升级 SDK 需要手动替换 `libs/` 下的文件并同步修改下面的版本号**，不会自动更新。
</Note>

---

### 声明依赖

在模块的 `oh-package.json5` 中加入：

```json5
{
  "dependencies": {
    "srtc": "file:./libs/srtc-1.11.0.har",
    "@ohos/webrtc": "file:./libs/ohos_webrtc-1.1.1-rc.4.1.har"
  }
}
```

再在**工程级**（工程根目录）的 `oh-package.json5` 里声明一次，路径相对工程根：

```json5
{
  "dependencies": {
    "srtc": "file:./entry/libs/srtc-1.11.0.har",
    "@ohos/webrtc": "file:./entry/libs/ohos_webrtc-1.1.1-rc.4.1.har"
  }
}
```

然后执行：

```bash
ohpm install
```

<Warning>
**`@ohos/webrtc` 必须由你声明。** SRTC 的 HAR 把它写成 `peerDependencies`（版本 `1.1.1-rc.4.1`），中心仓上没有这个版本，ohpm 不会自动安装；漏了它 `ohpm install` 会报缺依赖。工程级也要声明，否则 SRTC 声明文件里引用的 WebRTC 类型解析不到。1.7.0 及以前依赖中心仓的 `@ohos/webrtc` 1.0.5，不需要这两行。
</Warning>

`@ohos/mqtt` 仍由 ohpm 从 [OpenHarmony 三方库中心仓](https://ohpm.openharmony.cn/) 自动安装，你不需要手动声明。

---

### 权限配置

在模块的 `src/main/module.json5` 中声明：

```json5
{
  "module": {
    "requestPermissions": [
      {
        "name": "ohos.permission.INTERNET",
        "reason": "$string:internet_reason"
      },
      {
        "name": "ohos.permission.CAMERA",
        "reason": "$string:camera_reason",
        "usedScene": { "abilities": ["EntryAbility"], "when": "inuse" }
      },
      {
        "name": "ohos.permission.MICROPHONE",
        "reason": "$string:mic_reason",
        "usedScene": { "abilities": ["EntryAbility"], "when": "inuse" }
      }
    ]
  }
}
```

<Note>
自 1.3.0 起，SDK 的 HAR 自带声明 `ohos.permission.ACCELEROMETER`（`system_grant`，不弹授权框），构建时自动合并进你的应用，无需在 `module.json5` 中重复声明。它供底层在窗口方向锁定、手机实际朝向与窗口不一致时校正前置摄像头画面方向。

自 1.4.0 起，HAR 还自带声明 `ohos.permission.GET_NETWORK_INFO`（`system_grant`，不弹授权框），供[会前网络检测](/zh/rtc/harmony/api-reference/SRTCEngine#networkcheckoptions)读取当前网络类型，同样无需重复声明。
</Note>

摄像头与麦克风属于 `user_grant` 权限，除了在 `module.json5` 中声明，还必须在运行时主动申请：

```typescript
import { abilityAccessCtrl, common, Permissions } from '@kit.AbilityKit';

const permissions: Permissions[] = [
  'ohos.permission.CAMERA',
  'ohos.permission.MICROPHONE'
];

const mgr = abilityAccessCtrl.createAtManager();
await mgr.requestPermissionsFromUser(
  getContext(this) as common.UIAbilityContext,
  permissions
);
```

<Note>
**权限由宿主申请，SDK 不弹授权框。**

自 1.1.0 起，`startCapture()` 在采集前会**只读预检**一次授权状态：摄像头未授权直接抛 `SRTCError` `108231`，麦克风未授权抛 `108251`，可以据此引导用户去系统设置里打开权限。预检本身查询失败时会放行、照常采集。屏幕共享没有可预检的权限，走系统授权窗，见[屏幕共享](/zh/rtc/harmony/advanced/screen-sharing)。
</Note>

---

### 初始化

在 `UIAbility` 的 `onCreate` 中把 Ability 的 Context 交给 SDK：

```typescript
import UIAbility from '@ohos.app.ability.UIAbility';
import { SRTC } from 'srtc';

export default class EntryAbility extends UIAbility {
  onCreate(): void {
    SRTC.init(this.context);
  }
}
```

<Warning>
**这一步不要跳过。** 摄像头档位查询需要 Context，而 HAR 形态的库拿不到宿主的 Context（`getContext()` 只在 UI 组件里可用）。

不调用 `SRTC.init` 也能跑通，但摄像头分辨率会退化为"由底层自行吸附档位"，实际分辨率因机型而异，你在 `CameraPreset` 里设定的值不再生效。
</Warning>

如需固定 SDK 语言（影响后端业务错误文案与音频路由显示名，缺省跟随系统语言），可在同一处调用 `SRTC.setLanguage`，见 [SRTCEngine 接口](/zh/rtc/harmony/api-reference/SRTCEngine)：

```typescript
SRTC.setLanguage('en');
```

---

### 导入 SDK

```typescript
import { SRTCEngine, SRTCVideoView, Channel, Track } from 'srtc';
```

---

### 最小接入检查清单

+ `libs/` 下已放入 `srtc` 与 `ohos_webrtc` 两个 HAR，模块级与工程级 `oh-package.json5` 都已声明，`ohpm install` 已执行
+ `module.json5` 已声明 INTERNET / CAMERA / MICROPHONE
+ 运行时已申请摄像头与麦克风权限（SDK 不会代为弹窗，未授权时 `startCapture()` 抛 `108231` / `108251`）
+ `UIAbility.onCreate` 中已调用 `SRTC.init(this.context)`
+ 业务后端已能签发加入频道所需的 Token
+ 手上有一台 arm64-v8a 真机（视频功能无法在模拟器上验证）

完成以上步骤后，可以继续阅读 [快速开始](/zh/rtc/harmony/quickstart)。
