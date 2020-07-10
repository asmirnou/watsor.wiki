[Jetson Nano](https://developer.nvidia.com/embedded/jetson-nano-developer-kit) is a small computer with GPU on board, where the infrastructure for running neural networks to detect objects is available out of the box, therefore the device is suitable for running Watsor.

## Installation

1. Install system dependencies.

```bash
sudo apt-get update && sudo apt-get install -y --no-install-recommends \
    python3-pip \
    python3-venv \
    libjpeg-dev \
    libgeos-dev
```

2. Install FFmpeg with accelerated decode. Nano’s GPU will be used for neural network inference, while video decoding will be performed through L4T Multimedia API on dedicated video decoder hardware freeing up the GPU.

```bash
echo "deb https://repo.download.nvidia.com/jetson/ffmpeg main main" |  sudo tee -a /etc/apt/sources.list
sudo apt update
sudo apt install ffmpeg
```

3. Create Python virtual environment and activate it. The new environment will inherit the system modules, installed as part of JetPack.

```bash
python3 -m venv venv --system-site-packages

source venv/bin/activate
```

4. Install Python tools.

```bash
python3 -m pip install --upgrade \
    pip \
    setuptools \
    wheel
```

5. Build and install plugin for GPU model.

```bash
git clone https://github.com/asmirnou/watsor.git \
    && cd watsor \
    && make plugin \
    && sudo cp build/plugin/*.so /usr/lib \
    && cd .. \
    && rm -fr watsor
```

6. Install application dependencies.

```bash
export CPATH=$CPATH:/usr/local/cuda/targets/aarch64-linux/include
export LIBRARY_PATH=$LIBRARY_PATH:/usr/local/cuda/targets/aarch64-linux/lib

python -m pip install \
    Pillow \
    cerberus \
    shapely \
    werkzeug \
    paho-mqtt \
    pycuda \
    https://dl.google.com/coral/python/tflite_runtime-2.1.0.post1-cp36-cp36m-linux_aarch64.whl
```

7. Install Watsor.
```bash
python3 -m pip install --no-deps \
    watsor
```

8. Download object detection models.

```bash
mkdir model \
    && wget -q https://github.com/dusty-nv/jetson-inference/releases/download/model-mirror-190618/SSD-Mobilenet-v2.tar.gz -O model/gpu.tar.gz \
    && tar -xf model/gpu.tar.gz -C model SSD-Mobilenet-v2/ssd_mobilenet_v2_coco.uff --strip-components 1 \
    && mv model/ssd_mobilenet_v2_coco.uff model/gpu.uff \
    && rm model/gpu.tar.gz \
    && wget -q https://storage.googleapis.com/download.tensorflow.org/models/tflite/coco_ssd_mobilenet_v1_1.0_quant_2018_06_29.zip -O model/cpu.zip \
    && unzip model/cpu.zip detect.tflite -d model \
    && mv model/detect.tflite model/cpu.tflite \
    && rm model/cpu.zip
```

## Running

Prepare [configuration](https://github.com/asmirnou/watsor#configuration) file. When configuring FFmpeg decoder, enable hardware acceleration as follows:

<details>
<summary>H264</summary>

```yaml
- -c:v
-  h264_nvv4l2dec
- -i
- ...
```
</details>

<details>
<summary>H265</summary>

```yaml
- -c:v
-  hevc_nvv4l2dec
- -i
- ...
```
</details>

The GPU supports Half precision (also known as FP16), we enable this mode at the first run to boost performance. 

```bash
export TRT_FLOAT_PRECISION=16

python3 -m watsor.main_for_gpu --config config/config.yaml --model-path model/
```

## Running as a service

Create a new user, making sure to use the correct full path to the installation directory:

```bash
addgroup -gid 1001 watsor
adduser -uid 1001 -gid 1001 -gecos watsor -home /opt/watsor --no-create-home --disabled-password watsor
usermod -a --groups video,plugdev watsor
chown -R watsor /opt/watsor
```

Create a file for a new service:

```bash
 sudo vi /etc/systemd/system/watsor@watsor.service
```

Add the following context, making sure to use the correct full path to the installation directory.

```bash
[Unit]
Description=Watsor
After=network-online.target
[Service]
Type=simple
User=%i
WorkingDirectory=/opt/watsor
ExecStart=/opt/watsor/venv/bin/python -m watsor.main_for_gpu --config config/watsor.yaml
[Install]
WantedBy=multi-user.target
```

Activate `systemd` service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable watsor@watsor.service --now
```

Now Watsor should be up and running.