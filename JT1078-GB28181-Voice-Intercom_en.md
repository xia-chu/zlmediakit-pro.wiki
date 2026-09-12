[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/JT1078%E4%B8%8E%E5%9B%BD%E6%A0%87%E8%AF%AD%E9%9F%B3%E5%AF%B9%E8%AE%B2) | English

# Introduction
zlm has simplified the voice-intercom flow for both GB28181 and JT1078: the intercom integration flow is reduced from 4 steps to 2, significantly lowering the barrier for developers.

# Original Complex Flow
1. First push an audio stream (via WebRTC or any other means) to zlmediakit-pro. The push app **must** be `rtp`; the stream id is up to you. Ensure the intercom stream is registered — assume its stream id is A.

2. Send signaling via JT808 or GB28181 SIP to make the device start pushing its intercom stream to zlmediakit-pro. Ensure the device stream is registered — assume its stream id is B.

3. Call the `startSendRtpTalk` API to send the intercom stream to the device. Note the parameters:
- `app`: must be forced to `rtp`.
- `stream`: intercom stream A.
- `recv_stream_id`: stream B pushed by the GB28181 or JT1078 device.
- `ssrc`: for GB28181 this is a plain decimal number; for JT1078 the format is `phone_number + "_" + channel_id`. It is recommended to match the `recv_stream_id` parameter.

4. Play stream B pushed by the device.


# New Simplified Flow (Strongly Recommended!)
Overview: The new voice-intercom flow supports playing the device's audio/video stream and pushing the intercom stream simultaneously over a single WebRTC connection instance, and also supports specifying push RTP parameters and transcoding parameters.

- 1. Use signaling to instruct the device to start pushing its voice-intercom stream to zlm.
- 2. Use zlm's built-in WebRTC web page (open `https://ip:port/webrtc/`) to conduct two-way voice intercom with the device:
<img width="1000" alt="04e12fd0220ea22529b6eab74f2ae7ff" src="https://github.com/user-attachments/assets/94da148d-1c74-4815-b595-a41ae04e194a" />

Parameter reference:
| Parameter | Type | Required | Description |
|--|--|--|--|
| `app` | string | Y | Push app of the device, must be forced to `rtp` |
| `stream` | string | Y | Push stream id of the device. If transcoding is enabled, append the transcoding suffix |
| `type` | string | Y | WebRTC plugin name; must be forced to `talk` for intercom |
| `data_type` | int | N | Intercom RTP stream type. 0: ES, 1: PS, 2: TS. This parameter is meaningless for JT1078 intercom |
| `pt` | int | N | Intercom RTP stream payload type. PCMU = 0, PCMA = 8, ≥96 = dynamic type. This parameter is meaningless for JT1078 intercom |
| `ssrc` | string | Y | Intercom RTP stream SSRC (decimal). For JT1078 it must be `phone_number + "_" + channel_id` (the presence of an underscore identifies JT1078 intercom) |
| `audio_codec` | string | Y | Whether the intercom stream must be transcoded before being sent to the device. Supports `copy`, `PCMA`, `PCMU`, `opus`, `mpeg4-generic`, `mp3`, `G722.1`, `L16`, etc. Set to `copy` to skip transcoding |
| `audio_samplerate` | int | N | Target sample rate for intercom-stream transcoding |
| `audio_channel` | int | N | Target channel count for intercom-stream transcoding |
| `audio_bitrate` | int | N | Target bitrate for intercom-stream transcoding |

# Transcoding Support
- 1. Supports playing the transcoded device stream. Whether the device stream is transcoded is controlled by the `[transcode]` section of the config file and by the `setupTranscode` API — see the transcoding chapter of this wiki. The open-source edition does not support this feature.
- 2. Supports transcoding the intercom stream before sending it to the device, via the `audio_codec` and related parameters. The open-source edition supports neither these parameters nor this feature.
