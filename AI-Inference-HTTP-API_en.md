[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/AI%E6%8E%A8%E7%90%86http%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3) | English

# 1. Preface

Compatible with all open-source APIs. For details on existing open-source APIs, please refer to the [wiki](https://github.com/zlmediakit/ZLMediaKit/wiki/MediaServer%E6%94%AF%E6%8C%81%E7%9A%84HTTP-API). All APIs added by the professional edition follow the same conventions as the open-source APIs: both POST and GET are supported; parameters may be passed via URL query, body (multipart form / JSON), or headers; responses are returned in JSON.

# 2. HTTP API List

## 2.1 Add / Remove / Modify Real-Time Stream Transcoding and Inference Tasks

* Endpoint: `/index/api/setupTranscode` or `/index/api/setupTranscode2`
* Description: This API accepts every protocol-conversion parameter. Unspecified protocol-conversion parameters fall back to the same-named entries under the `[protocol]` section of the config file. Every transcoding parameter is accepted; unspecified transcoding parameters fall back to the same-named entries under the `[transcode]` section. `setupTranscode2` behaves the same as `setupTranscode`, but first checks whether resources are sufficient and returns failure if they are not.
* Request parameters:

|  Basic Parameters  |  Type  |                                       Description                                       | Required |
| :--------: | :--------: | :------------------------------------------------------------------------------: | :------: |
| `secret` | `string` |                            API operation secret (configured in the config file)                            |    Y    |
| `vhost` | `string` |                     Virtual host of the stream, e.g. `__defaultVhost__`                     |    Y    |
|  `app`  | `string` |                               Stream app name, e.g. `live`                               |    Y    |
| `stream` | `string` |                                Stream id, e.g. `test`                                |    Y    |
|  `name`  | `string` | Transcoding name (suffix); functionally equivalent to `transcode.suffix` in the config file.<br />A value of `null` means "replace the original stream." |    Y    |
|  `add`  |  `bool`  |                             1: add transcoding; 0: remove transcoding                             |    Y    |

|   Protocol-Conversion Parameters   |  Type  |                                 Description                                 | Required |
| :-----------------: | :--------: | :------------------------------------------------------------------: | :------: |
|   `enable_hls`   |  `bool`  |                    Whether to convert the transcoded stream to hls-mpegts                    |    N    |
| `enable_hls_fmp4` |  `bool`  |                     Whether to convert the transcoded stream to hls-fmp4                     |    N    |
|   `enable_mp4`   |  `bool`  |                        Whether to allow MP4 recording of the transcoded stream                        |    N    |
|   `enable_rtsp`   |  `bool`  |                         Whether to convert the transcoded stream to rtsp                         |    N    |
|   `enable_rtmp`   |  `bool`  |                       Whether to convert the transcoded stream to rtmp/flv                       |    N    |
|    `enable_ts`    |  `bool`  |                    Whether to convert the transcoded stream to http-ts/ws-ts                    |    N    |
|   `enable_fmp4`   |  `bool`  |                  Whether to convert the transcoded stream to http-fmp4/ws-fmp4                  |    N    |
|   `hls_demand`   |  `bool`  |                    Whether this protocol is only generated when there are viewers after transcoding                    |    N    |
|   `rtsp_demand`   |  `bool`  |                    Whether this protocol is only generated when there are viewers after transcoding                    |    N    |
|   `rtmp_demand`   |  `bool`  |                    Whether this protocol is only generated when there are viewers after transcoding                    |    N    |
|    `ts_demand`    |  `bool`  |                    Whether this protocol is only generated when there are viewers after transcoding                    |    N    |
|   `fmp4_demand`   |  `bool`  |                    Whether this protocol is only generated when there are viewers after transcoding                    |    N    |
|  `enable_audio`  |  `bool`  |                      Whether to enable audio during protocol conversion after transcoding                      |    N    |
| `add_mute_audio` |  `bool`  |                   Whether to add a silent AAC audio track when the transcoded stream has no audio                   |    N    |
|  `mp4_save_path`  | `string` |              Root directory for MP4 recording of the transcoded stream; leave empty to use the default              |    N    |
| `mp4_max_second` |  `int`  |                    MP4 recording segment size (in seconds) for the transcoded stream                    |    N    |
|  `mp4_as_player`  |  `bool`  |             Whether MP4 recording of the transcoded stream counts as a viewer in the player-count tally             |    N    |
|  `hls_save_path`  | `string` |              Root directory for HLS files of the transcoded stream; leave empty to use the default              |    N    |
|  `modify_stamp`  |  `int`  | Whether to enable timestamp rewriting on the transcoded stream (0: absolute / 1: system time / 2: relative) |    N    |
|   `auto_close`   |  `bool`  |           Whether to auto-close the transcoded stream when nobody is watching (does not trigger the no-viewer hook)           |    N    |

|      Transcoding Parameters      |  Type  |                                  Description                                  | Required |
| :--------------------: | :--------: | :--------------------------------------------------------------------: | :------: |
|    `video_codec`    | `string` |                Target video codec; supports H264/H265/JPEG/copy                |    N    |
|   `video_bitrate`   |  `int`  |                           Video bitrate after transcoding                           |    N    |
| `video_decoder_opt` | `string` |                           Video decoder options                           |    N    |
| `video_encoder_opt` | `string` | Video encoder options, e.g. `preset=ultrafast,profile=high,tune=zerolatency` |    N    |
|    `audio_codec`    | `string` |          Target audio codec; supports mpeg4-generic/PCMA/PCMU/opus/copy          |    N    |
|   `audio_bitrate`   |  `int`  |                            Audio bitrate after transcoding                            |    N    |
|  `audio_samplerate`  |  `int`  |                           Audio sample rate after transcoding                           |    N    |
|   `audio_channel`   |  `int`  |                            Audio channel count after transcoding                            |    N    |
|       `filter`       | `string` |               avfilter parameters; usage matches ffmpeg's `-vf` option               |    N    |
|   `filter_threads`   |  `int`  |                             Video filter thread count                             |    N    |
|       `force`       |  `bool`  |          Whether to force transcoding regardless of whether the target codec matches. Defaults to no.          |    N    |
|       `demand`       |  `bool`  |                 Whether to transcode on demand; when enabled, transcoding pauses with no viewers                 |    N    |
|  `decoder_threads`  |  `int`  |              Decoder thread count; default 2, max 32. Audio is forced to 1.              |    N    |
|  `encoder_threads`  |  `int`  |              Encoder thread count; default 4, max 32. Audio is forced to 1.              |    N    |
|     `hw_decoder`     |  `bool`  |                      Whether to enable hardware decoding. Enabled by default.                      |    N    |
|     `hw_encoder`     |  `bool`  |                      Whether to enable hardware encoding. Enabled by default.                      |    N    |
|    `decoder_list`    | `string` |            FFmpeg video decoder list, e.g. `h264_cuvid,h264_qsv`            |    N    |
|    `encoder_list`    | `string` |            FFmpeg video encoder list, e.g. `hevc_nvenc,hevc_qsv`            |    N    |
| `modify_audio_stamp` |  `bool`  |            Whether to regenerate audio timestamps based on the PCM data volume after decoding            |    N    |

| C++ AI Inference Plugin Parameters |  Type  |                                          Description                                          | Required |
| :--------------------: | :--------: | :------------------------------------------------------------------------------------: | :------: |
|       `plugin`       | `string` |                AI inference plugin name. Use `yolov8_trt` or omit (falls back to the config file).                |    N    |
|   `plugin_threads`   |  `int`  |                 Concurrent execution thread count for inference tasks. Fix to 0 or omit (falls back to the config file).                 |    N    |
|       `paint`       |  `bool`  |     Whether to draw on the image after AI inference and re-encode. When set to 0, only inference results are returned and the original video is unchanged.     |    N    |
|     `paint_txt`     |  `bool`  |                     If set to 0 while `paint` is 1, only detection boxes are drawn — no text.                     |    N    |
|        `font`        | `string` |                      Absolute path of the ttc font file. Recommended to omit (falls back to the config file).                      |    N    |
|     `confThresh`     | `float` |                                   Object-detection confidence threshold                                   |    N    |
|     `nmsThresh`     | `float` |                            NMS threshold (industry term; used to de-duplicate overlapping boxes)                            |    N    |
|    `enable_track`    |  `bool`  |                                    Whether to enable object tracking                                    |    N    |
|    `interval_ms`    |  `int`  |                Inference sampling interval — one frame is sampled every `interval_ms` ms. 0 means every frame is inspected.                |    N    |
|  `plugin_instances`  |  `int`  |                  Number of concurrent plugin instances / threads. Raising this increases the per-task FPS ceiling.                  |    N    |
|  `plugin_realtime`  |  `bool`  |                   Whether this task uses preemptive realtime mode. This mode raises task priority.                   |    N    |
|       `model`       | `string` |               Model folder name (relative path under the `models` directory; use an absolute path in the config file)               |    N    |
|        `yaml`        | `string` |                     Model class-labels config file. Recommended to omit (falls back to the config file).                     |    N    |
|       `labels`       | `string` | Model class-mapping table. Example: `labels=0:person,1:bicycle,2:car`. Classes not listed here are ignored by the algorithm. |    N    |
|   `python_plugin`   | `string` |                                      Python script name                                      |    N    |
|    `infer_retry`    |  `int`  |                                Retry count on inference failure. Default is 0.                                |    N    |

| Python AI Inference Plugin Parameters |  Type  |              Description              | Required |
| :-----------------------: | :--------: | :-----------------------------: | :------: |
|       `mqtt_user`       | `string` |      MQTT push client username      |    N    |
|     `mqtt_password`     | `string` |     MQTT push client password     |    N    |
|      `mqtt_client`      | `string` |        MQTT push client id        |    N    |
|       `mqtt_host`       | `string` |         MQTT server address         |    N    |
|       `mqtt_port`       |  `int`  |        MQTT server port        |    N    |
|  `mqtt_publish_topic`  | `string` |        MQTT publish topic        |    N    |
| `mqtt_publish_interval` |  `int`  |   MQTT publish interval (ms)   |    N    |
|       `draw_snap`       |  `bool`  |  Whether to draw boxes on snapshots; value 0/1  |    N    |
|     `draw_snap_txt`     |  `bool`  | Whether to draw text on snapshots; value 0/1 |    N    |
|     `record_back_ms`     |  `int`  | Retrospective recording duration |    N    |
|     `record_forward_ms`  |  `int`  | Forward recording duration |    N    |

| Other Parameters | Type |                   Description                   | Required |
| :------: | :------: | :---------------------------------------: | :------: |
| `...` | `...` | Other custom parameters, for use by C++ and Python plugins |    N    |

* Response:

  ```json
  {
     "code" : 0, // Success indicator; 0 means success
     "msg" : "success" // When code is non-zero, this explains the error
  }
  ```
* Recommended parameter combinations:

  - Real-time preview mode: `interval_ms=0` + `plugin_realtime=1` + `plugin_instances=2` + `paint=1`
  - Low-frequency sampling mode: `interval_ms != 0` + `plugin_realtime=0` + `plugin_instances=1` + `paint=0`

## 2.2 Create a Video Inference Task

* Endpoint: `/index/api/processVideo`
* Description: Takes an input file URL (local or network path), runs AI inference, and writes to an output file URL (local or network path).
* Request parameters:

|     Parameter     |  Type  |                                     Description                                     | Required |
| :----------: | :--------: | :--------------------------------------------------------------------------: | :------: |
|  `secret`  | `string` |                          API operation secret (configured in the config file)                          |    Y    |
| `in_file` | `string` |                                 Input file URL                                 |    Y    |
|    `re`    |  `bool`  |       Whether the input file is processed in realtime mode or as-fast-as-possible mode. Realtime mode supports file-to-live conversion.       |    N    |
|  `in_fmt`  | `string` | Input file format, e.g. `rtsp`, `flv`, etc. Used to select the FFmpeg demuxer. Usually auto-detected from the URL. |    N    |
|  `in_opt`  | `string` |         Input-file demuxer options, e.g. `rtsp_transprt=tcp,timeout=10`         |    N    |
| `out_file` | `string` |                                 Output file URL                                 |    Y    |
| `out_fmt` | `string` |            Output file format, e.g. `rtsp`, `flv`, etc. Used to select the FFmpeg muxer.            |    N    |
| `out_opt` | `string` |          Output-file muxer options, e.g. `rtsp_transprt=tcp,timeout=10`          |    N    |
|   `...`   |  `...`  |       Other parameters — see the `setupTranscode` API. Shared parameters across transcoding, C++, and Python plugins.       |    N    |

* Response (returned after the task ends):
  ```json
  {
    "code": 0,
    "message" : "success"
  }
  ```

## 2.3 Create an Image Inference Task

* Endpoint: `/index/api/processImage`
* Description: POST-upload an image (jpg/png/bmp/webp, etc.) and run AI inference on it.
* Request parameters:

|     Parameter     |  Type  |                                   Description                                   | Required |
| :----------: | :--------: | :----------------------------------------------------------------------: | :------: |
|  `secret`  | `string` |                        API operation secret (configured in the config file)                        |    Y    |
| `gpu_type` | `string` | Specifies the GPU hwaccel type, e.g. `bmcodec`/`cuda`/`ascend`. Used for load balancing in multi-GPU mode. |    N    |
|   `...`   |  `...`  |     Other parameters — see the `setupTranscode` API. Shared parameters across transcoding, C++, and Python plugins.     |    N    |

* Request body:
  Raw image binary data; any image format is supported.
* Response:

  ```json
  {
    "code": 0,
    "message" : "success",
    "data" {
      "image" : "/path/to/file.jpg" // Present when paint=1 (inference results drawn onto the image); absent otherwise
    }
  }
  ```

## 2.4 Download a Model

* Endpoint: `/index/api/downloadModel`
* Description: Downloads a model into the `models` directory.
* Request parameters:

|    Parameter    |  Type  |           Description           | Required |
| :--------: | :--------: | :-----------------------: | :------: |
| `secret` | `string` | API operation secret (configured in the config file) |    Y    |
|  `url`  | `string` |  HTTP[S] URL to download the model file from  |    Y    |
|  `hash`  | `string` |   Lowercase MD5 hash of the model file   |    Y    |

* Response:
  ```json
  {
    "code": 0,
    "message" : "success"
  }
  ```

## 2.5 Convert an ONNX Model

* Endpoint: `/index/api/transModel`
* Description: Converts an ONNX model to the local model format. **Currently not implemented on the Sophgo platform due to technical reasons.**
* Request parameters:

|    Parameter    |  Type  |                Description                | Required |
| :--------: | :--------: | :--------------------------------: | :------: |
| `secret` | `string` |     API operation secret (configured in the config file)     |    Y    |
| `plugin` | `string` | Plugin name used to convert the model. Use `yolov8_trt`. |    Y    |
| `model` | `string` |  ONNX model name (relative path under the `models` directory)  |    Y    |
| `modelW` |  `int`  |       Model inference input width       |    Y    |
| `modelH` |  `int`  |       Model inference input height       |    Y    |

* Response:
  ```json
  {
    "code": 0,
    "message" : "success"
  }
  ```

## 2.6 Get Load Information

* Endpoint: `/index/api/host-stats`
* Description: Retrieves performance statistics.
* Request parameters:

|    Parameter    |  Type  |           Description           | Required |
| :--------: | :--------: | :-----------------------: | :------: |
| `secret` | `string` | API operation secret (configured in the config file) |    Y    |

* Response:
  ```json
  {
    "code": 0,
    "data": {
        "time": "15:13:49",
        "cpu": 14.9, // CPU utilization
        "memory": {
            "used": 0.54, // Used memory in GB
            "total": 2.02 // Total memory in GB
        },
        "disk": {
            "used": 8.03, // Used disk in GB
            "total": 16.67 // Total disk in GB
        },
        "network": {
            "sent": 927.29, // Network send rate in KB/s
            "recv": 324.59 // Network receive rate in KB/s
        },
        "total_fps": {
            "infer_fps": 22.219054281196023, // Total AI inference FPS
            "infer_cost": 44.87234042553192,  // Total per-frame inference cost
            "decode_fps": 22.219054281196023, // Total successful decode FPS
            "decode_drop_fps": 0.0,  // Total decode-overload drop FPS
            "infer_drop_fps": 0.0,   // Deprecated
            "encode_drop_fps": 0.0   // Deprecated
        },
        "gpu": [ // Different GPUs may have different data structures
            {
                "dev_id": 0, // GPU id
                "vpu_util": [
                    6,  // Hardware encoder utilization
                    0,  // Hardware decoder 0 utilization
                    6   // Hardware decoder 1 utilization
                ],
                "vpp_util": [
                    20,   // VPP image-processing unit 0 utilization; subsequent entries are units 1..N
                    3,
                    0,
                    0,
                    0,
                    0,
                    0,
                    0,
                    0,
                    0
                ],
                "board_temp": 0, // Board temperature reading
                "chip_temp": 0,  // Chip temperature reading
                "dev_stat": {
                    "mem_total": 5628,  // Total VRAM
                    "mem_used": 234,    // Used VRAM
                    "tpu_util": 10      // TPU utilization (i.e. AI inference unit utilization)
                }
            }
        ]
    }
  }
  ```

## 2.7 Get AI Inference Task List

* Endpoint: `/index/api/getInferTasks`
* Description: Gets the details of all AI inference tasks.
* Request parameters:

|    Parameter    |  Type  |           Description           | Required |
| :--------: | :--------: | :-----------------------: | :------: |
| `secret` | `string` | API operation secret (configured in the config file) |    Y    |

* Response:

```json
{
    "code": 0,
    "data": [
        {
            "meta": {
                "add": "1",
                "app": "live",
                "audio_bitrate": "32000",
                "audio_channel": "1",
                "audio_codec": "copy",
                "audio_samplerate": "8000",
                "confThresh": "0.25",
                "const_transcode": "",
                "decoder_h264": "h264_bm,h264_cuvid,h264_qsv,h264_videotoolbox,h264_nvmpi,h264_bm,libopenh264",
                "decoder_h265": "hevc_bm,hevc_cuvid,hevc_qsv,hevc_videotoolbox,hevc_nvmpi,hevc_bm",
                "decoder_list": "",
                "decoder_threads": "4",
                "demand": "0",
                "draw_snap": "1",
                "draw_snap_txt": "1",
                "enable_ffmpeg_log": "0",
                "enable_obb": "0",
                "enable_sei": "1",
                "enable_track": "1",
                "encoder_h264": "h264_bm,h264_nvenc,h264_qsv,h264_videotoolbox,h264_nvmpi,h264_bm,libx264,libopenh264",
                "encoder_h265": "hevc_bm,hevc_nvenc,hevc_qsv,hevc_videotoolbox,hevc_nvmpi,hevc_bm,libx265",
                "encoder_threads": "4",
                "filter": "",
                "filter_threads": "4",
                "font": "/usr/share/fonts/opentype/noto/NotoSerifCJK-Regular.ttc",
                "force": "0",
                "gpu_index": "0",
                "hw_decoder": "1",
                "hw_encoder": "1",
                "hwaccel": "",
                "interval_ms": "0",
                "labels": "",
                "max_channel": "256",
                "max_task_size": "25",
                "model": "./models/yolov8s_int8_1b.bmodel",
                "model_plugins": "",
                "modify_audio_stamp": "0",
                "mqtt_client": "ai",
                "mqtt_host": "47.108.27.122",
                "mqtt_password": "test",
                "mqtt_port": "5088",
                "mqtt_publish_interval": "3000",
                "mqtt_publish_topic": "publish_topic",
                "mqtt_user": "test",
                "name": "null",
                "nmsThresh": "0.45",
                "paint": "1",
                "paint_txt": "1",
                "percent": "100",
                "plugin": "yolov8_trt",
                "pluginDir": "./plugin",
                "plugin_instances": "2",
                "plugin_realtime": "1",
                "plugin_threads": "8",
                "python_plugin": "py_plugin",
                "python_plugins": "py_plugin",
                "stream": "test",
                "suffix": "",
                "vhost": "__defaultVhost__",
                "video_bitrate": "2000000",
                "video_codec": "H264",
                "video_decoder_opt": "extra_frame_buffer_num=12",
                "video_encoder_opt": "",
                "yaml": "./coco.yaml"
            },
            "fps": {
                "infer_fps": 23.25581395348837,
                "infer_cost": 44.87234042553192,  // Total per-frame inference cost
                "decode_fps": 23.25581395348837,
                "decode_drop_fps": 0.0,
                "infer_drop_fps": 0.0,
                "encode_drop_fps": 0.0
            },
            "queue_size": 46, // Frames buffered in the decode queue
            "key": "__defaultVhost__/live/test1" // Task id
        }
    ]
}
```

## 2.8 Clear the Decode Queue of an AI Inference Task

* Endpoint: `/index/api/clearTaskQueue`
* Description: Clears the decode queue of an AI inference task.
* Request parameters:

|    Parameter    |  Type  |           Description           | Required |
| :--------: | :--------: | :-----------------------: | :------: |
| `secret` | `string` | API operation secret (configured in the config file) |    Y    |
| `key` | `string` | Task key returned by the `getInferTasks` API. This parameter is only accepted via query string. |    Y    |

* Response:

```json
{
    "code": 0,
    "data": {
        "queue_size": 8 // Number of frames discarded by the clear operation
    }
}
```

# 3. MQTT (protobuf) Message Push

## 3.1 Protobuf Message Definition

```protobuf
syntax = "proto3";

message AiMultiMessage {
  uint32 version = 1; // Version
  uint32 type = 2;  // Message type
  uint64 timeStamp = 3; // Message timestamp; usually the frame timestamp (ms)
  map<string, string> extra = 4; // Extra info; usually task metadata
  repeated AiMessage message = 5; // AI message list. A task supports multiple chained models; one AiMessage corresponds to all inference results of one model.
}

message AiMessage {
  string model = 1; // Model identifier; usually the model file path
  map<string, string> extra = 2; // Model-related metadata; usually empty
  repeated AiTargetInfo aiTargetInfo = 3; // Inference target results produced by this model
};

message AiTargetInfo {
  uint32 id = 1;   // Tracking id
  uint32 targetType = 2; // Target type
  uint32 topLeftX = 3;  // Top-left X coordinate (pixels)
  uint32 topLeftY = 4;  // Top-left Y coordinate (pixels)
  uint32 width = 5;    // Bounding-box width (pixels)
  uint32 height = 6;   // Bounding-box height (pixels)
  float conf = 7;      // Confidence
  map<string, string> extra = 8;  // Target metadata. Currently supports text, value, obb_angle, color, fontScale.
};

```

## 3.2 Object-Detection Message Example

```c++
version: 0 // Version
type: 0  // Object-detection result
timeStamp: 3042
extra {
  key: "..." // Task metadata
  value: "..."
}
message {
  model: "./models/yolov8s_int8_1b.bmodel"
  aiTargetInfo {
    id: 3
    topLeftX: 291
    topLeftY: 444
    width: 96
    height: 281
    conf: 0.819824219
    extra {
      key: "value"
      value: ""
    }
    extra {
      key: "text"
      value: "person(3) 0.820"
    }
    extra {
      key: "obb_angle"
      value: "0.0"
    }
    extra {
      key: "fontScale"
      value: "1.0"
    }
    extra {
      key: "color"
      value: "6454782"
    }
  }
  
  aiTargetInfo {
    // ... other targets
  }
}
```

## 3.3 Inference-Failure Message Example

```c++
version: 0 // Version
type: 1  // Inference failure
timeStamp: 5167 // Timestamp of the failed frame
extra {
  key: "err" // Failure-reason key
  value: "test error" // Failure reason
}
extra {
  key: "..." // Other task metadata
  value: "..."
}
```
