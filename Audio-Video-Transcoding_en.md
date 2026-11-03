[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/%E9%9F%B3%E8%A7%86%E9%A2%91%E8%BD%AC%E7%A0%81%E5%8A%9F%E8%83%BD) | English

# 1. Overview

zlmediakit pro supports FFmpeg-based transcoding. On top of the already powerful open-source edition, the following capabilities are added:

- 1. Arbitrary transcoding across audio/video codecs (including h265/h264/opus/g711/aac/g722/g722.1/mp3/svac).
- 2. Config-file-driven transcoding with bitrate, codec type and other parameters.
- 3. Dynamic transcoding add/remove via HTTP API with bitrate, resolution scaling, codec type, filters and other parameters.
- 4. Adaptive hardware/software transcoding.
- 5. On-demand transcoding — only transcodes when viewers are present.
- 6. Under heavy load, transcoding proactively lowers frame rate without introducing visual artifacts (glitches).
- 7. Filter support, including OSD text overlays and logo watermarks.
- 8. Full-GPU hardware encode/decode and filtering, avoiding frequent VRAM-to-RAM copies.

<img src="https://github.com/user-attachments/assets/78840cdb-91df-4b9d-87d9-2981bccf9907?imageMogr2/auto-orient/strip%7CimageView2/2/w/200" alt="diagram" style="zoom:50%;" />

# 2. Transcoding Architecture

- Video transcoding pipeline

<img src="https://github.com/user-attachments/assets/040017ea-3191-4b33-98a0-e0a195883b11?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240" alt="diagram" style="zoom:50%;" />


- Audio transcoding pipeline

<img src="https://github.com/user-attachments/assets/4df3b15f-62e3-47f4-b330-9231535c3c0b?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240" alt="diagram" style="zoom: 67%;" />

# 3. Usage

zlmediakit pro transcoding can be driven in two ways. The first is via the config file: once configured, every stream can be transcoded into the target codec for live playback. The second is via the HTTP API, which is more flexible and powerful, and exposes more transcoding parameters.

## 3.1 Config-File-Driven Transcoding

```ini
[transcode]
# Whether to enable FFmpeg logging
enable_ffmpeg_log=0

# Transcoded stream_id suffix. Empty disables transcoding; "null" enables transparent/replace mode, in which the transcoded stream id matches the original.
suffix=null
# Whether to force transcoding. When enabled, decode+re-encode runs even if the target codec already matches. Enabling filters or plugins is equivalent to forcing transcoding.
force=0
# Percentage of streams to transcode. Defaults to all streams. A value of 50 transcodes half the streams and leaves the other half untouched.
percent=100

# Target video codec. Supports H264/H265/JPEG/copy.
video_codec=H264
# Target video bitrate after transcoding. Defaults to 0 (when transcoding h265 to h264, the bitrate is doubled by default; otherwise it stays the same).
video_bitrate=4000000
# Video encoder options
video_encoder_opt=zerolatency=1,preset=ultrafast,profile=main,tune=zerolatency,nal-hrd=vbr
# Video decoder options; usage is similar to video_encoder_opt
video_decoder_opt=

# Target audio codec. Supports mpeg4-generic/PCMA/PCMU/opus/copy.
audio_codec=mpeg4-generic
# Audio bitrate after transcoding
audio_bitrate=32000
# Audio sample rate after transcoding
audio_samplerate=8000
# Audio channel count after transcoding
audio_channel=1

# avfilter parameters; usage matches ffmpeg's -vf option
filter=
# Video filter thread count
filter_threads=4

# Whether to enable hardware decoding
hw_encoder=1
# Whether to enable hardware encoding
hw_decoder=1

# Decoder thread count, up to 32. Audio is forced to 1; video defaults to 2.
decoder_threads=4
# Encoder thread count, up to 32. Audio is forced to 1; video defaults to 4.
encoder_threads=4

# h264 decoder whitelist; earlier entries have higher priority
decoder_h264=h264_cuvid,h264_qsv,h264_videotoolbox,h264_nvmpi,h264_bm,libopenh264
# h265 decoder whitelist; earlier entries have higher priority
decoder_h265=hevc_cuvid,hevc_qsv,hevc_videotoolbox,hevc_nvmpi,hevc_bm
# h264 encoder whitelist; earlier entries have higher priority
encoder_h264=h264_nvenc,h264_qsv,h264_videotoolbox,h264_nvmpi,h264_bm,libx264,libopenh264
# h265 encoder whitelist; earlier entries have higher priority
encoder_h265=hevc_nvenc,hevc_qsv,hevc_videotoolbox,hevc_nvmpi,hevc_bm,libx265

# Full-hardware transcoding switch. When enabled, VRAM-backed AVFrames flow directly from decode to encode without a system-memory round-trip, greatly improving performance.
# Supports cuda/qsv/videotoolbox/ascend, etc.
hwaccel=

# Whether to transcode on demand. When enabled, transcoding is paused if nobody is watching.
demand=1
# If audio transcoding takes effect, whether to recompute audio timestamps based on the PCM data volume
modify_audio_stamp=1
# Maximum channel count per codec card. Caps the number of encode/decode instances per GPU. Applies only to Ascend cards.
max_channel=256
```

With the config file above, once `suffix` is set, zlmediakit transcodes every live stream into the target codec uniformly. Users access the new stream URL to get video in the expected codec.

For example, if the source URL is `rtmp://127.0.0.1/live/test`, the transcoded URL becomes `rtmp://127.0.0.1/live/test_H264`.

When the config file sets `suffix=null`, the transcoded stream directly replaces the original (no `_suffix` is appended). To play the original stream in this mode, append `?origin_stream=1` to the URL.
In replace mode, it is recommended to set both `rtsp.directProxy` and `rtmp.directProxy` to 0.

