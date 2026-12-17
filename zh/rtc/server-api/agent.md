---
title: "设备接入"
description: "SIP / H323 / GB28181 监控等设备的接入与会中操作"
---

{/* 本页接口结构由后端源码自动生成，请勿手工编辑 —— 改动会在下次同步时被覆盖。
    内容一律改 rtc-backend 的源码，写法见那边 README 的「对外接口文档（srvapi）」一节。 */}

## 新增设备

`POST /server/v1/agent/create`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

把 SIP / H323 话机、国标监控、RTSP 流等外部设备登记到你的应用下，之后就能用
「邀请设备入会」把它拉进频道。返回的是设备 ID，请保存下来 —— 后续修改、删除、
查详情都用它。

请求体字段随 URL 查询参数 type 变化（每种接入方式的必填项不同），六种接入方式
各自要传什么在下面按取值列出；怎么选接入方式见「设备接入指南」。

**URL 查询参数**

<ParamField query="type" type="string" required>
  接入方式，取值见「设备接入指南」
</ParamField>

**请求参数**

请求体字段随 URL 查询参数 `type` 变化，下面按取值分别列出。

### `type=ipsip` —— SIP 话机，IP 直连

<ParamField body="uri" type="string" required>
  设备地址，ip:port（最大长度 100）
  示例：`192.168.1.50:5060`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`三楼会议室话机`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`三楼东侧`
</ParamField>


请求示例：

```json
{
  "display_name": "三楼会议室话机",
  "gw": "devgw-1",
  "remark": "三楼东侧",
  "uri": "192.168.1.50:5060"
}
```

### `type=regsip` —— SIP 话机，注册模式

<ParamField body="username" type="string" required>
  用户名，设备向网关注册用的账号，不能含 :（最大长度 100）
  示例：`6001`
</ParamField>

<ParamField body="auth_pwd" type="string" required>
  密码，需与设备端配置一致（最大长度 50）
  示例：`Abc123456`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`三楼会议室话机`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`三楼东侧`
</ParamField>


请求示例：

```json
{
  "auth_pwd": "Abc123456",
  "display_name": "三楼会议室话机",
  "gw": "devgw-1",
  "remark": "三楼东侧",
  "username": "6001"
}
```

### `type=iph323` —— H323 终端，IP 直连

<ParamField body="uri" type="string" required>
  设备地址，ip:port（最大长度 100）
  示例：`192.168.1.60:1720`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`三楼会议室终端`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`三楼东侧`
</ParamField>


请求示例：

```json
{
  "display_name": "三楼会议室终端",
  "gw": "devgw-1",
  "remark": "三楼东侧",
  "uri": "192.168.1.60:1720"
}
```

### `type=regh323` —— H323 终端，注册模式

<ParamField body="username" type="string" required>
  用户名，只能是数字短号（最大长度 100）
  示例：`6002`
</ParamField>

<ParamField body="auth_pwd" type="string" required>
  密码，需与设备端配置一致（最大长度 50）
  示例：`Abc123456`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`三楼会议室终端`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`三楼东侧`
</ParamField>


请求示例：

```json
{
  "auth_pwd": "Abc123456",
  "display_name": "三楼会议室终端",
  "gw": "devgw-1",
  "remark": "三楼东侧",
  "username": "6002"
}
```

### `type=gb28181` —— GB28181 国标监控设备

<ParamField body="sip_no" type="string" required>
  设备sip编号，18~20 位数字，可用「生成国标设备的 SIP 编号」生成（最大长度 20）
  示例：`33010806661328458475`
</ParamField>

<ParamField body="auth_pwd" type="string" required>
  密码，需与设备端的国标配置一致（最大长度 50）
  示例：`Abc123456`
</ParamField>

<ParamField body="subjects" type="object">
  通道编号 → 名称，一台设备下的各路画面，登记后也可用「设置国标设备的一个通道」增改
  示例：`{"33010806661329301268":"嘉宾席"}`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`一号球机`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`大厅入口`
</ParamField>


请求示例：

```json
{
  "auth_pwd": "Abc123456",
  "display_name": "一号球机",
  "gw": "devgw-1",
  "remark": "大厅入口",
  "sip_no": "33010806661328458475",
  "subjects": {
    "33010806661329301268": "嘉宾席"
  }
}
```

### `type=rtsp` —— RTSP 拉流

<ParamField body="uri" type="string" required>
  rtsp流地址，必须以 rtsp 开头（最大长度 100）
  示例：`rtsp://192.168.1.70:554/stream1`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`大厅监控`
</ParamField>

<ParamField body="transport_type" type="string">
  传输方式，UDP(默认)|TCP
  示例：`TCP`
</ParamField>

<ParamField body="retry_count" type="integer">
  断流重连次数，0~100，不传或 0 表示不重连。入会时拉不到流、会中断流都会按此重连，重连期间设备不离会，重新拉到流后次数清零
  示例：`5`
</ParamField>

<ParamField body="retry_interval" type="integer">
  断流重连间隔（秒），1~60，默认 3
  示例：`3`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`大厅入口`
</ParamField>


请求示例：

```json
{
  "display_name": "大厅监控",
  "gw": "devgw-1",
  "remark": "大厅入口",
  "retry_count": 5,
  "retry_interval": 3,
  "transport_type": "TCP",
  "uri": "rtsp://192.168.1.70:554/stream1"
}
```

**响应参数**

