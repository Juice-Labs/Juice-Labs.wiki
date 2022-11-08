**For help or feedback, hit us up on the [Juice Labs Discord](https://discord.gg/xWHXNX8b3V).**

### Latest release of Juice for Ubuntu 22
`2022-11-08-0427-05523754`

We're offering up our Community Version here for your use, which is governed by these [Terms and Conditions](https://github.com/Juice-Labs/juice-hub/wiki/Terms-and-Conditions).

***

## Juice Server (Ubuntu with NVIDIA GPU)
### Setting up a GPU Host (Server)
Any machine that houses a physical GPU and is intended to provide remote GPU service to clients should be set up as a GPU Host (Server):
1. Install NVIDIA driver 515.65
    * `sudo add-apt-repository ppa:graphics-drivers/ppa`
    * `sudo apt install nvidia-driver-515`
1. Reboot
    * `sudo reboot`
1. Install CUDA toolkit 11.7
    * `wget https://developer.download.nvidia.com/compute/cuda/11.7.1/local_installers/cuda_11.7.1_515.65.01_linux.run`
    * `sudo sh cuda_11.7.1_515.65.01_linux.run --silent --toolkit`
1. Allow access to port `43210`
    * `sudo ufw allow 43210`
1. `wget https://juice-us-east-2.s3.us-east-2.amazonaws.com/JuiceServer-ubuntu-22.tar.gz`
1. Open a shell in the directory that contains `JuiceServer-ubuntu-22.tar.gz`
1. `mkdir JuiceServer`
1. `cd JuiceServer`
1. `tar -xf ../JuiceServer-ubuntu-22.tar.gz`
1. `./setup.sh`

### Running a GPU Host (Server)
To make the GPU Host (Server) ready to serve remote GPU to Application Hosts (Clients):
1. Open a shell in the same directory, e.g. `JuiceServer`
1. Run `./run.sh`
1. Note the IP address of the GPU Host (Server)

**On the GPU Host (Server), there will be one log file for each Application Host (Client) that connects. These are stored in the `agent/log` directory relative to where the server is installed e.g. `JuiceServer/agent/log`.**

## Juice Client (Ubuntu)
### Setting up an Application Host (Client)
Any machine running applications that require acceleration by a remote GPU should be set up as an Application Host (Client).

1. `wget https://juice-us-east-2.s3.us-east-2.amazonaws.com/JuiceClient-ubuntu-22.tar.gz`
1. `cd <<path to the downloaded zip>>`
1. `unzip <<path>>/JuiceClient-ubuntu-22.zip -d JuiceClient`
1. In `JuiceClient`, edit `juice.cfg`:
   * Set `host` to the GPU Host (Server) IP address
   * Set `logFile` to a local path of your choice

### Running a sample application with Juice on an Application Host (Client)
Run sample image classification applications ([YOLOv5](https://docs.ultralytics.com/#what-is-yolov5) & [ResNet](https://pytorch.org/hub/pytorch_vision_resnet/)) with Juice by launching them through the `juicify` command line tool:

**Set up environment**

Install [Anaconda](https://www.anaconda.com/)

Open an Anaconda Prompt from your Start Menu. `cd` to your `JuiceClient-ubuntu` directory.  This creates an Anaconda environment and installs PyTorch dependencies:

~~~
conda env create -n juice --file pytorch/environment.yml
conda activate juice
pip install -r pytorch/requirements.txt
~~~

**Run ResNet sample via Juice Remote GPU from the Anaconda Prompt:**

~~~
juicify python pytorch/resnet.py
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
juicify python pytorch/yolo.py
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

### Running an application with Juice on an Application Host (Client)
_Charles: should we make a shell script so this doesn't have to happen explicitly?  That way Juicify matches Windows_
Open a shell and add the following environment variables:
```
export VK_DRIVER_FILES=<<path>>/JuiceVlk.json
export VK_ICD_FILENAMES=<<path>>/JuiceVlk.json
export LD_PRELOAD=<<path>>/libjuicejuda.so
```
_??_ Any application executed from here will be run through Juice: `<<application>> <<args>>`

**On the Application Host (Client), there will be a `juice.log` file stored in the location you set for the `logFile` parameter.**