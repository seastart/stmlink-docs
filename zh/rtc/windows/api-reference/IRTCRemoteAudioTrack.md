---
title: "IRTCRemoteAudioTrack"
description: "单个远端成员的音频轨道，控制这一路声音的播放与停止"
---

## 函数说明
单个远端成员的音频轨道，用 [IRTCChannel::getRemoteAudioTrack](./IRTCChannel.md#获取成员音频轨道对象) 获取。

远端声音默认自动播放，不需要先调用 `startPlay()`。这里的开关只影响这一路；
全部静音和选择扬声器见 [IRTCEngine](./IRTCEngine.md#开关扬声器)。



## 继承关系
[IRTCTrack](./IRTCTrack.md) ->IRTCRemoteAudioTrack





## 函数方法
### 开启音频输出
```cpp
virtual StatusCode startPlay() = 0;
```

恢复播放这一路声音。0.2.1-alpha.15 起不再带参数。




### 停止音频输出
```cpp
virtual StatusCode stopPlay() = 0;
```

不再播放这一路声音，其他成员不受影响。
