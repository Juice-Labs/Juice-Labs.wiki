
These instructions describe how to setup and run Juice in your own environment.

Install the Juice server on machines containing one or more physical GPUs that you want to access over the network.

Install the Juice client software on any machine with applications that require GPU acceleration, then immediately access any GPUs served by a Juice server over the network.

# Juice Server (Windows)

**Install prerequisites:**

1. Install NVIDIA driver 528.49 or later
2. Install the [Microsoft Visual C++ runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe)
3. Allow access to TCP port 43210

**Install the latest Juice server for Windows:**

1. Download the [latest Juice server for Windows](https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceServer-windows.zip)
2. Extract `JuiceServer-windows.zip` to a directory, e.g. `JuiceServer`

**Run the server:**

Run the Juice server by executing `agent.exe` from the `JuiceServer` directory created in the setup step above.  Leave the resulting window open.  You should see the following output once the server is running:

~~~
2023/07/19 23:24:44 Info: Juice Agent, v0.0.0
2023/07/19 23:24:44 Warning: TLS is disabled, data will be unencrypted
2023/07/19 23:24:45 Info: GPUs
2023/07/19 23:24:45 Info:   0 @ 00000000:01:00.0: NVIDIA GeForce RTX 2070 SUPER 8192MB
~~~

NOTE: Juice caches data on the server to reduce network traffic when loading.  The disk space needed varies based on use case, but starting with 50GB or more is a good idea.  [The cache can be cleared manually](https://github.com/Juice-Labs/Juice-Labs/wiki/FAQ#im-running-out-of-disk-space---how-can-i-clear-part-of-the-juice-server-cache) without interrupting Juice operation.

# Juice Server (Linux)

**Install prerequisites:**

1. Install NVIDIA driver 530.30 or later and reboot
2. Install CUDA toolkit 11.8
3. Allow access to TCP port 43210

For example on an Ubuntu-based system:

~~~
sudo apt update
sudo apt install libvulkan1 libgl1 libglib2.0-0

# Install CUDA toolkit 11.8
wget https://developer.download.nvidia.com/compute/cuda/11.8.0/local_installers/cuda_11.8.0_520.61.05_linux.run
sudo sh cuda_11.8.0_520.61.05_linux.run --silent --toolkit

# Install NVIDIA driver 530
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt install nvidia-driver-515
sudo reboot

# Open TCP port 43210 (optional)
sudo ufw allow 43210
~~~

NOTE: Installing NVIDIA drivers on AWS EC2 instances is more involved than installing with `apt`.  Follow the instructions at [Install NVIDIA drivers on Linux instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html) to install a GRID or NVIDIA gaming driver.

**Download and install the latest Juice server for Linux:**

1. Download the [latest Juice server for Linux](https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceServer-linux.tar.gz)
2. Extract `JuiceServer-linux.tar.gz` to a directory, e.g. `JuiceServer`

For example:

~~~
wget https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceServer-linux.tar.gz
mkdir JuiceServer
cd JuiceServer
tar -xf ../JuiceServer-linux.tar.gz
~~~

**Run the server:**

Run the Juice server by executing `agent` from the directory you have installed to.  Leave the resulting window open.  You should see the following output once the server is running:

~~~
2023/07/20 00:45:02 Info: Juice Agent, v0.0.0
2023/07/20 00:45:02 Warning: TLS is disabled, data will be unencrypted
2023/07/19 00:45:03 Info: GPUs
2023/07/19 00:45:03 Info:   0 @ 00000000:01:00.0: NVIDIA GeForce RTX 2070 SUPER 8192MB
~~~

NOTE: Juice caches data on the server to reduce network traffic when loading.  The disk space needed varies based on use case, but starting with 50GB or more is a good idea.  [The cache can be cleared manually](https://github.com/Juice-Labs/Juice-Labs/wiki/FAQ#im-running-out-of-disk-space---how-can-i-clear-part-of-the-juice-server-cache) without interrupting Juice operation.

# Juice Client (Windows)

**Install prerequisites:**

1. Download and install the [Microsoft Visual C++ runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe)

**Download and extract the latest Juice client:**

1. Download the [latest Juice client for Windows](https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceClient-windows.zip)
2. Extract `JuiceClient-windows.zip` to a directory, e.g. `JuiceClient`

**Configure the server to connect to:**

Edit `juice.cfg` and set `servers` to the IP address or hostname of the Juice server to connect to.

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

1. Download the [latest Juice client for Linux](https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceClient-linux.tar.gz)
2. Extract `JuiceClient-linux.tar.gz` to a directory, e.g. `JuiceClient`

For example:

~~~
wget https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceClient-linux.tar.gz
mkdir JuiceClient
cd JuiceClient
tar -xf ../JuiceClient-linux.tar.gz
~~~

**Configure the server to connect to:**

Edit `juice.cfg` and set `servers` to the IP address or hostname of the Juice server to connect to.

See [Juice for Compute](Run-Juice#juice-for-compute) for examples of running ResNet, YOLO, and Stable Diffusion on Linux with Juice.  The Juice client for Linux doesn't currently support graphics workloads.
