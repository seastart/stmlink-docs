---
title: "Windows UI SDK integration"
description: "meeting-windows-demo, the source code of a Windows meeting client (C++ / Qt 5 / MSVC, Visual Studio project), with login, home, scheduled / instant meetings, and the full in-meeting UI, built on the SMeeting Windows SDK. Read this to rebrand or trim the ready-made Windows meeting UI and ship it yourself: build environment, runtime dependencies, how to set the server address, how the code is organized, and common changes."
---

[meeting-windows-demo](https://github.com/seastart/meeting-windows-demo) is the source code of a complete Windows meeting client. Login and sign-up, the home page (scheduled / join / instant meeting, meeting list, contacts), and the in-meeting UI are all done.
Meeting features come from the [SMeeting Windows SDK](/en/meeting/windows/integration). Rebrand it and remove what you don't need to ship it as your own Windows meeting client.

First make sure this is the approach you want:

| What you want | Where to look |
| --- | --- |
| A complete Windows meeting client, customized from a ready-made UI | This page |
| No UI work at all; your business system only opens the meeting page we've deployed | [Server-side low-code integration](/en/meeting/ui-sdk/server-integration) |
| You build the UI entirely yourself (C++ / C / C#) | [SMeeting Windows SDK](/en/meeting/windows/integration) |

Tech stack: C++, Qt 5 Widgets, MSVC; QWindowKit for frameless windows and QCefView (CEF) for web content such as the whiteboard. The UI is in Chinese and English (follows the system language).

![In-meeting UI](/zh/meeting/ui-sdk/images/555421_1736990585079-5f917ad7-dd41-465f-b1b0-5e1efe1ec6a0.png)

---

### Run it

#### Requirements

+ Windows 10 / 11
+ Visual Studio 2019 or later with "Desktop development with C++", toolset v142 (when opening in a newer VS, retarget the toolset when prompted)
+ Qt 5.15.2 **msvc2019 32-bit**, with the multimedia and winextras modules
+ The Qt VS Tools extension: register the Qt above in it **with the name `msvc_qt_15_2`** (the project looks Qt up by this name), or change it to your registered name in the project's Qt settings
+ A deployed SMeeting service (self-hosted deployment or an environment we provide)

<Warning>
The project only has a **Release | Win32** (32-bit) configuration. The SDK, Qt, and all third-party libraries must be 32-bit; mixing in x64 fails at link time or startup.
</Warning>

#### Get the source

```bash
git clone https://github.com/seastart/meeting-windows-demo.git
```

The C++ client is in `CPP/MSVC-QT/`; open `CPP/MSVC-QT/smeeting-windows-demo.sln` in Visual Studio.
(`CSharp/` also contains a small WinForms sample that only demonstrates login, joining, and a 3×3 grid with the C# wrapper `SMeetingNet`. It isn't a complete client; for C# integration, follow the [C# quick start](/en/meeting/windows/quickstart-csharp).)

#### Build and runtime dependencies

The repository already includes the headers and import libraries needed to build (`SMeetingSdk/include`, `SMeetingSdk/lib/SMeeting.lib`, and the `.lib` files for QWindowKit and QCefView).
Select `Release | Win32` and build; the output is `CPP/out/stmlink.exe`.

The DLLs needed at runtime aren't in the repository. Put them next to `stmlink.exe`:

| Dependency | Source |
| --- | --- |
| SMeeting SDK runtime (`SMeeting.dll`, `srtc.dll`, `plugin/`, and so on) | Everything under `meeting_dll/bin/` in the **x86 package** of the SMeeting Windows SDK; for download and deployment requirements see [Integration](/en/meeting/windows/integration#download-the-sdk) |
| Qt runtime | Run Qt's `windeployqt` on `stmlink.exe` |
| `QWKCore.dll`, `QWKWidgets.dll` | Build [QWindowKit](https://github.com/stdware/qwindowkit) with the same Qt |
| `QCefView.dll` and the CEF runtime | Build [QCefView](https://github.com/CefView/QCefView) with the same Qt |

If you can't get the third-party runtimes or can't build them, contact us for a complete runtime directory.

<Warning>
The headers and `SMeeting.lib` under `SMeetingSdk/` follow the SDK mainline and must be the **same version** as the DLLs from `bin`.
If startup reports "The procedure entry point could not be located", the two versions don't match: overwrite `SMeetingSdk/` with `include/` and `lib/` from the SDK package and rebuild, or ask us for a runtime package that matches the source.
</Warning>

#### Set the server address

By default the client connects to our demo environment, which has no account for you. Point it to your own service in one of two ways:

+ **Change the default**: `DEFHOST` in `CPP/MSVC-QT/NetWork/HttpNetwork.h`. Enter `https://domain` or `https://IP:port`, without a path
+ **Change it at runtime**: press `Ctrl+F2` in the app window to open the debug panel and edit the server address. The address is saved as the `Host` entry in `Documents\<app name>\setting.ini`, which you can also edit directly

Enter only the domain / port. The meeting service API prefix `/meeting/stm` is appended in one place, `HttpNetwork::DemoRoot()`.

#### Login accounts

The login page supports "account + password" and "phone number + verification code". Accounts come from the meeting service's user system. Common sources:

+ Users created or imported in the contacts of the operations admin console
+ Users pushed by your backend through [batch user sync](/en/meeting/ui-sdk/server-integration#batch-sync-users) (to allow password login, also pass `password_hash` / `salt`)
+ "Sign up" on the login page (requires self sign-up to be enabled on the server)

Verification-code login and sign-up both require an SMS channel configured on the server.

<Note>
At startup the client checks the meeting service for a newer client version (`Tools/AutoUpdate2`). Change or remove this as needed when you ship your own build.
</Note>

---

### Features

#### Home

![Home](/zh/meeting/ui-sdk/images/299698_1736990171509-d9c591c2-6a39-4c2d-a2f1-7f72d7fdf906.png)

+ **Meeting actions**: scheduled meeting (can upload meeting materials and invite members), join meeting, instant meeting
+ **Meeting list**: upcoming meetings; view details, edit, cancel, join
+ **Contacts**: browse by department, search members
+ **Personal**: change nickname, settings (audio / video devices and preview), network check, about, log out

![Meeting list](/zh/meeting/ui-sdk/images/569215_1736990308491-accf3890-c16d-409c-9120-1bdc1fed553d.png)

![Contacts](/zh/meeting/ui-sdk/images/265695_1736990436632-b5e34a9e-e622-4b21-a852-44da6c40e103.png)

#### In-meeting

| Area | Features |
| --- | --- |
| Top bar | Lock the meeting, quality monitoring, meeting number, set layout |
| Video area | Grid views (default / full screen / split in two / 4, 5, 6, 8, 10, 12, 16 tiles) and large-and-small views (small windows on the right / top, bottom / top L-shape), with paging; shows the shared content when someone else shares |
| Bottom bar | Speaker, microphone, video (with device selection), share the screen or whiteboard (with annotation), recording (cloud / local), members, invite, chat, sub-meetings, sign-in, leave / end meeting |
| Members | In-meeting and waiting room lists; the host can mute all, ask members to unmute or turn on their cameras, set co-hosts, remove members, set member permissions, and admit people from the waiting room; raise hand requests and approvals |
| Chat | Text and file messages |
| Recording | Cloud recording layout, watermark, and member label settings; local recordings are saved as mp4 |
| Settings | Audio / video devices, virtual background, meeting and recording settings |
| Invite | Invite members, or invite devices (SIP / H.323 terminals and so on) to join |

![Layout switching](/zh/meeting/ui-sdk/images/349898_1736990629898-3f37942e-d99c-4bba-ae68-fea68736bd79.png)

![Member controls](/zh/meeting/ui-sdk/images/389780_1736990655323-47a06377-c71a-4152-8eb9-fcce5f06ae94.png)

![Chat](/zh/meeting/ui-sdk/images/865365_1736990750526-71141b3c-7d16-42c8-a911-80f82186cbfc.png)

![Recording settings](/zh/meeting/ui-sdk/images/783313_1736990840900-211e0b65-7ca8-4258-a28c-e04521199232.png)

![Inviting members and devices](/zh/meeting/ui-sdk/images/829876_1736994609639-f7129db6-64e5-4b89-b5cf-f2eeeb8e5786.png)

---

### Code structure

```text
CPP/MSVC-QT/
├── main.cpp                # Entry: single-instance check, load translations, check for updates, initialize CEF and styles
├── MainControl.*           # Main controller: switching between login / home / in-meeting windows and global events
├── MainWidget.*            # Main window
├── SMeetingSdk/            # SDK headers and import library; SMeetControl wraps all SDK calls, QtRenderView renders video
├── NetWork/                # Meeting service APIs; HttpNetwork manages the server address and requests
├── Global/                 # Global configuration (GlobalDataClass, reads and writes setting.ini)
├── DataModel/              # Data structures
├── BaseWindows/            # Frameless window base class and QWindowKit
├── View/
│   ├── Login/              # Login, sign-up
│   ├── Home/               # Home: Home meeting actions, MeetingList, PhoneList contacts, Invite scheduled meeting, History, NetworkCheck
│   ├── Room/               # In-meeting
│   │   ├── RoomMain/       # In-meeting main window and layouts (Layout/Grid tiles, OneMore large-and-small, Auto)
│   │   ├── Tool/           # Toolbar, layout picker, waiting room notice, recording, watermark
│   │   ├── Member/         # Member list and permissions
│   │   ├── Chat/           # Chat
│   │   ├── Share/          # Screen sharing, whiteboard (WebView), screen annotation (ScreenBoard)
│   │   ├── Mcu/            # Cloud recording layout and watermark
│   │   ├── Invite/         # In-meeting member / device invitations
│   │   ├── Fz/             # Sub-meetings
│   │   ├── SignIn/         # Sign-in
│   │   └── Setting/        # In-meeting settings and quality monitoring
│   ├── Common/             # Shared widgets; Setting/ is the settings panel used both in and outside meetings
│   └── Test/               # Debug panel (Ctrl+F2)
├── Tools/                  # Utilities, logging (log4qt), auto update
├── res/                    # Images and QSS styles
├── i18n/                   # Translations: app_zh_CN.ts / app_en.ts
└── third-party/QCefView/
```

Each `View` subdirectory is usually "a `*Control` for logic + `Wid*` windows under `MainView/` / `SubView/` for UI". Meeting features are always called through `SMeetControl`; see [ISMeetingEngine](/en/meeting/windows/api-reference/smeeting-engine) for the SDK API.

---

### Common customizations

#### Change branding and styles

Images and QSS styles are in `res/` (`res/Images`, `res/Qss`). The program name is the "Target Name" in the project properties (currently `stmlink`), and the icon is `favicon.ico` / `logo.rc`.

#### Change copy and languages

UI copy is written in Chinese in the code and `.ui` files; English is in `i18n/app_en.ts`. After changing copy, update the `.ts` files with Qt's `lupdate`, fill in translations in Qt Linguist, and generate `.qm` files with `lrelease` (the `.qm` files are compiled into the resource `i18n/i18n.qrc`).
Chinese is shown when the system language is Chinese; otherwise English.

#### Use your own login

The demo logs in with the meeting service's account system: `View/Login/LoginControl` logs in to get an app token, then exchanges it for a meeting token to log in to the SDK.
To switch to your own login, you only need to end up with an SMeeting token to log in to the SDK. For how tokens are issued, see [Token authentication](/en/meeting/token).

#### Remove features

In-meeting toolbar buttons are in `View/Room/RoomMain/MainView/WidRoom` and the "More" menu `View/Common/Setting/WidMoreTool`. Remove the entry button, then delete the corresponding `View/Room/` subdirectory.
Web content such as the whiteboard is loaded via QCefView in `View/Room/Share/WebView/`; if you keep the whiteboard, you must ship the CEF runtime with the program.
