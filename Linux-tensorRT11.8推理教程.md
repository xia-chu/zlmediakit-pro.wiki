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

# docker内安装依赖
```bash
apt update && apt install -y libeigen3-dev libssl-dev python3.9 libpython3.9-dev python3-pip python3.9-distutils
python3.9 -m pip install psutil uvloop fastapi
```

# 二、下载zlm-pro trt118包：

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


# 三、执行进程
```bash
./MediaServer -c conf/ai/config_trt.ini
```





 

