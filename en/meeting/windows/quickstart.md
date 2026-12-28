---
title: "C++ Quickstart"
sidebarTitle: "C++"
description: "Step-by-step C++ code for the SMeeting Windows SDK: initialize the engine, log in, create a meeting, create an ISMeetingChannel and enter, control the camera, microphone, speaker, and screen sharing, host actions, MCU playback, and cleanup. Read this after integration to get a first meeting running."
---

This page shows how to integrate the SMeeting SDK with C++ on Windows.

## Basic concepts

+ **ISMeetingEngine**: the SDK engine class. It handles login, the meeting management HTTP APIs, local devices, device enumeration, the pre-call network check, IM, and the channel object lifecycle.
+ **ISMeetingChannel**: each meeting corresponds to one channel object, created by `ISMeetingEngine::createChannel()`. It contains all in-meeting operations and remote media objects.
+ Some APIs can only be called after you enter the meeting.

Because `ISMeetingEngine` / `ISMeetingChannel` and the callbacks are all pure virtual interfaces, **any change to an API signature changes the vtable**. After upgrading the SDK you must recompile your project; replacing only the DLLs is not enough.

---

## Initialize the SDK

```cpp
#include "SMeeting.h"

// Initialize the engine
SMeeting::ISMeetingEngine* engine = nullptr;
SMeeting::StatusCode ret = SMeeting::SMeetingEngine_Init(&engine);
if (ret != SMeeting::StatusCode::OK) {
    return ret;
}

// Set the engine-level event handler (the current class must inherit ISMeetingEngineEvent)
engine->setEventHandler(this);
```

### Implement the engine event handler class

```cpp
class MyEngineHandler : public SMeeting::ISMeetingEngineEvent {
public:
    void onDeviceChange(SMeeting::DeviceType tp, bool isadd, std::string name) override {
        // Handle device changes
    }

    void onImEnabled(std::string uid, std::string sid) override {
        // IM is enabled
    }

    void onImCallMessage(std::string uid, std::string name, std::string content, bool forceJoin) override {
        // Incoming meeting call; when forceJoin is true, we recommend entering directly
    }

    // ... Implement all other pure virtual callbacks too; leave the ones you don't need empty
};
```

---

## Log in and log out

### Log in

```cpp
std::string token = "your_token_here";
engine->login(token, [&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // Login succeeded
    } else {
        // Login failed
    }
});
```

### Log out

```cpp
engine->logout([&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // Logout succeeded
    }
});
```

---

## Create a meeting

```cpp
SMeeting::SMeetingCreateMeetingModel model;
model.title = "My meeting";
model.content = "Meeting description";
model.meeting_type = 1;  // 1: instant meeting, 2: scheduled meeting
model.meeting_mode = 1;  // 1: normal

engine->createRoom(model, [&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // msg is JSON: {"meeting_id":"","room_no":""}; use room_no to enter the meeting
        std::cout << "Meeting created: " << msg << std::endl;
    }
});
```

---

## Enter a meeting

### Create and configure the channel object

```cpp
std::string roomno = "123456789";
SMeeting::ISMeetingChannel* channel = nullptr;
SMeeting::StatusCode sc = engine->createChannel(roomno, &channel);
if (sc != SMeeting::StatusCode::OK) {
    return;
}

// Set the channel-level configuration
SMeeting::ISMeetingChannelSetting* csetting = nullptr;
channel->getSetting(&csetting);
if (csetting) {
    csetting->set_stream_model(1);           // Set the streaming mode
    csetting->set_speaker_interval(500);     // Audio level callback interval (ms)
    csetting->set_stat_interval(10000);      // Network statistics callback interval (ms)
    csetting->set_enable_audio_record(1);    // Enable audio recording
    csetting->set_room_name("Alice");         // Display name for entering the meeting
}
```

### Set the channel event handler and enter