If the source codec already matches the target codec, zlmediakit copies the stream data directly (no re-encoding) for optimal performance.

Config-file-driven transcoding is the simplest to use, and is well suited to surveillance scenarios where H265 video cannot be played via WebRTC/MSE.

## 3.2 Multiple Transcoding Presets
Config-file-driven transcoding supports multiple presets at once. Users pick different transcoded streams by playing different URL suffixes — for example, the original stream, 1080P, or 720P:
```ini
[transcode]
# Make sure the default transcoding is disabled
suffix=

[transcode_1080p]
filter=scale=1920:1080
# 4 Mb/s
video_bitrate=4000000
# Any other transcoding parameter not specified here falls back to the [transcode] section (see 3.1).

[transcode_720p]
filter=scale=1280:720
# 1 Mb/s
video_bitrate=1000000
# Any other transcoding parameter not specified here falls back to the [transcode] section (see 3.1).
```
If the original stream id is `test`, then playing `test_1080p` causes zlm to automatically apply the `[transcode_1080p]` parameters and produce the `test_1080p` transcoded stream. `[transcode_720p]` works the same way. When nobody is watching a transcoded stream, transcoding is automatically shut down. To keep transcoding running even without viewers, add `const_transcode=1080p,720p` under `[transcode]`.

## 3.3 HTTP-API-Driven Transcoding

zlmediakit also exposes transcoding via HTTP API. This mode is more powerful and more flexible, and supports transcoding a single source stream into multiple target streams (e.g., different resolutions).

- Endpoint: `/index/api/setupTranscode`

- Description: This API accepts every protocol-conversion parameter. Unspecified protocol-conversion parameters fall back to the same-named entries under the `[protocol]` section of the config file. Every transcoding parameter is accepted; unspecified transcoding parameters fall back to the same-named entries under the `[transcode]` section.

- Request parameters:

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

- Response:

   ```json
   {
      "code" : 0,
      "msg" : "success"
   }
   ```

## 3.4 Fetching Transcoding Info via HTTP API

- Endpoint: `/index/api/getMediaInfo`
- Response: see the `transcode` field

```json
{
  "aliveSecond": 88,
  "app": "live",
  "bytesSpeed": 330246,
  "code": 0,
  "createStamp": 1691902256,
  "isRecordingHLS": true,
  "isRecordingMP4": false,
  "originSock": {
    "identifier": "2-51",
    "local_ip": "192.168.31.101",
    "local_port": 8000,
    "peer_ip": "192.168.31.101",
    "peer_port": 61801
  },
  "originType": 8,
  "originTypeStr": "rtc_push",
  "originUrl": "rtc://127.0.0.1/live/test?app=live&stream=test&type=push&session=1-50",
  "readerCount": 0,
  "schema": "rtsp",
  "stream": "test",
  "totalReaderCount": 0,
  "tracks": [
    {
      "codec_id": 0,
      "codec_id_name": "H264",
      "codec_type": 0,
      "fps": 30.0,
      "frames": 2648,
      "gop_interval_ms": 2012,
      "gop_size": 60,
      "height": 556,
      "key_frames": 51,
      "loss": 0.0,
      "ready": true,
      "width": 990
    },
    {
      "channels": 1,
      "codec_id": 4,
      "codec_id_name": "PCMU",
      "codec_type": 1,
      "frames": 4434,
      "loss": 0.0,
      "ready": true,
      "sample_bit": 16,
      "sample_rate": 8000
    }
  ],
  "transcode": [
    {
      "name": "codec",
      // Transcoding name
      "setting": {
        // Transcoding configuration
        "adecoder_threads": 1,
        // Audio decoder thread count
        "aencoder_threads": 1,
        // Audio encoder thread count
        "hw_decoder": true,
        // Hardware decoder enabled
        "hw_encoder": true,
        // Hardware encoder enabled
        "target_acodec": "mpeg4-generic",
        // Target audio codec
        "target_vcodec": "H265",
        // Target video codec
        "vdecoder_threads": 4,
        // Video decoder thread count
        "vencoder_threads": 8,
        // Video encoder thread count
        "force": false,
        // Whether transcoding is forced
        "filter": "",
        // Filter parameters
        "decoder_list": [
          "h264_cuvid",
          "h264_qsv"
        ],
        // Decoder list
        "encoder_list": [
          "hevc_nvenc",
          "hevc_qsv"
        ]
        // Encoder list
      },
      "adec": "pcm_mulaw",
      // Audio decoder name
      "aenc": "aac",
      // Audio encoder name
      "aenc_ctx": {
        // Audio AVCodecContext info
        "bit_rate": 32000,
        // Bitrate
        "channels": 1,
        // Channel count
        "frame_number": 4055,
        // Encoded frame count
        "frame_size": 1024,
        // Samples per frame
        "sample_fmt": "fltp",
        // Audio encoder input format
        "sample_rate": 48000
        // Encoder sample rate
      },
      "vdec": "h264",
      // Video decoder name
      "venc": "hevc_videotoolbox",
      // Video encoder name
      "venc_ctx": {
        // Video AVCodecContext info
        "bit_rate": 1000000,
        // Bitrate
        "fps": 20,
        // Frame rate
        "frame_number": 2595,
        // Encoded frame count
        "gop": 60,
        // GOP size
        "has_b_frames": 0,
        // Whether B-frames are encoded
        "height": 556,
        // Video height
        "pix_fmt": "nv12",
        // Encoder input pixel format
        "width": 990
        // Video width
      }
    }
  ],
  "vhost": "__defaultVhost__"
}
```
