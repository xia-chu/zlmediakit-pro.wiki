简体中文 | [English](https://github.com/xia-chu/zlmediakit-pro/wiki/Linux-tensorRT12.9-Inference-Tutorial_en)

# 一、准备工作
- 安装docker、NVIDIA驱动，这个不展开，用户自己解决。
- 安装NVIDIA Container Toolkit：
```bash
# 添加 NVIDIA 官方仓库
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit.gpg

curl -fsSL https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit.gpg] https://#g' \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update
sudo apt install -y nvidia-container-toolkit

# 配置 Docker
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```
- 拉取基础镜像：
```bash
docker pull zlmediakit/cuda_dev:12.9
```

- 创建docker实例并进入：
```bash
docker run -it --env NVIDIA_VISIBLE_DEVICES=all --env NVIDIA_DRIVER_CAPABILITIES=all \
    --runtime=nvidia --user=root --cap-add=SYS_PTRACE --security-opt seccomp=unconfined \
    --net=host --name=trt129 -w /root -v /root:/root zlmediakit/cuda_dev:12.9 bash
```

# 二、docker内安装依赖
```bash
# 删除docker中无效的源
rm -f /etc/apt/sources.list.d/nv-tensorrt-local-ubuntu2404-10.11.0-cuda-12.9.list
apt update && apt install -y libeigen3-dev libssl-dev python3.12 python3.12-venv libpython3.12-dev python3-pip fonts-noto-cjk
python3.12 -m venv ~/venv
source ~/venv/bin/activate
python3.12 -m pip install psutil uvloop fastapi
```

# 三、下载zlm-pro trt129包

- 点击[下载链接](https://github.com/xia-chu/zlmediakit-pro/issues/3), 找到`Linux trt129`字样的包，并下载(注意必须先登录github)：
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/a76aa58a-f112-469e-bced-7af231473303" />


- 上传至服务器并在docker内解压:
```bash
# 替换为真实的包名
unzip Linux_trt129_feature_all_xxxx.zip
tar -xvzf release.tar.gz
# 解压后的文件
cd Release
ls -hl ./
```
# 四、转换模型
```bash
./onnx2plan  ./models/yolov8s.onnx ./models/yolov8s.plan 640 640
```

# 五、修改配置文件
- 打开配置文件
```bash
vi ./conf/ai/config_trt.ini
```
- 修改配置文件
```ini
[transcode]
audio_bitrate=32000
audio_channel=1
# 音频不转码
audio_codec=copy
audio_samplerate=8000
const_transcode=
decoder_h264=h264_cuvid,h264_qsv,h264_videotoolbox,h264_nvmpi,h264_bm,libopenh264
decoder_h265=hevc_cuvid,hevc_qsv,hevc_videotoolbox,hevc_nvmpi,hevc_bm
decoder_threads=4
# 一直转码和ai推理(哪怕无人观看)
demand=1
enable_ffmpeg_log=0
encoder_h264=h264_nvenc,h264_qsv,h264_videotoolbox,h264_nvmpi,h264_bm,libx264,libopenh264
encoder_h265=hevc_nvenc,hevc_qsv,hevc_videotoolbox,hevc_nvmpi,hevc_bm,libx265
encoder_threads=4
filter=
filter_threads=4
force=0
hw_decoder=1
hw_encoder=1
# 全cuda硬件转码，不经过内存处理
hwaccel=cuda
max_channel=256
modify_audio_stamp=1
percent=100
# 开启转码，转码流id不加后缀
suffix=null
video_bitrate=4000000
video_codec=H264
video_decoder_opt=
# 不格外设置编码器参数
video_encoder_opt=

# 异步编解码最大缓存帧数，减小用于降低延时
max_task_size=30

# 绘制目标框
paint=1
# 绘制目标labels
paint_txt=1

# 中文字体文件
font=/usr/share/fonts/opentype/noto/NotoSerifCJK-Regular.ttc
# 指定目标labels说明文件
yaml=./coco.yaml
# 置信度阈值
confThresh=0.25
# nms阈值
nmsThresh=0.45
# 模型文件
model=./models/yolov8s.plan
# 请固定为yolov8_trt
plugin=yolov8_trt
# 动态加载插件路径，这里无用
pluginDir=./plugin

# 启动目标跟踪
enable_track=1

# 非obb模型
enable_obb=0

# 插件运行共享线程池,0时采用和cpu线程数一致
plugin_threads=0
# 并发插件实例数，提高该值可提高处理fps
plugin_instances=1
# 该任务是否采用抢占实时模式，该模式会提高任务优先级
plugin_realtime=0

# 抽帧间隔，默认全部都过检
interval_ms=0

# python插件名
python_plugin=py_plugin
# python插件预热白名单
python_plugins=py_plugin
```

# 六、测试体验
- 启动进程
```bash
./MediaServer -c conf/ai/config_trt.ini
```

- webrtc推流拉流播放体验







 

