---
title: "C 快速开始"
sidebarTitle: "C"
description: "Windows SMeeting 会议 SDK C 快速集成，10 分钟跑通基础功能"
---

> 注意：自 `1.0.0-alpha.7` 起，`SMeeting_C.h` / `SMeetingEngineGlobal` 已移植到引擎级 / 会议级的拆分接口，与新版 `ISMeetingEngine` / `ISMeetingChannel` 结构一致，可以正常使用。自 `1.0.0-alpha.8` 起，发布包（`meeting_dll/include/`）**已包含** `SMeeting_C.h`，直接 `#include "SMeeting_C.h"` 即可。

本文档介绍如何在 Windows 平台使用 C 语言集成 SMeeting SDK。

## 基本概念

+ **SMeetingEngine**：SDK 核心引擎，通过 `SMeetingEngine_setEventHandler` 绑定回调监听。
+ 配置接口通过 `SMeetingEngine_setXxx` 系列函数设置基本参数。
+ 部分接口只允许在进入会议后调用。

---

## 初始化 SDK

```c
#include "SMeeting_C.h"

// 初始化引擎
StatusCodeC ret = SMeetingEngine_Init_C();
if (ret != 0) {
    return ret;
}

// 设置事件回调
SMeetingEngine_setEventHandler(RoomEvent, NULL);
```

### 实现事件回调函数

```c
// 事件回调函数
int RoomEvent(int iEvent, const char* pEventData, int iDataSize, void* pContext)
{
    switch(iEvent) {
        case SMeeting_Func_CallBack:
            // 处理函数结果回调事件，参考(回调 Key:xx)
            break;
        case SMeeting_Event_Disconnected:
            // 处理断开连接事件
            break;
            
        case SMeeting_Event_Reconnected:
            // 处理重连成功事件
            break;
            
        case SMeeting_Event_UserEnter:
            // 处理用户进入事件
            break;
            
        case SMeeting_Event_UserExit:
            // 处理用户离开事件
            break;
            
        // ... 处理其他需要的事件
    }
    return 0;
}
```

事件数据是 UTF-8 编码的 JSON 字符串，长度为 `iDataSize`。函数结果统一通过 `SMeeting_Func_CallBack` 返回，数据为 `{"key":100,"code":0,"data":""}`：`key` 是回调 Key，`code` 是错误码，`data` 是结果，失败时为错误描述。

<Note>
下文标注的「回调 Key」是 `SMeeting_C.h` 里各函数的编号，对应回调数据里的 `key`，用它区分是哪个函数的结果（`1.0.0-alpha.10` 起）。
</Note>

---

## 设置语言

```c
// BCP 47 语言代码，如 "zh-CN"、"en"；影响 SDK 错误文案与后端请求语言
// 进程级，任意时刻可调用；未调用时 SDK 错误文案为英文，后端请求语言跟随 Windows 区域设置
StatusCodeC ret = SMeetingEngine_SetLanguage_C("zh-CN");
```

---

## 登录与登出

### 登录

```c
const char* token = "your_token_here";
StatusCodeC ret = SMeetingEngine_login(token);
// 登录结果通过回调函数异步返回（回调 Key: 100）
```

### 登出

```c
StatusCodeC ret = SMeetingEngine_logout();
// 登出结果通过回调函数异步返回（回调 Key: 101）
```

---

## 创建会议

```c
const char* json = "{\"title\":\"我的会议\",\"content\":\"会议说明\",\"meeting_type\":1,\"meeting_mode\":1}";
int json_len = strlen(json);

StatusCodeC ret = SMeetingEngine_createRoom(json, json_len);
// 创建结果通过回调函数异步返回（回调 Key: 110）
// 成功时 data 为 {"meeting_id":"","room_no":""}，入会用 room_no
```

---

## 加入会议

### 配置 SDK 参数

```c
SMeetingEngine_setStream_model(1);          // 设置流媒体模式
SMeetingEngine_setSpeaker_interval(500);    // 音柱回调周期 (ms)
SMeetingEngine_setStat_interval(10000);     // 网络统计回调周期 (ms)
SMeetingEngine_setEnable_audio_record(1);   // 启用音频录制
```

