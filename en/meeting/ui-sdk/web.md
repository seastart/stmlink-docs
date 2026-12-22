---
title: "Web UI SDK integration"
description: "meeting-web-demo, the open-source source code of a complete meeting web app (Vue 3 + TypeScript + Vite + Element Plus), with login, home, waiting room, and in-meeting UI; the in-meeting UI is built on the SMeeting Vue component library. Read this to fork the ready-made meeting UI, customize it, and deploy it yourself: how to run it, what it does, how the code is organized, and common changes."
---

[meeting-web-demo](https://github.com/seastart/meeting-web-demo) is the source code of a complete meeting web app. Login, the home page (instant / scheduled / join meeting, meeting history, contacts), the waiting room, and the in-meeting UI are all done.
Meeting features come from the [SMeeting Web SDK](/en/meeting/web/integration), and the in-meeting video area, member list, chat, subtitles, and so on are built on the [SMeeting Vue component library](/en/meeting/web/vue-components).
Fork it, change the branding and UI, remove what you don't need, and deploy it as your own meeting web client.

First make sure this is the approach you want:

| What you want | Where to look |
| --- | --- |
| A complete meeting web client, customized from a ready-made UI | This page |
| No UI work at all; your business system only opens the meeting page we've deployed | [Server-side low-code integration](/en/meeting/ui-sdk/server-integration) |
| You already have Vue 3 pages and only want to embed the meeting video, members, chat, and so on | [Vue component library](/en/meeting/web/vue-components) |
| You build the UI entirely yourself | [SMeeting Web SDK](/en/meeting/web/integration) |

Tech stack: Vue 3, TypeScript, Vite, Element Plus, Pinia, Vue Router, vue-i18n (Chinese / English), SCSS.

![In-meeting UI](/zh/meeting/ui-sdk/images/web-meeting-layout.png)

---

### Run it

#### Requirements

+ Node.js 20 or later (the project's unit tests need 22.18 or later)
+ A deployed SMeeting service (self-hosted deployment or an environment we provide); all requests from this project go to its `/meeting/stm` prefix
+ A modern browser such as Chrome or Edge; camera, microphone, and screen sharing require the page to be served over HTTPS or from `localhost`

#### Install and start

```bash
git clone https://github.com/seastart/meeting-web-demo.git
cd meeting-web-demo
npm install
```

During development the page runs locally and API calls are forwarded to the meeting service by the Vite proxy. Create `.env.development.local` (not committed) with your service address:

```bash
# The /meeting/stm address of the meeting service; replace <your-domain> with your actual domain
VITE_PROXY_TARGET=https://<your-domain>/meeting/stm
```

```bash
npm run dev
```

Open the address printed in the terminal (`http://localhost:5174` by default).

<Note>
Without `VITE_PROXY_TARGET`, the proxy points to our development environment, which has no accounts of yours, so you can't log in.
</Note>

#### Login accounts

The login page takes an account and a password. Accounts come from the meeting service's user system, typically:

+ Users created or imported in the contacts of the platform admin console
+ Users your backend pushes via [Batch sync users](/en/meeting/ui-sdk/server-integration#batch-sync-users) (to allow password login, also pass `password_hash` / `salt`)
+ If self-registration is enabled on the server, add `?type=register` to the login page URL to open the registration page (off by default)

If your users don't log in to the meeting service but come from your own business system, use the login-free entry `/meeting/stm/ui/outer?token=...`.
The token is issued by your backend via `member/grant`; see [Server-side low-code integration](/en/meeting/ui-sdk/server-integration#step-3:-open-the-meeting-page).

#### Build and deploy

```bash
npm run build      # type-checks first; output goes to dist/
```

When deploying:

+ **Path**: the production build's `base` is `/meeting/stm/ui/` (see `vite.config.ts`), API calls always go to `/meeting/stm/api/v1` on the same origin, and invitation links use `/meeting/stm/link/` on the same origin.
  So deploy the output under `/meeting/stm/ui/` on the **same domain** as the meeting service (a standard deployment ships its own copy with the meeting service; point that path to your `dist/` in nginx to override it).
  To use a different path, change `base` in `vite.config.ts` and make sure the same-origin addresses above stay reachable
+ **Route fallback**: the app uses history routing, so unknown paths under `/meeting/stm/ui/` must fall back to `index.html`
+ **Static assets**: the wasm files and models for AI noise suppression, virtual background, and similar plugins are copied into `dist/` at build time (`rnnoise/`, `deepfilternet/`, `visionkit/`).
  Serve `.wasm` as `application/wasm`, and don't add `Content-Encoding: gzip` to the `.tar.gz` models

---

### Features

#### Login page

![Login page](/zh/meeting/ui-sdk/images/web-login.png)

Account and password login, UI language switching, and a "Network check" that works before login. The SDK version and build time are shown at the bottom.

#### Home page

![Home page](/zh/meeting/ui-sdk/images/web-home.png)

+ **Meetings**: join a meeting, start an instant meeting, schedule a meeting (choose the meeting mode, auto recording, meeting background and materials; advanced options include a meeting password, invitees only, screen watermark, and more; scheduled meetings can be edited or canceled). Upcoming meetings are listed on the left
+ **Meeting history**: meeting details, AI meeting minutes, and the original transcription
+ **Contacts**: browse members by department, search, and view profiles
+ **Settings**: audio (AI noise suppression, voice changer), video (virtual background / background blur / face mosaic, with a local preview), network check
+ **Incoming calls**: when someone calls you, an incoming-call overlay appears; a forced join initiated by the server joins the meeting directly

#### Waiting room

For meetings with a waiting room, participants wait here until the host admits them.

#### In meeting

![Member list](/zh/meeting/ui-sdk/images/web-meeting-members.png)

![Chat](/zh/meeting/ui-sdk/images/web-meeting-chat.png)

| Area | Features |
| --- | --- |
| Top bar | Signal strength and quality monitoring, lock the meeting, layout settings, full screen |
| Video area | Grid views (default / full screen / two-way split / 4, 5, 6, 8, 10, 12, 16 tiles) and speaker views (small tiles on the right / top, L-shape top / bottom); switches to the shared content automatically when someone else shares; screen watermark |
| Bottom bar | Speaker, microphone (device selection, AI noise suppression, voice changer), camera (device selection, mirroring, video effects), share screen or whiteboard, cloud recording, local recording, members, chat, subtitles, sub-meetings, invite, sign-in, settings, leave / end meeting |
| Members | In meeting / waiting room / not joined lists; the host can mute all, set co-hosts, remove members, ask members to unmute or turn on their cameras, admit people from the waiting room, and set member permissions; raise-hand requests and approvals |
| Chat | Real-time messages and file sending |
| Subtitles | Local subtitle toggle; the host turns on transcription, real-time translation, and simultaneous interpretation |
| Sub-meetings | The host creates sub-meetings, assigns members, and starts / ends them; members in a sub-meeting can ask the host for help |
| Other | Sign-in (start, records, export), invite members or devices, meeting settings |

There are four meeting modes: normal meeting, voice meeting (no cameras), training meeting, and composite meeting. In a composite meeting everyone watches the same cloud-composited video;
the host picks the layout and who goes in each tile under "Set layout", and that layout is also used for cloud recording. In a normal meeting, "Set layout" only changes what you yourself see, and the recording layout is set separately under "Record".

In addition, when an admin turns off the camera / sharing permission for a member in the admin console, or the deployment configures external roles (per-role stream publishing and subscription, mosaic and voice changing), the UI hides the corresponding buttons according to that configuration.
See the README in the source repository for details on these features.

---

### Code structure

```text
src/
├── api/                    # APIs of the meeting service under /meeting/stm/api/v1 (login, contacts, meeting token, etc.)
├── stores/                 # Pinia: meeting.ts holds the SMeeting SDK singleton and login state; theme.ts holds the theme
├── router/                 # Routes and the login guard
├── views/
│   ├── login/              # Login, registration
│   ├── home/               # Home page and dialogs for instant / scheduled / join meeting, meeting history, contacts, incoming calls, etc.
│   ├── wait-room/          # Waiting room
│   ├── outer/              # Login-free entry (opened with a token) and the end page for embedded mode
│   ├── summary/            # Post-meeting minutes and original transcription
│   └── meeting/            # In meeting
│       ├── index.vue       # In-meeting root component: calls provideMeeting to set up meeting state and arranges the areas
│       ├── room-top/       # Top bar
│       ├── room-content/   # Video area: layouts, per-tile MeetingTile, composite meeting MixMode
│       ├── cpn/            # Bottom bar Footer, member / chat drawers, subtitles, recording layout, sign-in, watermark, etc.
│       ├── group/          # Sub-meetings
│       └── hooks/          # In-meeting lifecycle, room events, subtitles, interpretation, etc.
├── components/             # Cross-page components: device toggles, noise suppression / voice changer / video effect settings, network check panel
├── hooks/                  # Media toggles (useMediaControl), noise suppression, video effects, forced join, etc.
├── role/                   # Logic that applies external role configuration
├── i18n/  locales/         # i18n entry and the zh-CN / en-US language packs
└── styles/                 # Global styles and the Element Plus theme
```

The in-meeting page has two layers:

+ **From the component library**: the meeting page's root component calls `provideMeeting(smeeting)` to set up meeting state, which maintains members, raised hands, chat history, recording status, and device lists.
  Layouts (`SrtcGridLayout` / `SrtcFocusLayout`), per-participant tiles (`SrtcParticipantTile`), device selection, mic level, signal icons, and mixed audio playback come from `@seastart/srtc-vue`;
  the member list, raised-hand list, chat panel, subtitle bar, and recording indicator come from `@seastart/smeeting-vue`. The demo only wraps them and fills slots such as the host menu and file messages
+ **The demo's own business logic**: the bottom bar `cpn/Footer.vue`, the host menu, L-shape layouts, waiting room, sub-meetings, sign-in, recording layout, watermark, subtitle and interpretation settings, and external roles

So to change how the video area or member list looks, prefer the component library's slots and CSS variables; to change buttons, flows, and business logic, edit the demo code directly.

---

### Common customizations

#### Theme and colors

+ Pages outside the meeting and dialogs use the Element Plus theme: `VITE_APP_THEME` in `.env` picks the default theme (`theme1` / `theme2` / `theme3`); the colors are in `src/styles/element/index.scss`
+ The in-meeting area uses the component library's `--srtc-*` CSS variables, set in one place in the `.meeting` styles of `src/views/meeting/index.vue`; inside white drawers, `.smeeting-light` switches them to a light scheme.
  See [Vue component library](/en/meeting/web/vue-components) for the available variables

#### Branding and text

All UI text lives in per-module files under `src/locales/zh-CN/` and `src/locales/en-US/`, with keys like `<module>.<page or component>.<meaning>`; the logo and illustrations are in `src/assets/images/`.
On first visit the UI follows the browser language; a user's choice is saved locally. After changing text, run the check:

```bash
npm run i18n:check     # leftover Chinese, zh/en key alignment, and whether referenced keys exist
```

#### Layouts

The in-meeting layout lists are in `src/utils/global.ts` (`GridsLayoutList`, `SizeLayoutList`) and rendered in `src/views/meeting/room-content/`.
Grid and speaker layouts use the component library's layout components directly, so adding or removing layouts mostly means editing these two places.

#### Your own login

The demo logs in through the meeting service's account system: `pswLoginApi` in `api/` logs in, `meetTokenApi` exchanges for a meeting token, and `stores/meeting.ts` then calls the SDK's `login`.
To switch to your own login, all you need is a way to obtain an SMeeting token and call `login`; see [Token authentication](/en/meeting/token) for how tokens are issued.
Alternatively, keep the meeting service's account system and bring users in from your system through the login-free entry.

#### Removing features

For features you don't need, remove the button in the bottom bar `cpn/Footer.vue` and delete the corresponding dialog component. The plugins behind noise suppression, voice changing, and video effects are large;
if you don't use them, remove their `package.json` dependencies and their entries in `PLUGIN_ASSETS` in `vite.config.ts` as well, which shrinks the build output by about 30 MB.

#### Development commands

```bash
npm run dev            # local development
npm run build          # type check + production build
npm run lint           # lint
npm run type-check     # type check only
npm run i18n:check     # i18n check
```
