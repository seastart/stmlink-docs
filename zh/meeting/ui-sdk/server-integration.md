---
title: "服务端极简对接"
description: "不集成 SDK、不做会议界面，业务后端只对三个接口：创建会议、换免登录 token、拉起会议页"
---

如果你的诉求是「把会议能力挂到既有业务流程上」——一次招投标、一场评审、一个工单派发——
而不是做一款会议产品，那么你不需要集成 SMeeting SDK，也不需要写会议界面。

会议客户端、用户体系、登录态我们都已经部署好了，你的后端只做三件事：

| 步骤 | 接口 | 服务 |
| --- | --- | --- |
| 1. 建会议，挂上你的业务单据号 | `POST /server/v1/meet/create` | 会议服务 |
| 2. 给某个用户签发免登录 token | `POST /stm/srvapi/v1/member/grant` | 用户体系 |
| 3. 拉起会议页 | `GET /stm/ui/outer?...` | 会议客户端 |

第 1 步在业务活动创建时做，第 2、3 步在用户点「进入会议」时做。

**不需要预先注册用户。** 换 token 时把 `user_id` 和昵称一起传过来，人不存在就现场建、
已存在就顺带更新资料。只有当你要在会议客户端里提供通讯录时，才需要额外做
[批量同步用户](#批量同步用户)。

<Note>
这条路径和[带 UI 极简对接](/zh/meeting/ui-sdk/web)的区别：那边是你拿走前端源码自己改界面、
自己部署；这边是连界面都用我们部署好的，你只在服务端拼一个 URL。
</Note>

## 两组基地址

对接会用到两个前缀，域名相同：

```text
https://<你的域名>/meeting/server/v1/...        会议服务（建会、会控、录制）
https://<你的域名>/meeting/stm/srvapi/v1/...    用户体系（同步、授权）
```

两组接口的签名鉴权方式相同，见[服务端 API 概览](/zh/meeting/server-api/overview)。用户体系各接口的完整字段与返回值见
[用户同步](/zh/meeting/server-api/member)，下文只讲对接时用得到的部分。

<Note>
标准部署下会议服务挂在 `/meeting/` 网关前缀之下，**别把这段前缀漏掉** —— 同域名的根路径
`/server/v1/...` 走的是 SRTC 音视频服务，请求发过去会找不到会议接口。

下文各步骤只写接口路径（如 `POST /server/v1/meet/create`），实际请求时都要拼上
`https://<你的域名>/meeting` 这个基地址。如果你的环境是独立域名部署，前缀可能不同，
以我们提供的接入信息为准。
</Note>

两者用**同一组 `app_id` / `app_key`**，鉴权方式也完全一致——`app_id` / `nonce` /
`timestamp` / `signature` 四个请求头，HMAC-SHA256 签名，算法见
[服务端 API 概览](/zh/meeting/server-api/overview)。签名代码写一份，两个前缀都能用。

<Warning>
`app_key` 只能待在你的后端。上面三步里，只有第 3 步的 URL 会到达浏览器，
它携带的是一次性的用户 token，不是密钥。
</Warning>

## 用什么认人

整条链路上认人只靠一个值：**你的系统里的用户唯一标识**。用户 ID、工号、身份证号、
手机号都行，只要在你那边唯一、且不会变。

所有接口里它都叫 **`user_id`**——换 token、同步、白名单，填的都是同一个值。

<Warning>
**这个值一旦用过就不要再改。** 它是认人的唯一依据，改了等于换了一个人，
原来的参会记录不会跟过来。
</Warning>

<Note>
我们不再另外生成一套用户 ID，所以没有需要你保存的映射关系。
</Note>

## 第 1 步：创建会议

```text
POST /server/v1/meet/create
```

完整参数见[会议管理](/zh/meeting/server-api/meet#创建会议)，这里只说极简对接关心的几个：

```json
{
  "title": "XX 项目开标会",
  "meeting_type": 2,
  "plan_time": 1718250917,
  "plan_dur": 120,
  "attend_type": 3,
  "creator": "01hq8x7k2m",
  "co_hosts": ["01hq8x7k3n"],
  "conferee_details": [
    { "user_id": "310101199001011234", "real_name": "张三" }
  ],
  "extend_info": { "bid_no": "ZB-2026-0731", "biz_type": "kaibiao" }
}
```

+ **`extend_info`** 是挂业务单据的地方。它是一个自由结构的对象，我们只存储和回传，
  把招投标编号放进去，后面收到回调时就能反查到自己的业务。另有一个约定的 `watermark` 键用来定制屏幕水印，
  见下面的[自定义水印内容](#自定义水印内容)
+ **`conferee_details`** 指定参会白名单，配合 `attend_type: 3`（邀请人员参会）
  就能挡住无关的人。这里的人不需要预先存在：`user_id` 就是身份，只给 `user_id`、
  系统里查不到这个人，他照样能进会。但那样白名单里这条是没有名字的，参会人列表要等他
  自己入会才显示得出来，**所以每条尽量带上 `real_name` 或 `nickname`** —— 带了就顺手
  把人建出来。
+ **谁是主持人**由 `creator` 决定，**联席主持人**放 `co_hosts`（数组）。两者填的也是
  `user_id`，与白名单里是同一个值，不需要先同步用户再换一个 ID 回来。
  `creator` 不填，服务端不会把任何人标成主持人，这场会谁都拿不到会控权限，建会时记得带上
+ **`conferee_details` 里的 `role` 一般不用传**：用内置角色时它不生效，指定主持人 / 联席主持人
  走上面两个字段。只有开了[自定义角色](/zh/meeting/key-concepts#自定义角色)的项目（比如招投标
  要区分专家、见证人）才靠它给每个人定身份
+ **`meeting_type`**：`1` 即时会议、`2` 预约会议。预约会议必须给 `plan_time` 和 `plan_dur`
+ 要自动录像就加 `auto_record: true`，不用在业务里管录制启停，详见
  [合成录像与合流接入指南](/zh/meeting/server-api/guides/recording)；要每个人单独一份录像，加 `user_record`，
  详见[单人录像接入指南](/zh/meeting/server-api/guides/user-record)

返回里的 **`room_no`** 是第 3 步要用的房间号，`meeting_id` 是后续所有会议接口的入参：

```json
{ "meeting_id": "sny038", "room_no": "803707296" }
```

<Warning>
**不要用 `attend_type` 为 `2` 或 `4` 的密码会议。** 第 3 步的拉起地址不支持传密码，
用户落到会议页后还得手动输一次，极简对接的意义就没了。用 `1`（无限制）或
`3`（邀请人员参会）。
</Warning>

### 自定义水印内容

会议界面默认在画面上平铺参会人的昵称作为水印。想换成别的内容（比如「姓名 + 日期 + 时间」），
在创建会议或[会前修改会议](/zh/meeting/server-api/meet#会前修改会议)时，往 `extend_info`
里加一个 `watermark` 键，值是文字模板：

```json
{
  "extend_info": {
    "bid_no": "ZB-2026-0731",
    "watermark": "{nickname} {date} {time}\n{terminal}"
  }
}
```

模板里可以用这些变量，每个人看到的是替换成**自己**的值之后的文字：

| 变量 | 含义 | 示例 |
| --- | --- | --- |
| `{nickname}` | 自己的会中昵称 | 张三 |
| `{uid}` | 自己的用户 ID（即 `user_id`） | 310101199001011234 |
| `{room_no}` | 会议号 | 803707296 |
| `{date}` | 本机当前日期，`YYYY-MM-DD` | 2026-11-25 |
| `{time}` | 本机当前时间，`HH:mm`（24 小时制） | 14:05 |
| `{terminal}` | 本端终端类型，固定为英文 | Web / Windows / macOS / Android / iOS / HarmonyOS |

+ **不传 `watermark` 或传空字符串**时，水印显示昵称，与原来一样
+ 用 `\n` 换行，最多显示 3 行，多出的行丢弃；替换后每行超过 40 个字符的部分截断
+ 变量名区分大小写，只认上表的小写写法；写错的变量（如 `{abc}`）原样显示，方便发现拼写错误
+ 带 `{date}` 或 `{time}` 时，水印每分钟刷新一次
+ 不提供手机号等个人信息变量。**模板本身对全体参会人可见**（随会议信息下发到每个人的客户端），
  不要往里放敏感信息
+ **各端只在入会时读取一次模板**：会中修改 `extend_info`，已在会中的人要重新入会才看到新内容
+ **水印显不显示仍由 `watermark_disabled` 控制**，`watermark` 只决定显示什么文字；会中主持人开关水印照旧实时生效
+ 修改会议时 `extend_info` 是**整体替换**，原有的业务键（如上面的 `bid_no`）要一并传入，否则会丢

<Note>
水印由我们提供的会议界面绘制，SDK 本身不画水印。如果你改用 SMeeting SDK 自己做界面，
可以从会议信息的 `extend_info` 里读出 `watermark`，按上面的约定自行渲染。
</Note>

## 第 2 步：换免登录 token

用户在你的系统里点「进入会议」时，后端实时调一次：

```text
POST /stm/srvapi/v1/member/grant
```

```json
{
  "user_id": "310101199001011234",
  "nickname": "张三",
  "avatar": "https://example.com/avatar/zhangsan.png"
}
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `user_id` | 是 | 用户唯一标识，见[用什么认人](#用什么认人) |
| `nickname` | 否 | 会中显示的名字 |
| `real_name` | 否 | 真实姓名，留空取 `nickname` |
| `avatar` | 否 | 头像地址，留空表示不改，不会清掉已有头像 |
| `mobile` | 否 | 手机号，纯展示用，不参与认人，留空表示不改 |

**人不存在就用这几个字段现场建，已存在就顺带更新。** 所以你不必维护一份「哪些人同步过」
的账本，每次换 token 都把最新的昵称、头像带上即可，改了名字下次进会就生效。

<Note>
只传 `user_id` 而这个人从没出现过时会报错——因为没有昵称，建出来的用户在会中没有名字。
带上 `nickname` 就行。
</Note>

返回值直接就是一个 token 字符串：

```json
{ "code": 0, "data": "eyJhbGciOiJIUzI1NiIs..." }
```

有效期 7 天。**建议每次拉起前重新签发**，不要缓存下来复用——它等价于这个用户的登录态。

## 第 3 步：拉起会议页

把 token 和房间号拼成地址，让用户的浏览器打开它：

```text
https://<你的域名>/meeting/stm/ui/outer?token=<第2步的token>&room_no=<第1步的room_no>&nickname=<会中昵称>
```

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `token` | 是 | 第 2 步签发的 token |
| `room_no` | 否 | 省略则落到会议列表首页，让用户自己选 |
| `nickname` | 否 | 覆盖用户资料里的昵称，用于「张三（甲方代表）」这类临时身份 |
| `m` | 否 | 入会时麦克风：`1` 开、`2` 关，默认 `2` |
| `c` | 否 | 入会时摄像头：`1` 开、`2` 关，默认 `2` |
| `s` | 否 | 入会时扬声器：`1` 开、`2` 关，默认 `2` |
| `embed` | 否 | 带了 `room_no` 时默认按嵌入模式处理（见下文）；传 `0` 关闭 |

`nickname` 里如果有中文或特殊字符，记得做 URL 编码。

不传 `m` / `c` / `s` 时，进入会议后**麦克风、摄像头、扬声器都是关闭的**，由用户自己在会中打开。1 对 1 语音通话这类「一进来就要能说话」的场景，拼上 `&m=1&c=2&s=1`（开麦、关摄像头、开扬声器）。账号被禁用摄像头、或语音会议时，`c=1` 不生效。

### 嵌入模式：离会后跳到结束页

带 `room_no` 打开会议页时，默认按「嵌在你自己的窗口里」处理：离开会议、会议结束、被移出时，**不回到我们的会议首页**，
而是跳到固定的结束页 `/meeting/stm/ui/ended`，只显示「已离开会议，可以关闭此窗口」。

在自己的客户端里用新窗口（WebView）打开会议页时，监听窗口的页面跳转，地址里出现 `/stm/ui/ended` 就关闭这个窗口，即可做到离会自动关窗。
各类 WebView 都能监听：Tauri 的 `on_navigation`、Electron 的 `did-navigate`、WebView2 的 `NavigationStarting`、
iOS 的 `decidePolicyFor navigationAction`、Android 的 `shouldOverrideUrlLoading`。结束页自己也会调用一次 `window.close()`，
由脚本打开的浏览器窗口会直接关闭。

在普通浏览器标签页里打开、希望离会后回到会议首页的，拼上 `&embed=0`。

### 邀请别人入会

会中「邀请成员」默认只通知到我们的客户端。用户平时只开你自己的 IM 时，订阅
[`user_invite` 回调](/zh/meeting/server-api/guides/callbacks#user_invite-—-邀请真人入会)，收到后用你的 IM 通知被邀请人，
对方同意后照第 2、3 步换 token、拉起会议页。

## 完整时序

```text
业务活动创建时
  └─ POST /server/v1/meet/create        extend_info 挂单据号 → 存下 room_no

用户点「进入会议」
  ├─ POST /stm/srvapi/v1/member/grant   user_id + nickname + avatar → token（人不在就现场建）
  └─ 302 到 /stm/ui/outer?token=&room_no=&nickname=

会议过程中（可选）
  ├─ 订阅回调事件                        进出会、录制完成，见回调事件接入指南
  └─ POST /stm/srvapi/v1/member/info    查谁在线

活动结束后（可选）
  └─ POST /server/v1/mcu/vods-url       取回放，等 mcu_record_done 回调之后
                                        一次录制可能有多段，这里会一并返回
```

回调怎么接、怎么验签见[回调事件接入指南](/zh/meeting/server-api/guides/callbacks)。
`meeting_id` 会随事件回传，用它反查你在 `extend_info` 里存的单据号。

## 批量同步用户

上面三步不需要它。**只有当你希望用户在会议客户端里能翻通讯录、从人员列表挑人入会时，
才需要提前把人推过来。**

```text
POST /stm/srvapi/v1/member/sync
```

请求体是一个**数组**，单次不超过 1000 条：

```json
[
  {
    "user_id": "310101199001011234",
    "nickname": "张三",
    "real_name": "张三",
    "avatar": "https://example.com/avatar/zhangsan.png",
    "department": "招标一部"
  }
]
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `user_id` | 是 | 用户唯一标识，见[用什么认人](#用什么认人) |
| `nickname` | 是 | 会中显示的名字 |
| `real_name` | 否 | 真实姓名，留空则取 `nickname` |
| `avatar` | 否 | 头像地址，留空表示不改，不会清掉已有头像 |
| `department` | 否 | 组织名称 |
| `mobile` | 否 | 手机号，纯展示用，不参与认人，留空表示不改 |
| `password_hash` / `salt` | 否 | 只有当用户还需要用账号密码登录会议页时才传 |

返回按 `user_id` 分成成功与失败两张表：

```json
{
  "success": { "310101199001011234": "310101199001011234" },
  "fail": { "310101199001011299": "昵称不能为空" }
}
```

`success` 的键与值都是你传的 `user_id`，**没有需要存下来的东西**——建会时的 `creator`
和 `co_hosts` 直接填 `user_id` 即可。`fail` 的值是这条失败的原因。

重复同步同一个 `user_id` 是更新而不是新建，所以全量推和增量推都行。同一时刻只允许一个
同步任务在跑，并发调用会收到「频率过快 请稍候」。

### 组织结构的能力边界

`department` 是一个**平铺的字符串**，不是层级。多级部门树目前只能在管理后台用 Excel
导入（最多四级、单次 500 行），**没有对应的 API**。

所以如果你只是想让参会人看到「张三（招标一部）」，`department` 够用；如果你要把整棵
组织树同步过来供用户在通讯录里逐级点选，当前这条路径做不到，需要单独提。

## 另外两个可选接口

**查用户与在线状态** —— `POST /stm/srvapi/v1/member/info`

```json
{ "user_ids": ["310101199001011234"] }
```

返回里带 `is_online`，可以在你的界面上显示「张三 在线」。

**清理离职用户** —— `POST /stm/srvapi/v1/member/remove`

入参同上。删除后该用户无法再换 token 进会。

## 什么时候该改用完整 SDK

这条路径的代价是**界面不是你的**。出现下面任何一条，就该考虑集成 SMeeting SDK：

+ 会议界面要用你自己的品牌、布局或交互
+ 会议要嵌在你的 App 内部，而不是跳出去一个网页
+ 需要在会中做业务联动，比如开标环节到点自动解除全员静音

各端的集成方式见左侧「iOS SDK」「Android SDK」等分组。两条路径的服务端接口是同一套，
先用极简对接跑通业务流程、之后再换 SDK 做界面，前面的对接不会白做。
