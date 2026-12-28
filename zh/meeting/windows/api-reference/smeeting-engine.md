---
title: "ISMeetingEngine 引擎接口"
description: "Windows SMeeting SDK 引擎级 C++ 接口参考"
---

`ISMeetingEngine` 是 SDK 引擎对象，负责登录会话、会议管理 HTTP 接口、频道生命周期、本地设备、设备枚举、会前网络检测、IM、云存储等引擎级能力。

会中操作和远端媒体对象在 [ISMeetingChannel](/zh/meeting/windows/api-reference/smeeting-channel) 中。

---

## 全局函数

### 初始化引擎
```cpp
SMEETING_API StatusCode SMEETING_CALL SMeetingEngine_Init(ISMeetingEngine** meet);
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| meet | ISMeetingEngine** | 输出的引擎对象指针 |

**返回值**

`StatusCode` - 错误码

### 获取 SDK 版本
```cpp
SMEETING_API StatusCode SMEETING_CALL SMeetingEngine_Version(std::string& s);
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| s | std::string& | 输出版本信息字符串 |

**返回值**

`StatusCode` - 错误码

### 获取错误码描述
```cpp
SMEETING_API void SMEETING_CALL SMeetingEngine_GetStatusMsg(StatusCode code, char* msg);
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| code | StatusCode | 错误码 |
| msg | char* | 输出错误描述缓冲区，至少 256 字节 |

输出为 UTF-8 编码，以 `\0` 结尾，默认英文，语言跟随 `SMeetingEngine_SetLanguage`。`1.0.0-alpha.9` 及以前输出的是 GB2312 编码。

### 获取最近一次错误描述
```cpp
SMEETING_API void SMEETING_CALL SMeetingEngine_GetLastErrorMessage(char* msg);
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| msg | char* | 输出错误描述缓冲区，至少 256 字节，UTF-8 编码 |

自 `1.0.0-alpha.10` 起提供。同步接口返回 `1000`～`99999` 的服务端错误码时，紧接着调用可取到服务端给出的描述；没有错误时为空串。异步接口的错误描述直接看回调的第二个参数。

### 设置语言
```cpp
SMEETING_API void SMEETING_CALL SMeetingEngine_SetLanguage(const char* lang);
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| lang | const char* | 语言代码（BCP 47，如 `"zh-CN"`、`"en"`） |

进程级设置，影响 SDK 的错误文案与后端请求语言，任意时刻可调用。未调用时，SDK 错误文案为英文，后端请求语言跟随 Windows 的区域设置。

---

## 引擎配置与回调

### 获取引擎配置对象
```cpp
virtual StatusCode getSetting(ISMeetingSetting** sett) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| sett | ISMeetingSetting** | 输出配置对象指针 |

**返回值**

`StatusCode` - 错误码

