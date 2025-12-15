# 一、http接口列表

兼容开源版本所有接口，开源已有接口详情请参考：[wiki](https://github.com/zlmediakit/ZLMediaKit/wiki/MediaServer%E6%94%AF%E6%8C%81%E7%9A%84HTTP-API)；后续专业版新增接口都遵循开源接口一致之规范，接口都支持POST、GET方式，传参支持url参数、body(muilt form/json)、header方式；接口返回body采用json格式。

## 1.1 开启、删除、修改实时流转码、推理任务

* 请求地址：`/index/api/setupTranscode`
* 说明：该接口支持所有protocol转协议相关参数，转协议参数如果不指定则采用配置文件protocol域下同名配置参数；转码相关参数支持所有transcode相关参数，如果不指定则采用配置文件transcode域下同名配置参数。
* 请求参数：

|  基础参数  |  参数类型  |                                       释意                                       | 是否必选 |
| :--------: | :--------: | :------------------------------------------------------------------------------: | :------: |
| `secret` | `string` |                            api操作密钥(配置文件配置)                            |    Y    |
| `vhost` | `string` |                     流的虚拟主机，例如 `__defaultVhost__`                     |    Y    |
|  `app`  | `string` |                               流的应用名，例如live                               |    Y    |
| `stream` | `string` |                                流的id名，例如test                                |    Y    |
|  `name`  | `string` | 转码名(后缀)，功能类似配置文件transcode.suffix<br />为null时代表为替换原始流模式 |    Y    |
|  `add`  |  `bool`  |                             1：添加转码; 0: 删除转码                             |    Y    |

|   转协议相关参数   |  参数类型  |                                 释意                                 | 是否必选 |
| :-----------------: | :--------: | :------------------------------------------------------------------: | :------: |
|   `enable_hls`   |  `bool`  |                    转码后是否转换成hls-mpegts协议                    |    N    |
| `enable_hls_fmp4` |  `bool`  |                     转码后是否转换成hls-fmp4协议                     |    N    |
|   `enable_mp4`   |  `bool`  |                        转码后是否允许mp4录制                        |    N    |
|   `enable_rtsp`   |  `bool`  |                         转码后是否转rtsp协议                         |    N    |
|   `enable_rtmp`   |  `bool`  |                       转码后是否转rtmp/flv协议                       |    N    |
|    `enable_ts`    |  `bool`  |                    转码后是否转http-ts/ws-ts协议                    |    N    |
|   `enable_fmp4`   |  `bool`  |                  转码后是否转http-fmp4/ws-fmp4协议                  |    N    |
|   `hls_demand`   |  `bool`  |                    转码后该协议是否有人观看才生成                    |    N    |
|   `rtsp_demand`   |  `bool`  |                    转码后该协议是否有人观看才生成                    |    N    |
|   `rtmp_demand`   |  `bool`  |                    转码后该协议是否有人观看才生成                    |    N    |
|    `ts_demand`    |  `bool`  |                    转码后该协议是否有人观看才生成                    |    N    |
|   `fmp4_demand`   |  `bool`  |                    转码后该协议是否有人观看才生成                    |    N    |
|  `enable_audio`  |  `bool`  |                      转码后转协议时是否开启音频                      |    N    |
| `add_mute_audio` |  `bool`  |                   转码后无音频是否添加静音aac音频                   |    N    |
|  `mp4_save_path`  | `string` |              转码后mp4录制文件保存根目录，置空使用默认              |    N    |
| `mp4_max_second` |  `int`  |                    转码后mp4录制切片大小，单位秒                    |    N    |
|  `mp4_as_player`  |  `bool`  |             转码后MP4录制是否当作观看者参与播放人数计数             |    N    |
|  `hls_save_path`  | `string` |              转码后hls文件保存保存根目录，置空使用默认              |    N    |
|  `modify_stamp`  |  `int`  | 转码后该流是否开启时间戳覆盖(0:绝对时间戳/1:系统时间戳/2:相对时间戳) |    N    |
|   `auto_close`   |  `bool`  |           转码后无人观看是否自动关闭流(不触发无人观看hook)           |    N    |

|      转码相关参数      |  参数类型  |                                  释意                                  | 是否必选 |
| :--------------------: | :--------: | :--------------------------------------------------------------------: | :------: |
|    `video_codec`    | `string` |                视频转码的codec,支持H264/H265/JPEG/copy                |    N    |
|   `video_bitrate`   |  `int`  |                           转码后视频的比特率                           |    N    |
| `video_decoder_opt` | `string` |                           视频解码器配置参数                           |    N    |
| `video_encoder_opt` | `string` | 视频编码器配置参数，例如preset=ultrafast,profile=high,tune=zerolatency |    N    |
|    `audio_codec`    | `string` |          音频转码codec，支持mpeg4-generic/PCMA/PCMU/opus/copy          |    N    |
|   `audio_bitrate`   |  `int`  |                            转码后音频比特率                            |    N    |
|  `audio_samplerate`  |  `int`  |                           转码后音频采样率率                           |    N    |
|   `audio_channel`   |  `int`  |                            转码后音频通道数                            |    N    |
|       `filter`       | `string` |               avfilter滤镜参数,用法与ffmpeg -vf 参数一致               |    N    |
|   `filter_threads`   |  `int`  |                             视频滤镜线程数                             |    N    |
|       `force`       |  `bool`  |          是否强制转码，强制转码时不管目标编码是否一致，默认否          |    N    |
|       `demand`       |  `bool`  |                 是否按需转码，开启后无人观看后暂停转码                 |    N    |
|  `decoder_threads`  |  `int`  |              解码线程数，默认2个，最大32个，音频强制为1个              |    N    |
|  `encoder_threads`  |  `int`  |              编码线程数，默认4个，最大32个，音频强制为1个              |    N    |
|     `hw_decoder`     |  `bool`  |                      是否启用硬件解码器，默认启用                      |    N    |
|     `hw_encoder`     |  `bool`  |                      是否启用硬件编码器，默认启用                      |    N    |
|    `decoder_list`    | `string` |            视频ffmpeg解码器列表，例如: h264_cuvid,h264_qsv            |    N    |
|    `encoder_list`    | `string` |            视频ffmpeg编码器列表，例如: hevc_nvenc,hevc_qsv            |    N    |
| `modify_audio_stamp` |  `bool`  |            是否根据音频解码后的pcm数据量重新生成音频时间戳            |    N    |

| c++ ai推理插件相关参数 |  参数类型  |                                          释意                                          | 是否必选 |
| :--------------------: | :--------: | :------------------------------------------------------------------------------------: | :------: |
|       `plugin`       | `string` |                ai推理插件名，请使用 `yolov8_trt`或不传(使用配置文件)                |    N    |
|   `plugin_threads`   |  `int`  |                 推理任务并发执行线程数，请固定为0或不传(使用配置文件)                 |    N    |
|       `paint`       |  `bool`  |     ai推理后是否在图片上绘制、是否再编码，置0时，则只获取推理结果不改变原视频内容     |    N    |
|     `paint_txt`     |  `bool`  |                     如果置0且paint置1，那么只绘识别框，不绘制文字                     |    N    |
|        `font`        | `string` |                      ttc字体文件绝对路径，建议不传(使用配置文件)                      |    N    |
|     `confThresh`     | `float` |                                   目标识别置信度阈值                                   |    N    |
|     `nmsThresh`     | `float` |                            nms阈值(专业术语，去重重复框用)                            |    N    |
|    `enable_track`    |  `bool`  |                                    是否开启目标跟踪                                    |    N    |
|    `interval_ms`    |  `int`  |                推理抽检间隔，每interval_ms毫秒抽帧一次，为0则每帧都过检                |    N    |
|  `plugin_instances`  |  `int`  |                  并发插件实例/线程数，提高该值可提高单任务处理fps上限                  |    N    |
|  `plugin_realtime`  |  `bool`  |                   该任务是否采用抢占实时模式，该模式会提高任务优先级                   |    N    |
|       `model`       | `string` |               模型文件夹名(models目录下相对路径，配置文件中须用绝对路径)               |    N    |
|        `yaml`        | `string` |                     模型类别labels配置文件，建议不传(使用配置文件)                     |    N    |
|       `labels`       | `string` | 模型类别映射表，范例:`labels=0:person,1:bicycle,2:car`, 该字段之外的类型将被算法忽略 |    N    |
|   `python_plugin`   | `string` |                                      python脚本名                                      |    N    |

| 其他参数 | 参数类型 |                   释意                   | 是否必选 |
| :------: | :------: | :---------------------------------------: | :------: |
| `...` | `...` | 其他自定义参数，供c++插件和python插件使用 |    N    |

* 响应：

  ```json
  {
     "code" : 0, // 是否成功，0代表成功
     "msg" : "success" // code不为0时，说明错误原因
  }
  ```
* 推荐参数搭配：

  - 实时预览模式：interval_ms=0 + plugin_realtime=1 + plugin_instances=2
  - 低频抽检模式：interval_ms !=0 + plugin_realtime=0 + plugin_instances=1

## 1.2 创建视频推理任务

* 请求地址：`/index/api/processVideo`
* 说明：输入一个文件url(本地或网络路径)、ai推理后再输出到另外一个文件url(本地或网络路径)
* 请求参数：

|     参数     |  参数类型  |                                     释意                                     | 是否必选 |
| :----------: | :--------: | :--------------------------------------------------------------------------: | :------: |
|  `secret`  | `string` |                          api操作密钥(配置文件配置)                          |    Y    |
| `in_file` | `string` |                                 输入文件url                                 |    Y    |
|    `re`    |  `bool`  |       输入文件是否采用实时模式还是最快模式，实时模式可以支持文件转直播       |    N    |
|  `in_fmt`  | `string` | 输入文件格式，例如rtsp、flv等，用于指定ffmpeg解复用器用，一般根据url自动判断 |    N    |
|  `in_opt`  | `string` |         输入文件解复用器选项，例如 `rtsp_transprt=tcp,timeout=10`         |    N    |
| `out_file` | `string` |                                 输出文件url                                 |    Y    |
| `out_fmt` | `string` |            输出文件格式，例如rtsp、flv等，用于指定ffmpeg复用器用            |    N    |
| `out_opt` | `string` |          输出文件复用器选项，例如 `rtsp_transprt=tcp,timeout=10`          |    N    |
|   `...`   |  `...`  |       其他参数参考setupTranscode接口，共享(转码、c++、python插件)参数       |    N    |

* 响应(任务结束后返回)：
  ```json
  {
    "code": 0,
    "message" : "success"
  }
  ```

## 1.3 创建图片推理任务

* 请求地址：`/index/api/processImage`
* 说明：post上传一张图片(jpg/png/bmp/webp等)，然后对图片ai推理
* 请求参数：

|     参数     |  参数类型  |                                   释意                                   | 是否必选 |
| :----------: | :--------: | :----------------------------------------------------------------------: | :------: |
|  `secret`  | `string` |                        api操作密钥(配置文件配置)                        |    Y    |
| `gpu_type` | `string` | 指定显卡hwaccle类型，譬如bmcodec/cuda/ascend，用于多显卡模式下负载均衡用 |    N    |
|   `...`   |  `...`  |     其他参数参考setupTranscode接口，共享(转码、c++、python插件)参数     |    N    |

* 请求body:
  图片二进制数据，支持任意图片格式。
* 响应：

  ```json
  {
    "code": 0,
    "message" : "success",
    "data" {
      "image" : "/path/to/file.jpg" // 如果paint参数为1，则会绘制推理结果在图片上，则会存在该字段，否则无此字段
    }
  }
  ```

## 1.4 下载模型

* 请求地址：`/index/api/downloadModel`
* 说明：下载模型到models目录下
* 请求参数：

|    参数    |  参数类型  |           释意           | 是否必选 |
| :--------: | :--------: | :-----------------------: | :------: |
| `secret` | `string` | api操作密钥(配置文件配置) |    Y    |
|  `url`  | `string` |  模型文件下载http[s]地址  |    Y    |
|  `hash`  | `string` |   模型文件md5小写哈希值   |    Y    |

* 响应：
  ```json
  {
    "code": 0,
    "message" : "success"
  }
  ```

## 1.5 转换onnx模型

* 请求地址：`/index/api/transModel`
* 说明：转换onnx模型为本地模型格式，**目前算能平台由于技术原因能未实现**
* 请求参数：

|    参数    |  参数类型  |                释意                | 是否必选 |
| :--------: | :--------: | :--------------------------------: | :------: |
| `secret` | `string` |     api操作密钥(配置文件配置)     |    Y    |
| `plugin` | `string` | 转换模型的插件名，请使用yolov8_trt |    Y    |
| `model` | `string` |  onnx模型名(models目录下相对路径)  |    Y    |
| `modelW` |  `int`  |       模型推理输入分辨率之宽       |    Y    |
| `modelH` |  `int`  |       模型推理输入分辨率之高       |    Y    |

* 响应：
  ```json
  {
    "code": 0,
    "message" : "success"
  }
  ```

## 1.6 获取负载信息

* 请求地址：`/index/api/host-stats`
* 说明：获取性能统计信息
* 请求参数：

|    参数    |  参数类型  |           释意           | 是否必选 |
| :--------: | :--------: | :-----------------------: | :------: |
| `secret` | `string` | api操作密钥(配置文件配置) |    Y    |

* 响应：
  ```json
  {
    "code": 0,
    "data": {
        "time": "15:13:49",
        "cpu": 14.9, // cpu占用率
        "memory": {
            "used": 0.54, // 内存已使用，单位GB
            "total": 2.02 // 总内存，单位GB
        },
        "disk": {
            "used": 8.03, // 磁盘已用，单位GB
            "total": 16.67 // 磁盘总大小，单位GB
        },
        "network": {
            "sent": 927.29, // 网络发送速率，单位KB/s
            "recv": 324.59 // 网络接收速率，单位KB/s
        },
        "total_fps": {
            "infer_fps": 22.219054281196023, // ai推理总帧率
            "decode_fps": 22.219054281196023, // 解码成功总帧率
            "decode_drop_fps": 0.0,  // 解码过载丢帧总帧率
            "infer_drop_fps": 0.0,   // 已废弃
            "encode_drop_fps": 0.0   // 已废弃
        },
        "gpu": [ // 不同平台的信息不同，下面为算能平台的gpu信息
            {
                "dev_id": 0, // 显卡id
                "vpu_util": [
                    6,  // 硬件编码器占用率
                    0,  // 硬件解码器0占用率
                    6   // 硬件解码器1占用率
                ],
                "vpp_util": [
                    20,   // vpp图片处理单元0占用率，后续为1~N处理单元占用率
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
                "board_temp": 0, // 获取到的主板温度
                "chip_temp": 0,  // 获取到的芯片温度
                "dev_stat": {
                    "mem_total": 5628,  // 总显存大小
                    "mem_used": 234,    // 已使用显存大小
                    "tpu_util": 10      // tpu占用率，也就是ai推理单元占用率
                }
            }
        ]
    }
  }
  ```
