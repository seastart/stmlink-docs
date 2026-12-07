---
title: "发布与推流"
description: "SRTC C SDK 本地轨道的创建、发布、推送编码数据与关键帧请求响应"
---

C SDK 不做采集也不做编码。推流的完整链路是：**业务方采集 → 业务方编码 → `rtc_write_sample` 喂裸数据 → SDK 打包发送**。

标准流程：

```text
rtc_create_local_track  →  rtc_set_keyframe_request_callback  →  rtc_publish_local_track
        →  循环 rtc_write_sample  →  rtc_unpublish_local_track  →  rtc_destroy_local_track
```

---

## rtc_create_local_track

```c
void* rtc_create_local_track(int codec);
```

创建一条本地轨道，返回轨道句柄；失败返回 `NULL`。

| 参数 | 说明 |
| --- | --- |
| `codec` | 编码格式常量：`RTC_CODEC_H264` / `RTC_CODEC_H265` / `RTC_CODEC_VP8` / `RTC_CODEC_VP9` / `RTC_CODEC_AV1` / `RTC_CODEC_OPUS` / `RTC_CODEC_AAC` |

轨道是音频还是视频由 codec 决定，不需要额外指定。

## rtc_destroy_local_track

```c
void rtc_destroy_local_track(void* track_handle);
```

销毁本地轨道。已发布的轨道应先 `rtc_unpublish_local_track` 再销毁。

**0.0.11 起**会先摘掉关键帧请求回调，并等正在执行的关键帧回调返回后才返回，之后可以安全释放传给 `rtc_set_keyframe_request_callback` 的 `context`。0.0.10 及更早版本销毁轨道后仍可能触发关键帧回调。

---

## rtc_publish_local_track

```c
int rtc_publish_local_track(void* handle, void* track_handle, rtc_publish_options_t* options);
```

发布本地轨道到频道。

| 参数 | 说明 |
| --- | --- |
| `handle` | 实例句柄 |
| `track_handle` | `rtc_create_local_track` 返回的轨道句柄 |
| `options` | 发布选项，见下方 |

**发布选项 `rtc_publish_options_t`**

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `desc` | `char[64]` | 轨道描述，**必填且不能为空串**，如 `"camera"` / `"screen"` / `"microphone"` |
| `width` | `int` | 视频宽度，视频轨道必填 |
| `height` | `int` | 视频高度，视频轨道必填 |
| `fps` | `int` | 帧率，视频轨道必填 |
| `sample_rate` | `int` | 采样率，音频轨道必填 |
| `channel_count` | `int` | 声道数，音频轨道必填 |
| `angle` | `int` | 视频角度，可选 |
| `bitrate` | `int` | 码率（bps），可选 |
| `props` | `const char*` | 自定义业务属性，JSON 对象字符串，可选 |

<Note>
`props` 解析失败时 SDK 只打一条告警日志、按无自定义属性继续发布，不会让发布失败。
</Note>

**返回值**

| 返回值 | 含义 |
| --- | --- |
| `RTC_OK` | 发布成功 |
| `RTC_INVALID_PARAM` | 句柄无效、轨道句柄无效，或 `options` 为 `NULL` |
| `RTC_NOT_CONNECTED` | 尚未加入频道 |
| `RTC_ERROR` | 发布失败（必填参数缺失、引擎拒绝、协商失败等） |

## rtc_unpublish_local_track

```c
int rtc_unpublish_local_track(void* handle, void* track_handle);
```

取消发布。返回值同上。

## rtc_publish_mcu_video_track / rtc_publish_mcu_audio_track

发布频道级合成流，见 [合成流（program）](/zh/rtc/capi/advanced/mcu)。

---

## rtc_write_sample

```c
int rtc_write_sample(void* track_handle, uint8_t* data, int length, uint32_t samples);
```

向已发布的轨道推送一帧编码数据。

| 参数 | 说明 |
| --- | --- |
| `data` | 编码后的裸数据。视频为一个完整帧（Annex-B NALU），音频为一个编码包 |
| `length` | 数据字节数 |
| `samples` | **RTP 时间戳增量**，不是字节数也不是毫秒数 |

