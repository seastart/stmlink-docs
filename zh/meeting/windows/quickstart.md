---
title: "C++ 快速开始"
sidebarTitle: "C++"
description: "Windows SMeeting 会议 SDK C++ 快速集成，10 分钟跑通基础功能"
---

本文档介绍如何在 Windows 平台使用 C++ 集成 SMeeting SDK。

## 基本概念

+ **ISMeetingEngine**：SDK 引擎类，负责登录、会议管理 HTTP 接口、本地设备、设备枚举、会前网络检测、IM 以及频道生命周期。
+ **ISMeetingChannel**：一个会议对应一个 channel，由 `ISMeetingEngine::createChannel()` 创建，包含会中所有操作和远端媒体对象。
+ 部分接口只允许在进入会议后调用。

由于 `ISMeetingEngine` / `ISMeetingChannel` 及回调都是纯虚接口，**接口签名变动会改变 vtable**；升级 SDK 后必须重新编译业务工程，不能只替换 dll。

---

## 初始化 SDK

```cpp
#include "SMeeting.h"

// 初始化引擎
SMeeting::ISMeetingEngine* engine = nullptr;
SMeeting::StatusCode ret = SMeeting::SMeetingEngine_Init(&engine);
if (ret != SMeeting::StatusCode::OK) {
    return ret;
}

// 设置引擎级事件回调（当前类需继承 ISMeetingEngineEvent）
engine->setEventHandler(this);
```

### 实现引擎事件回调类

```cpp
class MyEngineHandler : public SMeeting::ISMeetingEngineEvent {
public:
    void onDeviceChange(SMeeting::DeviceType tp, bool isadd, std::string name) override {
        // 处理设备变化
    }

    void onImEnabled(std::string uid, std::string sid) override {
        // IM 已启用
    }

    void onImCallMessage(std::string uid, std::string name, std::string content, bool forceJoin) override {
        // 收到会议呼叫；forceJoin 为 true 时建议直接入会
    }

    // ... 其余纯虚回调都要实现，不需要的留空函数体即可
};
```

---

## 登录与登出

### 登录

```cpp
std::string token = "your_token_here";
engine->login(token, [&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // 登录成功
    } else {
        // 登录失败
    }
});
```

### 登出

```cpp
engine->logout([&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // 登出成功
    }
});
```

---

## 创建会议

```cpp
SMeeting::SMeetingCreateMeetingModel model;
model.title = "我的会议";
model.content = "会议说明";
model.meeting_type = 1;  // 1: 临时会议，2: 预约会议
model.meeting_mode = 1;  // 1: 普通

engine->createRoom(model, [&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // msg 为 JSON：{"meeting_id":"","room_no":""}，入会用 room_no
        std::cout << "会议创建成功：" << msg << std::endl;
    }
});
```

---

## 加入会议

### 创建频道并配置

```cpp
std::string roomno = "123456789";
SMeeting::ISMeetingChannel* channel = nullptr;
SMeeting::StatusCode sc = engine->createChannel(roomno, &channel);
if (sc != SMeeting::StatusCode::OK) {
    return;
}

// 设置频道级配置
SMeeting::ISMeetingChannelSetting* csetting = nullptr;
channel->getSetting(&csetting);
if (csetting) {
    csetting->set_stream_model(1);           // 设置流媒体模式
    csetting->set_speaker_interval(500);     // 音柱回调周期 (ms)
    csetting->set_stat_interval(10000);      // 网络统计回调周期 (ms)
    csetting->set_enable_audio_record(1);    // 启用音频录制
    csetting->set_room_name("张三");          // 入会昵称
}
```

### 设置频道回调并进入

```cpp
// 设置频道级事件回调（当前类需继承 ISMeetingChannelEvent）
channel->setEventHandler(this);

// 进入会议
std::string pass = "";  // 会议密码，无密码则为空
channel->enter(pass, [&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // 进入房间成功
    } else {
        // 进入房间失败，仍然需要 leaveChannel 回收对象
    }
});
```

### 实现频道事件回调类

