[简体中文](https://github.com/xia-chu/zlmediakit-pro/wiki/Linux-tensorRT12.9%E6%8E%A8%E7%90%86%E6%95%99%E7%A8%8B) | English

# 1. Prerequisites
- Install docker and the NVIDIA driver. These are not covered here — please resolve them on your own.
- Install the NVIDIA Container Toolkit:
```bash
# Add the official NVIDIA repository
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit.gpg

curl -fsSL https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit.gpg] https://#g' \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update
sudo apt install -y nvidia-container-toolkit

# Configure Docker
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```
- Pull the base image:
```bash
docker pull zlmediakit/cuda_dev:12.9
```

- Create the docker instance and enter it:
```bash
docker run -it --env NVIDIA_VISIBLE_DEVICES=all --env NVIDIA_DRIVER_CAPABILITIES=all \
    --runtime=nvidia --user=root --cap-add=SYS_PTRACE --security-opt seccomp=unconfined \
    --net=host --name=trt129 -w /root -v /root:/root zlmediakit/cuda_dev:12.9 bash
```

# 2. Install Dependencies Inside Docker
```bash
# Remove invalid apt sources inside docker
rm -f /etc/apt/sources.list.d/nv-tensorrt-local-ubuntu2404-10.11.0-cuda-12.9.list
apt update && apt install -y libeigen3-dev libssl-dev python3.12 python3.12-venv libpython3.12-dev python3-pip fonts-noto-cjk
python3.12 -m venv ~/venv
source ~/venv/bin/activate
python3.12 -m pip install psutil uvloop fastapi
```

# 3. Download the zlm-pro trt129 Package

- Click the [download link](https://github.com/xia-chu/zlmediakit-pro/issues/3), locate the package labeled `Linux trt129`, and download it (you must sign in to GitHub first):
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/a76aa58a-f112-469e-bced-7af231473303" />


- Upload it to the server and extract it inside docker:
```bash
# Replace with the actual package name
unzip Linux_trt129_feature_all_xxxx.zip
tar -xvzf release.tar.gz
# Files after extraction
cd Release
ls -hl ./
```
# 4. Convert the Model
```bash
./onnx2plan  ./models/yolov8s.onnx ./models/yolov8s.plan 640 640
```

# 5. Modify the Config File
- Open the config file:
```bash
vi ./conf/ai/config_trt.ini
```
- Modify the config file:
```ini
[transcode]
audio_bitrate=32000
audio_channel=1
# Do not transcode audio
audio_codec=copy
audio_samplerate=8000
const_transcode=
decoder_h264=h264_cuvid,h264_qsv,h264_videotoolbox,h264_nvmpi,h264_bm,libopenh264
decoder_h265=hevc_cuvid,hevc_qsv,hevc_videotoolbox,hevc_nvmpi,hevc_bm
decoder_threads=4
# Always transcode and run AI inference (even with no viewers)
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
# Full-CUDA hardware transcoding, never touching system memory
hwaccel=cuda
max_channel=256
modify_audio_stamp=1
percent=100
# Enable transcoding; do not append a suffix to the transcoded stream id
suffix=null
video_bitrate=4000000
video_codec=H264
video_decoder_opt=
# Do not set extra encoder parameters
video_encoder_opt=

# Maximum frame buffer size for asynchronous encode/decode. Reduce this to lower latency.
max_task_size=30

# Draw target boxes
paint=1
# Draw target labels
paint_txt=1

# Chinese font file
font=/usr/share/fonts/opentype/noto/NotoSerifCJK-Regular.ttc
# Target-labels description file
yaml=./coco.yaml
# Confidence threshold
confThresh=0.25
# NMS threshold
nmsThresh=0.45
# Model file
model=./models/yolov8s.plan
# Must be fixed to yolov8_trt
plugin=yolov8_trt
# Dynamic plugin loading path (unused here)
pluginDir=./plugin

# Enable object tracking
enable_track=1

# Not an OBB model
enable_obb=0

# Shared thread pool for plugin execution. When set to 0, matches the CPU thread count.
plugin_threads=0
# Number of concurrent plugin instances. Raising this increases processing FPS.
plugin_instances=1
# Whether this task uses preemptive realtime mode. This mode raises task priority.
plugin_realtime=0

# Frame sampling interval. Defaults to inspecting every frame.
interval_ms=0

# Python plugin name
python_plugin=py_plugin
# Python plugin warm-up whitelist
python_plugins=py_plugin
```

# 6. Test Drive
- Start the process:
```bash
./MediaServer -c conf/ai/config_trt.ini
```

- Push and pull streams via WebRTC to try it out.