```cpp
// Set the channel-level event handler (the current class must inherit ISMeetingChannelEvent)
channel->setEventHandler(this);

// Enter the meeting
std::string pass = "";  // Meeting password; empty if there is none
channel->enter(pass, [&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // Entered the room successfully
    } else {
        // Failed to enter the room; you still need to call leaveChannel to release the object
    }
});
```

### Implement the channel event handler class

```cpp
class MyChannelHandler : public SMeeting::ISMeetingChannelEvent {
public:
    void onDisconnected(SMeeting::DisconnectReason reason,
                        SMeeting::StatusCode code,
                        std::string message) override {
        // Handle the disconnect event
    }

    void onReconnected() override {
        // Reconnected
    }

    void onUserEnter(std::string userdata) override {
        // Handle a user entering
    }

    void onCustomMessage(std::string action, std::string msg, std::string uid, bool pri) override {
        // Custom message received
    }

    // ... Implement all other pure virtual callbacks too; leave the ones you don't need empty
};
```

---

## Exit the meeting

```cpp
// The channel object is destroyed after you exit; don't use the original pointer again
engine->leaveChannel(channel->getChannelId(), [&](SMeeting::StatusCode status, std::string msg) {
    // Result of exiting the room
});
channel = nullptr;
```

---

## End the meeting (host)

```cpp
// The host ends the meeting
channel->adminDestroyRoom([&](SMeeting::StatusCode status, std::string msg) {
    // Result of ending the meeting
});
```

---

## Cancel a meeting (outside the meeting)

```cpp
std::string meeting_id = "sw46gz";
engine->cancelRoom(meeting_id, [&](SMeeting::StatusCode status, std::string msg) {
    // Result of canceling the meeting
});
```

---

## Get room and member info

```cpp
std::string s;

// Get your own info
channel->getMe(s);

// Get the room info
channel->getRoom(s);

// Get info for all members
channel->getMembers(s);

// Get info for a specific member
std::string uid = "user_123";
channel->getMember(uid, s);
```

---

## Update your nickname

```cpp
std::string new_name = "New nickname";
channel->updateName(new_name, [&](SMeeting::StatusCode status, std::string msg) {
    // Result of changing the nickname
});
```

---

## Get the device list

```cpp
// Meeting devices, type: 2 = SIP, 3 = H323, 4 = GB28181, 5 = RTSP pull
std::vector<int> types = {2, 3, 5};
int page = 1;
std::string find_key = "";

engine->listAgent(types, page, find_key, [&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // msg is the device list as a JSON string
    }
});
```

---

## Camera operations

The camera, microphone, and screen sharing objects come from the engine, so you can open and preview them before entering a meeting. `openXxx` only opens the device; others see or hear it only after `requestPushXxx`. See [Opening devices and publishing](/en/meeting/windows/api-reference/smeeting-media#opening-devices-and-publishing).

### Get the camera object

```cpp
SMeeting::IMEETLocalCamera* camera = nullptr;
SMeeting::StatusCode sc = engine->getLocalCamera(&camera);
if (sc != SMeeting::StatusCode::OK) {
    return;
}
```

### Set the render window

`addPlayView` takes an `IRTCView*`. To render to a window, implement a class that returns the window handle:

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

// Keep the view object valid; release it only after removePlayView
HwndView* camera_view = new HwndView(hwnd);
camera->addPlayView(camera_view);
```

### Turn on the camera

```cpp
// Preview before the meeting: only opens the device, others can't see it
camera->openCamera();

// Publish after entering: opens the device first if it isn't open
camera->requestPushCamera([&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // Other members can see the video
    }
});
```

### Switch cameras

```cpp
std::string camera_name = "Integrated Camera";
int width = 640;
int height = 480;
camera->switchCamera(camera_name, width, height);
```

### Turn off the camera

```cpp
camera->unPushCamera();   // Only stops publishing; the local preview stays
camera->closeCamera();    // Turns off the camera and stops publishing
```

---

## Remote video playback

### Get the remote video object

```cpp
std::string uid = "user_123";
std::string track_desc = SMeeting::TRACK_DESC_CAMERA_BIG;  // Or TRACK_DESC_CAMERA_SMALL

