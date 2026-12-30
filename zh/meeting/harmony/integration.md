---
title: "集成方式"
description: "SMeeting HarmonyOS SDK 的环境要求、HAR 集成方式与权限配置"
---

SMeeting HarmonyOS SDK 是一套 `HAR`（静态共享包）形态的原生会议 SDK，对外模块名为 `smeeting`，当前支持：

+ HarmonyOS 5.0.3（API 15）及以上（自 1.5.0 起；1.4.x 及以前为 API 12）
+ DevEco Studio 5.0.3 及以上（需带 API 15 的 SDK），工程 `compatibleSdkVersion` 不低于 `5.0.3(15)`
+ ArkTS（Stage 模型）
+ **仅 arm64-v8a**

<Warning>
**SMeeting 依赖 SRTC，两个 HAR 都必须引入。**

HarmonyOS 的 HAR 没有依赖传递性，SMeeting 把 `srtc` 声明为 `peerDependencies`，需要由你的工程提供。只声明 `smeeting` 会在 `ohpm install` 阶段报缺少 `srtc`。
</Warning>

<Warning>
**视频编码只有硬编，没有软编兜底，所以视频功能必须在真机上验证。**

视频预设统一使用 H264，底层只走设备硬件编解码器。模拟器上建不出编码器；而在缺少 H264 硬编能力的真机上，SDK **不报错而是静默退回 VP8**，表现为"本机能看到画面，但和其它端互通不上"。自测时请确认实际协商到的编码格式。
</Warning>

---

### 获取 HAR

三个包都从制品仓下载（自 SMeeting 1.15.0 / SRTC 1.8.0 起多了 SRTC 依赖的 WebRTC 底座 `@ohos/webrtc` 1.1.1-rc.4.1，它不在 OpenHarmony 中心仓）：

```bash
curl -O https://repo.open.seastart.cn/repository/vcs-releases/smeeting-harmony-1.18.0.har
curl -O https://repo.open.seastart.cn/repository/vcs-releases/srtc-harmony-1.11.0.har
curl -O https://repo.open.seastart.cn/repository/vcs-releases/ohos-webrtc-harmony-1.1.1-rc.4.1.har
```

放进模块的 `libs/` 目录，去掉文件名里的 `-harmony`，WebRTC 底座用下划线：

```
your-project/
└── entry/
    ├── libs/
    │   ├── smeeting-1.18.0.har
    │   ├── srtc-1.11.0.har
    │   └── ohos_webrtc-1.1.1-rc.4.1.har
    ├── oh-package.json5
    └── src/main/module.json5
```

<Note>
两个 SDK **独立编号**，版本号不需要对齐。当前 SMeeting 1.18.0 依赖 SRTC 1.11.0（HAR 里以 `peerDependencies` 钉住 `srtc@1.11.0`），SRTC 1.11.0 又以 `peerDependencies` 钉住 `@ohos/webrtc@1.1.1-rc.4.1`，请搭配使用；升级 SMeeting 时请按本页说明确认它对应的 SRTC 版本。

HAR 校验值（sha256），可用 `shasum -a 256 <文件>` 核对：

| 文件 | SHA-256 |
|---|---|
| `smeeting-harmony-1.18.0.har` | `b0ed6ba641c9a70bba53c49cd2eacd802a8fb9be219826bbca0a74c4bdc50c63` |
| `srtc-harmony-1.11.0.har` | `6bca92eb96cc004f9985baa7c2f92a0cf4b1c5abcd12b1e30d5759bd2154a637` |
| `ohos-webrtc-harmony-1.1.1-rc.4.1.har` | `396ba8cd31b248509fd0f7d55737573ecef9c54e9debd077773bcb360c607d58` |

虚拟背景、AI 降噪、变声是 SRTC 的可选插件，会议层不依赖它们，用到时按[虚拟背景](/zh/meeting/harmony/advanced/virtual-background)、[AI 降噪](/zh/meeting/harmony/advanced/deepfilternet)、[变声](/zh/meeting/harmony/advanced/voice-changer)另加。
</Note>

---

### 声明依赖

在模块的 `oh-package.json5` 中**同时**声明两个包：

```json5
{
  "dependencies": {
    "smeeting": "file:./libs/smeeting-1.18.0.har",
    "srtc": "file:./libs/srtc-1.11.0.har",
    "@ohos/webrtc": "file:./libs/ohos_webrtc-1.1.1-rc.4.1.har"
  }
}
```

再在**工程级**（工程根目录）的 `oh-package.json5` 里声明一次 `srtc` 与 `@ohos/webrtc`，路径相对工程根：

```json5
{
  "dependencies": {
    "srtc": "file:./entry/libs/srtc-1.11.0.har",
    "@ohos/webrtc": "file:./entry/libs/ohos_webrtc-1.1.1-rc.4.1.har"
  }
}
```

<Warning>
**工程级这一行不能省。** ohpm 不会把 `peerDependencies` 链接到 smeeting 自己的依赖目录下，只在模块级声明 `srtc` 时，smeeting 声明文件里引用的 SRTC 类型全部解析不到：`meeting.cameraTrack` 等返回值变成 `any`，ArkTS 编译直接报错（`Use explicit types instead of "any"`），从 `smeeting` 导入的 `SRTCError` 也无法用 `instanceof` 收窄。SMeeting 1.3.0 及以前同样需要这一行。
</Warning>

然后执行：

```bash
ohpm install
```

`@ohos/webrtc` 必须像上面这样由你声明（SMeeting 1.14.x / SRTC 1.7.0 及以前依赖中心仓的 1.0.5，不需要）；`@ohos/mqtt` 仍由 ohpm 从 [OpenHarmony 三方库中心仓](https://ohpm.openharmony.cn/) 自动安装。

<Note>
HarmonyOS 的 ohpm 没有按 Git tag 解析版本的机制，SDK 通过 `file:` 路径直接引用具体的 HAR 文件。因此**升级需要手动替换 `libs/` 下的文件并同步修改上面的版本号**。
</Note>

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

摄像头与麦克风是 `user_grant` 权限，还必须在运行时主动申请：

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

---

### 初始化

在 `UIAbility` 的 `onCreate` 中把 Context 交给底层的 SRTC：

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
**这一步不要跳过。** 摄像头档位查询需要 Context，而 HAR 形态的库拿不到宿主的 Context。不调用也能跑通，但摄像头分辨率会退化为"由底层自行吸附档位"，你设定的预设不再生效。
</Warning>

---

### 导入 SDK

```typescript
import { SMeetingEngine, SMeetingDelegate } from 'smeeting';
// 渲染组件与轨道类型来自 srtc
import { SRTCVideoView, Track } from 'srtc';
```

---

### 最小接入检查清单

+ `libs/` 下已放入**两个** HAR，模块级 `oh-package.json5` 已同时声明 `smeeting` 与 `srtc`，工程级 `oh-package.json5` 也已声明 `srtc`
+ `ohpm install` 已执行且无报错
+ `module.json5` 已声明 INTERNET / CAMERA / MICROPHONE
+ 运行时已申请摄像头与麦克风权限
+ `UIAbility.onCreate` 中已调用 `SRTC.init(this.context)`
+ 业务后端已能签发会议 Token
+ 手上有一台 arm64-v8a 真机

完成以上步骤后，可以继续阅读 [快速开始](/zh/meeting/harmony/quickstart)。
