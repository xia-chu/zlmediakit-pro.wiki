简体中文 | [English](https://github.com/xia-chu/zlmediakit-pro/wiki/webrtc-k8s-cluster-traffic-proxy_en)

## 功能介绍
- 支持rtc流量代理，解决k8s部署zlmediakit webrtc服务时，http信令交互与rtc流量打不到同一个pod实例的问题。


## 开源版zlmediakit k8s部署痛点
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/25f42d2a-fb73-43c2-a09a-5b3ebbb1e9a1" />

上述情况在webrtc播放时也同时存在，这是两段式协议的痛点，其他rtmp/rtsp/http-flv等单链路协议不存在该问题。

## zlmediakit-pro解决方案
zlmediakit-pro支持pod间流量互相代理，如果发现流量不是发给本实例，则可以转发流量到其他实例：
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/41030fb9-6303-4768-a6aa-4f035390972d" />

<img width="500" height="60" alt="image" src="https://github.com/user-attachments/assets/89aa88a3-30d1-419d-8bc5-f78957edf056" />


## 相关配置文件
```ini
[rtc_proxy]
# 代理流量是否强制走tcp模式(有些k8s集群内部网络也会丢包)，默认情况下客户端用udp/tcp则代理流量走udp/tcp模式。
force_tcp=0
```