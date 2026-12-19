# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

StmLink 开发者文档站，基于 [Mintlify](https://mintlify.com) 构建，覆盖两款 SDK 产品：

- **SRTC 音视频 SDK** (`zh/rtc/`) - 底层音视频流媒体 SDK，支持 iOS、Swift、Android、Windows、Web、微信小程序，以及面向服务端/嵌入式的 C SDK（`zh/rtc/capi/`，内容源自 `rtc-go/capi`）和面向服务端 AI 的 Python SDK（`zh/rtc/python/`，内容源自 `rtc-python`，PyPI 包 `srtc`）
- **SMeeting 会议 SDK** (`zh/meeting/`) - 基于 SRTC 的会议业务 SDK，同样覆盖上述平台

## 本地开发

```bash
# 安装 Mintlify CLI（只需一次）
npm install -g mint

# 启动本地预览（localhost:3000）
mint dev

# 检查断链
mint broken-links

# 校验文档构建
mint validate
```

## 架构说明

### 配置文件

`docs.json` 是站点的核心配置，定义了：
- 导航结构（`navigation.languages[].tabs[].groups`）
- 主题色、Logo、页脚链接
- 站点 URL 和基本元数据

**添加新页面后，必须同步更新 `docs.json` 的导航配置，否则页面不会出现在侧边栏。** 中文页新增后的待办：

+ 改 `docs.json` 的 **zh** 导航（en 导航由 `python3 scripts/i18n.py nav` 推导，不手写）
+ 重跑 `python3 scripts/gen-llms-txt.py`
+ **无需同步英文**：若该页在英文版范围内（`i18n/scope.json`），它会出现在 `i18n.py status` 的「缺译」里，
  下次增量翻译时补上；不在任何批次、也不在排除列表的页会被报成「未纳入范围」，要回头改 `scope.json`

### 给 AI 看的产物（llms.txt）

**本仓根目录的 `llms.txt` 是自己生成的，会覆盖 Mintlify 的自动版本**（官方支持，见
mintlify.com/docs/ai/llmstxt「Custom files」）。原因：自动版按**仓库路径字母序平铺**
所有页面，AI 读到时分不清入口页和深层参考页，顺序也和侧边栏无关。

```bash
python3 scripts/gen-llms-txt.py          # 改了导航或 frontmatter 后重跑
python3 scripts/gen-llms-txt.py --check  # 只校验是否与当前导航一致
```

脚本按 `docs.json` 的导航顺序输出，用 `## {产品} · {分组} · {子分组}` 分节。多语言时遍历
`navigation.languages`：zh 分节不加标记、排在最前；en 分节标题前缀 `[EN]`（如 `## [EN] SRTC Audio & Video SDK · Web SDK`），
整体排在所有 zh 分节之后。所以：

- **新增页面后除了改 `docs.json`，还要重跑这个脚本**，否则 AI 侧看不到新页。
  忘了也不会白忘：CI（`.github/workflows/llms-txt-check.yml`）在 push / PR 上跑 `--check`，
  不一致直接红。**改了页面 frontmatter 的 `title` / `description` 同样要重跑**——
  llms.txt 的每行摘要就是从它们生成的，不是只有增删页面才需要
- 页面的 `description` 直接就是 AI 拿到的摘要（Mintlify 侧限 300 字符、截到第一个换行）。
  **别写「{平台} {产品} SDK {类名} 接口参考」这种模板句** —— 对 AI 选页零信息量，
  要写「这个类干什么、什么时候该读它」
- 英文版另有一条 CI：`.github/workflows/i18n-check.yml` 跑 `python3 scripts/i18n.py check`，
  只对硬错误红（en 导航与 zh 推导结果不一致、lock 与文件不符、en 页链接目标或锚点不存在、
  en 生成页 `##` 标题重名）；英文过期、未审校、翻译记忆缺失只打印告警，不拦中文更新
- `llms-full.txt` 仍是自动生成（1.6MB 量级，AI 无法整份读入，只能当按需取单页的索引用）

`docs.json` 里另有两处影响 AI 侧的配置：

| 字段 | 作用 |
| --- | --- |
| `description` | 站点总览，出现在 llms.txt 开头的引言里 |
| `markdown.instructions` | 逐页追加到喂给 AI 的 markdown 末尾，同时进 llms.txt 的 `Agent Instructions` 块。放的是客户的 AI 最容易搞错的硬约束（对外接口前缀、app_key 不进客户端、SRTC/SMeeting 术语不通用、各端 API 不通用），改动前想清楚是不是所有页面都该带这句 |

`contextual.options` 给每页加「复制 / 查看 markdown / 在 ChatGPT 或 Claude 中打开」按钮。

### 给 AI 看的产物（skill.md）

Mintlify 会用 agent 读文档**自动生成**一份 `/skill.md`，但那是单文件、覆盖不均（实测 SMeeting
只出现 1 次、Swift 和 C SDK 各 0 次），而且我们无法审核它每次生成的内容。所以**本仓自己维护
三份 skill 覆盖它**（官方支持，见 mintlify.com/docs/ai/skillmd「Custom skill files」）：

```
.mintlify/skills/
├── srtc-integration/SKILL.md      # 音视频层
├── smeeting-integration/SKILL.md  # 会议层（含三种对接方式的选择）
└── server-api/SKILL.md            # 签名、Token、回调，两层差异
```

客户侧用 `npx skills add https://docs.stmlink.com` 安装，或连 `https://docs.stmlink.com/mcp`
（站点自带 MCP server）自动发现。用法写在 `zh/ai.md`。

写这几份文件时注意：

- **`.mintlify/*` 在 .gitignore 里，靠 `!.mintlify/skills/` 放行**。加别的自定义文件要同步改规则
- **mint 会把 SKILL.md 当 MDX 解析**：不能用 HTML 注释 `<!-- -->`，不能用未闭合的 `<br>`，
  改完跑 `mint broken-links` 会报 `Syntax error` 
- 内容定位是**接入时最容易踩的坑**（调用顺序、两层术语、签名失败三大原因、做不到的设计），
  不是文档的复制品。每份控制在 5k 字符上下
- 有 frontmatter 的 `name` / `description`，AI 靠 description 判断何时加载，要写清适用场景

### 文档文件

- 格式：Markdown (`.md`)，每个文件需包含正文（目前使用 `.md`，非 `.mdx`）
- **例外**：文件名为 `changelog`、`readme` 等仓库元文件名的页面必须用 `.mdx` 扩展名——Mintlify 构建时会把任意目录下的 `changelog.md`/`readme.md`（不分大小写）当作仓库元文件排除，导致页面 404；`.mdx` 不受此规则影响，URL 不变
- 路径即 URL：`zh/rtc/ios/quickstart.md` → `/zh/rtc/ios/quickstart`
- 命名规范：小写英文 + 连字符（kebab-case）
- 图片存放在同目录的 `images/` 子目录下

### 语言目录

- `zh/` - 中文文档，**唯一源头**
- `en/` - 英文文档，从中文派生、与中文同路径（`zh/rtc/overview.md` → `en/rtc/overview.md`），只放已译的页。
  规则：先改中文再译英文，禁止先改英文；鸿蒙、微信小程序不翻，范围与批次见 `i18n/scope.json`；
  en 导航由 `python3 scripts/i18n.py nav` 从 zh 导航推导（en 文件不存在的页自动剔除，Mintlify 无回退、缺页即 404）；
  每个英文页对应哪个中文版本登记在 `i18n/en.lock.json`（不放 frontmatter，免得进 llms.txt 被客户的 AI 读到），
  `i18n.py status` 列出缺译 / 过期 / 未审校

翻译、增量同步、审校的操作步骤见项目 skill **`.claude/skills/translate-en/`**。`i18n/` 目录：

| 文件 | 作用 |
| --- | --- |
| `glossary.yml` | 术语表（含禁止译法），译前必读 |
| `STYLE.md` | 英文写作规范与审校清单 |
| `nav.en.json` | tab / group 标题的英文对照 + 英文 footer（`i18n.py nav` 读取） |
| `scope.json` | 英文版范围与批次 |
| `en.lock.json` | 英文页 ↔ 中文版本登记（`i18n.py lock` 写入） |
| `server-api/<产品>.en.json` / `.missing.json` | 服务端 API 生成页的翻译记忆表与缺失清单，见「自动生成的页面」 |

### 不发布的文件（.mintignore）

Mintlify 会把仓库里**所有** md 都发布出去——不在导航里也能按 URL 直接访问（2026-09-29 曾因此公开了
本文件 `CLAUDE.md`）。默认只排除 `.git` / `.github` / `.claude` / `README.md` 等少数路径。
**新增内部 md（规范、计划、脚本说明等）要加进 `.mintignore`**，模式必须以 `/` 开头锚定根目录——
不锚定的 `skills/` 会连带忽略要发布的 `.mintlify/skills/`。

### 导航层级结构

```
navigation.languages（中文/英文）
  └── tabs（SRTC SDK / SMeeting SDK）
        └── groups（概览 / iOS SDK / Android SDK ...）
              └── pages（具体文档路径）
                    └── group（嵌套子分组，如"进阶实践"、"接口文档"）
```

## 注意事项

- 配置文件为 `docs.json`，**不要使用已废弃的 `mint.json`**
- 内部链接使用根相对路径，不带文件扩展名：`/zh/rtc/ios/quickstart`
- 代码块必须标注语言标识符
- 推送到 Git 主分支后 Mintlify 自动部署

---

## 自动生成的页面（服务端 API）

**两个产品的服务端 API 页面都是生成的**，不要手工编辑，改动会在下次同步时被覆盖：

| 产品 | 目录 | 源码仓 | 生成的页 |
| --- | --- | --- | --- |
| SRTC | `zh/rtc/server-api/` | `rtc-backend` | `channel` / `mcu` / `talkrec` / `agent` / `im` / `white-board` / `asr` / `ai` / `interp` / `stream` / `network` / `ai-agent` + `error-codes` |
| SMeeting | `zh/meeting/server-api/` | `meeting-backend` | `user-auth` / `meet` / `meet-admin` / `mcu` / `stream` / `network` / `ai-agent` / `member` + `error-codes` |

页面清单不是写死的 —— 分组来自 `router.go` 的 gin group，新增分组会自动多出一页。

SMeeting 的 `member`（用户同步：`member/sync`、`member/grant` 等）来自另一套路由 `app/demo/srvapi`，
由 meeting-backend 的 main 挂在 `/stm` 下。脚本里用 `Project.extra_apps` 登记（app 目录 + 挂载前缀），
多跑一遍生成器并把接口页并进同一个「接口文档」分组；要与 meeting-backend Makefile 的 `apidoc` 目标
（`APIDOC_DEMO_ARGS`，产出 `openapi/demo-srvapi.json`）保持一致。

```bash
python3 scripts/sync-server-api.py            # 两个都同步
python3 scripts/sync-server-api.py meeting    # 只同步 SMeeting
python3 scripts/gen-llms-txt.py                # 页面有增删时同步重跑
mint broken-links                              # 提交前校验
```

**英文页**：每个产品在 zh 之后再跑一遍 `apidoc -lang en`，输出到 `en/{rtc,meeting}/server-api/`，
同样不要手工编辑。后端注释只写中文，英文靠翻译记忆表（TM）`i18n/server-api/<产品>.en.json`
（扁平 `{中文原文: 英文}`，译文为空视同缺失）；查不到的串在页面上回退为中文，并汇总到
`i18n/server-api/<产品>.missing.json`。补译：`python3 scripts/sync-server-api.py --tm-missing`
只刷新缺失清单（不写页面、不动 docs.json）→ 填好译文后 `python3 scripts/i18n.py tm-merge <产品>`
合并进 `.en.json`（重跑 `--tm-missing` 会把缺失清单重置为空值，必须先合并）→ 重跑 sync，
细则（锚点、同一次提交等）见 translate-en skill。生成页靠页内标记识别：中文「由后端源码自动生成」、
英文「auto-generated from the backend source」，两个脚本的 `GENERATED_MARKS` 要保持一致；
生成页不走 `i18n.py lock`。zh 导航重写后脚本会调 `i18n.py nav` 刷新 en 导航。

后端默认在同级目录（`../rtc-backend`、`../meeting-backend`），可用 `RTC_BACKEND` /
`MEETING_BACKEND` 覆盖。生成器只有一份，在 `rtc-backend/tools/apidoc`，SMeeting 也是跑它，
只是换一套参数（见脚本里的 `PROJECTS`）。

**本仓不存任何接口内容。** 页面上的每一个字——接口名（router.go 路由行上方那一行）、
简介（controller 方法的文档注释）、字段说明与示例值（DTO 字段行尾注释）、错误码
（`app/internal/enum/errcode` 的常量 + sgo/serror 的内置码）——全部来自后端源码，要改
就去改代码（写法见对应后端 README 的「对外接口文档（srvapi）」一节）。本仓只维护两类东西：

| 内容 | 位置 |
| --- | --- |
| 概览（鉴权、签名、响应格式、uid/sid） | `zh/{rtc,meeting}/server-api/overview.md`（手写） |
| 篇幅长的玩法说明（调用时序、多接口配合、值域表格） | `zh/{rtc,meeting}/server-api/guides/`（手写，新增时在脚本对应 `Project` 的 `manual_guides` 里加一行） |

分组的中文标题是唯一的例外：gin group 名是英文，标题表 SRTC 内置在生成器里，
SMeeting 在 `meeting-backend/openapi/groups.json`。**两个产品不能共用一张表** ——
都有 `mcu` / `im` / `agent` 分组但含义不同。

`docs.json` 里「服务端 API」整个分组的 `pages` 由脚本整块重写，顺序固定为
概览 → 接入指南 → 接口文档 → 错误码 → 其它 —— 所以手工往里加页面、调顺序
都会在下次同步时丢失，要改去改脚本里对应 `Project` 的 `manual_head` / `manual_guides` /
`tail`。脚本还会清理孤儿页：接口从代码删除后，对应页面自动消失。

**不进对外文档的路由**用 `Project.skip` 排除。SMeeting 排掉了两类：`callback/rtc` 是
RTC 调进来的入站回调（客户不会调），`im/*api` 与 `agent/*api` 是原样转发到 RTC 的通配
代理（真正的接口文档在 SRTC 那两页，由手写的 `guides/agent-and-im.md` 交代指向）。
SRTC 排掉 `agent/list` 与 `mcu/record-detail` —— 都是为兼容存量调用保留的废弃别名，分别与 `list-invite`、`mcu/detail` 等价。
**这份清单要与后端 Makefile 的 `apidoc` 目标的 `-skip` 保持一致**：后端加别名时只改了
Makefile 而漏了这里，下次同步就会把别名生成成一页对外接口，接口名还会取成路由上方
「内部：」注释的最后一行（`agent/list` 就这么漏过一次）。

**参数渲染用 Mintlify 的 `<ParamField>` / `<ResponseField>` 组件，不用 markdown 表格**
（与下面「各端通用文档规范」里 SDK 文档的表格约定不同）。原因是 Mintlify 把表格列等宽
均分，5 列时每列仅 150px，长的参数说明会被压成竖条。生成器另有 `-render table` 输出
不依赖 Mintlify 组件的通用 markdown，供将来做 llms.txt 这类纯文本产物使用。

接口页与指南页互相引用时：**指南页可以用链接**（`/zh/rtc/server-api/agent#新增设备`），
**代码注释里只用书名号写页名**（如「设备接入指南」）—— 注释同时会进 `openapi/srvapi.json`，
那里的站内相对链接对 apipost 用户是无效的。

下面的「各端通用文档规范」针对**客户端 SDK** 文档（iOS/Android/Web 等手写页面），
不适用于本节所述的自动生成页面。

---

## 各端通用文档规范

整理新平台文档时，参照以下结构和格式规范，保持各端文档风格统一。

### 通用目录结构

```
{platform}/
├── integration.md          # 集成（环境要求 + 安装 + 引入）
├── quickstart.md           # 快速开始（目标：10 分钟内最小可跑 demo，~80 行代码）
├── key-concepts.md         # 核心概念（SRTC/Channel/Track/事件体系）
├── advanced/               # 进阶实践（每个场景独立一页）
│   ├── mute-vs-unpublish.md    # 静音 vs 停止发布（轻操作 vs 重操作对比）
│   ├── screen-sharing.md       # 屏幕共享（含平台特有特性）
│   └── custom-track.md         # 自定义推流
├── api-reference/          # 接口文档（结构化，含参数表格）
│   ├── {MainClass}.md      # 主类接口
│   └── media-tracks.md     # 轨道类（含继承关系说明）
├── events.md               # 事件参考（表格：事件名 + 触发时机 + data 类型）
├── types.md                # 完整类型定义
├── error-codes.md          # 错误码
├── changelog.mdx           # 更新日志（必须 .mdx，见上文「文档文件」的例外说明）
└── faq.md                  # 常见问题
```

### 格式规范

- 有 YAML frontmatter，含 `title` 与 `description`（与现有 iOS/Android 文档一致）
- 标题层级：`###` 主标题，`####` 小标题
- 列表用 `+`
- 代码块注明语言标识符（`typescript` / `swift` / `kotlin` 等）
- 接口文档每个方法格式：签名 + 参数表格（参数名 / 类型 / 必填 / 说明）+ 返回值 + 异常（如有）
- `quickstart.md` 只覆盖核心最小流程（~80 行代码），进阶内容放 `advanced/` 下独立页面

### docs.json 导航模板

```json
{ "group": "{平台} SDK", "pages": [
  "{platform}/integration",
  "{platform}/quickstart",
  "{platform}/key-concepts",
  { "group": "进阶实践", "pages": [
    "{platform}/advanced/mute-vs-unpublish",
    "{platform}/advanced/screen-sharing",
    "{platform}/advanced/custom-track"
  ]},
  { "group": "接口文档", "pages": [
    "{platform}/api-reference/{MainClass}",
    "{platform}/api-reference/media-tracks"
  ]},
  "{platform}/events",
  "{platform}/types",
  "{platform}/error-codes",
  "{platform}/changelog",
  "{platform}/faq"
]}
```
