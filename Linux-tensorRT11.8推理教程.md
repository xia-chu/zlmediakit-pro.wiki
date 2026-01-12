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
docker pull zlmediakit/cuda_dev:11.8
```

- 创建docker实例并进入：
```bash
docker run -it --env NVIDIA_VISIBLE_DEVICES=all --env NVIDIA_DRIVER_CAPABILITIES=all \
    --runtime=nvidia --user=root --cap-add=SYS_PTRACE --security-opt seccomp=unconfined \
    --net=host --name=trt118 -w /root -v /root:/root zlmediakit/cuda_dev:11.8 bash
```

# 二、docker内安装依赖
```bash
apt update && apt install -y libeigen3-dev libssl-dev python3.9 libpython3.9-dev python3-pip python3.9-distutils fonts-noto-cjk
python3.9 -m pip install psutil uvloop fastapi
```

# 三、下载zlm-pro trt118包：

- 点击[下载链接](https://github.com/xia-chu/zlmediakit-pro/issues/3), 找到`Linux trt118`字样的包，并下载(注意必须先登录github)：
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/e96fb48c-4800-493c-bb1a-60f69d1594aa" />

- 上传至服务器并在docker内解压:
```bash
# 替换为真实的包名
unzip Linux_trt118_feature_all_xxxx.zip
tar -xvzf release.tar.gz
# 解压后的文件
ls -hl Release
```

# 四、执行进程
```bash
./MediaServer -c conf/ai/config_trt.ini
```

# 五、配置文件说明
```ini
[transcode]
audio_bitrate=32000
audio_channel=1
audio_codec=copy
audio_samplerate=8000
const_transcode=
decoder_h264=h264_cuvid,h264_qsv,h264_videotoolbox,h264_nvmpi,h264_bm,libopenh264
decoder_h265=hevc_cuvid,hevc_qsv,hevc_videotoolbox,hevc_nvmpi,hevc_bm
decoder_threads=4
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
# 全cuda硬件转码
hwaccel=cuda
max_channel=256
modify_audio_stamp=1
percent=100
suffix=null
video_bitrate=4000000
video_codec=H264
video_decoder_opt=
video_encoder_opt=
;video_encoder_opt=zerolatency=1,preset=ultrafast,profile=main,tune=zerolatency,nal-hrd=vbr

# 异步编解码最大缓存帧数，减小用于降低延时
max_task_size=30

paint=1
paint_txt=1
# 中文字体文件
font=/usr/share/fonts/opentype/noto/NotoSerifCJK-Regular.ttc
confThresh=0.25
nmsThresh=0.45
# 模型文件
model=./models/yolov8s.plan
plugin=yolov8_trt
pluginDir=./plugin

enable_track=1
enable_obb=0

# 插件运行共享线程池,0时采用和cpu线程数一致
plugin_threads=0
# 并发插件实例数，提高该值可提高处理fps
plugin_instances=1
# 该任务是否采用抢占实时模式，该模式会提高任务优先级
plugin_realtime=0

# 抽帧间隔，默认全部都过检
interval_ms=0

python_plugin=py_plugin
python_plugins=py_plugin
```





 

