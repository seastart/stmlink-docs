---
title: "IRTCRemoteAudioTrack"
description: "API reference for IRTCRemoteAudioTrack, the Windows SRTC audio track of a single remote user: start and stop playing that track. Read when controlling the audio of one user."
---

## Description
The audio track of a single remote user, obtained with [IRTCChannel::getRemoteAudioTrack](/en/rtc/windows/api-reference/IRTCChannel#get-a-users-audio-track-object).

Remote audio plays automatically by default, so you don't need to call `startPlay()` first. The switch here affects only this track;
to mute everything or choose the speaker, see [IRTCEngine](/en/rtc/windows/api-reference/IRTCEngine#turn-the-speaker-on-or-off).



## Inheritance
[IRTCTrack](/en/rtc/windows/api-reference/IRTCTrack) ->IRTCRemoteAudioTrack





## Methods
### Start audio output
```cpp
virtual StatusCode startPlay() = 0;
```

Resumes playing this track. It no longer takes a parameter since 0.2.1-alpha.15.




### Stop audio output
```cpp
virtual StatusCode stopPlay() = 0;
```

Stops playing this track. Other users aren't affected.