<ResponseField name="data" type="string">
  新增设备的 ID，后续修改、删除、查详情都用它
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": ""
}
```

---

## 修改设备

`POST /server/v1/agent/update`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

修改已登记设备的连接信息或显示名称。请求体字段与「新增设备」相同（按 type 变化），
另需带上设备 id，各取值下的完整字段在下面列出。

+ type 必须与设备原本的接入方式一致，不能借此把 SIP 设备改成 RTSP；要换接入方式请删除后重新登记
+ 改动会在设备下次连接时生效，正在会中的设备不受影响

**URL 查询参数**

<ParamField query="type" type="string" required>
  接入方式，必须与该设备登记时的一致
</ParamField>

**请求参数**

请求体字段随 URL 查询参数 `type` 变化，下面按取值分别列出。

### `type=ipsip` —— SIP 话机，IP 直连（修改）

<ParamField body="id" type="string" required>
  设备id，来自「新增设备」的返回值或「设备列表」（最大长度 64）
  示例：`sw8kjx`
</ParamField>

<ParamField body="uri" type="string" required>
  设备地址，ip:port（最大长度 100）
  示例：`192.168.1.50:5060`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`三楼会议室话机`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`三楼东侧`
</ParamField>


请求示例：

```json
{
  "display_name": "三楼会议室话机",
  "gw": "devgw-1",
  "id": "sw8kjx",
  "remark": "三楼东侧",
  "uri": "192.168.1.50:5060"
}
```

### `type=regsip` —— SIP 话机，注册模式（修改）

<ParamField body="id" type="string" required>
  设备id，来自「新增设备」的返回值或「设备列表」（最大长度 64）
  示例：`sw8kjx`
</ParamField>

<ParamField body="username" type="string" required>
  用户名，设备向网关注册用的账号，不能含 :（最大长度 100）
  示例：`6001`
</ParamField>

<ParamField body="auth_pwd" type="string" required>
  密码，需与设备端配置一致（最大长度 50）
  示例：`Abc123456`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`三楼会议室话机`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`三楼东侧`
</ParamField>


请求示例：

```json
{
  "auth_pwd": "Abc123456",
  "display_name": "三楼会议室话机",
  "gw": "devgw-1",
  "id": "sw8kjx",
  "remark": "三楼东侧",
  "username": "6001"
}
```

### `type=iph323` —— H323 终端，IP 直连（修改）

<ParamField body="id" type="string" required>
  设备id，来自「新增设备」的返回值或「设备列表」（最大长度 64）
  示例：`sw8kjx`
</ParamField>

<ParamField body="uri" type="string" required>
  设备地址，ip:port（最大长度 100）
  示例：`192.168.1.60:1720`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`三楼会议室终端`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`三楼东侧`
</ParamField>


请求示例：

```json
{
  "display_name": "三楼会议室终端",
  "gw": "devgw-1",
  "id": "sw8kjx",
  "remark": "三楼东侧",
  "uri": "192.168.1.60:1720"
}
```

### `type=regh323` —— H323 终端，注册模式（修改）

<ParamField body="id" type="string" required>
  设备id，来自「新增设备」的返回值或「设备列表」（最大长度 64）
  示例：`sw8kjx`
</ParamField>

<ParamField body="username" type="string" required>
  用户名，只能是数字短号（最大长度 100）
  示例：`6002`
</ParamField>

<ParamField body="auth_pwd" type="string" required>
  密码，需与设备端配置一致（最大长度 50）
  示例：`Abc123456`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`三楼会议室终端`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`三楼东侧`
</ParamField>


请求示例：

```json
{
  "auth_pwd": "Abc123456",
  "display_name": "三楼会议室终端",
  "gw": "devgw-1",
  "id": "sw8kjx",
  "remark": "三楼东侧",
  "username": "6002"
}
```

### `type=gb28181` —— GB28181 国标监控设备（修改）

<ParamField body="id" type="string" required>
  设备id，来自「新增设备」的返回值或「设备列表」（最大长度 64）
  示例：`sw8kjx`
</ParamField>

<ParamField body="sip_no" type="string" required>
  设备sip编号，18~20 位数字，可用「生成国标设备的 SIP 编号」生成（最大长度 20）
  示例：`33010806661328458475`
</ParamField>

<ParamField body="auth_pwd" type="string" required>
  密码，需与设备端的国标配置一致（最大长度 50）
  示例：`Abc123456`
</ParamField>

<ParamField body="subjects" type="object">
  通道编号 → 名称，一台设备下的各路画面，登记后也可用「设置国标设备的一个通道」增改
  示例：`{"33010806661329301268":"嘉宾席"}`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`一号球机`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`大厅入口`
</ParamField>


请求示例：

```json
{
  "auth_pwd": "Abc123456",
  "display_name": "一号球机",
  "gw": "devgw-1",
  "id": "sw8kjx",
  "remark": "大厅入口",
  "sip_no": "33010806661328458475",
  "subjects": {
    "33010806661329301268": "嘉宾席"
  }
}
```

### `type=rtsp` —— RTSP 拉流（修改）

<ParamField body="id" type="string" required>
  设备id，来自「新增设备」的返回值或「设备列表」（最大长度 64）
  示例：`sw8kjx`
</ParamField>

<ParamField body="uri" type="string" required>
  rtsp流地址，必须以 rtsp 开头（最大长度 100）
  示例：`rtsp://192.168.1.70:554/stream1`
</ParamField>

<ParamField body="display_name" type="string" required>
  显示名称，设备入会后的会中昵称（最大长度 100）
  示例：`大厅监控`
</ParamField>

