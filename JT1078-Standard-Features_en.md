[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/%E9%83%A8%E6%A0%87JT1078%E5%8A%9F%E8%83%BD) | English

## Features
- 1. Accepts JT1078 publishing and converts it to other protocols; adapts to both shared-seq and separate-seq modes for audio/video.
- 2. Supports JT1078 cascading and JT1078 intercom.
- 3. JT1078 APIs, ports and usage remain compatible with GB28181.
- 4. Supports h264/h265/g711/aac/mp3/g721/g722/g723/g729/g726/adpcm codecs.
- 5. Compatible with both the 2013 and 2019 revisions (distinguished by 6-byte vs 10-byte phone numbers).

## JT1078 Ingest Port
The JT1078 ingest port is exactly the same as the GB28181 port; zlmediakit-pro auto-detects the protocol from packet characteristics.

- Single-port mode:
The default port is 10000; both TCP and UDP are supported for ingest. Users can change it via the config file entry `rtp_proxy.port`.
Because the JT1078 protocol has a fixed stream-id format, single-port mode is the recommended way to receive JT1078 streams.

- Multi-port mode:
Ports created via `openRtpServer` also accept JT1078 ingest, but multi-port mode is not recommended.


## JT1078 Stream ID Format
The JT1078 stream app is fixed to `rtp`, and the stream id is `phone_number + "_" + channel_id`:

<img width="600" height="100" alt="image" src="https://github.com/user-attachments/assets/2f2f35a8-6598-4b69-9038-e47061a549e4" />

## Other Protocols to JT1078
The `startSendRtp` family of APIs supports converting streams of other protocols into JT1078 for egress. The usage is essentially the same as for GB28181, except that the SSRC **must** follow the JT1078 stream-id format (`phone_number + "_" + channel_id`):
<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/c773d36f-c328-43f5-a5e4-c8bc58f0e282" />

### Sending JT1078 over HTTP Chunked (startSendRtpChunked)
The `startSendRtpChunked` API actively replies the JT1078 stream to the requester as an HTTP chunked response, so `dst_url`/`dst_port` are not required. Its parameters are basically the same as `startSendRtp`:

- Required: `vhost`, `app`, `stream`, `ssrc` (JT1078 stream-id format, e.g. `12345678901_1`).
- Optional: `type` (0: ES, 1: PS, 2: TS, default 1), `pt` (default 96), `only_audio`, `ssrc_multi_send`, `from_mp4`.
- The response uses `Transfer-Encoding: chunked`, and each chunk payload is one complete JT1078 packet. Sending stops automatically when the client disconnects, or can be stopped via `stopSendRtp`.
- Example: `http://127.0.0.1/index/api/startSendRtpChunked?secret=xxx&vhost=__defaultVhost__&app=live&stream=test&ssrc=12345678901_1`

## JT1078 Voice Intercom
Please refer to [Voice Intercom](https://github.com/xia-chu/zlmediakit-pro/wiki/JT1078-GB28181-Voice-Intercom_en).

## JT1078 Configuration
```ini
[1078]
# Whether to prepend a 4-byte audio prefix when the startSendRtp API packages other protocols into a JT1078 stream (some devices require this)
add_audio_prefix=0
# Whether to strictly validate the payload-length field when receiving JT1078 streams
check_payload_len=1
# Whether to generate timestamps for g711/adpcm streams based on data volume
modify_audio_stamp=0
# Whether to package JT1078 intercom audio according to the 2019 revision (10-byte BCD phone number)
version_2019=0

[rtp_proxy]
# Packet duration in milliseconds for g711 RTP when sending JT1078 intercom audio (40 ms / 320 bytes recommended)
rtp_g711_dur_ms=40
```
