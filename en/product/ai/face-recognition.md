---
title: "Face recognition check-in"
sidebarTitle: "Face recognition check-in"
description: "What face recognition check-in does: register attendee photos beforehand, verify faces at entry, and keep verifying the video during the meeting. An optional capability delivered per project; covers scenarios and what to confirm before starting. Read when a customer asks for identity verification."
---

Face recognition check-in confirms that the person in front of the camera is the one who should be there. It suits scenarios with strict attendee identity requirements, such as remote bid evaluation, exams and interviews, and important meetings.

<Note>
Face recognition check-in is an **optional capability delivered per project**. It isn't part of the standard installation package or SDKs, and must be integrated with your account system and business process. Contact SeaStart if you need it.
</Note>

---

## What it does

| Stage | Capability |
| --- | --- |
| **Registration before the meeting** | Submit attendee photos and link the face information to accounts |
| **Verification at entry** | Run face recognition when someone enters the meeting to check that they are an attendee of this meeting |
| **Verification during the meeting** | Check members' video during the meeting to verify that the person on screen is an attendee of this meeting |

---

## What to confirm before starting a project

| Item | Description |
| --- | --- |
| Where photos come from | Uploaded by attendees themselves, or synced from your existing personnel system |
| Which recognition service to use | Your existing face recognition service, or a solution we provide; whether it must run offline on an internal network |
| Which clients it runs on | Web, mobile apps, Windows, and so on; each captures video differently |
| What happens when verification fails | Refuse entry, allow entry but notify the host, or hand over to manual confirmation |
| How often to verify during the meeting | Affects server resource usage |
| Data compliance | Faces are sensitive personal information; decide how to inform people and obtain consent, where the data is stored, and for how long |

---

## Related capabilities

+ If you only need roll call or sign-in without checking faces: SMeeting has built-in sign-in; see the [SMeeting overview](/en/meeting/overview)
+ To detect abnormal behavior such as leaving a seat: see [AI behavior analysis and in-meeting alarms](/en/product/ai/voice-agent#ai-behavior-analysis-and-in-meeting-alarms)
+ To hide attendees' identity: see [person masking and voice changer](/en/product/ai/media-ai)
