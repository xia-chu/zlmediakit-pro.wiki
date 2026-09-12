[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/webrtc-k8s%E9%9B%86%E7%BE%A4%E6%B5%81%E9%87%8F%E4%BB%A3%E7%90%86) | English

## Features
- Supports RTC traffic proxying, resolving the Kubernetes deployment issue where HTTP signaling and RTC traffic fail to land on the same zlmediakit WebRTC pod instance.


## Pain Points of Open-Source zlmediakit in Kubernetes
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/25f42d2a-fb73-43c2-a09a-5b3ebbb1e9a1" />

The same problem occurs during WebRTC playback. This is a pain point of two-phase protocols; single-channel protocols such as rtmp/rtsp/http-flv are unaffected.

## zlmediakit-pro Solution
zlmediakit-pro supports inter-pod traffic proxying. When traffic is not destined for the current instance, it is forwarded to the correct instance:
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/41030fb9-6303-4768-a6aa-4f035390972d" />

<img width="500" height="60" alt="image" src="https://github.com/user-attachments/assets/89aa88a3-30d1-419d-8bc5-f78957edf056" />


## Configuration
```ini
[rtc_proxy]
# Whether proxied traffic is forced to use TCP mode (some Kubernetes internal networks also drop packets).
# By default, the proxied traffic uses the same UDP/TCP mode as the client.
force_tcp=0
```