### 设置引擎事件回调
```cpp
virtual StatusCode setEventHandler(ISMeetingEngineEvent* e) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| e | ISMeetingEngineEvent* | 事件回调对象 |

**返回值**

`StatusCode` - 错误码

---

## 登录登出接口

### 用户登录
```cpp
virtual StatusCode login(std::string token, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| token | std::string | 登录凭证 token |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 用户登出
```cpp
virtual StatusCode logout(Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 获取自身信息
```cpp
virtual StatusCode getSelf(Callback back) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 获取设备列表
```cpp
virtual StatusCode listAgent(std::vector<int> type, int page, std::string find_key = "", Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| type | `std::vector<int>` | 设备类型列表 |
| page | int | 页码 |
| find_key | std::string | 搜索关键词 |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

---

## 会议室管理接口

### 创建会议
```cpp
virtual StatusCode createRoom(SMeetingCreateMeetingModel model, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| model | SMeetingCreateMeetingModel | 房间配置模型 |
| back | Callback | 异步回调函数 |

成功时回调数据为 `{"meeting_id":"","room_no":""}`，入会用 `room_no`。

**返回值**

`StatusCode` - 错误码

### 更新房间信息
```cpp
virtual StatusCode updateRoom(SMeetingCreateMeetingModel model, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| model | SMeetingCreateMeetingModel | 房间配置模型 |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 更新背景与附件
```cpp
virtual StatusCode updateBgAndAttach(std::string meeting_id, std::string background, std::vector<SMeetingMeetingAttachments>, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| meeting_id | std::string | 会议 ID |
| background | std::string | 背景 URL |
| attachments | `std::vector<SMeetingMeetingAttachments>` | 附件列表 |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 获取进行中的会议
```cpp
virtual StatusCode attendeeRoom(int page, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| page | int | 页码 |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 获取历史会议
```cpp
virtual StatusCode attendedRoom(int page, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| page | int | 页码 |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 获取会议详情
```cpp
virtual StatusCode detailRoom(std::string meeting_id, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| meeting_id | std::string | 会议 ID |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 按房间号获取会议详情
```cpp
virtual StatusCode detailRoomByRoomNo(std::string room_no, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| room_no | std::string | 房间号 |
| back | Callback | 异步回调函数 |

自 `1.0.0-alpha.10` 起提供，返回的数据与 `detailRoom` 相同。适合入会得到 `2120`（等主持人）或 `2118`（等候室）时，在等待页显示会议主题和开始时间。

**返回值**

`StatusCode` - 错误码

### 取消会议
```cpp
virtual StatusCode cancelRoom(std::string meeting_id, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| meeting_id | std::string | 会议 ID |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 获取会议成员列表
```cpp
virtual StatusCode participantRoom(std::string meeting_id, int page, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| meeting_id | std::string | 会议 ID |
| page | int | 页码 |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

---

## 会议频道接口

### 创建频道
```cpp
virtual StatusCode createChannel(std::string roomno, ISMeetingChannel** ch) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| roomno | std::string | 房间号 |
| ch | ISMeetingChannel** | 输出频道对象指针 |

`createChannel` 只创建频道对象，**不会**立即入会。返回后需要通过 `ISMeetingChannel::enter()` 真正入会。

**返回值**

`StatusCode` - 错误码

### 通过会议 ID 创建频道
```cpp
virtual StatusCode createChannelByMeetingId(std::string meetingid, ISMeetingChannel** ch) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| meetingid | std::string | 会议 ID |
| ch | ISMeetingChannel** | 输出频道对象指针 |

**返回值**

`StatusCode` - 错误码

### 离开频道
```cpp
virtual StatusCode leaveChannel(std::string channelId, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| channelId | std::string | 频道 ID，即 `createChannel` 时传入的房间号 |
| back | Callback | 异步回调函数 |

离开后频道对象会被销毁，不要再使用原来的 `ISMeetingChannel*` 指针。

**返回值**

`StatusCode` - 错误码

### 离开所有频道
```cpp
virtual StatusCode leaveAllChannel(Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 获取当前频道 ID 列表
```cpp
virtual StatusCode getChannelIds(std::string& s) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| s | std::string& | 输出 JSON 数组形式的频道 ID 列表 |

**返回值**

`StatusCode` - 错误码

---

## 本地设备接口

自 `1.0.0-alpha.10` 起，麦克风、摄像头、屏幕共享对象从引擎获取，不需要先创建频道：

```cpp
virtual StatusCode getLocalMic(IMEETLocalMic**) = 0;
virtual StatusCode getLocalCamera(IMEETLocalCamera**) = 0;
virtual StatusCode getLocalScreen(IMEETLocalScreen**) = 0;
```

参数与用法见[本地媒体流接口](/zh/meeting/windows/api-reference/smeeting-media#本地媒体流接口)。

---

## 设备枚举接口

### 获取视频设备列表
```cpp
virtual StatusCode getEnumVideo(std::string& dev) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| dev | std::string& | 输出视频设备 JSON 字符串 |

**返回值**

`StatusCode` - 错误码

### 获取屏幕设备列表
```cpp
virtual StatusCode getEnumScreen(std::string& dev) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| dev | std::string& | 输出屏幕设备 JSON 字符串 |

**返回值**

`StatusCode` - 错误码

### 获取音频设备列表
```cpp
virtual StatusCode getEnumAudio(std::string& dev) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| dev | std::string& | 输出音频设备 JSON 字符串 |

**返回值**

`StatusCode` - 错误码

### 获取扬声器设备列表
```cpp
virtual StatusCode getEnumSpeaker(std::string& dev) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| dev | std::string& | 输出扬声器设备 JSON 字符串 |

**返回值**

`StatusCode` - 错误码

---

## 日志与 IM 接口

### 上传日志
```cpp
virtual StatusCode addUploadLog(const char* type, const char* msg) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| type | const char* | 日志类型 |
| msg | const char* | 日志内容 |

**返回值**

`StatusCode` - 错误码

### 启用 IM
```cpp
virtual StatusCode enableIm(Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

### 禁用 IM
```cpp
virtual void disableIm(Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| back | Callback | 异步回调函数 |

---

## 会前网络检测

自 `1.0.0-alpha.10` 起提供。入会前检测网络权限、网络连接、MTU、域名解析、服务器连接五项，不需要入会。

### 开始检测
```cpp
virtual StatusCode networkCheck(SMeetingNetworkCheckOptions opt) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| opt | [SMeetingNetworkCheckOptions](/zh/meeting/windows/api-reference/smeeting-types#smeetingnetworkcheckoptions) | 检测参数，已登录时传默认值即可 |

调用前先用 `setEventHandler` 设置引擎回调。检测异步执行，每完成一项回调 `onNetworkCheckItem`，全部结束回调一次 `onNetworkCheckResult`。回调在 SDK 内部线程触发，不要在里面做耗时操作。

```cpp
engine->networkCheck(SMeeting::SMeetingNetworkCheckOptions());
```

`onNetworkCheckResult` 的 `resultJson`：

```json
{
  "status": "ok",
  "items": [
    { "id": "connectivity", "status": "pass", "reason": "", "message": "", "costMs": 12, "data": {} }
  ],
  "costMs": 4800
}
```

| 字段 | 说明 |
| --- | --- |
| status | 汇总结果：`ok` 正常、`warning` 有风险但可用、`fail` 有检测项失败 |
| items | 固定 5 项，顺序为 `permission`（网络权限）、`connectivity`（网络连接）、`mtu`、`dns`（域名解析）、`server`（服务器连接）。`onNetworkCheckItem` 每次给出其中一项 |
| items[].status | `pass` 通过、`warning` 有风险、`fail` 失败、`skipped` 未检测、`unsupported` 不支持 |
| items[].reason | 原因码，通过时为空串 |
| items[].message | 说明文字 |
| costMs | 耗时（毫秒） |

`server` 项的 `data.meeting_api` 表示会议服务是否可达。不可达时该项为 `fail`，`reason` 为 `meeting_api_unreachable`。未登录时不检测会议服务，`meeting_api` 为 `skipped`。

**返回值**

`StatusCode` - 错误码。未登录且没有提供服务地址或 token 时返回 `MeetingNotLoggedIn`，没有设置回调时返回 `MeetingInvalidArgument`，已有检测在进行时返回 `Conflict`。

### 取消检测
```cpp
virtual StatusCode cancelNetworkCheck() = 0;
```

取消后会收到 `onNetworkCheckResult`，`code` 为 `UserCancelled`。没有检测在进行时不做任何事。

**返回值**

`StatusCode` - 错误码

---

## 云存储接口

### 预签名上传
```cpp
virtual StatusCode presignedPutObject(std::string type, std::string meeting_id, std::string ext, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| type | std::string | 用途：`chat` 聊天文件、`attach` 会议附件、`background` 会议背景图 |
| meeting_id | std::string | 会议 ID |
| ext | std::string | 文件扩展名，不带点，如 `pdf`；必填，没有扩展名时传 `bin` |
| back | Callback | 异步回调函数 |

成功时回调数据为 `{"url":"","key":"","ext":""}`。应用自己把文件 PUT 到 `url`，请求头带 `Content-Type: application/octet-stream`，再按用途使用 `key`：

+ 聊天文件：用 `sendRoomChatMessage` 或 `sendRoomChatMessageTo` 发出，消息格式见[文件消息](/zh/meeting/windows/api-reference/smeeting-channel#发送聊天消息可私聊)
+ 会议附件、背景图：在 `updateBgAndAttach` 里保存

**返回值**

`StatusCode` - 错误码

### 预签名下载
```cpp
virtual StatusCode presignedGetObject(std::string id, std::string res_key, Callback back = NULL) = 0;
```

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| id | std::string | 资源 ID（服务端目前不支持，传空串即可） |
| res_key | std::string | 资源键（聊天文件传消息里的 key） |
| back | Callback | 异步回调函数 |

下载地址有时效，每次下载前重新获取。

**返回值**

`StatusCode` - 错误码

### 获取会议背景地址
```cpp
virtual StatusCode resourcesMeetingBg(std::string id, Callback back = NULL) = 0;
```

换取某场会议背景图的带签名下载地址，成功时回调数据为 `{"url": "..."}`。

**参数**

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| id | std::string | 会议 ID |
| back | Callback | 异步回调函数 |

**返回值**

`StatusCode` - 错误码

---

## 释放接口

### 释放引擎
```cpp
virtual void del() = 0;
```
