---
title: "IRTCLocalCameraTrack"
description: "API reference for IRTCLocalCameraTrack, the Windows SRTC local camera track: update capture options (RTCCameraCaptureOptions) and start or stop camera capture. Read when publishing camera video."
---



## Description
The local video publishing object, obtained with [IRTCEngine::getLocalCameraTrack](/en/rtc/windows/api-reference/IRTCEngine#get-the-camera-track-object).
You can open and preview it before joining a channel. Leaving a channel doesn't stop capture automatically.



## Inheritance
[IRTCTrack](/en/rtc/windows/api-reference/IRTCTrack) -> [IRTCLocalVideoTrack](/en/rtc/windows/api-reference/IRTCLocalVideoTrack) ->IRTCLocalCameraTrack



## Methods
### Update capture options
```cpp
virtual StatusCode updateOptions(RTCCameraCaptureOptions* cap) = 0;
```

**Parameters**

| cap | Video track capture options; see [RTCCameraCaptureOptions](/en/rtc/windows/types#video-track-capture-options-rtccameracaptureoptions) |
| --- | --- |


Note:

1\. After updating, we recommend also updating the publishing options; otherwise the previous publishing parameters are used.

2\. If capture is already running, you don't need to start it again.



### Start capture
```cpp
virtual StatusCode startCapture(RTCCameraCaptureOptions* cap = nullptr) = 0;
```

**Parameters**

| cap | Video track capture options; see [RTCCameraCaptureOptions](/en/rtc/windows/types#video-track-capture-options-rtccameracaptureoptions) |
| --- | --- |




### Stop capture
```cpp
virtual StatusCode stopCapture() = 0;
```




## Virtual background

Blurs or replaces the background of the camera video. The preview and the published video show the same processed picture.
It depends on `visionkit.dll`, `onnxruntime.dll`, and `models/selfie_segmenter_fixed.onnx` from the release package.

Virtual background and person masking may require a purchased license; contact SeaStart to get a license code.

```cpp
// 1) Install, preferably before startCapture
cam->setVirtualBackgroundLicense("SKL1.xxxx");
if (cam->installVirtualBackground("D:/app/models/selfie_segmenter_fixed.onnx") != SRTC::StatusCode::OK) {
    return;
}
// 2) Choose the effect, then turn on the main switch
cam->setVirtualBackgroundBlur(5);
cam->enabledVirtualBackground(true);
cam->startCapture();
```

### Install and uninstall
```cpp
virtual StatusCode installVirtualBackground(const char* modelPath);
virtual void uninstallVirtualBackground();
```

**Parameters**

| modelPath | Absolute path of the model file `selfie_segmenter_fixed.onnx`, UTF-8 encoded |
| --- | --- |


Note: if the camera is already on, installing reopens it once automatically. Uninstalling turns off both virtual background and person masking.

+ Returns `InvalidArgs`: the path is empty
+ Returns `NotSupport`: a dependency is missing, or the model can't be read




### Turn virtual background on or off
```cpp
virtual StatusCode enabledVirtualBackground(bool enabled);
virtual bool isVirtualBackgroundEnabled();
```

**Parameters**

| enabled | true turns it on; false shows the original video |
| --- | --- |


Note: returns `NotSupport` if it isn't installed. It's off by default after installing, so call this method to turn it on.




### Background blur
```cpp
virtual void setVirtualBackgroundBlur(int level);
```

**Parameters**

| level | Blur strength, 1 to 10, 5 by default |
| --- | --- |


Note: mutually exclusive with background replacement; the last call wins.




### Background replacement
```cpp
virtual void setVirtualBackgroundImage(const char* imagePath);
```

**Parameters**

| imagePath | Path of a jpg / png image, UTF-8 encoded |
| --- | --- |


Note: mutually exclusive with background blur; the last call wins.




### Performance settings
```cpp
virtual void setVirtualBackgroundInferenceInterval(int n);
virtual void setVirtualBackgroundMaskSync(bool on);
```

**Parameters**

| n | Process once every n frames, 1 by default. Values above 1 use less CPU, but the video updates more slowly |
| --- | --- |
| on | Reserved; setting it has no effect in the current version |




### Person masking
```cpp
virtual StatusCode setVirtualBackgroundAnonymize(bool enabled,
    VirtualBackgroundAnonymizeStyle style = VirtualBackgroundAnonymizeStyle::Mosaic, int level = 5,
    VirtualBackgroundAnonymizeTarget target = VirtualBackgroundAnonymizeTarget::Person);
virtual bool isVirtualBackgroundAnonymizeEnabled();
```

**Parameters**

| enabled | true turns it on; false turns it off and restores the previous background effect |
| --- | --- |
| style | Style, [VirtualBackgroundAnonymizeStyle](/en/rtc/windows/enums#masking-style-virtualbackgroundanonymizestyle) |
| level | Strength, 1 to 10, 5 by default. Below 3, the person may still be recognizable |
| target | Target, [VirtualBackgroundAnonymizeTarget](/en/rtc/windows/enums#masking-target-virtualbackgroundanonymizetarget) |


Note: install first. Masking isn't affected by the virtual background switch, and it overrides blur and replacement while it's on.
If no person can be segmented, the whole frame is masked. If processing fails, the last masked frame or a gray frame is sent; the original video is never sent.

<Warning>
If the return value isn't `OK`, masking isn't in effect and the video is the original video. **Don't publish the camera in this case.**
</Warning>




### Set the virtual background license
```cpp
virtual StatusCode setVirtualBackgroundLicense(const char* license);
virtual int getVirtualBackgroundLicenseStatus(const char* feature);
```

**Parameters**

| license | License code, obtained from SeaStart. Pass nullptr or an empty string to clear it |
| --- | --- |
| feature | `vb` (virtual background) or `anon` (person masking) |


Note: can be set before or after installing. Without a valid license, the watermark "SeaStart 未授权" (*SeaStart unlicensed*) appears in the lower-right corner of the video; the effect itself isn't affected.
For the license status values, see [VirtualBackgroundLicenseStatus](/en/rtc/windows/enums#virtual-background-license-status-virtualbackgroundlicensestatus); `0` means valid. Returns `1` before installing.
