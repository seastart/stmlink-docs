---
title: "IRTCLocalCameraTrack"
description: "本地摄像头推流对象：更新采集参数、开始与停止采集"
---



## 函数说明
本地视频流推流对象，用 [IRTCEngine::getLocalCameraTrack](./IRTCEngine.md#获取摄像头轨道对象) 获取。
加入频道前即可打开和预览。退出频道不会自动停止采集。



## 继承关系
[IRTCTrack](./IRTCTrack.md) -> [IRTCLocalVideoTrack](./IRTCLocalVideoTrack.md) ->IRTCLocalCameraTrack



## 函数方法
### 更新采集参数
```cpp
virtual StatusCode updateOptions(RTCCameraCaptureOptions* cap) = 0;
```

**参数**

| cap | 视频轨道采集对象[查看](../types.md#视频轨道采集信息（RTCCameraCaptureOptions）) |
| --- | --- |


注意：

1，更新后，推荐更新推流信息否则会使用之前的推流参数

2，已经打开采集后，无需调用再次打开



### 开始采集
```cpp
virtual StatusCode startCapture(RTCCameraCaptureOptions* cap = nullptr) = 0;
```

**参数**

| cap | 视频轨道采集对象[查看](../types.md#视频轨道采集信息（RTCCameraCaptureOptions）) |
| --- | --- |




### 停止采集
```cpp
virtual StatusCode stopCapture() = 0;
```




## 虚拟背景

虚化或替换摄像头画面的背景，预览和推流看到的是同一份处理后的画面。
依赖发布包里的 `visionkit.dll`、`onnxruntime.dll` 和 `models/selfie_segmenter_fixed.onnx`。

虚拟背景和人像打码可能需要购买授权，请联系 SeaStart 获取授权码。

```cpp
// 1) 装载，建议在 startCapture 之前
cam->setVirtualBackgroundLicense("SKL1.xxxx");
if (cam->installVirtualBackground("D:/app/models/selfie_segmenter_fixed.onnx") != SRTC::StatusCode::OK) {
    return;
}
// 2) 选效果，再打开总开关
cam->setVirtualBackgroundBlur(5);
cam->enabledVirtualBackground(true);
cam->startCapture();
```

### 装载与卸载
```cpp
virtual StatusCode installVirtualBackground(const char* modelPath);
virtual void uninstallVirtualBackground();
```

**参数**

| modelPath | 模型文件 `selfie_segmenter_fixed.onnx` 的绝对路径，UTF-8 编码 |
| --- | --- |


注：摄像头已打开时装载，会自动重新打开一次摄像头。卸载会同时关闭虚拟背景和人像打码。

+ 返回 `InvalidArgs`：路径为空
+ 返回 `NotSupport`：依赖文件缺失，或模型读取失败




### 开关虚拟背景
```cpp
virtual StatusCode enabledVirtualBackground(bool enabled);
virtual bool isVirtualBackgroundEnabled();
```

**参数**

| enabled | true 开启，false 显示原始画面 |
| --- | --- |


注：未装载时返回 `NotSupport`。装载后默认关闭，需要调用本接口打开。




### 背景虚化
```cpp
virtual void setVirtualBackgroundBlur(int level);
```

**参数**

| level | 虚化强度 1 ~ 10，默认 5 |
| --- | --- |


注：与背景替换互斥，后调用的生效。




### 背景替换
```cpp
virtual void setVirtualBackgroundImage(const char* imagePath);
```

**参数**

| imagePath | jpg / png 图片路径，UTF-8 编码 |
| --- | --- |


注：与背景虚化互斥，后调用的生效。




### 性能设置
```cpp
virtual void setVirtualBackgroundInferenceInterval(int n);
virtual void setVirtualBackgroundMaskSync(bool on);
```

**参数**

| n | 每 n 帧处理一次，默认 1。大于 1 时更省 CPU，但画面更新变慢 |
| --- | --- |
| on | 预留参数，当前版本设置后没有变化 |




### 人像打码
```cpp
virtual StatusCode setVirtualBackgroundAnonymize(bool enabled,
    VirtualBackgroundAnonymizeStyle style = VirtualBackgroundAnonymizeStyle::Mosaic, int level = 5,
    VirtualBackgroundAnonymizeTarget target = VirtualBackgroundAnonymizeTarget::Person);
virtual bool isVirtualBackgroundAnonymizeEnabled();
```

**参数**

| enabled | true 开启，false 关闭并恢复原来的背景效果 |
| --- | --- |
| style | 样式，[VirtualBackgroundAnonymizeStyle](../enums.md#打码样式-virtualbackgroundanonymizestyle) |
| level | 强度 1 ~ 10，默认 5。低于 3 时可能辨认出本人 |
| target | 范围，[VirtualBackgroundAnonymizeTarget](../enums.md#打码范围-virtualbackgroundanonymizetarget) |


注：需要先装载。打码不受虚拟背景开关影响，开启期间覆盖虚化和替换效果。
识别不出人像时整个画面打码；处理失败时送出上一帧打码画面或灰色画面，不会送出原始画面。

<Warning>
返回值不是 `OK` 时打码没有生效，画面是原始画面，**此时不要发布摄像头**。
</Warning>




### 设置虚拟背景授权
```cpp
virtual StatusCode setVirtualBackgroundLicense(const char* license);
virtual int getVirtualBackgroundLicenseStatus(const char* feature);
```

**参数**

| license | 授权码，向 SeaStart 获取。传 nullptr 或空串清除 |
| --- | --- |
| feature | `vb`（虚拟背景）或 `anon`（人像打码） |


注：装载前后都可以设置。没有有效授权时画面右下角有「SeaStart 未授权」水印，效果本身不受影响。
授权状态取值见 [VirtualBackgroundLicenseStatus](../enums.md#虚拟背景授权状态-virtualbackgroundlicensestatus)，`0` 为有效；装载前返回 `1`。
