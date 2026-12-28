---
title: "类型定义"
description: "Windows SRTC 音视频 SDK 完整类型与结构体定义"
---

### 引擎初始化参数（RTCEngineOptions）
```cpp
struct RTCEngineOptions {
    int         enable_log = 1;
    const char* log_path   = nullptr;
};
```

| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| enable_log | int | 0 表示完全不写 SDK 日志。不给 `RTCEngine_Init` 传 `RTCEngineOptions`（传 nullptr）等同于 0 |
| log_path | const char* | SDK 日志目录，为空则使用「文档/应用名/logs/」 |

传给 [RTCEngine_Init](./api-reference/IRTCEngine.md#创建irtcengine)。
这两项原先是 `IRTCSetting` 的 `enable_stream_log` / `sdk_log_path`。



### 视频轨道推流信息（RTCVideoPublishOptions）
| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| desc | char * | 轨道描述信息 |
| codec | int | 编码类型[查看](./enums.md#数据编码类型 StreamCodec) |
| width | int | 编码宽度，-1为自动匹配采集宽度 |
| height | int | 编码高度，-1为自动匹配采集高度 |
| maxFps | int | 最大帧率，-1为自动匹配采集帧率 |
| maxBitrate | int | 最大码率，-1为自动匹配合适码率 |
| simucast | RTCVideoPublishOptions* | 协同辅流 |
| simucast_size | int | 协同辅流个数 |




### 视频轨道采集信息（RTCCameraCaptureOptions）
| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| deviceId | char * | 设备名称 |
| width | int | 采集视频宽度，-1为自动匹配 |
| height | int | 采集视频高度，-1为自动匹配 |
| maxFps | int | 采集视频最大帧率，-1为自动匹配 |


### 屏幕轨道采集信息（RTCScreenCaptureOptions）
| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| deviceId | char * | 设备名称 |
| width | int | 采集屏幕宽度，-1为自动匹配 |
| height | int | 采集屏幕高度，-1为自动匹配 |
| maxFps | int | 采集视频最大帧率 |
| showCursor | int | 是否采集鼠标 |
| x | int | 采集屏幕左上角点x坐标 |
| y | int | 采集屏幕左上角点y坐标 |






### 音频轨道推流信息（RTCAudioPublishOptions）
| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| desc | char * | 轨道描述信息 |
| codec | int | 编码类型[查看](./enums.md#数据编码类型 StreamCodec) |
| maxBitrate | int | 最大码率，-1为自动匹配合适码率 |




### 音频轨道采集信息（RTCMicCaptureOptions）
| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| deviceId | char * | 设备名称，default 为默认设备 |
| echoCancellation | int | aec，回音消除 |
| noiseSuppression | int | ans，噪声抑制 |
| autoGainControl | int | agc，自动增益 |
| channelCount | int | 声道数 |
| sampleRate | int | 采样率 |
| sampleSize | int | 采样位深 |




### 音频轨道输出信息（RTCAudioOutputOptions）
| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| deviceId | char * | 设备名称，default 为默认设备 |

注：0.2.1-alpha.15 起没有接口使用此结构体，选择扬声器改用 [IRTCEngine::setAudioOutputDevice](./api-reference/IRTCEngine.md#设置扬声器设备)。




### 会前网络检测参数（RTCNetworkCheckOptions）
```cpp
struct RTCNetworkCheckOptions {
    const char* api_base   = nullptr;
    const char* app_id     = nullptr;
    const char* token      = nullptr;
    int         timeout_ms = 3000;
};
```

| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| api_base | const char* | 接口地址前缀，如 `https://rtc.example.com/client/`，末尾的 `/` 可省略 |
| app_id | const char* | 应用 ID |
| token | const char* | 任意一个 SRTC token。`api_base` 或 `app_id` 为空时从中解析 |
| timeout_ms | int | 单项超时（毫秒），小于等于 0 时按 3000 处理 |

`api_base` + `app_id` 与 `token` 二选一。传给 [networkCheck](./api-reference/IRTCEngine.md#开始会前网络检测)。


### 会前网络检测回调（IRTCNetworkCheckEvent）
```cpp
class IRTCNetworkCheckEvent {
public:
    virtual void onNetworkCheckItem(const char* itemJson, int itemSize) = 0;
    virtual void onNetworkCheckResult(StatusCode code, const char* resultJson, int resultSize) = 0;
};
```

| 回调 | 说明 |
| --- | --- |
| onNetworkCheckItem | 每完成一项回调一次，`itemJson` 为单项结果 |
| onNetworkCheckResult | 检测结束时回调一次，`resultJson` 为整体结果。`code` 为 `OK` 表示检测跑完，`UserCancelled` 表示被取消 |

两个回调都在 SDK 的工作线程上触发，更新界面需自行切换线程。回调对象要保持有效，直到 `onNetworkCheckResult` 返回。

整体结果：

```json
{
    "status": "warning",
    "items": [
        {
            "id": "mtu",
            "status": "warning",
            "reason": "mtu_too_small",
            "message": "……",
            "costMs": 620,
            "data": {}
        }
    ],
    "costMs": 5000
}
```

| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| status | string | 汇总状态：有 `fail` 即 `fail`；没有 `fail` 但有 `warning` 即 `warning`；否则 `ok` |
| items | list | 固定 5 项，顺序为 `permission`、`connectivity`、`mtu`、`dns`、`server` |
| costMs | int | 总耗时（毫秒） |

单项结果：

| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| id | string | 检测项：`permission`（网络权限，Windows 固定通过）、`connectivity`（网络连接）、`mtu`（最大传输单元）、`dns`（域名解析）、`server`（接口 / 信令 / 媒体服务器） |
| status | string | `pass` 通过、`warning` 有风险但可用、`fail` 失败、`skipped` 无需检测、`unsupported` 当前设备不支持 |
| reason | string | 原因码，通过时为空，取值见下表 |
| message | string | 可直接展示的中文说明，不随语言设置变化 |
| costMs | int | 本项耗时（毫秒） |
| data | obj | 本项测量值，见下 |

`data` 的内容：

| 检测项 | 字段 |
| --- | --- |
| connectivity | `netType`：`wifi` / `ethernet` / `cellular` / `unknown` |
| mtu | `maxSize`：能通过的最大包长（字节） |
| dns | `hosts`：每个域名的 `host`、`ips`、`costMs`、`ok` |
| server | `api`、`signal`、`media` 三个子检查，各含 `ok`、`status`、`reason`、`rttMs`。`api` 失败时另有 `httpStatus`、`code`，`signal` 另有 `via`（`tcp` / `ws`） |

原因码：

| 原因码 | 说明 |
| --- | --- |
| offline | 当前没有网络连接 |
| query_failed | 查询不到网络状态 |
| mtu_too_small | 1200 字节的探测包不通，但媒体服务器可达 |
| udp_blocked | 媒体 UDP 不通 |
| df_not_supported | 系统不允许设置不分片，无法检测 MTU |
| dns_failed | 域名解析失败 |
| api_unreachable | 接口服务器不可达，或服务端不支持会前网络检测 |
| signal_unreachable | 信令服务器不可达 |
| media_unavailable | 服务端没有可用的媒体节点 |
| server_info_unavailable | 拿不到服务端检测信息，依赖它的检测会跳过 |
| vendor_not_supported | 当前流媒体类型无需媒体检测 |
| cancelled | 检测被取消，该项没有执行 |




### 轨道信息
| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| id | char* | 轨道id |
| desc | char* | 轨道描述 |
| kind | char* | 轨道种类 |
| codec | int | 编码类型：[StreamCodec](./enums.md#数据编码类型 StreamCodec) |
| width | int | 视频宽度 |
| height | int | 视频高度 |
| fps | int | 视频帧率 |
| angle | int | 视频流角度 |
| bitrate | int | 码率 |
| sample_rate | int | 音频采样频率 |
| track | int | 轨道号 |








### 用户信息
| 参数名称 | 参数类型 | 参数说明 |
| --- | --- | --- |
| channel | string | 频道id |
| device_id | string | 设备id |
| device_type | int | 设备类型 |
| name | string | 昵称 |
| props | json | 扩展信息 |
| sid | string | sid |
| stream_tracks | `list<stream_track>` | 流轨道集合 |
| uid | string | uid |
| version | string | 版本信息 |


#### 流信息
stream_track

| angle | int | 角度 |
| --- | --- | --- |
| bitrate | int | 码率 |
| codec | int | 编码类型 |
| desc | string | 流描述 |
| fps | int | 编码帧率 |
| height | int | 高度 |
| id | string | 流id |
| kind | string | 流类型 |
| sample_rate | int | 音频采样率 |
| track | int | 轨道号 |
| width | int | 宽度 |


### 摄像头枚举信息
```json
{
    "count":1,
    "equip_list":[
        {"name":"USB HD Webcam",
            "resolutions":[
                {"height":480,"width":640,"type":0},
                {"height":144,"width":176,"type":0},
                {"height":240,"width":320,"type":0},
                {"height":288,"width":352,"type":0},
                {"height":360,"width":640,"type":0},
                {"height":720,"width":1280,"type":0}
            ]
        }
    ]
}
```

| count | int | 设备个数 |
| --- | --- | --- |
| equip_list | `list<obj>` | 设备信息集合 |
| equip_list[0].name | string | 设备名称 |
| equip_list[0].resolutions | `list<obj>` | 设备分辨率集合 |
| equip_list[0].resolutions[0].width | int | 设备分辨率宽 |
| equip_list[0].resolutions[0].height | int | 设备分辨率高 |
| equip_list[0].resolutions[0].type | int | 设备分辨率类型 |


### 麦克风/扬声器枚举信息
```cpp
{
    "count":1,
    "equip_list":[
        {"name":"麦克风 (Realtek(R) Audio)","type":"default"}
    ]
}
```

| count | int | 设备个数 |
| --- | --- | --- |
| equip_list | `list<obj>` | 设备信息集合 |
| equip_list[0].name | string | 设备名称 |
| equip_list[0].type | string | 表示是否为系统默认设备 |


### 共享屏幕枚举信息
```json
{
    "count":1,
    "equip_list":[
        {
            "name":"//display",
            "height":1080,
            "width":1920,
            "x":0,
            "y":0
        }
    ]
}
```

| count | int | 设备个数 |
| --- | --- | --- |
| equip_list | `list<obj>` | 设备信息集合 |
| equip_list[0].name | string | 设备名称 |
| equip_list[0].x | int | 设备左上坐标x |
| equip_list[0].y | int | 设备左上坐标y |
| equip_list[0].height | int | 设备分辨率高 |
| equip_list[0].width | int | 设备分辨率宽 |




### 流数据自定义收流结构体
av_frame_s

| bits | unsigned char* | frame buffer |
| --- | --- | --- |
| bitslen | unsigned int | frame length |
| bitspos | unsigned int | frame start pos within buffer |
| medtype | unsigned int | media type such as audio or video |
| stmtype | unsigned int | stream type such as h264, aac etc |
| frmtype | unsigned int | frame type such as key frame |
| frmmisc | unsigned int | misc character |
| tmscale | unsigned int | time scale for pts and dts |
| frmsequ | unsigned int | frame's sequence |
| pcr | long long | frame pcr |
| pts | long long | frame pts |
| dts | long long | frame dts |
| dur | int | frame duration |
| track | track | frame track |
| arg | void* | |
| language | int | frame language |




### 上行回调
| delay | int | 延迟,delay = -1 表示流媒体断线 |
| --- | --- | --- |
| rate | int | 速率 |
| first_lost | double | 丢包 |
| re_lost | double | 补偿丢包 |
| signal | int | 信号塔能量 0最差，4最好 |


```cpp
{
    "delay":20,
    "rate":0,
    "first_lost":0,
    "re_lost":0,
    "signal":4
}
```

### 下行回调
| audio | int | 音频包 |
| --- | --- | --- |
| comp | int | 补偿包数 |
| losf | int | 总丢包 |
| lr1 | double | 端到端丢包 |
| lr2 | double | 服务端到本端丢包 |
| recv | int | 总包 |
| userid | std::string | userid |


```cpp
[
    {
        "audio":10,
        "comp":0,
        "losf":0,
        "lr1":0,
        "lr2":0,
        "recv":20,
        "userid":"123131231"
    }
]
```


### 音柱回调
| [0].pow | long | 能量 |
| --- | --- | --- |
| [0].uid | string | 用户 uid。`onLocalSpeakers` 在加入频道前固定为 `self` |
| [0].db | int | db |

频道的 `onSpeakers` 和引擎的 `onLocalSpeakers` 使用同一格式。


```cpp

[
    {
        "pow":10,
        "uid":"12345678",
        "db":-60
    }
]

```



### 网络检测回调
| probe_time | int |  |
| --- | --- | --- |
| stream | int | 流媒体是否正常 |
| network | int | 网络 |
| delay | int | 延迟 |
| up_data | obj | 上行数据集合 |
| up_data.delay | int | 延迟 |
| up_data.recv | int | 接收包数 |
| up_data.miss | int | 错续包数 |
| up_data.losf | int | 丢包数 |
| up_data.speed | int | 速度 |
| up_data.losf2 | double | 丢包率 |
| up_data.status | int | 综合状态值，0 好，1不佳，2 较差，3极差 |
| up_data.test_data | int | 测试速率 |
| down_data | obj | 下行数据集合 |
| down_data.delay | int | 延迟 |
| down_data.recv | int | 接收包数 |
| down_data.miss | int | 错续包数 |
| down_data.losf | int | 丢包数 |
| down_data.speed | int | 速度 |
| down_data.losf2 | double | 丢包率 |
| down_data.status | int | 综合状态值，0 好，1不佳，2 较差，3极差 |
| down_data.test_data | int | 测试速率 |


```cpp
{
    "probe_time":10,
    "stream":1,
    "network":1,
    "delay":100,
    "up_data":{
        "delay":100,
        "recv":10000,
        "miss":0,
        "losf":0,
        "speed":100,
        "losf2":0,
        "status":0,
        "test_data":1024
    },
    "down_data":{
        "delay":100,
        "recv":10000,
        "miss":0,
        "losf":0,
        "speed":100,
        "losf2":0,
        "status":0,
        "test_data":1024
    }
}
```

### 录制布局成员视图配置
设置录制布局时使用的成员视图配置 JSON 格式：

```json
{
    "layout": 0,
    "all_member": 20,
    "member": [
        {
            "uid": "__uid__",
            "name": "昵称",
            "track_id": "camera",
            "portrait": "",
            "layout_index": 0,
            "cam_st": 1,
            "mic_st": 1
        }
    ]
}
```

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| layout | int | 布局类型（0：自动布局） |
| all_member | int | 用户总数 |
| member | list | 成员配置数组 |
| member[].uid | string | 用户 ID |
| member[].name | string | 用户昵称 |
| member[].track_id | string | 流 ID 或推流的 key（如 camera、screen） |
| member[].portrait | string | 头像地址 |
| member[].layout_index | int | 用户所在位置索引 |
| member[].cam_st | int | 摄像头开关状态（1：关，2：开） |
| member[].mic_st | int | 麦克风开关状态（1：关，2：开） |





