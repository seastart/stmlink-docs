---
title: "MeetingMessageEvent"
description: "Receive the current meeting's member chat messages, system messages, and app extension messages through MeetingEngine.messageEvent. Read this when you build in-meeting chat or exchange in-meeting custom messages."
---

`MeetingMessageEvent` receives messages in the current meeting and is registered through `MeetingEngine.messageEvent`. You can extend `MeetingMessageSimpleEvent` and override only what you need.

## Usage notes

+ Use `onReceiveChatMessage` for chat messages and `onCustomMessage` (since 2.1.6) for custom messages.
+ For backward compatibility, a custom message still triggers the original `onReceiveChatMessage` / `onReceiveSystemMessage` / `onExtensionMessage` as well. Handle it in only one place to avoid duplicates.
+ This listener is cleared when you exit the meeting; reassign it for the next meeting.

## Methods

### onCustomMessage(action, message, operatorUid, isPrivate)

```kotlin
fun onCustomMessage(
    action: String,
    message: String,
    operatorUid: String,
    isPrivate: Boolean
)
```

Description: Received a custom message (since 2.1.6). Messages sent by members and by the server both arrive here, and in-meeting messages the SDK does not recognize are passed through as is.

Parameters:

| Parameter | Description |
| --- | --- |
| `action` | Message name. `user_send_room_chat_message` for messages members send with `sendRoomCustomMessage`, `admin_send_room_chat_message` for messages sent through the server API, and the original name for others. |
| `message` | Content of the custom message; for messages the SDK does not recognize, the original content (JSON string). |
| `operatorUid` | Sender UID; may be an empty string when sent by the server. |
| `isPrivate` | Whether the message was sent only to specified members; always `false` for messages the SDK does not recognize, because it cannot be determined. |

Returns: None (`Unit`).

### onReceiveChatMessage(operatorUid, message, chatMessageType)

```kotlin
fun onReceiveChatMessage(
    operatorUid: String,
    message: String,
    chatMessageType: ChatMsgType
)
```

Description: Received a room chat message sent by a member.

Parameters:

| Parameter | Description |
| --- | --- |
| `operatorUid` | Sender member UID. |
| `message` | Message content. |
| `chatMessageType` | Chat type such as text, file, image, or voice. |

Returns: None (`Unit`).

### onReceiveSystemMessage(message, chatMessageType)

```kotlin
fun onReceiveSystemMessage(
    message: String,
    chatMessageType: ChatMsgType
)
```

Description: Received a room message sent by the server. For custom messages (type `ChatMsgType.Custom`), prefer `onCustomMessage`.

Parameters:

| Parameter | Description |
| --- | --- |
| `message` | System message content. |
| `chatMessageType` | Message type. |

Returns: None (`Unit`).

### onExtensionMessage(uid, nickname, action, content)

```kotlin
fun onExtensionMessage(
    uid: String?,
    nickname: String?,
    action: String,
    content: String
)
```

Description: Received an in-meeting custom message whose name starts with `app`; prefer `onCustomMessage`.

Parameters:

| Parameter | Description |
| --- | --- |
| `uid` | Nullable sender UID. |
| `nickname` | Nullable sender nickname. |
| `action` | App-defined action name. |
| `content` | App-defined content. |

Returns: None (`Unit`).
