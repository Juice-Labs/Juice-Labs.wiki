
These instructions describe how to setup and run Juice in your own environment.

Install the Juice server on machines containing one or more physical GPUs that you want to access over the network.

Install the Juice client software on any machine with applications that require GPU acceleration, then immediately access any GPUs served by a Juice server over the network.

# Juice Server (Windows)

**Install prerequisites:**

1. Install NVIDIA driver 516.59 or later
2. Install the [Microsoft Visual C++ runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe)
3. Allow access to TCP port 43210

**Install the latest Juice server for Windows:**

1. Download the [latest Juice server for Windows](https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceServer-windows.zip)
2. Extract `JuiceServer-windows.zip` to a directory, e.g. `JuiceServer`
3. Run `setup.bat`

**Run the server:**

Run the Juice server by executing `run.bat` from the `JuiceServer` directory created in the setup step above.  Leave the resulting window open.  You should see the following output once the server is running:

~~~
Juice Agent, version undefined
Copyright 2021-2022 Juice Technologies, Inc.
Hostname: DESKTOP-JV14IDF
Controller: undefined
listening on :::43210
info: GPU UDP update broadcast disabled.
~~~

NOTE:  Juice caches data on the server to reduce network traffic when loading.  The disk space needed varies based on use case, but starting with 50GB or more is a good idea.  [The cache can be cleared manually](https://github.com/Juice-Labs/Juice-Labs/wiki/FAQ#im-running-out-of-disk-space---how-can-i-clear-part-of-the-juice-server-cache) without interrupting Juice operation.

# Juice Server (Linux)

**Install prerequisites:**

1. Install NVIDIA driver 515.48 or later and reboot
2. Install CUDA toolkit 11.7
3. Allow access to TCP port 43210 (optional)

For example on an Ubuntu-based system:

~~~
# Install NVIDIA driver 515
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt install nvidia-driver-515
sudo reboot

# Install CUDA toolkit 11.7
wget https://developer.download.nvidia.com/compute/cuda/11.7.1/local_installers/cuda_11.7.1_515.65.01_linux.run
sudo sh cuda_11.7.1_515.65.01_linux.run --silent --toolkit

# Open TCP port 43210 (optional)
sudo ufw allow 43210
~~~

**Download and install the latest Juice server for Linux:**

1. Download the [latest Juice server for Linux](https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceServer-ubuntu-18.tar.gz)
2. Extract `JuiceServer-ubuntu-18.tar.gz` to a directory, e.g. `JuiceServer`
3. Run `setup.sh` in that directory

For example:

~~~
wget https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceServer-ubuntu-18.tar.gz
mkdir JuiceServer
cd JuiceServer
tar -xf ../JuiceServer-ubuntu-18.tar.gz
./setup.sh
~~~

NOTE: This example uses the Ubuntu 18 build that works across Ubuntu 18, 20, and 22.  There are also builds available specifically for Ubuntu 20 and 22.  We're happy to support other Linux distributions if there is demand -- contact us on the [Juice Labs Discord](https://discord.gg/xWHXNX8b3V) or at [info@juicelabs.co](mailto:info@juicelabs.co).

**Run the server:**

Run the Juice server by executing `run.sh` from the directory you have installed to.  Leave the resulting window open.  You should see the following output once the server is running:

~~~
Juice Agent, version undefined
Copyright 2021-2022 Juice Technologies, Inc.
Hostname: DESKTOP-JV14IDF
Controller: undefined
listening on :::43210
info: GPU UDP update broadcast disabled.
~~~

NOTE:  Juice caches data on the server to reduce network traffic when loading.  The disk space needed varies based on use case, but starting with 50GB or more is a good idea.  [The cache can be cleared manually](https://github.com/Juice-Labs/Juice-Labs/wiki/FAQ#im-running-out-of-disk-space---how-can-i-clear-part-of-the-juice-server-cache) without interrupting Juice operation.

# Juice Client (Windows)

**Install prerequisites:**

1. Download and install the [Microsoft Visual C++ runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe)

**Download and extract the latest Juice client:**

1. Download the [latest Juice client for Windows](https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceClient-windows.zip)
2. Extract `JuiceClient-windows.zip` to a directory, e.g. `JuiceClient`

**Configure the server to connect to:**

Edit `juice.cfg` and set `host` to the IP address or hostname of the Juice server to connect to.

See [Juice for Graphics](Run-Juice#juice-for-graphics) and [Juice for Compute](Run-Juice#juice-for-compute) for examples of running applications with Juice on Windows.

# Juice Client (Linux)

**Install prerequisites:**

1. Install Vulkan, OpenGL, and GLib

For example on an Ubuntu-based system:

~~~
sudo apt update
sudo apt install libvulkan1 libgl1 libglib2.0-0
~~~

**Download and extract the latest Juice client:**

1. Download the [latest Juice client for Linux](https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceClient-ubuntu-18.tar.gz)
2. Extract `JuiceClient-ubuntu-18.tar.gz` to a directory, e.g. `JuiceClient`

For example:

~~~
wget https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceClient-ubuntu-18.tar.gz
mkdir JuiceClient
tar -xf ../JuiceClient-ubuntu-18.tar.gz -C JuiceClient
~~~

NOTE: This example uses the Ubuntu 18 build that works across Ubuntu 18, 20, and 22.  There are also builds available specifically for Ubuntu 20 and 22.  We're happy to support other Linux distributions if there is demand -- contact us on the [Juice Labs Discord](https://discord.gg/xWHXNX8b3V) or at [info@juicelabs.co](mailto:info@juicelabs.co).

**Configure the server to connect to:**

Edit `juice.cfg` and set `host` to the IP address or hostname of the Juice server to connect to.

See [Juice for Compute](Run-Juice#juice-for-compute) for examples of running ResNet, YOLO, and Stable Diffusion on Linux with Juice.  The Juice client for Linux doesn't currently support graphics workloads.
