[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/IPTV%E7%9B%B8%E5%85%B3%E5%8A%9F%E8%83%BD) | English

## Features
- 1. Origin pull from rtsp-ts/srt/hls/http-ts/rtp-multicast/udp-multicast with protocol conversion; supports TS passthrough that skips demuxing and converts directly to rtsp-ts/hls/http-ts/srt.
- 2. Accepts rtsp-ts/srt/rtp-ts publishing; supports TS passthrough that skips demuxing and converts directly to rtsp-ts/hls/http-ts/srt.
- 3. The above features also support demuxing TS into ES streams and re-converting to rtsp/rtmp/flv/http-ts/hls/hls-fmp4/mp4/fmp4/webrtc.

## Pull Mode
The `addStreamProxy` API accepts rtsp-ts/srt/hls/http-ts/rtp/udp pull URLs. A new `demux_frame` parameter is added (falls back to the config file when unset), with a value of 0 or 1. When set to 0, the TS stream is not demuxed and is converted directly to rtsp-ts/srt/hls/http-ts.
- RTP pull URL format: `rtp://ip:port/`. The IP may be a multicast address or a local listening IP; the port is the multicast port or the local listening port (determined by the IP type).
- UDP pull URL format: `udp://ip:port/`. The IP may be a multicast address or a local listening IP; the port is the multicast port or the local listening port (determined by the IP type).

## Push Mode
- zlmediakit accepts rtsp-ts/rtp-ts/srt publishing. A new `demux_frame` parameter is added to the config file, with a value of 0 or 1. When set to 0, the TS stream is not demuxed and is converted directly to rtsp-ts/srt/hls/http-ts. Users may also override the default via the `demux_frame` field returned by the `on_publish` hook.