日志相关配置要在登录之前设置：

```c
SMeetingEngine_setSdk_log_path("D:\\log\\");   // 日志目录
SMeetingEngine_setEnable_stream_log(1);        // 启用流日志
```

### 进入房间

```c
const char* roomno = "123456789";
const char* pass = "";  // 会议密码，无密码则为空

// 昵称取自 SMeetingEngine_login 使用的 token，不再作为入会参数
StatusCodeC ret = SMeetingEngine_enterRoom(roomno, pass);
// 进入房间结果通过回调函数异步返回（回调 Key: 112）
```

以下两种结果不是错误，应进入等待页，并可用 `SMeetingEngine_detailRoomByRoomNo(roomno)`（回调 Key: 116）获取会议主题和开始时间：

+ `2120`：主持人还没入会。收到 `SMeeting_Event_HostEnteredMessage` 后带原密码重新调用 `SMeetingEngine_enterRoom`
+ `2118`：会议开启了等候室，等待主持人放行

被踢出、会议结束等原因断开后，可以直接再次调用 `SMeetingEngine_enterRoom`，不需要先调用 `SMeetingEngine_exitRoom`。

---

## 退出会议

```c
StatusCodeC ret = SMeetingEngine_exitRoom();
// 退出房间结果通过回调函数异步返回（回调 Key: 114）
```

---

## 结束会议（主持人）

```c
// 主持人解散会议
StatusCodeC ret = SMeetingEngine_adminDestroyRoom();
// 结束会议结果通过回调函数异步返回（回调 Key: 200）
```

---

## 取消会议（会前）

```c
const char* meeting_id = "sw46gz";
StatusCodeC ret = SMeetingEngine_cancelRoom(meeting_id);
// 取消会议结果通过回调函数异步返回（回调 Key: 108）
```

---

## 获取房间和成员信息

```c
char* out = NULL;
int len = 0;

// 获取自身信息
SMeetingEngine_getMe(&out, &len);

// 获取房间信息
SMeetingEngine_getRoom(&out, &len);

// 获取所有成员信息
SMeetingEngine_getMembers(&out, &len);

// 获取指定成员信息
const char* uid = "user_123";
SMeetingEngine_getMember(uid, &out, &len);
```

---

## 更新昵称

```c
const char* new_name = "新昵称";
StatusCodeC ret = SMeetingEngine_updateName(new_name);
// 昵称修改结果通过回调函数异步返回（回调 Key: 401）
```

---

## 获取设备列表

```c
// type: 2 SIP，3 H323，4 GB28181，5 RTSP 拉流
char types[] = "2|3|5";  // 竖线分隔
int page = 1;
const char* find_key = "";

StatusCodeC ret = SMeetingEngine_listAgent(types, page, find_key);
// 设备列表结果通过回调函数异步返回（回调 Key: 103）
```

---

## 会前网络检测

自 `1.0.0-alpha.10` 起提供，不需要入会。

```c
// 已登录时前三个参数都可以传空串；未登录时填服务地址和应用 ID，或只填 token
StatusCodeC ret = SMeetingEngine_networkCheck("", "", "", 3000);
// 每完成一项触发 SMeeting_Event_NetworkCheckItem，结束时触发 SMeeting_Event_NetworkCheckResult

// 取消检测
SMeetingEngine_cancelNetworkCheck();
```

