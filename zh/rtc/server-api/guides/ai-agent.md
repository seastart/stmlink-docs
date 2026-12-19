---
title: "AI 智能体接入指南"
description: "把你自己的 AI（视觉分析、语音对话等）接进频道：登记智能体、平台用 webhook 派发任务、智能体以观众身份入会、发现异常回写告警。做 AI 行为分析、AI 监考 / 监标这类功能前读这页。"
---

AI 智能体是**你自己开发和部署的 AI 程序**，比如盯着摄像头画面判断人有没有离开座位的视觉分析服务。
平台负责在需要的时候把它「派」进频道：通知它入会、给它入会令牌、它掉线了重新派，频道结束时让它退出；
智能体发现异常时调接口回写告警，告警再经回调通知你的业务后端，使用会议服务时还会提示给会中的主持人。

单个接口的参数与返回结构见 [AI 智能体](/zh/rtc/server-api/ai-agent)。

## 整体流程

```text
1. 登记智能体        POST /server/v1/ai-agent/create        → agent_id + secret（只返回这一次）
2. 派进频道          POST /server/v1/ai-agent/start         → task_id
3. 平台通知智能体    POST {webhook_url}?event=agent_start   → 带 rtc_token、task_token
4. 智能体入会        用 rtc_token 以观众身份加入频道，订阅要分析的音视频
5. 回写告警          POST {api_url}ai-agent/task/alarm      → 平台发 alarm 回调给你
6. 结束              ai-agent/stop 或频道销毁 → 平台通知 agent_stop，并把智能体移出频道
```

第 1、2 步由你的业务后端调用（app_key 签名，与其它服务端 API 相同）；第 3~6 步是平台与智能体之间的交互。
使用会议服务时，第 2 步可以不调：会议服务能在会议开始时自动拉起智能体，见 SMeeting 的 [AI 智能体](/zh/meeting/server-api/guides/ai-agent)。

## 登记智能体

