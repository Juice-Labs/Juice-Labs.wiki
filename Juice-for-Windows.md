**For help or feedback, hit us up on [Juice Labs Discord](https://discord.gg/xWHXNX8b3V).**

### Latest release of Juice for Windows
`2022-11-03-2240-dcac5cd9`

Your use of Juice is governed by these [Terms and Conditions](https://github.com/Juice-Labs/juice-hub/wiki/Terms-and-Conditions).

***

#### Download:

The Visual C++ runtime: [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)

The Juice Client software: [JuiceClient-windows.zip](https://s3.console.aws.amazon.com/s3/object/juice-artifacts?region=us-east-2&prefix=builds/2022-11-03-2240-dcac5cd9/JuiceClient-windows.zip)

The Juice Server software: [JuiceServer-windows.zip](https://s3.console.aws.amazon.com/s3/object/juice-artifacts?region=us-east-2&prefix=builds/2022-11-03-2240-dcac5cd9/JuiceServer-windows.zip)

***

## Juice Server (Windows with NVIDIA GPU)
### Setting up a GPU Host (Server)
Any machine that houses a physical GPU and is intended to provide remote GPU service to clients should be set up as a GPU Host (Server):
1. Make sure that NVIDIA driver version `516.59`, is installed ([download the 516.59 driver here](https://www.nvidia.com/Download/driverResults.aspx/190552/en-us/)).
1. Allow access to port `43210`
1. Extract `JuiceServer-windows.zip` to any directory, e.g. `JuiceServer-windows`
1. Open a command prompt in that directory
1. Run `setup.bat`
1. Wait for the setup to complete (3-5 minutes).
### Running a GPU Host (Server)
To make the GPU Host (Server) ready to serve remote GPU to Application Hosts (Clients):
1. Open a command prompt in the same directory, e.g. `JuiceServer-windows`
1. Run `run.bat`
1. Leave the resulting window open
1. Note the IP address of the GPU Host (Server)

**On the GPU Host (Server), there will be one log file for each Application Host (Client) that connects, stored in `JuiceServer-windows\agent\log`.**

## Juice Client (Windows)
### Setting up an Application Host (Client)
Any machine running applications that require acceleration by a remote GPU should be set up as an Application Host (Client).
1. Run `VC_redist.x64.exe` to install the Visual C++ runtime environment
1. Extract `JuiceClient-windows.zip` to a directory - call it `JuiceClient-windows`
1. Inside `JuiceClient-windows`, edit `juice.cfg` with a text editor (e.g. Notepad):
   1. Set the `host` parameter to the IP address of the GPU Host (Server)
   1. Set the `logFile` parameter to a local path of your choice
   1. Save `juice.cfg`

### Running a sample application with Juice on an Application Host (Client)
Run sample image classification applications ([YOLO v5](https://docs.ultralytics.com/#what-is-yolov5) & ResNet) with Juice by launching them through the `juicify` command line tool:

**Set up environment**

Install [Anaconda](https://www.anaconda.com/)

Open an Anaconda Prompt from your Start Menu. `cd` to your `JuiceClient-windows` directory.  This creates an Anaconda environment and installs PyTorch dependencies:

~~~
conda env create -n juice --file pytorch/environment.yml
conda activate juice
pip install -r pytorch/requirements.txt
~~~

**Run Resnet with the Juice GPU from the Anaconda Prompt:**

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

**Run YOLO with the Juice GPU from the Anaconda Prompt:**

~~~
juicify python pytorch/yolo.py
~~~

Once you see the result like:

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
1. Open a command prompt in your `JuiceClient-windows` directory
1. Run `juicify "[full application path]"`; e.g. `juicify "C:\Users\Charles\Desktop\JuiceClient-windows\vkcube.exe"`

**On the Application Host (Client), there will be a `juice.log` file stored in the location you set for the `logFile` parameter.**

***
For help or feedback, hit us up on [Juice Labs Discord](https://discord.gg/xWHXNX8b3V).