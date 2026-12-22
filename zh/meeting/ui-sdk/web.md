---
title: "Web UI SDK 极简对接"
description: "开源的会议 Web 应用源码 meeting-web-demo（Vue 3 + TypeScript + Vite + Element Plus），含登录、首页、等候室、会中全套界面，会中画面基于 SMeeting Vue 组件库。要拿现成会议界面 fork 二开、自己部署时读这页：怎么跑起来、有哪些功能、代码怎么组织、常见改法。"
---

[meeting-web-demo](https://github.com/seastart/meeting-web-demo) 是一个完整的会议 Web 应用的源码：登录、首页（即时 / 预约 / 加入会议、历史会议、通讯录）、等候室、会中界面都已做好，
会议能力来自 [SMeeting Web SDK](/zh/meeting/web/integration)，会中画面、成员列表、聊天、字幕等基于 [SMeeting Vue 组件库](/zh/meeting/web/vue-components)。
你可以 fork 它，改品牌、改界面、删减功能后部署成自己的会议 Web 端。

先确认这是你要的方式：

| 你的诉求 | 该看哪里 |
| --- | --- |
| 要一套完整的会议 Web 端，在现成界面上改 | 本页 |
| 界面也不想要，业务系统只想拉起我们部署好的会议页 | [服务端极简对接](/zh/meeting/ui-sdk/server-integration) |
| 已有自己的 Vue 3 页面，只想把会议画面、成员、聊天等嵌进去 | [Vue 组件库](/zh/meeting/web/vue-components) |
| 完全自己画界面 | [SMeeting Web SDK](/zh/meeting/web/integration) |

技术栈：Vue 3、TypeScript、Vite、Element Plus、Pinia、Vue Router、vue-i18n（中 / 英双语）、SCSS。

![会中界面](images/web-meeting-layout.png)

---

### 快速运行

#### 环境要求

+ Node.js 20 及以上（跑项目自带的单测需 22.18 及以上）
+ 一套已部署的 SMeeting 服务（私有化部署或我们提供的环境），本项目的请求都发往它的 `/meeting/stm` 前缀下
+ Chrome / Edge 等现代浏览器；摄像头、麦克风、屏幕共享要求页面是 HTTPS 或 `localhost`

#### 安装与启动

```bash
git clone https://github.com/seastart/meeting-web-demo.git
cd meeting-web-demo
npm install
```

开发时页面跑在本机，接口经 Vite 代理转发到会议服务。新建 `.env.development.local`（不入库）指定你的服务地址：

```bash
# 会议服务的 /meeting/stm 地址，<你的域名> 换成实际部署的域名
VITE_PROXY_TARGET=https://<你的域名>/meeting/stm
```

```bash
npm run dev
```

打开终端里提示的地址（默认 `http://localhost:5174`）即可。

<Note>
不配 `VITE_PROXY_TARGET` 时代理指向我们的开发环境，那里没有你的账号，登录不了。
</Note>

#### 登录账号

登录页是「账号 + 密码」，账号来自会议服务的用户体系，常见来源：

+ 运营管理后台的通讯录里新建或导入的用户
+ 你的后端调[批量同步用户](/zh/meeting/ui-sdk/server-integration#批量同步用户)推过来的用户（要能密码登录需同时传 `password_hash` / `salt`）
+ 服务端开启自助注册时，登录页地址加 `?type=register` 可进入注册页（默认关闭）

如果你的用户不在会议服务里登录，而是从自己的业务系统跳过来，用免登录入口 `/meeting/stm/ui/outer?token=...`，
token 由你的后端调 `member/grant` 签发，见[服务端极简对接](/zh/meeting/ui-sdk/server-integration#第-3-步：拉起会议页)。

#### 构建与部署

```bash
npm run build      # 先做类型检查，产物在 dist/
```

部署时注意：

+ **路径**：生产构建的 `base` 是 `/meeting/stm/ui/`（见 `vite.config.ts`），接口固定请求同域的 `/meeting/stm/api/v1`，邀请链接是同域的 `/meeting/stm/link/`。
  所以产物要部署在与会议服务**同一个域名**的 `/meeting/stm/ui/` 下（标准部署里会议服务自带一份，用 nginx 把这个路径指向你的 `dist/` 即可覆盖）。
  要换路径，改 `vite.config.ts` 的 `base`，并确认上面几个同域地址仍能访问
+ **路由回退**：使用 history 路由，`/meeting/stm/ui/` 下找不到的路径要回退到 `index.html`
+ **静态资源**：AI 降噪、虚拟背景等插件的 wasm 与模型在构建时拷进 `dist/`（`rnnoise/`、`deepfilternet/`、`visionkit/`），
  `.wasm` 要以 `application/wasm` 返回，`.tar.gz` 模型不要再加 `Content-Encoding: gzip`

---

### 功能一览

#### 登录页

![登录页](images/web-login.png)

账号密码登录、界面语言切换、未登录也能用的「网络检测」，底部显示 SDK 版本与编译时间。

#### 首页

![首页](images/web-home.png)

+ **会议**：加入会议、即时会议、预约会议（可选会议模式、自动录制、会议背景与资料，高级选项里有会议密码、仅限受邀人、屏幕水印等；预约后可编辑、取消），左侧列出待开的会议
+ **历史会议**：查看会议详情、AI 纪要与转写原文
+ **通讯录**：按部门浏览、搜索成员，查看资料
+ **设置**：音频（AI 降噪、变声）、视频（虚拟背景 / 背景虚化 / 人像打码，带本机预览）、网络检测
+ **来电**：被别人呼叫时弹出来电浮层；服务端发起的强制入会直接入会

#### 等候室

开了等候室的会议，入会前在这里等主持人放行。

#### 会中

![成员列表](images/web-meeting-members.png)

![聊天](images/web-meeting-chat.png)

| 区域 | 功能 |
| --- | --- |
| 顶栏 | 信号强度与质量监测、锁定会议、设置布局、全屏 |
| 画面区 | 宫格视图（默认 / 全屏 / 二等分 / 四、五、六、八、十、十二、十六宫格）与大小画面视图（右侧 / 顶部小窗口、上 / 下 L 型）；他人共享时自动切到共享画面；屏幕水印 |
| 底栏 | 扬声器、麦克风（选设备、AI 降噪、变声）、摄像头（选设备、镜像、画面效果）、共享屏幕或白板、云录制、本地录制、成员、聊天、字幕、分组讨论、邀请、签到、设置、离开 / 结束会议 |
| 成员 | 会议中 / 等候室 / 未入会三个列表；主持人可全体静音、设联席主持人、移出、请求开麦开摄像头、放行等候室、设置成员权限；举手申请与审批 |
| 聊天 | 实时消息与文件收发 |
| 字幕 | 本机字幕开关；主持人开启转写、实时翻译、同声传译 |
| 分组讨论 | 主持人创建讨论组、分配成员、开始 / 结束；组内可向主持人求助 |
| 其它 | 签到（发起、记录、导出）、邀请成员或设备入会、会议设置 |

会议有四种模式：普通会议、语音会议（不开摄像头）、培训会议、合成会议。合成会议里所有人看同一路云端合成画面，
主持人在「设置布局」里指定布局与每格的人，这个布局也用于云录制；普通会议的「设置布局」只改自己看到的画面，录制布局另在「录制」里设。

此外，管理员在后台按成员关闭摄像头 / 共享权限、部署配置了外部角色（按角色收发流、打码变声）时，界面会按配置隐藏对应按钮，
这些能力的细节见源码仓 README。

---

### 代码结构

```text
src/
├── api/                    # 会议服务 /meeting/stm/api/v1 的接口（登录、通讯录、会议 token 等）
├── stores/                 # Pinia：meeting.ts 持有 SMeeting SDK 单例与登录态，theme.ts 主题
├── router/                 # 路由与登录守卫
├── views/
│   ├── login/              # 登录、注册
│   ├── home/               # 首页及即时 / 预约 / 加入会议、历史会议、通讯录、来电等弹窗
│   ├── wait-room/          # 等候室
│   ├── outer/              # 免登录入口（token 拉起）与嵌入模式的结束页
│   ├── summary/            # 会后纪要与转写原文
│   └── meeting/            # 会中
│       ├── index.vue       # 会中根组件：provideMeeting 建立会议状态，组织各区域
│       ├── room-top/       # 顶栏
│       ├── room-content/   # 画面区：各布局、每格画面 MeetingTile、合成会议 MixMode
│       ├── cpn/            # 底栏 Footer、成员 / 聊天抽屉、字幕、录制布局、签到、水印等
│       ├── group/          # 分组讨论
│       └── hooks/          # 会中生命周期、房间事件、字幕、同传等
├── components/             # 跨页面组件：设备开关、降噪 / 变声 / 画面效果设置、网络检测面板
├── hooks/                  # 媒体开关 useMediaControl、降噪、画面效果、强制入会等
├── role/                   # 外部角色配置的执行逻辑
├── i18n/  locales/         # 多语言入口与 zh-CN / en-US 语言包
└── styles/                 # 全局样式与 Element Plus 主题
```

会中页分两层：

+ **来自组件库**：会议页根组件调 `provideMeeting(smeeting)` 建立会议状态，成员、举手、聊天记录、录制状态、设备列表都由它维护。
  画面布局（`SrtcGridLayout` / `SrtcFocusLayout`）与每格画面（`SrtcParticipantTile`）、设备选择、音柱、信号图标、混音播放来自 `@seastart/srtc-vue`，
  成员列表、举手列表、聊天面板、字幕条、录制标识来自 `@seastart/smeeting-vue`。demo 只是给它们包一层，接上主持人菜单、文件消息等插槽
+ **demo 自己的业务**：底栏 `cpn/Footer.vue`、主持人菜单、L 型布局、等候室、分组讨论、签到、录制布局、水印、字幕与同传设置、外部角色

所以改画面或成员列表的展示，优先用组件库的插槽和 CSS 变量；改按钮、流程和业务，直接改 demo 的代码。

---

### 常见二开

#### 换主题与配色

+ 会外页面与弹窗用 Element Plus 主题：`.env` 的 `VITE_APP_THEME` 选默认主题（`theme1` / `theme2` / `theme3`），色值在 `src/styles/element/index.scss`
+ 会中画面区用组件库的 `--srtc-*` CSS 变量，在 `src/views/meeting/index.vue` 的 `.meeting` 样式里统一设置，白底抽屉内由 `.smeeting-light` 换成浅色。
  可用变量见 [Vue 组件库](/zh/meeting/web/vue-components)

#### 改品牌与文案

界面文案都在 `src/locales/zh-CN/`、`src/locales/en-US/` 下按模块分文件，key 形如 `<模块>.<页面或组件>.<语义>`，Logo 与插图在 `src/assets/images/`。
首次打开跟随浏览器语言，用户切换后记在本地。改完文案跑一遍检查：

```bash
npm run i18n:check     # 残留中文、中英 key 是否对齐、引用的 key 是否存在
```

#### 改布局

会中布局列表在 `src/utils/global.ts`（`GridsLayoutList`、`SizeLayoutList`），渲染在 `src/views/meeting/room-content/`。
宫格与「一大多小」直接用组件库布局组件，增删布局主要是改这两处。

#### 接自己的登录

demo 的登录走会议服务的账号体系：`api/` 里的 `pswLoginApi` 登录，`meetTokenApi` 换取会议 token，再由 `stores/meeting.ts` 调 SDK 的 `login`。
要改成你自己的登录，保证最终能拿到 SMeeting token 调 `login` 即可，token 的签发方式见 [Token 鉴权](/zh/meeting/token)；
或者保留会议服务账号体系，只走免登录入口从你的系统跳转进来。

#### 裁剪功能

不需要的功能，在底栏 `cpn/Footer.vue` 去掉入口按钮，再删对应的弹窗组件即可。降噪、变声、画面效果依赖的插件包体积较大，
不用时连同 `package.json` 依赖和 `vite.config.ts` 里的 `PLUGIN_ASSETS` 条目一起删，构建产物能小 30MB 左右。

#### 开发命令

```bash
npm run dev            # 本地开发
npm run build          # 类型检查 + 生产构建
npm run lint           # 代码检查
npm run type-check     # 只做类型检查
npm run i18n:check     # 多语言检查
```