```cpp
class MyChannelHandler : public SMeeting::ISMeetingChannelEvent {
public:
    void onDisconnected(SMeeting::DisconnectReason reason,
                        SMeeting::StatusCode code,
                        std::string message) override {
        // 处理断开连接事件
    }

    void onReconnected() override {
        // 重连成功
    }

    void onUserEnter(std::string userdata) override {
        // 处理用户进入事件
    }

    void onCustomMessage(std::string action, std::string msg, std::string uid, bool pri) override {
        // 收到自定义消息
    }

    // ... 其余纯虚回调都要实现，不需要的留空函数体即可
};
```

---

## 退出会议

```cpp
// 离开后 channel 对象会被销毁，不要再使用原指针
engine->leaveChannel(channel->getChannelId(), [&](SMeeting::StatusCode status, std::string msg) {
    // 退出房间结果
});
channel = nullptr;
```

---

## 结束会议（主持人）

```cpp
// 主持人解散会议
channel->adminDestroyRoom([&](SMeeting::StatusCode status, std::string msg) {
    // 结束会议结果
});
```

---

## 取消会议（会议外）

```cpp
std::string meeting_id = "sw46gz";
engine->cancelRoom(meeting_id, [&](SMeeting::StatusCode status, std::string msg) {
    // 取消会议结果
});
```

---

## 获取房间和成员信息

```cpp
std::string s;

// 获取自身信息
channel->getMe(s);

// 获取房间信息
channel->getRoom(s);

// 获取所有成员信息
channel->getMembers(s);

// 获取指定成员信息
std::string uid = "user_123";
channel->getMember(uid, s);
```

---

## 更新昵称

```cpp
std::string new_name = "新昵称";
channel->updateName(new_name, [&](SMeeting::StatusCode status, std::string msg) {
    // 昵称修改结果
});
```

---

## 获取设备列表

```cpp
// 会议设备，type: 2=SIP，3=H323，4=GB28181，5=RTSP 拉流
std::vector<int> types = {2, 3, 5};
int page = 1;
std::string find_key = "";

engine->listAgent(types, page, find_key, [&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // msg 为设备列表 JSON 字符串
    }
});
```

---

## 摄像头操作

