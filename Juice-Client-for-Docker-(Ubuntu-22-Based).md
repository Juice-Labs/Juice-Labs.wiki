**For help or feedback, hit us up on the [Juice Labs Discord](https://discord.gg/xWHXNX8b3V).**

**Download the latest release from [https://github.com/Juice-Labs/Juice-Labs/releases/latest](https://github.com/Juice-Labs/Juice-Labs/releases/latest).**

We're offering up our Community Version here for your use, which is governed by these [Terms and Conditions](https://github.com/Juice-Labs/juice-hub/wiki/Terms-and-Conditions).

***

## Juice Server
Please see either [Juice Server for Linux](https://github.com/Juice-Labs/Juice-Labs/wiki/Juice-for-Linux-(Ubuntu-22)#juice-server-ubuntu-with-nvidia-gpu) or [Juice Server for Windows](https://github.com/Juice-Labs/Juice-Labs/wiki/Juice-for-Windows#juice-server-windows-with-nvidia-gpu)

## Juice Client (Ubuntu)
### Setting up an Application Host (Client)
Any machine running applications that require acceleration by a remote GPU should be set up as an Application Host (Client).

1. `docker pull ubuntu:jammy`
1. `docker run -it [additional options] ubuntu:jammy`

### Setting up the Docker Container
These instructions specifically start from scratch so Juice can be added in to other Dockerfiles.

1. `apt update`
1. `apt install wget libvulkan1 libgl1 libglib2.0-0`
1. `wget https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceClient-ubuntu-22.tar.gz`
1. `mkdir JuiceClient`
1. `cd JuiceClient`
1. `tar -xf ../JuiceClient-ubuntu-22.tar.gz`
1. In `JuiceClient`, edit `juice.cfg` to set `host` to the GPU Host (Server) IP address
    * If your Docker host is running the Juice Server, the following commands will provide the IP address
    * `apt install iputils-ping`
    * `ping host.docker.internal`

### Running a sample application with Juice on an Application Host (Client)
Run sample image classification applications ([YOLOv5](https://docs.ultralytics.com/#what-is-yolov5) & [ResNet](https://pytorch.org/hub/pytorch_vision_resnet/)) with Juice by launching them through the `juicify` command line tool:

**Set up environment**

Install [Anaconda](https://www.anaconda.com/). You will need to re-open your shell after installation.

This creates an Anaconda environment and installs PyTorch dependencies:

~~~
conda env create -n juice --file pytorch/environment.yml
conda activate juice
pip install -r pytorch/requirements.txt
~~~

**Run ResNet sample via Juice Remote GPU from the Anaconda Prompt:**

~~~
./juicify python pytorch/resnet.py
~~~

When you see a result like:
```
Juice GPU
Using cache found in C:\Users\charles/.cache\torch\hub\pytorch_vision_v0.9.0
Samoyed 0.7907482981681824
Pomeranian 0.08977659046649933
white wolf 0.0361027754843235
keeshond 0.02681436948478222
Arctic fox 0.022788094356656075
```

...you've confirmed that Juice is working for ResNet.

**Run YOLOv5 sample via Juice Remote GPU from the Anaconda Prompt:**

~~~
./juicify python pytorch/yolo.py
~~~

When you see a result like:
```
Juice GPU
Using cache found in C:\Users\charles/.cache\torch\hub\ultralytics_yolov5_master
YOLOv5  2022-7-19 Python-3.10.6 torch-1.11.0 CUDA:0 (Juice GPU, 8192MiB)

Fusing layers...
YOLOv5s summary: 213 layers, 7225885 parameters, 0 gradients
Adding AutoShape...
image 1/1: 720x1280 2 persons, 2 ties
Speed: 1185.4ms pre-process, 54.8ms inference, 184.0ms NMS per image at shape (1, 3, 384, 640)
```
... you've confirmed that Juice is working for YOLOv5.

### Running other applications with Juice on an Application Host (Client)
In the JuiceClient directory, run `./juicify [path to program executable]`; e.g. `./juicify python pytorch/resnet.py`