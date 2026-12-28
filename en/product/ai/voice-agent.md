---
title: "AI voice agent and custom agents"
sidebarTitle: "Voice agent and custom agents"
description: "Three ways to have AI talk by voice in calls: the built-in voice agent (configured in the admin console), your own agent with the Python SDK or pipecat (including enterprise knowledge bases and agents), and phone lines to AI. Also covers AI behavior analysis and in-meeting alarms for proctoring."
---

There are three ways to let AI talk with people during calls, ordered from least to most development effort:

| Route | Best for | Development effort |
| --- | --- | --- |
| [Built-in AI voice agent](#built-in-ai-voice-agent) | Voice Q&A on a web page, customer service trials, internal assistants; seeing results quickly | No development; just configure a prompt in the console |
| [Build your own agent](#build-your-own-agent) | Connecting business systems, looking up orders, calling tools, or using real-time voice LLMs and custom conversation flows | Write a program with the Python SDK / pipecat |
| [Phone lines to AI](#connect-phone-calls-to-ai) | AI answering incoming calls, AI outbound calls | Phone lines connected to the device gateway + an agent you build yourself |

If the AI doesn't need to talk but should **watch the video and detect issues**, see [AI behavior analysis and in-meeting alarms](#ai-behavior-analysis-and-in-meeting-alarms).

---

## Built-in AI voice agent

The media gateway has a built-in voice agent: a visitor clicks "Start conversation" on a web page, the AI greets them, and from then on they can chat as on a phone call;
**they can interrupt the AI at any time while it's speaking**. Recognition, LLM, and synthesis all use the services configured in the AI profile, and all of them can be self-hosted.

### What you can configure

| Setting | Where | Description |
| --- | --- | --- |
| Prompt | "Voice agent" in the AI profile | The AI's identity, knowledge, and answering rules. The system automatically appends voice-call requirements (short spoken sentences, no lists or emoji) |
| Greeting | Same place | The first thing the AI says before the visitor speaks |
| Voice, speaking rate | "Voice" and "Speaking rate" in the AI profile | Chosen per language |
| Which models to use | Speech recognition / LLM / speech synthesis in the AI profile | See [AI services and profiles](/en/product/ai/models) |
| Hot words | "Hot words" in App AI settings | Shared with in-meeting transcription; for priority, see [Hot words](/en/product/ai/transcription#hot-words). Requires audio and video service 1.12.0+ |

All of these are changed only in the admin console and take effect from the next conversation; with multiple media gateways they stay consistent automatically. The trial page is for visitors only and has no settings.

### Trial page

After deployment, open the trial page through the gateway's address, choose a profile, language (中文 / English), and microphone, and click "Start conversation".
The page shows both sides' text in real time and the AI's state (listening / thinking / speaking). "AI noise suppression" on the page is on by default and removes steady noise such as fans, keyboards, and air conditioning;
if it fails to load, the page falls back to the browser's built-in noise suppression without affecting the call.

+ **HTTPS is required**: browsers only allow web pages to use the microphone over HTTPS, so the trial page must be opened over HTTPS through the reverse proxy at the platform entry point; we configure this at deployment
+ **We recommend setting an access passcode**: without one, anyone who can open the page can start conversations (consuming LLM quota). With one, visitors enter the passcode the first time they open the page
+ We recommend wearing headphones: a computer's built-in microphone picks up people nearby, who may interrupt the AI or be taken as the visitor's speech

### How it decides "started speaking" and "finished speaking"

+ **Started speaking**: when the recognition service returns an interim result that still has at least 2 characters after removing filler words such as "um" and "uh", the visitor is considered to have started speaking; if the AI is talking, it stops immediately (interruption).
  A single "mm" or "OK" does not interrupt the AI
+ **Finished speaking**: once the recognition service decides a sentence has ended (about 0.8 seconds of pause), the sentence is sent to the LLM for an answer
+ **Volume gate**: the threshold adapts to each visitor's background noise level, blocking speech from people farther away and background noise to avoid false interruptions
+ **Greeting protection**: the first 1.5 seconds of the greeting cannot be interrupted, so noise right after a visitor joins doesn't cut it off

This avoids deploying a separate voice activity detection model and keeps the offline package smaller. AI noise suppression does little against people talking nearby, so headphones are still recommended in noisy open offices. The trade-offs: interruption is about 0.3 seconds slower than with a dedicated detection model; since "finished" is judged by pauses alone,
a slightly longer pause mid-sentence is taken as the end; **English conversations have no interim results, so the AI can only be interrupted after the visitor finishes a whole sentence**.

### Limits and duration

| Item | Default | Description |
| --- | --- | --- |
| Concurrent conversations | 5 | When full, the visitor is asked to try again later; adjustable to the server's and model's capacity |
| Duration per conversation | 10 minutes | The AI ends the conversation when time is up |
| Both sides silent | 90 seconds | The conversation ends after this |
| Conversation turns | 50 | Beyond this, the AI says a closing line and ends |

+ Each conversation uses **2 user concurrency** slots (visitor + AI)
+ When the visitor says goodbye, the AI says goodbye and hangs up automatically
+ Timeouts catch a stalled LLM or speech synthesis, so the AI never stays "thinking" forever; for voice scenarios, we recommend **turning off thinking mode** in the LLM service, otherwise the first sentence is noticeably slower

### Troubleshooting

**Per-turn latency breakdown**: when the AI is slow to respond after the visitor finishes speaking, the media gateway's logs and metrics break down each turn's time into stages—recognition wrap-up, LLM first token, first-sentence buffering, first-sentence synthesis, and waiting for playback—so you can see at a glance whether recognition, the LLM, or synthesis is slow.

**Session recording**: to reproduce problems such as "misheard" or "interrupted by mistake", you can temporarily turn on session recording. Each conversation is saved in its own directory:

| Content | Description |
| --- | --- |
| `visitor.wav` | The visitor's original audio |
| `agent.wav` | The AI's voice |
| `events.jsonl` | Events and logs for the whole conversation |
| `meta.json` | Basic information about the conversation |

Both recordings are 16 kHz mono and aligned to the start of the conversation, so you can load them into an audio editor and listen side by side. Turn it on under `modules.agent.record` in the media gateway configuration:

| Setting | Default | Description |
| --- | --- | --- |
| `enabled` | Off | Whether to record sessions |
| `dir` | `/var/www/media-gw/records/agent` | Directory to save to |
| `keep_days` | `7` | Days to keep recordings; expired ones are cleaned up automatically |

<Warning>
Session recording saves the visitor's original audio and the conversation content, which involves privacy. Turn it on only temporarily while troubleshooting, then turn it off and delete the recordings.
</Warning>

### Known limitations

+ Each AI sentence is played only after the whole sentence is synthesized; first-response time ≈ recognition finalization + LLM generating the first sentence + synthesizing one sentence
+ One conversation serves one visitor; multiple people can't talk to the AI in the same conversation
+ The web trial page is currently the only entry point; it doesn't answer phone calls directly—for phone calls, see below
+ Tool calling (such as querying business systems) isn't supported; if you need it, go with "Build your own agent"

---

## Build your own agent

When you need to connect business systems, look up data, call tools, or use real-time voice LLMs, use the **Python SDK** to have your program join the channel as a user,
receive audio itself, connect any recognition / LLM / synthesis service, and send the AI's voice back into the channel:

+ [Python SDK quickstart](/en/rtc/python/quickstart): install, join, send and receive audio
+ [Voice AI agent guide](/en/rtc/python/advanced/ai-agent): sentence segmentation per speaker, interruption, filling silent frames, choosing a sample rate
+ [Integrate pipecat](/en/rtc/python/advanced/pipecat): if you already have a pipecat voice pipeline, swap in one transport to join SRTC channels

The agent appears in the channel like any other user, and people on web, apps, and in meetings can all talk with it.

### Connect enterprise knowledge bases and agents

This is also the route for letting employees or customers ask the company's own knowledge base by voice, or talk directly with an agent the company already has: the agent you build handles listening and speaking,
passes the recognized question to the enterprise knowledge base or agent, and speaks the returned text through speech synthesis.

Every enterprise knowledge base and agent has a different API, so this part is integrated per project: your team can develop it with the Python SDK, or we can do the integration. Contact SeaStart.

---

## Connect phone calls to AI

Once a carrier SIP trunk or the customer's existing IP-PBX is connected to the **device gateway**, each incoming call is a regular user in a channel.
Your backend creates a channel for each call and brings an agent you built into the same channel, enabling AI phone customer service and AI outbound calls.
See [Connect phone lines](/en/product/device-access/phone-lines).

---

## AI behavior analysis and in-meeting alarms

An agent doesn't have to talk; it can also just watch. Bring an AI program such as visual analysis into the meeting, and have it raise an alarm when someone leaves their seat or the video looks abnormal.
This suits remote exam proctoring, remote bid evaluation, and bid supervision. The analysis model and rules are up to your own AI program; the platform takes care of the following:

+ **Automatic entry**: registered agents are brought into the meeting when it starts, re-dispatched if they drop, and told to leave when it ends; you can also start them only in specific meetings
+ **No disruption**: the agent enters as an audience member, isn't shown in the member list, and doesn't count toward concurrency licenses
+ **Alarm delivery**: alarms reported by the agent are sent to your backend through a callback and shown in the meeting to members with alarm permission, such as the host

| You use | Read |
| --- | --- |
| SMeeting meetings | [AI agents and in-meeting alarms](/en/meeting/server-api/guides/ai-agent) |
| SRTC channels, or you are developing the agent itself | [AI agent integration guide](/en/rtc/server-api/guides/ai-agent) |

If you don't have an analysis program and need us to provide a solution, contact SeaStart.