摄像头、麦克风、屏幕共享对象从引擎获取，入会前就能打开和预览。`openXxx` 只打开设备，`requestPushXxx` 才会让其他人看到或听到，见[打开设备与推流](/zh/meeting/windows/api-reference/smeeting-media#打开设备与推流)。

### 获取摄像头对象

```cpp
SMeeting::IMEETLocalCamera* camera = nullptr;
SMeeting::StatusCode sc = engine->getLocalCamera(&camera);
if (sc != SMeeting::StatusCode::OK) {
    return;
}
```

### 设置渲染窗口

`addPlayView` 的参数是 `IRTCView*`，渲染到窗口时实现一个返回窗口句柄的类即可：

```cpp
class HwndView : public SMeeting::IRTCView {
public:
    explicit HwndView(HWND hwnd) : _hwnd(hwnd) {}
    SMeeting::ViewEnumType ViewType() override { return SMeeting::ViewEnumType::Hwnd; }
    void* getHwnd() override { return _hwnd; }
    void updatePlanes(const unsigned char* buf, int w, int h, int fourcc, int label) override {}
    void updateFull(int r, int g, int b) override {}
private:
    HWND _hwnd;
};

// view 对象要保持有效，removePlayView 之后才能释放
HwndView* camera_view = new HwndView(hwnd);
camera->addPlayView(camera_view);
```

### 打开摄像头

```cpp
// 会前预览：只打开设备，其他人看不到
camera->openCamera();

// 入会后推流：设备没打开时会先打开
camera->requestPushCamera([&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // 其他成员可以看到画面
    }
});
```

### 切换摄像头

```cpp
std::string camera_name = "Integrated Camera";
int width = 640;
int height = 480;
camera->switchCamera(camera_name, width, height);
```

### 关闭摄像头

```cpp
camera->unPushCamera();   // 只停止推流，本地预览保留
camera->closeCamera();    // 关闭摄像头，同时停止推流
```

---

## 远端视频播放

### 获取远端视频对象

```cpp
std::string uid = "user_123";
std::string track_desc = SMeeting::TRACK_DESC_CAMERA_BIG;  // 或 TRACK_DESC_CAMERA_SMALL

SMeeting::IMEETRemoteVideo* remote_video = nullptr;
channel->getRemoteVideo(uid, track_desc, &remote_video);
```

### 开始播放

```cpp
// 设置渲染窗口，HwndView 见上文「设置渲染窗口」
HwndView* remote_view = new HwndView(hwnd);
remote_video->addPlayView(remote_view);

// 开始加载远端视频流
remote_video->loadRemoteVideo();
```

### 停止播放

```cpp
remote_video->unLoadRemoteVideo();
remote_video->removeAllPlayView();
```

---

## 麦克风操作

### 获取麦克风对象

```cpp
SMeeting::IMEETLocalMic* mic = nullptr;
engine->getLocalMic(&mic);
```

### 打开麦克风

```cpp
// 会前检测：只打开设备，音量见引擎回调 onLocalSpeakers
mic->openMic();

// 入会后推流：设备没打开时会先打开
mic->requestPushMic([&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // 其他成员可以听到声音
    }
});
```

### 切换麦克风

```cpp
std::string mic_name = "Default Microphone";
mic->switchMic(mic_name);
```

### 关闭麦克风

```cpp
mic->unPushMic();   // 只停止推流，本地采集保留
mic->closeMic();    // 关闭麦克风，同时停止推流
```

---

## 扬声器操作

### 获取远端音频对象

```cpp
SMeeting::IMEETRemoteAudio* audio = nullptr;
channel->getRemoteAudio("", &audio);
```

### 打开扬声器

```cpp
audio->openSpeaker();
```

### 切换扬声器

```cpp
std::string speaker_name = "Default Speakers";
audio->switchSpeaker(speaker_name);
```

### 关闭扬声器

```cpp
audio->closeSpeaker();
```

---

## 屏幕共享

### 获取屏幕共享对象

```cpp
SMeeting::IMEETLocalScreen* screen = nullptr;
engine->getLocalScreen(&screen);
```

### 开始共享

```cpp
// tp: 显示器和窗口共享都传 1
// data: 显示器传 "x,y,width,height"，窗口传 "hwnd:句柄"
int tp = 1;
std::string data = "0,0,1920,1080";  // 主屏幕
//std::string data = "hwnd:123321";  // 窗口

screen->requestPushScreen(tp, data, [&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // 共享开始成功
    }
});
```

### 停止共享

```cpp
screen->unPushScreen();   // 停止推流，并通知其他成员共享已结束
screen->stopShare();      // 停止本地采集
```

---

## 聊天消息

### 发送聊天消息

```cpp
// tp: 1=文本，2=文件，3=图片，4=声音
int msg_type = 1;
std::string msg = "大家好！";

channel->sendRoomChatMessage(msg_type, msg, [&](SMeeting::StatusCode status, std::string m) {
    // 发送结果
});

// 私聊：第三个参数传对方 uid
channel->sendRoomChatMessageTo(msg_type, msg, "user_123");
```

### 发送自定义消息

```cpp
// 第一个参数为接收者 uid，空串发给全房间；接收方在 onCustomMessage 里收到
channel->sendRoomCustomMessage("", "{\"cmd\":1}");
```

---

## 主持人管理接口

### 请求用户打开摄像头

```cpp
std::string uid = "user_123";
channel->adminRequestUserOpenCamera(uid, [&](SMeeting::StatusCode status, std::string msg) {
    // 请求结果
});
```

### 关闭用户摄像头

```cpp
channel->adminCloseUserCamera(uid, [&](SMeeting::StatusCode status, std::string msg) {
    // 操作结果
});
```

### 请求用户打开麦克风

```cpp
channel->adminRequestUserOpenMic(uid, [&](SMeeting::StatusCode status, std::string msg) {
    // 请求结果
});
```

### 关闭用户麦克风

```cpp
channel->adminCloseUserMic(uid, [&](SMeeting::StatusCode status, std::string msg) {
    // 操作结果
});
```

### 踢出用户

```cpp
channel->adminKickUserOut(uid, [&](SMeeting::StatusCode status, std::string msg) {
    // 踢出结果
});
```

### 设置房间麦克风权限

```cpp
bool self_unmute_mic_disabled = true;   // 是否禁止自行解除静音
bool mic_disabled = true;               // 是否禁用房间音频

channel->adminUpdateRoomMicState(self_unmute_mic_disabled, mic_disabled, 
    [&](SMeeting::StatusCode status, std::string msg) {
        // 设置结果
    });
```

---

## MCU 合成视频

### 获取 MCU 视频对象

```cpp
SMeeting::IMEETRemoteVideo* mcu_video = nullptr;
channel->getMcuVideo(&mcu_video);
```

### 播放合成流

```cpp
HwndView* mcu_view = new HwndView(hwnd);
mcu_video->addPlayView(mcu_view);
mcu_video->loadRemoteVideo();
```

### 停止播放

```cpp
mcu_video->unLoadRemoteVideo();
```

---

## 释放资源

```cpp
// 先离开所有会议
engine->leaveAllChannel();

// 释放引擎
if (engine) {
    engine->del();
    engine = nullptr;
}
```

---

## 完整示例

```cpp
#include "SMeeting.h"
#include <chrono>
#include <iostream>
#include <thread>

// 为突出流程，示例省略了部分纯虚回调；实际工程需全部实现，不需要的留空函数体
class MyEngineHandler : public SMeeting::ISMeetingEngineEvent {
public:
    void onDeviceChange(SMeeting::DeviceType tp, bool isadd, std::string name) override {
        // 处理设备变化
    }

    void onImEnabled(std::string uid, std::string sid) override {
        // IM 已启用
    }
};

class MyChannelHandler : public SMeeting::ISMeetingChannelEvent {
public:
    void onDisconnected(SMeeting::DisconnectReason reason,
                        SMeeting::StatusCode code,
                        std::string message) override {
        std::cout << "Disconnected: " << (int)code << std::endl;
    }

    void onUserEnter(std::string userdata) override {
        std::cout << "User entered: " << userdata << std::endl;
    }

    // 其余纯虚回调...
};

// 用你工程里的 JSON 库取出 room_no
std::string parseRoomNo(const std::string& json);

int main() {
    // 初始化引擎
    SMeeting::ISMeetingEngine* engine = nullptr;
    SMeeting::StatusCode ret = SMeeting::SMeetingEngine_Init(&engine);
    if (ret != SMeeting::StatusCode::OK) {
        return -1;
    }

    MyEngineHandler engine_handler;
    engine->setEventHandler(&engine_handler);

    // 会议回调对象要一直有效，直到离开会议
    MyChannelHandler channel_handler;

    // 登录
    std::string token = "your_token";
    engine->login(token, [&](SMeeting::StatusCode status, std::string msg) {
        if (status != SMeeting::StatusCode::OK) {
            return;
        }

        // 创建会议
        SMeeting::SMeetingCreateMeetingModel model;
        model.title = "测试会议";
        engine->createRoom(model, [&](SMeeting::StatusCode status, std::string data) {
            if (status != SMeeting::StatusCode::OK) {
                return;
            }

            // 创建频道
            SMeeting::ISMeetingChannel* channel = nullptr;
            engine->createChannel(parseRoomNo(data), &channel);
            if (!channel) {
                return;
            }

            channel->setEventHandler(&channel_handler);

            // 进入会议
            channel->enter("", [&](SMeeting::StatusCode status, std::string msg) {
                if (status == SMeeting::StatusCode::OK) {
                    std::cout << "进入会议成功" << std::endl;
                }
            });
        });
    });

    // 等待异步操作完成（实际应用中应有事件循环）
    std::this_thread::sleep_for(std::chrono::seconds(30));

    // 清理
    engine->leaveAllChannel();
    engine->logout();
    engine->del();

    return 0;
}
```