结果字段见[会前网络检测](/zh/meeting/windows/api-reference/smeeting-engine#会前网络检测)。

---

## 摄像头操作

自 `1.0.0-alpha.10` 起，打开设备和推流是两步：`openXxx` 只打开设备，`requestPushXxx` 才会让其他人看到或听到。`openXxx`、`closeXxx`、`unPushXxx` 的结果直接看返回值，不再触发回调。

### 打开摄像头

```c
// 设置画面的渲染 key，登录后即可调用；退出会议后失效，需重新设置
int camera_render_key = 1;
SMeetingEngine_setCameraRenderKey(camera_render_key);

// 开始推流，设备没打开时会先打开
StatusCodeC ret = SMeetingEngine_requestPushCamera();
// 结果通过回调函数异步返回（回调 Key: 814）
```

只打开设备、不推流时用 `SMeetingEngine_openCamera`，入会前也能调用：

```c
StatusCodeC ret = SMeetingEngine_openCamera("", 0, 0);  // 空串和 0 表示使用默认设备与分辨率
```

### 切换摄像头

```c
const char* camera_name = "Integrated Camera";
int width = 640;
int height = 480;

StatusCodeC ret = SMeetingEngine_switchCamera(camera_name, width, height);
```

### 关闭摄像头

```c
SMeetingEngine_unPushCamera();   // 只停止推流，设备继续采集
SMeetingEngine_closeCamera();    // 关闭摄像头，同时停止推流
```

### 回应主持人的请求

```c
// 收到 SMeeting_Event_AdminRequestOpenCamera 后调用，uid 取自事件数据；第一个参数传 false 为拒绝
StatusCodeC ret = SMeetingEngine_confirmPushCamera(true, uid);
// 结果通过回调函数异步返回（回调 Key: 811）
```

### 虚拟背景与人像打码

```c
SMeetingEngine_setVirtualBackgroundLicense("SKL1.xxxx");          // 授权码，向 SeaStart 获取
SMeetingEngine_enableVirtualBackground(true, 5, "");              // 背景虚化，强度 1～10；空串使用默认模型路径
SMeetingEngine_setVirtualBackgroundImage("D:/app/bg.jpg");        // 换成背景图
SMeetingEngine_setVirtualBackgroundAnonymize(true, 0, 5, 0, "");  // 人像打码：样式、强度、范围、模型路径
```

参数、依赖文件和注意事项与 C++ 接口相同，见[虚拟背景](/zh/meeting/windows/api-reference/smeeting-media#虚拟背景)。打码接口的返回值不是 `0` 时不要推流。

---

## 远端视频播放

### 开始播放远端视频

```c
const char* uid = "user_123";
const char* track_desc = "camera_big";  // 或 "camera_small"
int render_key = 2;  // 渲染key

StatusCodeC ret = SMeetingEngine_loadRemoteVideo(uid, track_desc, render_key);
```

### 停止播放

```c
const char* uid = "user_123";
const char* track_desc = "camera_big";

StatusCodeC ret = SMeetingEngine_unloadRemoteVideo(uid, track_desc);
```

---

## 麦克风操作

### 打开麦克风

```c
// 开始推流，设备没打开时会先打开
StatusCodeC ret = SMeetingEngine_requestPushMic();
// 结果通过回调函数异步返回（回调 Key: 812）
```

### 切换麦克风

```c
const char* mic_name = "Default Microphone";
StatusCodeC ret = SMeetingEngine_switchMic(mic_name);
```

### 关闭麦克风

```c
SMeetingEngine_unPushMic();   // 只停止推流，设备继续采集
SMeetingEngine_closeMic();    // 关闭麦克风，同时停止推流
```

只打开麦克风、不推流时用 `SMeetingEngine_openMic("")`。收到 `SMeeting_Event_AdminRequestOpenMic` 后，用 `SMeetingEngine_confirmPushMic(approve, uid)`（回调 Key: 810）回应主持人。

### AI 降噪与变声

```c
SMeetingEngine_enableAiDenoise("", 50);               // 空串使用默认模型路径，强度 0～100；约需 1 秒，不要在界面线程调用
SMeetingEngine_setVoiceChangerLicense("SKL1.xxxx");   // 授权码，向 SeaStart 获取
SMeetingEngine_setVoiceChangerPreset(0);              // 0 低沉，1 明亮
SMeetingEngine_enableVoiceChanger(true);
```

参数、依赖文件和出错时的处理与 C++ 接口相同，见 [AI 降噪](/zh/meeting/windows/api-reference/smeeting-media#ai-降噪)和[变声](/zh/meeting/windows/api-reference/smeeting-media#变声)。

---

## 扬声器操作

### 打开扬声器

```c
StatusCodeC ret = SMeetingEngine_openSpeaker();
```

### 切换扬声器

```c
const char* speaker_name = "Default Speakers";
StatusCodeC ret = SMeetingEngine_switchSpeaker(speaker_name);
```

### 关闭扬声器

```c
StatusCodeC ret = SMeetingEngine_closeSpeaker();
```

---

## 屏幕共享

### 开始共享

```c
// tp: 显示器和窗口共享都传 1
// data: 显示器传 "x,y,width,height"，窗口传 "hwnd:句柄"
int tp = 1;
const char* data = "0,0,1920,1080";  // 主屏幕

StatusCodeC ret = SMeetingEngine_requestPushScreen(tp, data);
// 共享结果通过回调函数异步返回（回调 Key: 806）
```

### 停止共享

```c
SMeetingEngine_unPushScreen();   // 停止推流，并通知其他成员共享已结束
SMeetingEngine_stopShare();      // 停止本地采集
```

---

## 聊天消息

### 发送聊天消息

```c
// tp: 1=文本，2=文件，3=图片，4=声音
int msg_type = 1;
const char* msg = "大家好！";

StatusCodeC ret = SMeetingEngine_sendRoomChatMessage(msg_type, msg);
// 发送结果通过回调函数异步返回（回调 Key: 402）
```

### 私聊与历史消息

自 `1.0.0-alpha.10` 起提供。

```c
// 第三个参数为接收者 uid，空串为群发（回调 Key: 406）
SMeetingEngine_sendRoomChatMessageTo(1, "单独说一句", "user_123");

// 历史消息：页码从 1 开始，每页最多 1000 条（回调 Key: 407）
SMeetingEngine_roomChatMsgList(1, 20);
```

### 发送自定义消息

```c
// 第一个参数为接收者 uid，空串发给全房间；接收方收到 SMeeting_Event_CustomMessage
SMeetingEngine_sendRoomCustomMessage("", "{\"cmd\":1}");
```

---

## 主持人管理接口

### 请求用户打开摄像头

```c
const char* uid = "user_123";
StatusCodeC ret = SMeetingEngine_adminRequestUserOpenCamera(uid);
// 请求结果通过回调函数异步返回（回调 Key: 220）
```

### 关闭用户摄像头

```c
StatusCodeC ret = SMeetingEngine_adminCloseUserCamera(uid);
// 操作结果通过回调函数异步返回（回调 Key: 218）
```

### 请求用户打开麦克风

```c
StatusCodeC ret = SMeetingEngine_adminRequestUserOpenMic(uid);
// 请求结果通过回调函数异步返回（回调 Key: 221）
```

### 关闭用户麦克风

```c
StatusCodeC ret = SMeetingEngine_adminCloseUserMic(uid);
// 操作结果通过回调函数异步返回（回调 Key: 219）
```

### 踢出用户

```c
StatusCodeC ret = SMeetingEngine_adminKickUserOut(uid);
// 踢出结果通过回调函数异步返回（回调 Key: 222）
```

### 设置房间麦克风权限

```c
bool self_unmute_mic_disabled = true;   // 是否禁止自行解除静音
bool mic_disabled = true;               // 是否禁用房间音频

StatusCodeC ret = SMeetingEngine_adminUpdateRoomMicState2(self_unmute_mic_disabled, mic_disabled);
// 设置结果通过回调函数异步返回（回调 Key: 207）
```

### 开关房间水印

```c
// true 关闭水印，false 开启水印；自 1.0.0-alpha.10 起提供
StatusCodeC ret = SMeetingEngine_adminUpdateWatermarkDisabled(true);
// 设置结果通过回调函数异步返回（回调 Key: 231）
```

---

## MCU 合成视频

### 播放合成流

```c
int mcu_render_key = 3;
StatusCodeC ret = SMeetingEngine_loadMcuVideo(mcu_render_key);
```

### 停止播放

```c
StatusCodeC ret = SMeetingEngine_unloadMcuVideo();
```

---

## 本地录制

### 设置录制参数

```c
const char* filepath = "C:\\record\\meeting.mp4";
int filepath_len = strlen(filepath);

SMeetingEngine_setRecordFileName(filepath, filepath_len);

// 设置水印
const char* mask = "会议录制";
SMeetingEngine_setWaterMask(mask, strlen(mask));

// 设置录制窗口
void* hwnd = GetWindowHandle();
SMeetingEngine_setRecordHwnd(hwnd, 0, 0, 0, 0);
```

### 开始录制

```c
StatusCodeC ret = SMeetingEngine_startRecord();
```

### 暂停/继续录制

```c
SMeetingEngine_pauseRecord();
```

### 停止录制

```c
SMeetingEngine_stopRecord();
```

---

## 错误码处理

### 获取错误码描述

```c
StatusCodeC code = 101025;
char msg[256];
int len = SMeetingEngine_GetStatusMsg_C(code, msg, sizeof(msg));
printf("错误描述：%s\n", msg);
```

输出为 UTF-8 编码，缓冲区建议 256 字节。同步接口返回 `1000`～`99999` 的服务端错误码时，紧接着调用 `SMeetingEngine_GetLastErrorMessage_C(msg, sizeof(msg))` 可取到服务端给出的描述（`1.0.0-alpha.10` 起）。

### 常见错误码

| 错误码 | 说明 |
| --- | --- |
| 0 | 成功 |
| 101006 | 网络错误 |
| 101025 | 内部错误 |
| 101031 | 参数无效 |
| 201001 | 未登录 |
| 201003 | 不在会议中 |
| 201004 | 房间权限拒绝 |

`1.0.0-alpha.10` 重新编排了错误码，完整列表和旧码对照见[错误码](/zh/meeting/windows/error-codes)。

---

## 完整示例

```c
#include "SMeeting_C.h"
#include <stdio.h>
#include <string.h>
#include <windows.h>


#define camera_render_key 1
#define remote_render_key 2
#define mcu_render_key 3

YUV420Player* camera_player = nullptr;
YUV420Player* remote_player = nullptr;
YUV420Player* mcu_player = nullptr;
// 事件回调函数
int RoomEvent(int iEvent, const char* pEventData, int iDataSize, void* pContext)
{
    switch(iEvent) {
        case SMeeting_Func_CallBack:
            // 处理函数结果回调事件，参考(回调 Key:xx)
            break;
        case SMeeting_Event_Disconnected:
            printf("Disconnected\n");
            break;
            
        case SMeeting_Event_Reconnected:
            printf("Reconnected\n");
            break;
            
        case SMeeting_Event_UserEnter:
            printf("User entered\n");
            break;
        //...
    }
    return 0;
}

void RenderEvent(int renderkey, const unsigned char* buf, int w, int h, int label, void* pContext)
{
    if(renderkey == camera_render_key){
        if(camera_player){
            camera_player->render(buf,w,h,label);
        }
    }
    //...
}

int main() {
    // 初始化
    StatusCodeC ret = SMeetingEngine_Init_C();
    if (ret != 0) {
        printf("Init failed: %d\n", ret);
        return -1;
    }

    // 设置事件回调
    SMeetingEngine_setEventHandler(RoomEvent, NULL);
    SMeetingEngine_setRenderHandler(RenderEvent, NULL);


    // 登录
    const char* token = "your_token";
    ret = SMeetingEngine_login(token);
    if (ret != 0) {
        printf("Login failed: %d\n", ret);
        return -1;
    }

    // 等待登录回调...SMeeting_Func_CallBack key:100
    Sleep(1000);

    // 创建会议
    const char* json = "{\"title\":\"测试会议\",\"meeting_type\":1}";
    ret = SMeetingEngine_createRoom(json, strlen(json));
    
    // 等待创建结果...SMeeting_Func_CallBack key:110
    Sleep(1000);

    // 配置参数
    SMeetingEngine_setStream_model(1);
    SMeetingEngine_setStat_interval(10000);

    // 进入会议，房间号取自创建会议的结果
    SMeetingEngine_enterRoom("111222333", "");

    // 等待会议进行（实际应用中应有事件循环）
    Sleep(30000);

    // 清理
    SMeetingEngine_exitRoom();
    SMeetingEngine_logout();
    return 0;
}
```

---

## 回调事件参考

### 连接状态事件

| 事件常量 | 值 | 说明 |
| --- | --- | --- |
| SMeeting_Event_Disconnected | 1 | 断开连接 |
| SMeeting_Event_Reconnected | 2 | 重连成功 |
| SMeeting_Event_Reconnecting | 3 | 重连中 |

### 用户事件

| 事件常量 | 值 | 说明 |
| --- | --- | --- |
| SMeeting_Event_UserEnter | 100 | 用户进入 |
| SMeeting_Event_UserExit | 101 | 用户离开 |
| SMeeting_Event_UserCameraStateChanged | 102 | 摄像头状态变化 |
| SMeeting_Event_UserAudioStateChanged | 103 | 音频状态变化 |
| SMeeting_Event_UserNameChanged | 104 | 名称变化 |

### 房间事件

| 事件常量 | 值 | 说明 |
| --- | --- | --- |
| SMeeting_Event_RoomChatMessage | 208 | 聊天消息 |
| SMeeting_Event_RoomShareStart | 206 | 共享开始 |
| SMeeting_Event_RoomShareStop | 207 | 共享停止 |
| SMeeting_Event_RoomMeetingAlarm | 214 | 会中告警，数据为 `{"roomno","alarm_id","source","kind","level","brief","detail","target_uid","target_name","alarm_at"}`，字段见 [SMeetingMeetingAlarm](/zh/meeting/windows/api-reference/smeeting-types#smeetingmeetingalarm) |
| SMeeting_Event_CustomMessage | 215 | 自定义消息，数据为 `{"roomno","action","msg","uid","pri"}`，字段见 [onCustomMessage](/zh/meeting/windows/api-reference/smeeting-events#房间事件) |

`SMeeting_Event_CustomMessage` 是 `1.0.0-alpha.10` 新增的。同一条消息仍会触发原来的 `SMeeting_Event_RoomChatMessage`（208）或 `SMeeting_Event_RoomCustomMessage`（209），只处理其中一处即可。

### 网络检测与降噪事件

| 事件常量 | 值 | 说明 |
| --- | --- | --- |
| SMeeting_Event_NetworkCheckItem | 507 | 会前网络检测完成一项 |
| SMeeting_Event_NetworkCheckResult | 508 | 会前网络检测结束，数据为 `{"code","result"}`，检测没能进行时 `result` 为 null |
| SMeeting_Event_AiDenoiseOverload | 509 | CPU 性能不足，AI 降噪已自动暂停，用 `SMeetingEngine_resumeAiDenoise` 恢复 |
| SMeeting_Event_LocalSpeakers | 510 | 本地麦克风音量，打开麦克风后触发，不需要入会，格式见 [onLocalSpeakers](/zh/meeting/windows/api-reference/smeeting-events) |

### 会外消息事件

| 事件常量 | 值 | 说明 |
| --- | --- | --- |
| SMeeting_Event_ImCallMessage | 604 | 呼叫消息，`1.0.0-alpha.10` 起数据新增 `force_join`，为 true 时建议直接入会 |
| SMeeting_Event_ImCustomMessage | 606 | 会外自定义消息，数据为 `{"action","content","sid","uid","name"}` |
| SMeeting_Event_HostEnteredMessage | 607 | 主持人已入会，数据为 `{"meeting_id","room_no","title"}` |
| SMeeting_Event_WaitingMeetingEndMessage | 608 | 正在等待的会议已结束或取消，数据同上 |

更多事件常量见 `SMeeting_C.h`。

---

## 注意事项

1. **回调异步**：大多数 API 都是异步返回结果，需要通过回调函数处理
2. **线程安全**：回调函数可能在不同线程调用，注意线程安全
3. **初始化顺序**：必须先调用 `SMeetingEngine_Init_C()` 才能使用其他接口
4. **UTF-8 编码**：所有字符串参数使用 UTF-8 编码
