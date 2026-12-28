---
title: "MeetingMessageEvent"
description: "接收当前会议的成员聊天、系统消息与应用扩展消息"
---

`MeetingMessageEvent` 接收当前会议的消息，通过 `MeetingEngine.messageEvent` 注册。可继承 `MeetingMessageSimpleEvent` 按需覆写。

## 使用说明

+ 聊天消息用 `onReceiveChatMessage`，自定义消息用 `onCustomMessage`（2.1.6 起）。
+ 为兼容旧版本，自定义消息仍会同时触发原来的 `onReceiveChatMessage` / `onReceiveSystemMessage` / `onExtensionMessage`，应用只需处理其中一处，避免重复。
+ 该监听在离会时清除；下一场会议需要重新赋值。

## 接口方法

### onCustomMessage(action, message, operatorUid, isPrivate)

```kotlin
fun onCustomMessage(
    action: String,
    message: String,
    operatorUid: String,
    isPrivate: Boolean
)
```

方法说明：收到自定义消息（2.1.6 起）。成员发的、服务端发的都从这里通知，SDK 不认识的会中消息也从这里原样交给应用。

参数说明：

| 参数 | 说明 |
| --- | --- |
| `action` | 消息名。成员用 `sendRoomCustomMessage` 发的为 `user_send_room_chat_message`，服务端接口发的为 `admin_send_room_chat_message`，其余为原始消息名。 |
| `message` | 自定义消息的内容；SDK 不认识的消息为原始内容（JSON 字符串）。 |
| `operatorUid` | 发送者 UID，服务端发送时可能为空串。 |
| `isPrivate` | 是否只发给了指定成员；SDK 不认识的消息无法判断，固定为 `false`。 |

返回值说明：无（`Unit`）。

### onReceiveChatMessage(operatorUid, message, chatMessageType)

```kotlin
fun onReceiveChatMessage(
    operatorUid: String,
    message: String,
    chatMessageType: ChatMsgType
)
```

方法说明：收到成员发送的房间聊天消息。

参数说明：

| 参数 | 说明 |
| --- | --- |
| `operatorUid` | 发送成员 UID。 |
| `message` | 消息内容。 |
| `chatMessageType` | 文本、文件、图片或语音等聊天类型。 |

返回值说明：无（`Unit`）。

### onReceiveSystemMessage(message, chatMessageType)

```kotlin
fun onReceiveSystemMessage(
    message: String,
    chatMessageType: ChatMsgType
)
```

方法说明：收到服务端发送的房间消息。自定义消息（类型为 `ChatMsgType.Custom`）建议改用 `onCustomMessage`。

参数说明：

| 参数 | 说明 |
| --- | --- |
| `message` | 系统消息内容。 |
| `chatMessageType` | 消息类型。 |

返回值说明：无（`Unit`）。

### onExtensionMessage(uid, nickname, action, content)

```kotlin
fun onExtensionMessage(
    uid: String?,
    nickname: String?,
    action: String,
    content: String
)
```

方法说明：收到消息名以 `app` 开头的会中自定义消息，建议改用 `onCustomMessage`。

参数说明：

| 参数 | 说明 |
| --- | --- |
| `uid` | 可空发送者 UID。 |
| `nickname` | 可空发送者昵称。 |
| `action` | 应用自定义动作名。 |
| `content` | 应用自定义内容。 |

返回值说明：无（`Unit`）。