SMeeting::IMEETRemoteVideo* remote_video = nullptr;
channel->getRemoteVideo(uid, track_desc, &remote_video);
```

### Start playback

```cpp
// Set the render window; for HwndView, see "Set the render window" above
HwndView* remote_view = new HwndView(hwnd);
remote_video->addPlayView(remote_view);

// Start loading the remote video stream
remote_video->loadRemoteVideo();
```

### Stop playback

```cpp
remote_video->unLoadRemoteVideo();
remote_video->removeAllPlayView();
```

---

## Microphone operations

### Get the microphone object

```cpp
SMeeting::IMEETLocalMic* mic = nullptr;
engine->getLocalMic(&mic);
```

### Turn on the microphone

```cpp
// Test before the meeting: only opens the device; for the level, see the engine callback onLocalSpeakers
mic->openMic();

// Publish after entering: opens the device first if it isn't open
mic->requestPushMic([&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // Other members can hear you
    }
});
```

### Switch microphones

```cpp
std::string mic_name = "Default Microphone";
mic->switchMic(mic_name);
```

### Turn off the microphone

```cpp
mic->unPushMic();   // Only stops publishing; local capture stays
mic->closeMic();    // Turns off the microphone and stops publishing
```

---

## Speaker operations

### Get the remote audio object

```cpp
SMeeting::IMEETRemoteAudio* audio = nullptr;
channel->getRemoteAudio("", &audio);
```

### Turn on the speaker

```cpp
audio->openSpeaker();
```

### Switch speakers

```cpp
std::string speaker_name = "Default Speakers";
audio->switchSpeaker(speaker_name);
```

### Turn off the speaker

```cpp
audio->closeSpeaker();
```

---

## Screen sharing

### Get the screen sharing object

```cpp
SMeeting::IMEETLocalScreen* screen = nullptr;
engine->getLocalScreen(&screen);
```

### Start sharing

```cpp
// tp: pass 1 for both monitor and window sharing
// data: "x,y,width,height" for a monitor, "hwnd:handle" for a window
int tp = 1;
std::string data = "0,0,1920,1080";  // Primary screen
//std::string data = "hwnd:123321";  // Window

screen->requestPushScreen(tp, data, [&](SMeeting::StatusCode status, std::string msg) {
    if (status == SMeeting::StatusCode::OK) {
        // Sharing started
    }
});
```

### Stop sharing

```cpp
screen->unPushScreen();   // Stops publishing and notifies other members that sharing ended
screen->stopShare();      // Stops local capture
```

---

## Chat messages

### Send a chat message

```cpp
// tp: 1 = text, 2 = file, 3 = image, 4 = audio
int msg_type = 1;
std::string msg = "Hello, everyone!";

channel->sendRoomChatMessage(msg_type, msg, [&](SMeeting::StatusCode status, std::string m) {
    // Send result
});

// Private message: pass the recipient's uid as the third parameter
channel->sendRoomChatMessageTo(msg_type, msg, "user_123");
```

### Send a custom message

```cpp
// The first parameter is the recipient's uid; an empty string sends to the whole room. Recipients get it in onCustomMessage
channel->sendRoomCustomMessage("", "{\"cmd\":1}");
```

---

## Host management APIs

### Ask a member to turn on the camera

```cpp
std::string uid = "user_123";
channel->adminRequestUserOpenCamera(uid, [&](SMeeting::StatusCode status, std::string msg) {
    // Request result
});
```

### Turn off a member's camera

```cpp
channel->adminCloseUserCamera(uid, [&](SMeeting::StatusCode status, std::string msg) {
    // Operation result
});
```

### Ask a member to turn on the microphone

```cpp
channel->adminRequestUserOpenMic(uid, [&](SMeeting::StatusCode status, std::string msg) {
    // Request result
});
```

### Turn off a member's microphone

```cpp
channel->adminCloseUserMic(uid, [&](SMeeting::StatusCode status, std::string msg) {
    // Operation result
});
```

### Remove a member

```cpp
channel->adminKickUserOut(uid, [&](SMeeting::StatusCode status, std::string msg) {
    // Removal result
});
```

### Set the room's microphone permissions

```cpp
bool self_unmute_mic_disabled = true;   // Whether members are prevented from unmuting themselves
bool mic_disabled = true;               // Whether room audio is disabled