`samples` 按各编码的时钟频率算：

| 编码 | 时钟频率 | 常见取值 |
| --- | --- | --- |
| H264 / H265 / VP8 / VP9 / AV1 | 90000 | 30fps → `90000/30 = 3000`；25fps → `3600` |
| OPUS | 48000 | 20ms 一包 → `48000 * 0.02 = 960` |

**返回值**

| 返回值 | 含义 |
| --- | --- |
| `RTC_OK` | 写入成功 |
| `RTC_INVALID_PARAM` | 轨道句柄无效，或 `data` 为 `NULL` / `length <= 0` |
| `RTC_ERROR` | 写入失败（轨道未发布、底层发送出错等） |

<Note>
SDK 会拷贝一份传入的数据，调用返回后你可以立即复用或释放 `data` 缓冲区。
</Note>

<Warning>
**SDK 不控制写帧节奏**：音频写入即发出；视频一帧拆出的多个包会在 30 毫秒内均匀发出（0.5.3 起），但帧与帧之间的节奏仍由你决定。数据源比实时快时（读文件、TTS 合成），必须由你按帧时长的节奏写入（如音频每 20ms 写一包），否则一瞬间发出几秒的数据，对端的抖动缓冲装不下就会丢，听起来是吞字或加速。
</Warning>

---

## rtc_write_sample_ts

```c
int rtc_write_sample_ts(void* track_handle, uint8_t* data, int length, int64_t capture_time_us);
```

0.2.0 新增。与 `rtc_write_sample` 作用相同，区别是不传时间戳增量，而是传这一帧的**内容时刻**（采集或合成的时刻）。SDK 据此换算 RTP 时间戳，并按内容时刻生成 RTCP SR。

适合音视频分别采集、编码耗时不固定的场景（如服务端合流、转码）：订阅端按 SR 对齐音画时，用的是内容时刻而不是发送时刻，编码耗时和发送排队的抖动不会影响音画同步，你也不需要为此自己整形发送节奏。

| 参数 | 说明 |
| --- | --- |
| `data` | 同 `rtc_write_sample` |
| `length` | 同 `rtc_write_sample` |
| `capture_time_us` | 这一帧的内容时刻，**平台单调时钟**的微秒数，即 C++ 的 `std::chrono::steady_clock`：Linux / Android 为 `CLOCK_MONOTONIC`，macOS / iOS 为 `CLOCK_UPTIME_RAW`，Windows 为 `QueryPerformanceCounter` |

**返回值**：同 `rtc_write_sample`；同一轨道混用 `rtc_write_sample` 与 `rtc_write_sample_ts` 时返回 `RTC_ERROR`。

<Warning>
- **同一轨道二选一**：一条轨道从发布起只用其中一个接口写入。
- **同一进程内所有调用本接口的轨道必须用同一个时钟**，音视频才能对齐。传入的时钟与上面的单调时钟相差超过 60 秒时，SDK 改为按首帧写入时刻换算：音画对齐不受影响，只是 SR 的绝对时间整体晚一个首帧写入延迟。
- **同一轨道在一个线程里按时刻递增的顺序写入**。时刻回退、重复，或一次前跳超过 1 小时，会被当作时钟异常：RTP 时间戳继续递增，并以这一帧重新建立换算基准。停发一段时间后再写，RTP 时间戳按真实间隔推进。
- 与 `rtc_write_sample` 一样，SDK 不控制发送节奏，写入即发出。
</Warning>

---

## rtc_set_audio_level

```c
int rtc_set_audio_level(void* track_handle, int level, int voice);
```

0.5.2 新增。设置本地**音频**轨道的当前音量。设置后，之后发出的每个音频包都带上音量信息（RFC 6464 audio-level），服务端据此判断「谁在说话」，并下发给频道内其他成员（见 [rtc_set_active_speakers_callback](/zh/rtc/capi/api-reference/engine)），网页端等据此显示说话人。