<ParamField body="transport_type" type="string">
  传输方式，UDP(默认)|TCP
  示例：`TCP`
</ParamField>

<ParamField body="retry_count" type="integer">
  断流重连次数，0~100，不传或 0 表示不重连。入会时拉不到流、会中断流都会按此重连，重连期间设备不离会，重新拉到流后次数清零
  示例：`5`
</ParamField>

<ParamField body="retry_interval" type="integer">
  断流重连间隔（秒），1~60，默认 3
  示例：`3`
</ParamField>

<ParamField body="gw" type="string" required>
  设备网关，取值见「设备网关列表」（最大长度 60）
  示例：`devgw-1`
</ParamField>

<ParamField body="remark" type="string">
  备注（最大长度 200）
  示例：`大厅入口`
</ParamField>


请求示例：

```json
{
  "display_name": "大厅监控",
  "gw": "devgw-1",
  "id": "sw8kjx",
  "remark": "大厅入口",
  "retry_count": 5,
  "retry_interval": 3,
  "transport_type": "TCP",
  "uri": "rtsp://192.168.1.70:554/stream1"
}
```

**响应参数**

<ResponseField name="data" type="string">
  被修改的设备 ID
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": ""
}
```

---

## 设置国标设备的一个通道

`POST /server/v1/agent/set-gb28181-subject`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

给国标设备添加或更新一个通道（一台国标设备下可以有多个摄像头通道）。
通道编号已存在时是更新名称，不存在则新增。

也可以在「新增设备」时用 subjects 一次性批量传入。

**请求参数**

<ParamField body="id" type="string" required>
  设备id，来自「新增设备」的返回值或「设备列表」（最大长度 64）
  示例：`sw8kjx`
</ParamField>

<ParamField body="subject" type="string" required>
  通道编号，需与设备端的实际配置一致；可用「生成国标设备的通道编号」按规范自动生成（最大长度 20）
  示例：`50010700001320000001`
</ParamField>

<ParamField body="name" type="string" required>
  通道名称，会中用它区分同一台设备的不同画面（最大长度 100）
  示例：`嘉宾席`
</ParamField>


请求示例：

```json
{
  "id": "sw8kjx",
  "name": "嘉宾席",
  "subject": "50010700001320000001"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 删除国标设备的一个通道

`POST /server/v1/agent/del-gb28181-subject`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

删除国标设备的一个通道。设备本身不受影响，只是该通道不再可被邀请入会。
正在会中的通道会先被移出频道。

**请求参数**

<ParamField body="id" type="string" required>
  设备id（最大长度 64）
  示例：`sw8kjx`
</ParamField>

<ParamField body="subject" type="string" required>
  通道编号（最大长度 20）
  示例：`50010700001320000001`
</ParamField>


请求示例：

```json
{
  "id": "sw8kjx",
  "subject": "50010700001320000001"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 生成国标设备的通道编号

`POST /server/v1/agent/gen-gb28181-subject`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

按国标规范为指定设备生成一个尚未使用的通道编号，避免自己拼编号时格式出错
或与已有通道冲突。

生成的编号只是返回给你，不会自动登记 —— 拿到后仍需调「设置国标设备的一个通道」
并填上通道名称。

**请求参数**

<ParamField body="id" type="string" required>
  设备id（最大长度 64）
  示例：`sw8kjx`
</ParamField>


请求示例：

```json
{
  "id": "sw8kjx"
}
```

**响应参数**

<ResponseField name="data" type="string">
  生成的通道编号，尚未登记，需再调「设置国标设备的一个通道」
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": ""
}
```

---

## 生成国标设备的 SIP 编号

`POST /server/v1/agent/gen-gb28181-sip-no`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

生成一个尚未使用的国标设备 SIP 编号，用于登记新的国标设备（type=gb28181 时的
sip_no）。无请求参数。

同样只是返回编号，不会自动创建设备。

**请求参数**

无

**响应参数**

<ResponseField name="data" type="string">
  生成的设备 SIP 编号，尚未创建设备
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": ""
}
```

---

## 控制国标设备的云台（方向与变焦）

`POST /server/v1/agent/gb28181-ptz`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

控制国标摄像头的云台（方向与变焦）。

command 支持 up/down/left/right/zoomin/zoomout/stop，以及两个动作的"+"组合（如 left+up）；
速度取 0~255：speed_h/speed_v/speed_zoom 为 0 时回落到 speed，speed 也为 0 时使用
网关默认速度 50。

设备必须已用「新增设备」登记（type 为 gb28181），否则无法定位它所属的网关。

**请求参数**

<ParamField body="contact" type="string" required>
  设备编号，国标设备的 SIP 编号（最大长度 20）
  示例：`33010806661328458475`
</ParamField>

<ParamField body="subject" type="string" required>
  通道编号，需与设备端配置一致；可用「生成国标设备的通道编号」生成（最大长度 20）
  示例：`33010806661329301268`
</ParamField>

<ParamField body="command" type="string" required>
  云台动作，支持两个动作的+组合
  示例：`left+up`
</ParamField>

<ParamField body="speed" type="integer">
  基准速度
  示例：`50`
</ParamField>

<ParamField body="speed_h" type="integer">
  水平旋转速度
  示例：`50`
</ParamField>

<ParamField body="speed_v" type="integer">
  垂直旋转速度
  示例：`50`
</ParamField>

<ParamField body="speed_zoom" type="integer">
  缩放速度
  示例：`50`
</ParamField>


请求示例：

```json
{
  "command": "left+up",
  "contact": "33010806661328458475",
  "speed": 50,
  "speed_h": 50,
  "speed_v": 50,
  "speed_zoom": 50,
  "subject": "33010806661329301268"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 操作国标设备的预置位

`POST /server/v1/agent/gb28181-preset`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

操作国标摄像头的预置位：set 设置到当前位置、goto 跳到预置位、delete 删除预置位，
三种动作都要传预置位号 num(1~255)。

与「控制国标摄像头的云台」一样，设备必须已登记。

**请求参数**

<ParamField body="contact" type="string" required>
  设备编号，国标设备的 SIP 编号（最大长度 20）
  示例：`33010806661328458475`
</ParamField>

<ParamField body="subject" type="string" required>
  通道编号（最大长度 20）
  示例：`33010806661329301268`
</ParamField>

<ParamField body="action" type="string" required>
  预置位动作，set 设置到当前位置、goto 跳到预置位、delete 删除预置位
  示例：`goto`
</ParamField>

<ParamField body="num" type="integer" required>
  预置位号
  示例：`1`
</ParamField>


请求示例：

```json
{
  "action": "goto",
  "contact": "33010806661328458475",
  "num": 1,
  "subject": "33010806661329301268"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 设备网关列表

`POST /server/v1/agent/list-gw`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

列出可用的设备网关。登记设备前先调它拿 gw 的取值。

设备网关是介于外部设备与 RTC 之间的转换层：SIP/H323/国标各有自己的信令协议，
由网关负责对接，并把媒体转成 RTC 能用的格式。不同网关支持的接入方式不同，
所以用 type 筛选，取值见「设备接入指南」。

**URL 查询参数**

<ParamField query="type" type="string" required>
  按接入方式筛选，只返回支持该方式的网关；取值见「设备接入指南」
</ParamField>

**请求参数**

无（参数全部通过 URL 查询串传递）

**响应参数**

<ResponseField name="id" type="string">
  gw id
</ResponseField>

<ResponseField name="types" type="array<integer>">
  代理类型
</ResponseField>

<ResponseField name="heartbeat_at" type="integer">
  上次心跳时间
</ResponseField>

<ResponseField name="host" type="string">
  api接口，用于rtc调设备网关
</ResponseField>

<ResponseField name="load" type="object">
  最近一次心跳捎带的节点负载（老网关不报为空）
  <Expandable title="字段">
    <ResponseField name="cpu_usage" type="number">
      CPU使用率(0~100)
    </ResponseField>

    <ResponseField name="mem_usage" type="number">
      内存使用率(0~100)
    </ResponseField>

    <ResponseField name="metrics" type="object">
      业务指标名值对（如 tasks=进行中任务数）
    </ResponseField>

  </Expandable>
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": [
    {
      "heartbeat_at": 0,
      "host": "",
      "id": "",
      "load": {
        "cpu_usage": 0,
        "mem_usage": 0,
        "metrics": {}
      },
      "types": [
        0
      ]
    }
  ]
}
```

---

## 设备网关平台信息列表

`POST /server/v1/agent/list-gw-info`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

获取网关的平台侧信息，用于配置设备端。

典型用法是国标接入：国标摄像头需要在设备端填写"上级平台"的 SIP 编号、域、IP、
端口，这些值就从这里取，填进摄像头的国标配置页面，设备才能注册上来。

与「设备网关列表」的区别：那个是"我们有哪些网关"，这个是"要让设备连上某个网关，
设备端该怎么填"。

**URL 查询参数**

<ParamField query="type" type="string" required>
  接入方式，不同方式返回的平台信息字段不同；取值见「设备接入指南」
</ParamField>

**请求参数**

无（参数全部通过 URL 查询串传递）

**响应参数**

<ResponseField name="id" type="string">
  gw id
</ResponseField>

<ResponseField name="types" type="array<integer>">
  代理类型
</ResponseField>

<ResponseField name="heartbeat_at" type="integer">
  上次心跳时间
</ResponseField>

<ResponseField name="host" type="string">
  api接口，用于rtc调设备网关
</ResponseField>

<ResponseField name="load" type="object">
  最近一次心跳捎带的节点负载（老网关不报为空）
  <Expandable title="字段">
    <ResponseField name="cpu_usage" type="number">
      CPU使用率(0~100)
    </ResponseField>

    <ResponseField name="mem_usage" type="number">
      内存使用率(0~100)
    </ResponseField>

    <ResponseField name="metrics" type="object">
      业务指标名值对（如 tasks=进行中任务数）
    </ResponseField>

  </Expandable>
</ResponseField>

<ResponseField name="info" type="any">
  网关的平台信息
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": [
    {
      "heartbeat_at": 0,
      "host": "",
      "id": "",
      "info": null,
      "load": {
        "cpu_usage": 0,
        "mem_usage": 0,
        "metrics": {}
      },
      "types": [
        0
      ]
    }
  ]
}
```

---

## 调用网关的api接口

`POST /server/v1/agent/call-gw-api`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

透传调用设备网关自身的 API，用于常规接口覆盖不到的排查与运维场景
（如查询网关内部状态、触发设备重连）。响应的 data 是网关原样返回的数据。

这是面向运维的低层接口：api 与 params 的取值取决于网关版本，没有稳定性承诺。
业务代码请不要依赖它，优先使用本组其它具名接口。

**请求参数**

<ParamField body="gw" type="string" required>
  网关，取值见「设备网关列表」
  示例：`devgw-1`
</ParamField>

<ParamField body="api" type="string" required>
  网关自身的接口路径
  示例：`/api/v1/status`
</ParamField>

<ParamField body="params" type="object">
  传给网关接口的参数
  示例：`{"device_id":"sw8kjx"}`
</ParamField>


请求示例：

```json
{
  "api": "/api/v1/status",
  "gw": "devgw-1",
  "params": {
    "device_id": "sw8kjx"
  }
}
```

**响应参数**

<ResponseField name="data" type="any">
  网关原样返回的数据（结构不固定）
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 删除设备

`POST /server/v1/agent/delete`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

删除已登记的设备。响应的 data 是被删除的设备 ID。

设备若正在会中，会先被移出频道。删除后同一台物理设备可以重新登记，
但会得到新的设备 ID。

**请求参数**

<ParamField body="id" type="string" required>
  设备id（最大长度 64）
  示例：`sw8kjx`
</ParamField>


请求示例：

```json
{
  "id": "sw8kjx"
}
```

**响应参数**

<ResponseField name="data" type="string">
  被删除的设备 ID
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": ""
}
```