调[登记 AI 智能体](/zh/rtc/server-api/ai-agent#登记-ai-智能体)，传名称和接收通知的 `webhook_url`，返回：

+ `agent_id`：启停任务时用
+ `secret`：通知签名密钥，**只在登记时返回一次**，请配置到智能体里。丢了或泄露了调[重置 AI 智能体密钥](/zh/rtc/server-api/ai-agent#重置-ai-智能体密钥)，旧密钥立即失效

`name` 同时是智能体在频道里的昵称。停用（`enabled: false`）后不能再启动新任务，已在运行的不受影响。

`webhook_url` 要能被 SRTC 服务端访问到。私有化部署时智能体通常与服务端在同一内网，填内网地址即可。

## 派进频道

调[启动 AI 智能体任务](/zh/rtc/server-api/ai-agent#启动-ai-智能体任务)，传 `agent_id`、`channel`，可选 `biz`：

+ 频道须已开启，否则返回 `1024`
+ `biz` 是你的业务信息（如会议 ID、标题），平台不解析，原样放进给智能体的 `agent_start` 通知里
+ 同一频道同一智能体已有未结束的任务时不另起，直接返回该任务，所以可以放心重复调用

任务状态：`1` 启动中（已派发，等智能体入会）、`2` 运行中（智能体在频道里）、`3` 已结束、`4` 失败。
用[任务列表](/zh/rtc/server-api/ai-agent#ai-智能体任务列表)查看，`end_reason` 是结束原因。

## 接收派发通知（webhook）

平台向 `webhook_url` 发 POST 请求，格式与[事件回调](/zh/rtc/server-api/guides/callbacks)相同，只是**签名密钥换成登记时拿到的 `secret`**：

```text
POST {webhook_url}?event=agent_start
Content-Type: application/json; charset=utf-8
app_id: 68b3ft51smhz0x5glscw9whm78bw57uu
nonce: m4x9k2a1b2c3d4
timestamp: 1718250917
signature: 9f2c…
```

```json
{
  "app_id": "68b3ft51smhz0x5glscw9whm78bw57uu",
  "time": 1718250917,
  "event": "agent_start",
  "data": {
    "task_id": "t3n8vx",
    "agent_id": "a8k2mq",
    "channel": "fire",
    "uid": "_agentx_ai_t3n8vx",
    "rtc_token": "eyJ…",
    "task_token": "Zk3q…",
    "api_url": "https://rtc.example.com/server/v1/",
    "biz": { "meeting_id": "m123", "title": "评标会" }
  }
}
```

这些通知**不会**发到你用「设置回调」注册的 `cb_url`，也不需要订阅。

### 验签

```text
signature = HMACSHA256(secret, "app_id={app_id}&nonce={nonce}&timestamp={timestamp}&{请求体原文}")
```

结果是小写十六进制。请求体用收到的**原始字节**参与计算，不要先解析再序列化。
验签不通过的请求一律拒绝，建议同时检查 `timestamp` 与本机时间相差不超过 5 分钟，防止重放。
`rtc_token` 与 `task_token` 都是凭证，不要写进日志。

### 应答

+ HTTP 状态码 `200`，响应体 `{"code":0}`
+ 超时 **5 秒**。入会要花几秒，**先应答、再异步入会**
+ 应答失败（非 200、非 JSON、`code` 非 0、超时）时，`agent_start` 会重试 3 次，仍失败则任务失败（`end_reason` 为 `notify_failed`），并产生一条告警；`agent_stop` 只重试 1 次

### `agent_start` — 请入会开始工作

| 字段 | 说明 |
| --- | --- |
| `task_id` | 任务 ID。同一任务重新派发时不变 |
| `agent_id` | 智能体 ID |
| `channel` | 频道 |
| `uid` | 智能体在频道里的 uid，令牌里已带，用来在成员列表里认出自己 |
| `rtc_token` | 观众入会令牌，直接交给 SDK 加入频道 |
| `task_token` | 任务凭证，回写告警时放在请求头 `task-token`。任务结束即失效 |
| `api_url` | 服务端接口地址前缀（以 `/` 结尾），回写告警即 `POST {api_url}ai-agent/task/alarm` |
| `biz` | 启动任务时传入的业务信息，原样转交 |

**同一个 `task_id` 可能收到多次 `agent_start`**：派发后 60 秒内没进入频道，或运行中掉线 60 秒没回来，
平台会重新派发，每次都带新的 `rtc_token` 与 `task_token`，旧的作废。所以按 `task_id` 管理任务，
收到新的 `agent_start` 时用新令牌重新入会。一个任务最多派发 3 次（含首次），仍不成功则任务失败
（`end_reason` 为 `join_timeout`），并产生一条告警。

### `agent_stop` — 任务已结束，请退出

```json
{ "task_id": "t3n8vx", "channel": "fire", "reason": "stop" }
```

`reason`：`stop` 主动停止、`channel_destroy` 频道销毁、`notify_failed` 通知送不到、`join_timeout` 迟迟未进入频道。

平台发通知的同时会把智能体移出频道，所以即使没收到这条通知，智能体也会被断开。收到后释放这个任务的资源即可。

## 入会

用 `rtc_token` 加入频道，各端 SDK 都可以；服务端 AI 推荐 [Python SDK](/zh/rtc/python/quickstart)，它带了处理通知的工具（见下文示例）。

+ 智能体以**观众身份**入会：只收流，不能发布音视频
+ 不计入并发授权；uid 以 `_` 开头，各端不会把它显示在成员列表里
+ 其它端在用户扩展属性 `props` 里能看到 `ai_agent_id`、`ai_agent_kind`，据此认出这是哪个智能体
+ 入会后订阅要分析的流即可，订阅方式与普通成员相同

## 回写告警

智能体发现异常时调[AI 智能体上报告警](/zh/rtc/server-api/ai-agent#ai-智能体上报告警)：

```text
POST {api_url}ai-agent/task/alarm
Content-Type: application/json
task-token: {agent_start 里的 task_token}
```

```json
{
  "level": 2,
  "kind": "leave_seat",
  "brief": "专家张三离开座位超过 30 秒",
  "detail": "14:02:10 起画面中无人",
  "target_uid": "u1001",
  "extra": { "snapshot_key": "x.jpg" }
}
```

**这个接口不用 app_key 签名**（智能体不应持有 app_key），只凭请求头 `task-token` 鉴权。

| 字段 | 说明 |
| --- | --- |
| `brief` | 必填，一句话说明，超过 60 字截断 |
| `level` | `1` 提示、`2` 警告（默认）、`3` 严重。提示级只记录和回调，不在会中弹提示 |
| `kind` | 自定义告警类型，不传为 `agent_alarm` |
| `detail` | 详细说明，超过 600 字截断 |
| `target_uid` | 告警针对的频道成员，无则不传 |
| `extra` | 自定义附加信息，原样随告警回调下发 |

+ 同一 `kind` 针对同一 `target_uid`，10 秒内只记一条，多余的直接忽略（同样返回成功），智能体不必自己去重
+ 凭证错误返回 `1072`，任务已结束返回 `1073`，收到 `1073` 就停止上报
+ 告警经 [`alarm` 回调](/zh/rtc/server-api/guides/callbacks#alarm-—-业务告警)通知你的业务后端，`source` 为 `agent`，`resource` 为任务 ID，
  `extra` 里带 `agent_id`、`agent_name`、`task_id` 和你上报的 `extra` 字段
+ 使用会议服务时，警告及以上级别的告警还会提示给会中有权限查看告警的成员，见 SMeeting 的 [AI 智能体](/zh/meeting/server-api/guides/ai-agent#会中告警提示)

## 用 Python SDK 实现智能体

Python SDK（0.2.7 起）的 [`srtc.agent`](/zh/rtc/python/api-reference/agent) 模块封装了验签、解析通知和回写告警，只用标准库，
webhook 服务可以与入会进程分开部署：

```python
import srtc
import srtc.agent as agent

SECRET = "登记智能体时拿到的 secret"

def on_webhook(headers, body: bytes) -> tuple[int, bytes]:
    """接到 webhook 时调用，返回 (HTTP 状态码, 响应体)"""
    try:
        evt = agent.parse_webhook(headers, body, SECRET)   # 验签 + 解析，失败抛 srtc.SdkError
    except srtc.SdkError:
        return 401, b""
    if isinstance(evt, agent.AgentStart):
        start_task(evt)      # 投递到你的事件循环里异步入会，不要在这里等
    elif isinstance(evt, agent.AgentStop):
        stop_task(evt.task_id)
    return 200, agent.WEBHOOK_OK                          # 先应答，再干活


async def run_task(evt: agent.AgentStart):
    async with await srtc.Channel.join(evt.rtc_token, handler=MyHandler()) as ch:
        # 订阅要分析的流，发现异常时回写告警
        await agent.report_alarm(evt, "专家张三离开座位超过 30 秒",
                                 kind="leave_seat", target_uid="u1001")
        ...
```

各接口的参数与异常见 [srtc.agent](/zh/rtc/python/api-reference/agent)。

## 错误码

| 错误码 | 含义 | 处理 |
| --- | --- | --- |
| `1069` | AI 智能体不存在 | 检查 `agent_id` |
| `1070` | AI 智能体未启用 | 调修改接口把 `enabled` 改为 `true` |
| `1071` | AI 任务不存在 | 检查 `task_id` |
| `1072` | AI 任务凭证无效 | 用最近一次 `agent_start` 里的 `task_token` |
| `1073` | AI 任务已结束 | 停止上报，等待新的 `agent_start` |

全部错误码见[错误码](/zh/rtc/server-api/error-codes)。
