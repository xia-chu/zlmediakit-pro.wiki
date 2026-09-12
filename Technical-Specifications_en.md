[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/%E6%8A%80%E6%9C%AF%E8%A7%84%E6%A0%BC%E4%B9%A6) | English

# ZLMediaKit-Pro Technical Specifications

**Version**: v2026.3  
**Date**: March 16, 2026  
**Classification**: Public

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [S3 Cloud Storage & Transcoding](#2-s3-cloud-storage--transcoding)
3. [Streaming Protocol Capabilities](#3-streaming-protocol-capabilities)
4. [AI Inference](#4-ai-inference)
5. [WebRTC Cluster & Voice Chat Room](#5-webrtc-cluster--voice-chat-room)
6. [Industry Protocol Support](#6-industry-protocol-support)
7. [Platforms & Deployment](#7-platforms--deployment)
8. [Performance Metrics](#8-performance-metrics)
9. [Licensing & Delivery](#9-licensing--delivery)

---

## 1. Product Overview

ZLMediaKit-Pro is the **closed-source professional edition** built on the latest source of the open-source [ZLMediaKit](https://github.com/ZLMediaKit/ZLMediaKit) project (⭐ 16.7k). The open-source edition is written in C++11 and is an industry-leading high-performance, carrier-grade streaming media framework, supporting the full protocol stack including RTSP/RTMP/HLS/WebRTC/SRT/GB28181.

The professional edition is fully compatible with every open-source capability, and adds the following differentiating features:

| Capability | Core Feature |
|-------|---------|
| **S3 Cloud Storage** | Fully in-memory stream read/write, zero disk I/O; cloud-native recording, on-demand playback, snapshots, and file browsing |
| **Audio/Video Transcoding** | Adaptive software/hardware, full-GPU pipeline, on-demand/transparent transcoding, multi-GPU load balancing |
| **AI Inference** | Multi-platform (TensorRT/ONNX/Sophon/Ascend), full YOLO family, C++/Python hybrid programming |
| **WebRTC Cluster** | RTC traffic proxying, Kubernetes-friendly deployment |
| **MCU Voice Chat Room** | 100-party speakers, 1000+ listeners, noise suppression, optimized mixing |
| **JT1078 / IPTV** | Full support for the JT1078 standard, TS passthrough, multicast origin pull |

On trial or license expiry, the software automatically falls back to the open-source edition with identical features and usage — **zero risk**.

---

## 2. S3 Cloud Storage & Transcoding

### 2.1 S3 Cloud Storage (Highlight)

The S3 cloud-storage module is one of ZLMediaKit-Pro's core differentiators, designed to fundamentally solve the problem of **disk I/O becoming a system bottleneck** in large-scale video surveillance / live-streaming scenarios.

#### 2.1.1 Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     ZLMediaKit-Pro                           │
│  ┌──────────┐   ┌──────────────┐   ┌──────────────────────┐  │
│  │ Recording│──▶│ In-Memory    │──▶│ S3/MinIO Cloud Write │  │
│  │ MP4/HLS  │   │ Stream Buffer│   │ (Async Batch Upload) │  │
│  │          │   │ (Zero Disk IO)│  │                      │  │
│  └──────────┘   └──────────────┘   └──────────────────────┘  │
│                                                              │
│  ┌──────────┐   ┌──────────────┐   ┌──────────────────────┐  │
│  │ VOD      │◀──│ Cache Read   │◀──│ S3/MinIO Cloud Read  │  │
│  │ Request  │   │ Layer        │   │ (On-Demand Load)     │  │
│  │ HTTP/RTSP│   │ (Memory)     │   │                      │  │
│  └──────────┘   └──────────────┘   └──────────────────────┘  │
│                                                              │
│  ┌──────────────────────────────────────────────────────────┐│
│  │ HTTP File Service ── Cloud Dir Browsing / Download / Snap││
│  └──────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │  AWS S3 / MinIO   │
                    │  Object Storage   │
                    └───────────────────┘
```

#### 2.1.2 Functional Specifications

| Feature | Specification |
|-------|---------|
| **In-Memory Stream Write** | MP4/HLS recording data is written directly to S3/MinIO through an in-memory stream — never touching disk, achieving **zero disk I/O** |
| **MP4 Cloud Recording** | Supports MP4 recording to cloud storage; both fMP4 and legacy MP4 formats |
| **HLS Cloud Recording** | Supports writing HLS segments (TS/fMP4) directly to cloud storage |
| **Cloud VOD** | Loads MP4 files from S3 cloud storage and plays them back as RTSP/RTMP/HTTP-FLV/WebRTC, with seek support |
| **HTTP File Service** | Downloads and serves cloud-storage files directly via ZLMediaKit's built-in HTTP service — no extra gateway required |
| **Directory Browsing** | Enumerates cloud-storage files and auto-generates an HTTP menu web page; experience matches a local file server |
| **Cloud Snapshots** | Snapshots are written directly to cloud storage; snapshots can be loaded from cloud storage and returned to clients |
| **Cache Optimization** | Uses an in-memory cache to optimize cloud read/write performance and reduce request QPS against the S3 service |
| **API Compatibility** | `deleteRecordDirectory`, `deleteSnapDirectory`, `getMP4RecordFile`, `getSnap` and other HTTP APIs fully support cloud storage |
| **Folder Management** | Supports deleting S3 cloud-storage folders and batch file operations |
| **Compatibility** | Compatible with AWS S3, MinIO, Alibaba Cloud OSS (S3-compatible mode), Tencent Cloud COS, and other S3-protocol storage |

#### 2.1.3 Configuration Example

```ini
[awss3]
# S3 access key
key=YOUR_ACCESS_KEY
# S3 secret key
secret=YOUR_SECRET_KEY
# S3 region
region=us-east-1
# S3 endpoint URL (self-hosted MinIO uses a custom address)
url=https://s3.amazonaws.com
```

#### 2.1.4 Application Scenarios

| Scenario | Traditional Pain Points | S3 Cloud-Storage Solution |
|-----|------------|-------------|
| **Large-Scale Video Surveillance Recording** | Local disk I/O bottleneck; high RAID cost | In-memory stream writes directly to S3 — no I/O bottleneck, elastic storage scaling |
| **Recording Playback / VOD** | High NFS/NAS latency; limited bandwidth | Cloud storage read close to the client; CDN acceleration |
| **Multi-Node Recording Aggregation** | Disks scattered across nodes; hard to search | Unified object storage; globally searchable |
| **AI Event Snapshot Archiving** | Snapshot lands on disk first, then uploaded — long pipeline | Snapshot written to cloud storage directly via in-memory stream; millisecond-level archiving |
| **Disaster Recovery & Compliance** | Single-point-of-failure risk on local disks | S3 multi-replica / cross-region replication; 99.999999999% durability |

---

### 2.2 Audio/Video Transcoding

#### 2.2.1 Transcoding Capability Matrix

| Feature | Specification |
|-----|------|
| **Supported Codecs** | H.264, H.265, VP8, VP9, AV1, OPUS, G.711, AAC, G.722, G.722.1/C, MP3, SVAC, etc. — any-to-any |
| **Transcoding Modes** | Static transcoding via config file / dynamic add-remove via HTTP API |
| **Hardware Acceleration** | NVIDIA CUDA (nvenc/cuvid), Intel QSV, AMD AMF, Apple VideoToolbox, Huawei Ascend, Sophgo (Sophon) |
| **Full-GPU Pipeline** | Decode → filter → encode runs entirely in VRAM, with no VRAM/RAM copy overhead |
| **On-Demand Transcoding** | Starts only when viewers are present; automatically pauses when idle, saving resources |
| **Transparent Transcoding** | Transcoded stream shares the same ID as the original; business layer is unaware; zero code changes |
| **Overload Protection** | Automatically lowers frame rate under heavy load, without introducing visual artifacts (glitches) |
| **Filters / OSD** | Supports AVFilter chains, OSD text overlays, and logo watermarks |
| **Multi-GPU Load Balancing** | Multiple GPUs in parallel with automatic task distribution |
| **Private Decoders** | Supports G.722.1/C and SVAC private codecs (via secondary development on FFmpeg) |

#### 2.2.2 Transcoding Parameter Configuration

```ini
[transcode]
# Transcoding suffix; "null" enables transparent transcoding
suffix=null
# Target video codec
video_codec=H264
# Video bitrate (bps)
video_bitrate=4000000
# Target audio codec
audio_codec=mpeg4-generic
# Audio bitrate
audio_bitrate=32000
# Audio sample rate
audio_samplerate=8000
# On-demand transcoding
demand=1
# Hardware encoder
hw_encoder=1
# Hardware decoder
hw_decoder=1
# Full-hardware transcoding (cuda/qsv/videotoolbox/ascend)
hwaccel=cuda
# Maximum channels per GPU
max_channel=256
```

#### 2.2.3 Combined S3 + Transcoding Capability

S3 cloud storage and the transcoding module work together to form a complete **cloud record → transcode → VOD** closed loop:

```
Publisher ──▶ Transcode (H.265 → H.264) ──▶ MP4 Recording ──▶ S3 In-Memory Write ──▶ Cloud Storage
                                                                                              │
Client   ◀── RTSP/RTMP/WebRTC VOD ◀── MP4 Load ◀── S3 In-Memory Read ◀──────────────────────┘
```

- **Transcoded Recording to S3**: When the publisher is H.265, transcoding to H.264 followed by an in-memory stream write to S3 requires no disk landing.
- **`enable_transcode_mp4`**: MP4 recording of the transcoded stream can be enabled independently of the original stream's recording.
- **Cloud Snapshots**: Frames with OSD overlays added by transcoding can be snapshotted directly into cloud storage.

---

## 3. Streaming Protocol Capabilities

The following are the complete streaming protocol capabilities of the ZLMediaKit open-source edition, fully inherited by the professional edition:

### 3.1 Protocol Matrix

| Protocol | Publish | Pull / Playback | Protocol Conversion | Codec Support |
|------|:----:|:--------:|:-----:|---------|
| **RTSP/RTSPS** | ✅ UDP/TCP | ✅ Proxy/Playback | ✅ | H.264/H.265/AAC/G.711/OPUS/MJPEG/MP3/VP8/VP9/AV1/MP2 |
| **RTMP/RTMPS** | ✅ | ✅ Proxy/Playback | ✅ | H.264/H.265/AAC/G.711/OPUS/MP3, enhanced-rtmp |
| **HTTP-FLV** | — | ✅ | ✅ | Same as RTMP |
| **WebSocket-FLV** | — | ✅ | ✅ | Same as RTMP |
| **HLS (TS/fMP4)** | — | ✅ Pull proxy | ✅ | H.264/H.265/AAC/G.711/OPUS/MP3/VP8/VP9/AV1/MP2 |
| **HTTP-TS** | — | ✅ | ✅ | Same as HLS |
| **WebSocket-TS** | — | ✅ | ✅ | Same as HLS |
| **HTTP-fMP4** | — | ✅ | ✅ | H.264/H.265/AAC/G.711/OPUS/MJPEG/MP3/VP8/VP9/AV1/MP2 |
| **WebSocket-fMP4** | — | ✅ | ✅ | Same as fMP4 |
| **WebRTC** | ✅ WHIP | ✅ WHEP | ✅ | Same as RTSP; Simulcast/NACK/TWCC/DataChannel |
| **SRT** | ✅ | ✅ | ✅ | TS packaging |
| **GB28181 (RTP)** | ✅ PS/TS/ES | ✅ Active pull | ✅ | H.264/H.265/AAC/G.711/OPUS/MP3/VP8/VP9/AV1 |
| **MP4 Recording/VOD** | ✅ Recording | ✅ VOD (seek) | — | Same as fMP4 |

### 3.2 Core Technical Metrics

| Metric | Value |
|-----|------|
| Concurrent players per host | **100,000+** |
| I/O bandwidth | **100 Gbps**-class |
| Time to first frame | **Instant playback (zero-delay startup)**; as low as 100 ms |
| End-to-end latency | **Under 500 ms** |
| Language | C++11, zero raw pointers |
| Network model | Multiplexing / multi-threaded / asynchronous non-blocking I/O |
| IPv6 | Full support |
| Multi-track | Multiple audio/video tracks per stream |
| Grace period for publisher reconnection | Playback remains unaware when the publisher reconnects within the timeout after an abnormal disconnect |

### 3.3 Cluster & High Availability

| Feature | Description |
|-----|------|
| **Origin-Pull Cluster** | Supports RTSP/RTMP/HLS/HTTP-TS origin pull; multi-tier edge/origin deployment |
| **On-Demand Stream Pulling** | Automatically shuts down when idle; automatically origin-pulls when a viewer arrives |
| **On-Demand Protocol Conversion** | Generates HLS/RTSP/RTMP/TS/fMP4 on demand, saving CPU |
| **Play-Before-Publish** | Players may connect and wait; video appears immediately once the publisher arrives |
| **WebRTC Cluster** | RTC traffic proxying with Kubernetes pod-affinity support |

### 3.4 APIs & Integration

| Type | Description |
|-----|------|
| **RESTful API** | Complete HTTP API covering publish/pull management, recording control, snapshots, stream info queries, etc. |
| **WebHook** | Callbacks for publish/playback authentication, stream registration/unregistration, recording completion, no-viewer events, etc. |
| **C API/SDK** | Complete standard C API — usable as an embeddable SDK or callable from other languages |
| **Multi-Language SDKs** | Community-provided Java / C# / Golang / Python SDKs |
| **Cookie Authentication** | Cookie-based login authentication, avoiding the security pitfall of hard-coded `secret` |
| **Python Hybrid Programming** | Python can implement HTTP API endpoints and handle hook event callbacks |

---

## 4. AI Inference

### 4.1 Inference Platform Support

| Platform | Acceleration | Deployment |
|------|---------|---------|
| **TensorRT** | Full-CUDA GPU acceleration (encode/decode + inference + post-processing all in VRAM) | Linux x86_64 + NVIDIA GPU |
| **ONNXRuntime** | CPU / CUDA GPU / CoreML | Linux / Windows / macOS |
| **Sophgo (Sophon)** | BM1684/BM1684X NPU | Linux x86_64 / ARM |
| **Huawei Ascend** | CANN NPU acceleration | Linux x86_64 / ARM |

### 4.2 AI Feature Matrix

| Feature | Description |
|-----|------|
| YOLO Object Detection | Supports YOLOv8 detect / OBB / Pose models; person, vehicle, and other object recognition |
| Object Tracking | Multi-object tracking (MOT) with unique Track IDs |
| Polygon Arming Zones | Detection within arbitrary polygon regions; targets outside the region are automatically filtered |
| OCR Text Recognition | Recognizes text in the video frame |
| YOLOv8-Pose | Pose estimation; extracts and renders the 17 COCO keypoints |
| C++/Python Hybrid Development | Python plugins call C++ APIs to operate media streams and draw on frames |
| Multi-GPU Load Balancing | Multi-GPU parallel inference with automatic task distribution |
| Multi-Instance Concurrency | Multi-thread, multi-instance parallel inference; real-time inference achievable even on CPU |
| Resource Circuit Breaking | Resource inspection, rate limiting, circuit breaking, exception protection & reporting |
| Event Push | Snapshots, retrospective recording, MQTT push with protobuf serialization |

---

## 5. WebRTC Cluster & Voice Chat Room

### 5.1 WebRTC Cluster

| Feature | Description |
|-----|------|
| RTC Traffic Proxying | Resolves the Kubernetes issue where HTTP signaling and RTC traffic fail to reach the same pod |
| Single-Port Multi-Thread | Unique in the open-source world; supports client network-connection migration |
| WebRTC over TCP | Automatic fallback to TCP transport when UDP is blocked |
| WHIP/WHEP | Standard protocol support |
| ICE/STUN/TURN | Built-in TURN service; NAT traversal support |

### 5.2 MCU Voice Chat Room

| Feature | Specification |
|-----|------|
| Concurrent speakers | **100** real-time speakers |
| Concurrent listeners | **1000+** listeners (via live stream) |
| Noise suppression | Background noise suppression before mixing |
| Smart mixing | Silent users are excluded from the mix, saving compute |
| Intercom transcoding | Automatic transcoding of intercom audio |

---

## 6. Industry Protocol Support

### 6.1 JT1078 (Chinese National Standard)

| Feature | Description |
|-----|------|
| Publishing Ingest | Accepts JT1078 publishing; automatically converts to other protocols |
| Adaptive SEQ | Adapts to both shared-seq and separate-seq modes for audio/video |
| Cascading & Intercom | Supports JT1078 cascading and two-way intercom |
| GB28181 Compatibility | APIs, ports, and usage remain consistent with GB28181 |
| Codecs | H.264/H.265/G.711/AAC/MP3/G.721/G.722/G.723/G.729/G.726/ADPCM |

### 6.2 IPTV

| Feature | Description |
|-----|------|
| Multicast Origin Pull | RTP multicast / UDP multicast origin pull with protocol conversion |
| TS Passthrough | Skips demuxing and converts directly to RTSP-TS/HLS/HTTP-TS/SRT |
| Demux + Protocol Conversion | Demuxes TS into ES streams and converts to RTSP/RTMP/FLV/WebRTC — all protocols |
| Publishing Ingest | Accepts RTSP-TS/SRT/RTP-TS publishing |

---

## 7. Platforms & Deployment

### 7.1 Operating System Support

| Platform | Architecture | Build Environment | Notes |
|------|------|---------|------|
| **Linux x86_64** | x86_64 | CentOS 7+ | Main build; most complete feature set |
| **Linux ARM** | aarch64 | Kylin V10 SP1 | Domestic Xinchuang support |
| **Windows** | x86_64 | MSVC | Supports CUDA/QSV/AMF |
| **macOS** | x86_64 / ARM64 | Xcode | Supports VideoToolbox / CoreML |
| **Docker** | x86_64 / ARM64 | Ubuntu | `docker pull zlmediakit/zlmediakit-pro:feature_all` |

### 7.2 Binary Distribution Types

| Build | AI Inference | Dependencies | Use Case |
|------|:------:|------|---------|
| **Standard** | ❌ | No extra dependencies | Pure streaming + transcoding + S3 |
| **ONNX** | ✅ CPU/GPU | Python 3.11+ / Miniconda | General AI inference |
| **TRT 11.8** | ✅ Full CUDA | Python 3.9 + CUDA | Older NVIDIA GPUs |
| **TRT 12.9** | ✅ Full CUDA | Python 3.12 + CUDA | Newer NVIDIA GPUs (RTX 50-series) |
| **macOS ONNX** | ✅ CoreML | Python 3.14 + brew | AI inference on Apple silicon |

### 7.3 Hardware Codec Support

| Platform | Codec |
|------|---------|
| **NVIDIA** | nvenc / cuvid (CUDA) |
| **Intel** | QSV (Quick Sync Video) |
| **AMD** | AMF |
| **Apple** | VideoToolbox |
| **Huawei** | Ascend |
| **Sophgo** | BM1684/BM1684X |
| **Software** | libx264 / libx265 / libopenh264 / libvpx / libaom / libopus, etc. |

---

## 8. Performance Metrics

| Metric | Value | Notes |
|-----|------|-----|
| Concurrent playback per host | 100,000+ | Multiplexing / async I/O |
| I/O bandwidth | 100 Gbps-class | Depends on NIC and system tuning |
| Time to first frame | < 100 ms (best case) | Instant playback via GOP cache |
| End-to-end latency | < 500 ms | WebRTC/RTMP |
| S3 write | Zero disk I/O | In-memory stream direct write |
| Transcoding latency | 1 frame | Full-GPU pipeline |
| AI inference FPS | Real-time (30 fps+) | TensorRT + multi-instance concurrency |
| Voice chat room | 100 speakers / 1000+ listeners | MCU mixing |

---

## 9. Licensing & Delivery

### 9.1 Licensing Model

| Item | Description |
|-----|------|
| **Trial** | 15-day full-feature trial per machine; non-Docker environment; automatic online activation |
| **Formal license** | Requires purchasing an activation key; supports online/offline activation |
| **Expiry fallback** | Automatically falls back to the open-source edition on license expiry — zero business-interruption risk |
| **Delivery form** | Binary distribution packages (source code not provided by default) |

### 9.2 Activation Methods

| Method | Flow |
|-----|------|
| **Online activation** | Startup argument `--key xxxxxxx`, or configure `api.key` |
| **Offline activation** | Startup argument `--req` generates a request file → upload to the [license site](https://licence.zlmediakit.com/) → download the `licence.txt` certificate |
| **Docker trial** | Contact the author to enable separately |

### 9.3 Contact

| Method | Info |
|-----|------|
| **WeChat** | xiachuziyue |
| **Email** | 1213642868@qq.com |
| **Pricing** | See the [License Pricing Table](https://github.com/xia-chu/zlmediakit-pro/wiki/License-Pricing-Table_en) |
| **Technical Documentation** | [Wiki](https://github.com/xia-chu/zlmediakit-pro/wiki/Home_en) |

---

*This document is based on the March 2026 release of ZLMediaKit-Pro. Actual features may vary by distribution.*