channel->adminUpdateRoomMicState(self_unmute_mic_disabled, mic_disabled, 
    [&](SMeeting::StatusCode status, std::string msg) {
        // Result of the setting
    });
```

---

## MCU composite video

### Get the MCU video object

```cpp
SMeeting::IMEETRemoteVideo* mcu_video = nullptr;
channel->getMcuVideo(&mcu_video);
```

### Play the composite stream

```cpp
HwndView* mcu_view = new HwndView(hwnd);
mcu_video->addPlayView(mcu_view);
mcu_video->loadRemoteVideo();
```

### Stop playback

```cpp
mcu_video->unLoadRemoteVideo();
```

---

## Release resources

```cpp
// First exit all meetings
engine->leaveAllChannel();

// Release the engine
if (engine) {
    engine->del();
    engine = nullptr;
}
```

---

## Complete example

```cpp
#include "SMeeting.h"
#include <chrono>
#include <iostream>
#include <thread>

// To focus on the flow, this example omits some pure virtual callbacks; a real project must implement all of them, leaving unneeded ones empty
class MyEngineHandler : public SMeeting::ISMeetingEngineEvent {
public:
    void onDeviceChange(SMeeting::DeviceType tp, bool isadd, std::string name) override {
        // Handle device changes
    }

    void onImEnabled(std::string uid, std::string sid) override {
        // IM is enabled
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

    // Other pure virtual callbacks...
};

// Extract room_no with the JSON library in your project
std::string parseRoomNo(const std::string& json);

int main() {
    // Initialize the engine
    SMeeting::ISMeetingEngine* engine = nullptr;
    SMeeting::StatusCode ret = SMeeting::SMeetingEngine_Init(&engine);
    if (ret != SMeeting::StatusCode::OK) {
        return -1;
    }

    MyEngineHandler engine_handler;
    engine->setEventHandler(&engine_handler);

    // The meeting event handler must stay valid until you exit the meeting
    MyChannelHandler channel_handler;

    // Log in
    std::string token = "your_token";
    engine->login(token, [&](SMeeting::StatusCode status, std::string msg) {
        if (status != SMeeting::StatusCode::OK) {
            return;
        }

        // Create a meeting
        SMeeting::SMeetingCreateMeetingModel model;
        model.title = "Test meeting";
        engine->createRoom(model, [&](SMeeting::StatusCode status, std::string data) {
            if (status != SMeeting::StatusCode::OK) {
                return;
            }

            // Create the channel object
            SMeeting::ISMeetingChannel* channel = nullptr;
            engine->createChannel(parseRoomNo(data), &channel);
            if (!channel) {
                return;
            }

            channel->setEventHandler(&channel_handler);

            // Enter the meeting
            channel->enter("", [&](SMeeting::StatusCode status, std::string msg) {
                if (status == SMeeting::StatusCode::OK) {
                    std::cout << "Entered the meeting" << std::endl;
                }
            });
        });
    });

    // Wait for the asynchronous operations to complete (a real app should have an event loop)
    std::this_thread::sleep_for(std::chrono::seconds(30));

    // Clean up
    engine->leaveAllChannel();
    engine->logout();
    engine->del();

    return 0;
}
```