---

## 设备详情

`POST /server/v1/agent/detail`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

查询单个设备的详情，包含连接参数、所属网关、在线状态。
设备 id 来自「新增设备」的返回值，或「设备列表」。

**请求参数**

<ParamField body="id" type="string" required>
  设备id（最大长度 64）
  示例：`sw8kjx`
</ParamField>


请求示例：

```json
{
  "id": "sw8kjx"
}
```

**响应参数**

<ResponseField name="id" type="string">
  agent id
</ResponseField>

<ResponseField name="name" type="string">
  代理名称
</ResponseField>

<ResponseField name="type" type="integer">
  代理类型
</ResponseField>

<ResponseField name="status" type="integer">
  在线状态
</ResponseField>

<ResponseField name="heartbeat_at" type="integer">
  上次心跳时间
</ResponseField>

<ResponseField name="contact" type="string">
  设备标识
</ResponseField>

<ResponseField name="conn_params" type="object">
  连接参数，已剔除机密项，见 NewAgent
</ResponseField>

<ResponseField name="gw" type="string">
  设备网关
</ResponseField>

<ResponseField name="remark" type="string">
  备注
</ResponseField>

<ResponseField name="subjects" type="array<object>">
  通道列表, 每个通道带最后一次上报的位置
  <Expandable title="元素字段">
    <ResponseField name="subject" type="string">
      通道编号, 空表示设备级位置
    </ResponseField>

    <ResponseField name="name" type="string">
      通道名称
    </ResponseField>

    <ResponseField name="lng" type="number">
      经度
    </ResponseField>

    <ResponseField name="lat" type="number">
      纬度
    </ResponseField>

    <ResponseField name="alt" type="number">
      海拔(米)
    </ResponseField>

    <ResponseField name="speed" type="number">
      速度
    </ResponseField>

    <ResponseField name="dir" type="number">
      方向(度)
    </ResponseField>

    <ResponseField name="pos_at" type="integer">
      设备侧定位时间, 0表示从未上报过位置
    </ResponseField>

  </Expandable>
