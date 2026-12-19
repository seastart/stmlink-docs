---
title: "srtc.agent"
description: "AI 智能体接入工具（0.2.7 起）：校验并解析平台派发的 webhook 通知（agent_start / agent_stop），用任务凭证回写告警。把自己的 AI 做成可被平台派进频道的智能体时读这页。"
---

`srtc.agent` 配合服务端的 [AI 智能体接入](/zh/rtc/server-api/guides/ai-agent)使用：平台需要智能体进频道时 POST 你登记的 webhook，
本模块负责验签、解析通知和回写告警。只用标准库、不依赖 C 库，webhook 服务可以和入会进程分开部署。

```python
import srtc
import srtc.agent as agent

evt = agent.parse_webhook(headers, body, secret)     # 验签 + 解析
if isinstance(evt, agent.AgentStart):                # 以观众身份入会：只收流，不计并发
    ch = await srtc.Channel.join(evt.rtc_token, handler=MyHandler())
    await agent.report_alarm(evt, "专家张三离开座位超过 30 秒", target_uid="u1001", kind="leave_seat")
elif isinstance(evt, agent.AgentStop):               # 任务已结束，退出频道
    ...
# webhook 须返回 HTTP 200 + agent.WEBHOOK_OK
```

---

## parse_webhook

```python
def parse_webhook(headers: Mapping[str, str], body: bytes, secret: str,
                  max_skew: int = 300) -> AgentStart | AgentStop | _Unknown
```

校验 webhook 签名并解析事件。

| 参数 | 说明 |
| --- | --- |
| `headers` | 请求头映射，键名不区分大小写（如 `http.server` 的 `self.headers`、Flask 的 `request.headers`） |
| `body` | 请求体**原始字节**，不要先解析再序列化 |
| `secret` | 登记智能体时拿到的签名密钥 |
| `max_skew` | 请求头 `timestamp` 与本机时间允许的最大偏差（秒），超出视为重放；传 `0` 不检查 |

**返回**：`AgentStart`、`AgentStop`，或未识别的事件（平台新增事件时老版本 SDK 不会报错，同样应返回 `WEBHOOK_OK`）。

**异常**：

+ `SdkError`（`ErrorCode.TOKEN_INVALID`）：签名不对或时间戳超出范围
+ `SdkError`（`ErrorCode.MESSAGE_DECODE_FAILED`）：请求体不是合法 JSON

## sign

```python
def sign(app_id: str, secret: str, nonce: str, timestamp: str, body: bytes) -> str
```

按平台的算法计算签名：`HmacSHA256(secret, "app_id=..&nonce=..&timestamp=..&" + 请求体)`，返回小写十六进制。
`parse_webhook` 内部已调用，自己实现验签或写测试时才需要。

## report_alarm

```python
async def report_alarm(start: AgentStart, brief: str, *, level: int = ALARM_WARNING, kind: str = "",
                       detail: str = "", target_uid: str = "", extra: dict | None = None,
                       timeout: float = 10) -> None
```

回写告警：记入平台告警并经 `alarm` 回调通知业务系统；使用会议服务时，会中有告警权限的人会收到提示。
内部用 `start.api_url` 与 `start.task_token` 调用[AI 智能体上报告警](/zh/rtc/server-api/ai-agent#ai-智能体上报告警)接口。

| 参数 | 说明 |
| --- | --- |
| `start` | 本任务**最近一次**收到的 `AgentStart`（重新派发后旧的凭证作废） |
| `brief` | 一句话说明，超过 60 字截断 |
| `level` | `ALARM_INFO` / `ALARM_WARNING`（默认）/ `ALARM_SEVERE`；提示级不弹会中提示 |
| `kind` | 自定义告警类型；同一 `kind` 针对同一 `target_uid` 10 秒内只记一条 |
| `detail` | 详细说明，超过 600 字截断 |
| `target_uid` | 告警针对的频道成员 |
| `extra` | 自定义附加信息，原样随告警回调下发 |
| `timeout` | 请求超时（秒） |

**异常**：`SdkError`

+ `code` 为 `1073`：任务已结束，应停止上报
+ `code` 为 `1072`：任务凭证无效
+ `ErrorCode.CONNECTION_FAILED`：网络错误或 HTTP 非 200
+ `ErrorCode.INVALID_ARGUMENT`：`start` 里没有 `api_url` 或 `task_token`

## report_alarm_sync

```python
def report_alarm_sync(start: AgentStart, brief: str, *, level: int = ALARM_WARNING, kind: str = "",
                      detail: str = "", target_uid: str = "", extra: dict | None = None,
                      timeout: float = 10) -> None
```

`report_alarm` 的同步版本，参数与异常相同，用于不在事件循环里的代码（如推理线程）。

---

## AgentStart

```python
@dataclass(frozen=True)
class AgentStart:
    task_id: str
    agent_id: str
    channel: str
    uid: str
    rtc_token: str
    task_token: str
    api_url: str
    biz: Any = None
    app_id: str = ""
```

`agent_start` 通知：请入会开始工作。同一任务可能因重新派发再收到一次，以最新的为准。

| 字段 | 说明 |
| --- | --- |
| `task_id` | 任务 ID，重新派发时不变 |
| `agent_id` | 智能体 ID |
| `channel` | 频道（使用会议服务时即会议 ID） |
| `uid` | 入会 uid（令牌里已带），用来在成员列表里认出自己 |
| `rtc_token` | 观众入会令牌，交给 `Channel.join` |
| `task_token` | 任务凭证，回写告警时用；任务结束即失效 |
| `api_url` | 服务端接口地址前缀（以 `/` 结尾） |
| `biz` | 发起方透传的业务信息；使用会议服务时为 `{meeting_id, room_no, title}` |
| `app_id` | 应用 ID |

## AgentStop

```python
@dataclass(frozen=True)
class AgentStop:
    task_id: str
    channel: str
    reason: str = ""
    app_id: str = ""
```

`agent_stop` 通知：任务已结束，请退出（平台同时会把智能体移出频道）。
`reason`：`stop` 主动停止、`channel_destroy` 频道销毁、`notify_failed` 通知失败、`join_timeout` 迟迟未入会。

## 常量

| 常量 | 值 | 说明 |
| --- | --- | --- |
| `WEBHOOK_OK` | `b'{"code":0}'` | webhook 的成功响应体，配合 HTTP 200 返回 |
| `EVENT_START` | `"agent_start"` | 事件名 |
| `EVENT_STOP` | `"agent_stop"` | 事件名 |
| `ALARM_INFO` | `1` | 提示：只记录和回调，不弹会中提示 |
| `ALARM_WARNING` | `2` | 警告（默认） |
| `ALARM_SEVERE` | `3` | 严重 |