不调用本接口时，频道内其他成员**看不到这一路在说话**。用 C SDK 把终端、设备的声音接入频道时，建议每帧调用一次。

| 参数 | 说明 |
| --- | --- |
| `track_handle` | 音频轨道句柄 |
| `level` | 音量，取 dBov 的相反数，范围 0~127：`0` 最响（满幅），`127` 静音。例如 -30 dBov 传 `30`。按编码前的 16 位 PCM 计算：`level = -20 × log10(rms / 32768)`，超出范围自动截断 |
| `voice` | 非 0 表示这一帧是人声。没有语音检测时可按 `level` 粗判 |

**返回值**：`RTC_OK` 成功；句柄无效返回 `RTC_INVALID_PARAM`。

<Note>
- SDK 拿到的是编码后的数据（如 Opus），无法自行计算音量，必须由调用方按编码前的 PCM 算好传入。
- 建议每帧（约 20ms）调用一次，可以和写入样本不在同一个线程，不会阻塞写入。
- 从未调用过本接口的轨道，行为与 0.5.1 及以前完全一致。对视频轨道调用没有效果。
- 目前只有 SeaStart 引擎会据此下发说话人。
</Note>

---

## rtc_set_keyframe_request_callback

```c
typedef void (*rtc_keyframe_request_callback)(void* context, const char* track_id);
void rtc_set_keyframe_request_callback(void* track_handle,
                                       rtc_keyframe_request_callback callback,
                                       void* context);
```

设置关键帧请求回调。当 SFU 通过 RTCP（PLI / FIR）要求这条轨道立即产出关键帧时触发，业务方应在回调里让编码器立刻编一个 IDR 并通过 `rtc_write_sample` 发出去。

<Warning>
**必须在发布之前对该轨道设置。** 不设置的话，新加入的观众要等到编码器下一个自然 GOP 才出画面 —— GOP 长的话就是几秒钟黑屏。

回调在独立线程触发，注意与编码线程的同步。传 `NULL` 可清除回调。
</Warning>

```c
static void on_keyframe_request(void* ctx, const char* track_id) {
    // 不要在这里做重活，置个标志让编码线程下一帧编 IDR
    encoder_request_idr(track_id);
}

void* video = rtc_create_local_track(RTC_CODEC_H264);
rtc_set_keyframe_request_callback(video, on_keyframe_request, NULL);
rtc_publish_local_track(rtc, video, &vopts);   // 设置完回调再发布
```

---

## 完整示例

```c
// 1. 创建轨道
void* video = rtc_create_local_track(RTC_CODEC_H264);
void* audio = rtc_create_local_track(RTC_CODEC_OPUS);

// 2. 视频轨道注册关键帧请求回调（发布前）
rtc_set_keyframe_request_callback(video, on_keyframe_request, NULL);

// 3. 配置发布选项
rtc_publish_options_t vopts = {0};
strcpy(vopts.desc, "camera");
vopts.width = 1280; vopts.height = 720; vopts.fps = 30;

rtc_publish_options_t aopts = {0};
strcpy(aopts.desc, "microphone");
aopts.sample_rate = 48000; aopts.channel_count = 2;

// 4. 发布
rtc_publish_local_track(rtc, video, &vopts);
rtc_publish_local_track(rtc, audio, &aopts);

// 5. 推数据
rtc_write_sample(video, h264_frame, h264_len, 3000);  // 30fps
rtc_write_sample(audio, opus_frame, opus_len, 960);   // 20ms

// 6. 收尾
rtc_unpublish_local_track(rtc, video);
rtc_unpublish_local_track(rtc, audio);
rtc_destroy_local_track(video);
rtc_destroy_local_track(audio);
```

---

<Note>
C 接口不支持发布 simulcast 多层流 —— 服务端场景（录制 / MCU / AI Agent）几乎不需要主动发多层。订阅侧的多层自动切换由 SDK 自动完成，无需任何配置。确有发多层的需求请联系我们。
</Note>