</ResponseField>

<ResponseField name="pos" type="object">
  设备级位置(上报时不带通道编号的那条)
  <Expandable title="字段">
    <ResponseField name="lng" type="number">
      经度
    </ResponseField>

    <ResponseField name="lat" type="number">
      纬度
    </ResponseField>

    <ResponseField name="alt" type="number">
      海拔(米)
    </ResponseField>

    <ResponseField name="speed" type="number">
      速度
    </ResponseField>

    <ResponseField name="dir" type="number">
      方向(度)
    </ResponseField>

    <ResponseField name="pos_at" type="integer">
      设备侧定位时间
    </ResponseField>

  </Expandable>
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": {
    "conn_params": {},
    "contact": "",
    "gw": "",
    "heartbeat_at": 0,
    "id": "",
    "name": "",
    "pos": {
      "alt": 0,
      "dir": 0,
      "lat": 0,
      "lng": 0,
      "pos_at": 0,
      "speed": 0
    },
    "remark": "",
    "status": 0,
    "subjects": [
      {
        "alt": 0,
        "dir": 0,
        "lat": 0,
        "lng": 0,
        "name": "",
        "pos_at": 0,
        "speed": 0,
        "subject": ""
      }
    ],
    "type": 0
  }
}
```

---

## 设备列表

`POST /server/v1/agent/list-invite`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

分页查询可邀请的设备列表，通常用于在你的界面上给用户挑设备。

国标设备的每个通道会各占一条。响应里的 contact（设备标识）就是「邀请设备入会」
要传的值。

**请求参数**

<ParamField body="type" type="array<integer>" required>
  代理类型，2 SIP、3 H323、4 GB28181监控、5 RTSP拉流
  示例：`2,4`
</ParamField>

<ParamField body="keyword" type="string">
  关键词，模糊匹配显示名与设备标识（最大长度 100）
  示例：`会议室`
</ParamField>

<ParamField body="name" type="string">
  显示名称，精确筛选（最大长度 100）
  示例：`嘉宾席摄像头`
</ParamField>

<ParamField body="contact" type="string">
  设备标识，精确筛选（最大长度 100）
  示例：`50010700001320000001`
</ParamField>

<ParamField body="page" type="integer">
  页数，从1开始
  示例：`1`
</ParamField>

<ParamField body="per-page" type="integer">
  每页数据量
  示例：`10`
</ParamField>


请求示例：

```json
{
  "contact": "50010700001320000001",
  "keyword": "会议室",
  "name": "嘉宾席摄像头",
  "page": 1,
  "per-page": 10,
  "type": "2,4"
}
```

**响应参数**

<ResponseField name="id" type="string">
  agent id
</ResponseField>

<ResponseField name="name" type="string">
  代理名称
</ResponseField>

<ResponseField name="type" type="integer">
  代理类型
</ResponseField>

<ResponseField name="status" type="integer">
  在线状态
</ResponseField>

<ResponseField name="heartbeat_at" type="integer">
  上次心跳时间
</ResponseField>

<ResponseField name="contact" type="string">
  设备标识
</ResponseField>

<ResponseField name="conn_params" type="object">
  连接参数，已剔除机密项，见 NewAgent
</ResponseField>

<ResponseField name="gw" type="string">
  设备网关
</ResponseField>

<ResponseField name="remark" type="string">
  备注
</ResponseField>

<ResponseField name="subjects" type="array<object>">
  通道列表, 每个通道带最后一次上报的位置
  <Expandable title="元素字段">
    <ResponseField name="subject" type="string">
      通道编号, 空表示设备级位置
    </ResponseField>

    <ResponseField name="name" type="string">
      通道名称
    </ResponseField>

    <ResponseField name="lng" type="number">
      经度
    </ResponseField>

    <ResponseField name="lat" type="number">
      纬度
    </ResponseField>

    <ResponseField name="alt" type="number">
      海拔(米)
    </ResponseField>

    <ResponseField name="speed" type="number">
      速度
    </ResponseField>

    <ResponseField name="dir" type="number">
      方向(度)
    </ResponseField>

    <ResponseField name="pos_at" type="integer">
      设备侧定位时间, 0表示从未上报过位置
    </ResponseField>

  </Expandable>
</ResponseField>

<ResponseField name="pos" type="object">
  设备级位置(上报时不带通道编号的那条)
  <Expandable title="字段">
    <ResponseField name="lng" type="number">
      经度
    </ResponseField>

    <ResponseField name="lat" type="number">
      纬度
    </ResponseField>

    <ResponseField name="alt" type="number">
      海拔(米)
    </ResponseField>

    <ResponseField name="speed" type="number">
      速度
    </ResponseField>

    <ResponseField name="dir" type="number">
      方向(度)
    </ResponseField>

    <ResponseField name="pos_at" type="integer">
      设备侧定位时间
    </ResponseField>

  </Expandable>
</ResponseField>


响应示例：

```json
{
  "_meta": {
    "currentPage": 1,
    "pageCount": 5,
    "perPage": 20,
    "totalCount": 100
  },
  "code": 0,
  "data": [
    {
      "conn_params": {},
      "contact": "",
      "gw": "",
      "heartbeat_at": 0,
      "id": "",
      "name": "",
      "pos": {
        "alt": 0,
        "dir": 0,
        "lat": 0,
        "lng": 0,
        "pos_at": 0,
        "speed": 0
      },
      "remark": "",
      "status": 0,
      "subjects": [
        {
          "alt": 0,
          "dir": 0,
          "lat": 0,
          "lng": 0,
          "name": "",
          "pos_at": 0,
          "speed": 0,
          "subject": ""
        }
      ],
      "type": 0
    }
  ]
}
```

---

## 邀请设备入会

`POST /server/v1/agent/invite`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

把设备拉进频道，可以一次邀请多台。设备的 type 与 contact 从「设备列表」取。

设备入会是异步的：本接口返回成功只表示邀请已下发，设备实际上线要等 user_join
回调（设备的 uid 带 _agent_ 前缀）。邀请一个已在该频道的设备不会重复拉入。

设备接受邀请前会触发 agent_join 回调。若你订阅了该事件，需要按要求返回 sid，
否则设备无法入会 —— 详见「回调事件接入指南」。

SIP / H323 设备不支持 share_enabled=true：只要有一台这样传，整个请求返回错误码 1037，一台都不呼。

**请求参数**

<ParamField body="agents" type="array<object>" required>
  待邀请的设备列表
  <Expandable title="元素字段">
    <ParamField body="type" type="integer" required>
      代理类型，2 SIP、3 H323、4 GB28181监控、5 RTSP拉流
      示例：`4`
    </ParamField>

    <ParamField body="contact" type="string" required>
      设备标识，从「设备列表」取；国标设备格式为 设备编号:通道编号
      示例：`37070000082008000001:34020000001320000001`
    </ParamField>

    <ParamField body="nickname" type="string">
      会中昵称(可选)，留空则用设备的显示名
      示例：`嘉宾席摄像头`
    </ParamField>

    <ParamField body="dtmf" type="string">
      接通后自动发给设备的按键(可选，仅 SIP/H323)，用于呼第三方 MCU / 云会议时输入会议密码、走语音导航。 只允许 0-9 * # A-D，逗号表示停顿 0.5 秒，最长 64 个字符（最大长度 64）
      示例：`123456#`
    </ParamField>

    <ParamField body="dtmf_delay_ms" type="integer">
      音频接通后等多久再发 dtmf(可选)，单位毫秒，0~60000，不传默认 2000。对端要先放完提示音才收按键时调大
      示例：`3000`
    </ParamField>

    <ParamField body="camera_enabled" type="boolean">
      入会后是否发摄像头画面(可选)，不传默认 true。仍受会议层禁止策略约束：会议禁了摄像头，传 true 也开不了
      示例：`true`
    </ParamField>

    <ParamField body="mic_enabled" type="boolean">
      入会后是否发声音(可选)，不传默认 true。仍受会议层禁止策略约束
      示例：`true`
    </ParamField>

    <ParamField body="share_enabled" type="boolean">
      入会后是否直接共享画面(可选)，不传默认 false。仍受会议层禁止策略约束。 仅 RTSP / 国标等拉流设备生效(主画面改以屏幕共享发布)；SIP / H323 不支持，传 true 整个请求报 1037，终端要共享请在终端上按共享键
      示例：`false`
    </ParamField>

    <ParamField body="speaker_enabled" type="boolean">
      会议声音是否从设备喇叭放出(可选)，与 mic_enabled(设备麦克风进会)成对。 SIP / H323 不传默认 true；国标不传取网关配置(默认 false)，传 true 时入会后发起国标语音广播；RTSP 等拉流设备忽略
      示例：`true`
    </ParamField>

  </Expandable>
