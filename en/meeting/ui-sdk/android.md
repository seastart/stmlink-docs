---
title: "Android UI SDK integration"
description: "meeting-android-demo, the source code of the STM Link Android meeting app (Kotlin + XML, two-module Gradle project), with login, home, scheduled / instant meetings, the waiting room, and the full in-meeting UI, built on the SMeeting Android SDK. Read this to rebrand or trim the ready-made Android meeting UI, or embed it into your own app: how to build and run it, how to set the server address, how the code is organized, and common changes."
---

[meeting-android-demo](https://github.com/seastart/meeting-android-demo) is the complete source code of STM Link, our Android meeting app. Login and sign-up, the home page (join / instant / scheduled meeting, wireless casting, meeting history), contacts, settings, the waiting room, and the in-meeting UI are all done.
Meeting features come from the [SMeeting Android SDK](/en/meeting/android/integration). Rebrand it and remove what you don't need to ship it as your own Android meeting client, or embed its UI modules into an existing app as a whole.

First make sure this is the approach you want:

| What you want | Where to look |
| --- | --- |
| A complete Android meeting client, customized from a ready-made UI | This page |
| No UI work at all; your business system only opens the meeting page we've deployed | [Server-side low-code integration](/en/meeting/ui-sdk/server-integration) |
| You build the UI entirely yourself | [SMeeting Android SDK](/en/meeting/android/integration) |

Tech stack: Kotlin, XML layouts + ViewBinding, MVVM (`*Contract` / `*Model` / `*ViewModel`), EventBus, Retrofit + OkHttp, MMKV. The UI is in Chinese and English (follows the system language).

---

### Run it

#### Requirements

+ Android Studio (its bundled JDK 17 is fine); command-line builds need JDK 17 (Android Gradle Plugin 8.0.2 + Gradle 8.0)
+ Compile SDK 33; minimum Android 7.0 (minSdk 24)
+ Access to Google / Maven Central and our Maven repository `https://maven.open.seastart.cn/repository/maven-vcs/` (already in `settings.gradle`)
+ A deployed SMeeting service (self-hosted deployment or an environment we provide)

#### Get the source

```bash
git clone https://github.com/seastart/meeting-android-demo.git
```

Open the root directory in Android Studio and wait for the Gradle sync to finish. The project has two modules:

| Module | Purpose |
| --- | --- |
| `:app` | Shell project: only `MyApplication`, the splash `MainActivity`, and the app icon |
| `:StmLink` | All pages and business logic (Android Library), package `cn.seastart.stmlink` |

#### Configure signing

Both debug and release in `app/build.gradle` reference `STM_Link-demo.jks` in the root directory. That is our own keystore and is **not included in the source**,
so building as-is fails with a missing keystore. Pick one:

+ Use your own signing: change `storeFile` and `keyAlias` in `signingConfigs.config`, and put the passwords in `local.properties` in the root directory (not committed):

```properties
SIGNING_STORE_PASSWORD=your keystore password
SIGNING_KEY_PASSWORD=your key password
```

+ Just get it running first: delete the `signingConfig signingConfigs.config` line under `buildTypes.debug`, so debug builds use Android Studio's default debug signing

#### Set the server address

By default the app connects to our demo environment, which has no account for you. Point it to your own service in one of two ways:

+ **In the app**: on the login page, **long-press the version number at the bottom**, or after login go to "Me → Settings → Server address". Enter `https://domain` or `https://IP:port`, without a path
+ **Change the default**: `DEFAULT_URL` in `StmLink/src/main/java/cn/seastart/stmlink/http/ConstantHttp.kt`

Enter only the domain / port. All API paths are built in one place, `http/ServerAddress.kt`: the meeting service APIs are under `{address}/meeting/stm/api/v1/`, the network check uses `{address}/client/`,
and invitation links are `{address}/meeting/stm/link/?room_no=<meeting number>`.

<Note>
Self-hosted environments are often accessed by IP, with certificates issued by a private CA generated at deployment. For this reason the demo app trusts that CA in `res/xml/network_security_config.xml` (one copy each in the `app` and `StmLink` modules; keep them identical).
If your production app uses a publicly trusted certificate, we recommend removing this entry and trusting system certificates only.
</Note>

#### Login accounts

The login page supports "account + password" and "phone number + verification code". Accounts come from the meeting service's user system. Common sources:

+ Users created or imported in the contacts of the operations admin console
+ Users pushed by your backend through [batch user sync](/en/meeting/ui-sdk/server-integration#batch-sync-users) (to allow password login, also pass `password_hash` / `salt`)
+ The "Sign up" entry on the login page (requires self sign-up to be enabled on the server)

Verification-code login and sign-up both require an SMS channel configured on the server.

#### Build and install

```bash
./gradlew :app:assembleDebug        # output in app/build/outputs/apk/debug/
./gradlew :app:installDebug         # install directly on a connected device
./gradlew :app:assembleRelease      # release build (R8 enabled; signing must be configured)
```

APK files are named like `STM_Link-v<version>-<time>.apk`. Change the package name, app name, icon, and version via `applicationId` / `versionName` in `app/build.gradle` and under `app/src/main/res`.

---

### Features

#### Outside meetings

| Page | Features |
| --- | --- |
| Login / sign-up | Password login, verification-code login, sign-up, terms of service and privacy policy; network check available without logging in |
| Home "Meetings" | Join meeting, instant meeting, scheduled meeting (name, time, duration, mode, password, invited members, and so on), wireless casting (enter a large screen's cast code to join and share the screen), upcoming meetings, meeting history |
| Meeting details | View, edit, and cancel scheduled meetings; copy / share the invitation |
| Contacts | Browse by department, search members, view profiles, edit remarks |
| Me | Profile, settings (video resolution, encoding bitrate, server address, network check), about us, privacy, log out |
| Incoming calls | Answer / decline when called; a forced join initiated by the server joins directly |

#### In-meeting

| Area | Features |
| --- | --- |
| Top bar | Switch front / rear camera, audio routing (earpiece / speaker / headset), meeting lock status, meeting number and duration, leave / end meeting |
| Video area | Single large view, multi-member grid (with paging), screen sharing view, whiteboard, the composite view of composite meetings; quality monitoring overlay |
| Bottom bar | Mute, turn off video, share screen, members, "More" |
| More | Chat, cloud recording, invite devices, call members, sign-in, sub-meetings (members in a sub-meeting can ask for help), meeting settings, mirroring |
| Members | In-meeting and waiting room lists; the host can mute all, ask members to unmute or turn on their cameras, set co-hosts, remove members, and admit people from the waiting room; raise hand requests and approvals |
| Chat | Text and file messages |

For meetings with a waiting room or "members can't join before the host" enabled, joining first goes to a waiting page, and the app joins automatically once admitted or once the host arrives.

---

### Code structure

`StmLink/src/main/java/cn/seastart/stmlink/` is split into packages by feature:

```text
stmlink/
├── SeaStarClient.kt / SeaStarClientImpl.kt  # Public entry: SSC_Init to initialize, SSC_StartHomeActivity to open home
├── MeetingEngineHelper.kt     # Creates, logs in, and releases the SMeeting SDK; global singleton
├── MeetingCallbackFactory.kt  # SDK callback dispatch
├── activity/                  # All Activities (page containers; content comes from Fragments in each feature package)
├── authorize/                 # Login, sign-up; SdkLoginHelper chains "app login → SDK login → IM login"
├── home/                      # The three home tabs: meet, contact, mine
├── preMeetingRoom/            # Join / instant / scheduled meeting, wireless casting
├── meetDetail/  history/      # Meeting details, meeting history
├── contactDetail/  inviteMember/  callMember/  callAgent/   # Contact details, invite members, call members, invite devices
├── waitingRoom/               # Waiting page before joining (waiting room / waiting for the host)
├── meeting/                   # In-meeting
│   ├── room/                  # In-meeting main page: MeetingRoomFragment and single / multi / sharing / whiteboard / composite views
│   ├── member/  chat/         # Member list, chat
│   ├── requestApproval/       # Raise hand requests and approvals
│   ├── waitingRoomMember/     # Waiting room members as seen by the host
│   ├── breakoutRoom/  checkIn/ # Sub-meetings, sign-in
│   ├── forceJoin/             # Forced join
│   └── impl/                  # Empty base implementations of SDK events; override as needed
├── meetingSet/                # In-meeting "Meeting settings"
├── set/                       # Settings: resolution, bitrate, server address, network check
├── http/                      # Meeting service APIs (Retrofit); ServerAddress is the single entry for the server address
├── base/  ui/  utils/         # Base classes, custom views, utilities
└── webPage/  privacy/  aboutUs/
```

Each feature package is usually organized as `*Contract`, `*Model` (calls the SDK or HTTP), `*ViewModel` (`LiveData` state), `*Fragment`, and `*EventBean` (EventBus events).
Meeting features are always called through `MeetingEngineHelper.instance.engine`; see the [SMeeting Android SDK API reference](/en/meeting/android/api-reference/MeetingEngine).

---

### Common customizations

#### Embed it into your own app

Copy the `StmLink` directory into your project, add `include ':StmLink'` to `settings.gradle`, and add both our Maven repository and `jitpack.io` to the repository configuration (some of `StmLink`'s third-party dependencies come from JitPack). Then:

```groovy
dependencies {
    implementation project(path: ':StmLink')
}
```

Initialize in your `Application`, and open the meeting home wherever needed (users who aren't logged in go to the login page first):

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        SeaStarClient.instance.SSC_Init(this)
        // In-meeting pages rely on Activity lifecycle callbacks; copy MyLifecycleCallback from the app module
        registerActivityLifecycleCallbacks(MyLifecycleCallback())
    }
}

// Open the meeting home
SeaStarClient.instance.SSC_StartHomeActivity(context)
```

You can also skip the home page and open a specific page directly: `PreMeetingActivity.startJoinMeetingPage(context)` (join meeting), `startCreateImmediateMeetingPage`, `startCreateScheduleMeetingPage`,
`HistoryActivity.startHistoryListPage(context)`, and so on. The entry points are the `start*` methods in each Activity's companion object.

#### Use your own login

The demo logs in with the meeting service's account system: `authorize/login` logs in to the meeting service to get an app token, then `SdkLoginHelper` exchanges it for a meeting token and logs in to the SDK and IM.
To switch to your own login, you only need to end up with an SMeeting token to log in to the SDK. For how tokens are issued, see [Token authentication](/en/meeting/token).

#### Change branding and copy

Copy is in `StmLink/src/main/res/values/strings.xml` (Chinese) and `values-en/strings.xml` (English), with matching keys; colors and images are in `values/colors.xml`, `drawable*`, and `mipmap*` in the same directory.
The app name and icon are in `app/src/main/res`.

#### Remove features

To drop a feature, remove its button at the entry point: home entries are in `home/meet/MeetFragment.kt`, the in-meeting bottom bar is `include_meeting_room_bottom_toolbar.xml`, the "More" menu is `layout_popup_more.xml`,
and the click handling is in `meeting/room/MeetingRoomFragment.kt`. Once a feature package is no longer referenced, you can delete it entirely.

#### Upgrade the SDK

The SDK version is `SDK_VERSION_NAME` in `gradle.properties` in the root directory (currently `2.0.48`). Before upgrading, check the entries marked as breaking in the [changelog](/en/meeting/android/changelog) and update your code following the migration notes.