</ParamField>

<ParamField body="no" type="string" required>
  目标房间号：SMeeting 应用填会议房间号 room_no（不是 meeting_id），SRTC 应用填频道名
  示例：`021890611`
</ParamField>


请求示例：

```json
{
  "agents": [
    {
      "camera_enabled": true,
      "contact": "37070000082008000001:34020000001320000001",
      "dtmf": "123456#",
      "dtmf_delay_ms": 3000,
      "mic_enabled": true,
      "nickname": "嘉宾席摄像头",
      "share_enabled": false,
      "speaker_enabled": true,
      "type": 4
    }
  ],
  "no": "021890611"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 开关设备视频

`POST /server/v1/agent/set-camera-enabled`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

开关设备的摄像头。设备不像普通客户端那样能自己操作，只能由服务端下发。

若你订阅了 agent_operate 回调，本次操作会先征询你的业务后端，返回非 0 表示拒绝；
不订阅则默认允许。

**请求参数**

<ParamField body="uid" type="string">
  设备会中用户ID，不传代表对全频道设备操作。带 _agent_ 前缀，从「在线/离线成员列表」或 user_join 回调拿（仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`_agent_co63jg6g54hu3b0xhtie`
</ParamField>

<ParamField body="channel" type="string" required>
  频道名（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="enabled" type="boolean">
  是否启用
</ParamField>

<ParamField body="op_uid" type="string">
  主持人uid，用于审计
  示例：`1001`
</ParamField>


请求示例：

```json
{
  "channel": "fire",
  "enabled": false,
  "op_uid": "1001",
  "uid": "_agent_co63jg6g54hu3b0xhtie"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 开关设备音频

`POST /server/v1/agent/set-mic-enabled`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

开关设备的麦克风，语义与「开关设备视频」一致。

**请求参数**

<ParamField body="uid" type="string">
  设备会中用户ID，不传代表对全频道设备操作。带 _agent_ 前缀（仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`_agent_co63jg6g54hu3b0xhtie`
</ParamField>

<ParamField body="channel" type="string" required>
  频道名（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="enabled" type="boolean">
  是否启用
</ParamField>

<ParamField body="op_uid" type="string">
  主持人uid，用于审计
  示例：`1001`
</ParamField>


请求示例：

```json
{
  "channel": "fire",
  "enabled": false,
  "op_uid": "1001",
  "uid": "_agent_co63jg6g54hu3b0xhtie"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 向设备发按键

`POST /server/v1/agent/send-dtmf`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

向通话中的 SIP / H323 设备发按键（DTMF），用于语音导航选菜单、输入第三方会议的密码等。
设备会依次按下 digits 里的键；接口只表示已交给设备网关，不等按键发完。
若只是入会时要输一次会议密码，直接在「邀请设备入会」里传 dtmf 更省事。

**请求参数**

<ParamField body="uid" type="string" required>
  设备会中用户ID，带 _agent_ 前缀，从「在线/离线成员列表」或 user_join 回调拿（仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`_agent_co63jg6g54hu3b0xhtie`
</ParamField>

<ParamField body="channel" type="string" required>
  设备所在频道名（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="digits" type="string" required>
  按键串，只允许 0-9 * # A-D，逗号表示停顿 0.5 秒，最长 64 个字符（最大长度 64）
  示例：`1#`
</ParamField>

<ParamField body="duration_ms" type="integer">
  每个键的按下时长(可选)，单位毫秒，不传或 0 用默认 160，最小按 40 算
  示例：`160`
</ParamField>


请求示例：

```json
{
  "channel": "fire",
  "digits": "1#",
  "duration_ms": 160,
  "uid": "_agent_co63jg6g54hu3b0xhtie"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 切换设备看到的画面

`POST /server/v1/agent/switch-subscribe`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

设备入会后默认看 MCU 合成画面，调用本接口可以改成看频道里某位成员的摄像头或屏幕共享，
也可以随时切回合成画面。设备不会退会、话机呼叫不会断，只换它收到的那一路视频。
一次可以切多台设备（uids），整批切到同一画面，各台互不影响。

目标成员还没开摄像头 / 还没入会也能切：设备会保持原画面，等对方开始发布后自动出画。
设备在上一次切换完成前（通常一两秒内）再次切换会失败，稍后重试即可。

部分设备切换失败时整个请求仍返回成功（code 为 0），data 里逐台列出失败的设备及原因，
data 为空数组表示全部成功；只有请求本身不合法（如没传 sub_tdesc）时才整体报错。
需设备网关 1.8.5 及以上版本。

**请求参数**

<ParamField body="uids" type="array<string>" required>
  要切换的设备会中用户ID列表，带 _agent_ 前缀，从「在线/离线成员列表」或 user_join 回调拿；单次最多 100 个，整批切到同一画面（仅支持大小写字母、数字、下划线 _ 与连字符 -）（最大长度 100）
  示例：`["_agent_co63jg6g54hu3b0xhtie","_agent_co63jg6g54hu3b0xhtif"]`
</ParamField>

<ParamField body="uid" type="string">
  已废弃，请改用 uids。只切一台设备的旧写法，仅在 uids 为空时生效，失败时直接返回错误（不走 data 里的失败明细）（仅支持大小写字母、数字、下划线 _ 与连字符 -）
</ParamField>

<ParamField body="channel" type="string" required>
  设备所在频道名（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="sub_uid" type="string">
  要让设备看谁：频道里另一位成员的用户ID。不传、传空或传 __mcu__ 表示切回 MCU 合成画面(设备入会时的默认画面)（最大长度 64）
  示例：`1001`
</ParamField>

<ParamField body="sub_tdesc" type="string">
  看这位成员的哪一路视频：camera_big 摄像头大流、camera_small 摄像头小流、screen 屏幕共享。sub_uid 是普通成员时必传，切回合成画面时忽略（最大长度 32）
  示例：`camera_big`
</ParamField>


请求示例：

```json
{
  "channel": "fire",
  "sub_tdesc": "camera_big",
  "sub_uid": "1001",
  "uids": [
    "_agent_co63jg6g54hu3b0xhtie",
    "_agent_co63jg6g54hu3b0xhtif"
  ]
}
```

**响应参数**

<ResponseField name="uid" type="string">
  切换失败的设备会中用户ID
  示例：`_agent_co63jg6g54hu3b0xhtie`
</ResponseField>

<ResponseField name="code" type="integer">
  错误码。设备网关返回的有：设备不在网关上为404、设备不能看自己为400、设备上一次切换还没完成或正在跳转会议为409(稍后重试即可)；其余为本平台错误码，如成员不在频道中为1023
  示例：`409`
</ResponseField>

<ResponseField name="msg" type="string">
  错误描述
  示例：`switch in progress`
</ResponseField>


响应示例：

```json
{
  "code": 0,
  "data": [
    {
      "code": 409,
      "msg": "switch in progress",
      "uid": "_agent_co63jg6g54hu3b0xhtie"
    }
  ]
}
```

---

## 开关设备共享

`POST /server/v1/agent/set-share-enabled`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

开关设备的屏幕共享。enabled=true 时：RTSP / 国标等拉流设备把主画面改为以屏幕共享（screen）发布，
频道里的客户端会像看普通屏幕共享一样看到它，MCU 合成画面也按共享显示。
SIP / H323 终端不支持远程开始共享，enabled=true 返回错误码 1037：终端要共享请在终端上按共享键（辅流 / 双流键）。
enabled=false 撤销设备的屏幕共享，拉流设备切回摄像头画面；SIP / H323 终端自己发起的辅流会被撤销，并尽量让终端交出共享权。

本接口只负责让设备发出 / 撤销共享，**不做共享互斥**：频道里同一时刻只允许一人共享的话，
请在你的业务后端先判断再调用。需设备网关支持外部启动共享的版本。

**请求参数**

<ParamField body="uid" type="string" required>
  设备会中用户ID，带 _agent_ 前缀，从「在线/离线成员列表」或 user_join 回调拿（仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`_agent_co63jg6g54hu3b0xhtie`
</ParamField>

<ParamField body="channel" type="string" required>
  设备所在频道名（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="enabled" type="boolean">
  true 开始共享，false 停止共享。SIP / H323 终端不支持远程开始共享，传 true 报 1037(要共享请在终端上按共享键)； 传 false 可停止终端正在发的辅流共享
  示例：`true`
</ParamField>


请求示例：

```json
{
  "channel": "fire",
  "enabled": true,
  "uid": "_agent_co63jg6g54hu3b0xhtie"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

## 开关设备喇叭

`POST /server/v1/agent/set-speaker-enabled`

鉴权：需要（见[概览](/zh/rtc/server-api/overview)）

开关设备喇叭：会议里的声音是否从设备放出来，与「开关设备音频」（设备麦克风的声音进不进会）成对。
SIP / H323 终端：开关送给终端的会议声音；国标监控：开 = 发起国标语音广播，关 = 结束广播；
RTSP 等拉流设备没有喇叭，调用无效果。设备入会时的初始值见「邀请设备入会」的 speaker_enabled。
需设备网关支持设备喇叭开关的版本。

**请求参数**

<ParamField body="uid" type="string" required>
  设备会中用户ID，带 _agent_ 前缀，从「在线/离线成员列表」或 user_join 回调拿（仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`_agent_co63jg6g54hu3b0xhtie`
</ParamField>

<ParamField body="channel" type="string" required>
  设备所在频道名（长度 64 字节以内，仅支持大小写字母、数字、下划线 _ 与连字符 -）
  示例：`fire`
</ParamField>

<ParamField body="enabled" type="boolean">
  true 让会议声音从设备喇叭放出，false 不放。SIP / H323 开关送给终端的会议声音； 国标开 = 发起语音广播、关 = 结束广播；RTSP 等拉流设备没有喇叭，调用无效果
  示例：`true`
</ParamField>


请求示例：

```json
{
  "channel": "fire",
  "enabled": true,
  "uid": "_agent_co63jg6g54hu3b0xhtie"
}
```

**响应参数**

`data` 为 null

响应示例：

```json
{
  "code": 0,
  "data": null
}
```

---

