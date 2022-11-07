For help or feedback, hit us up on [Juice Labs Discord](https://discord.gg/xWHXNX8b3V).

### Latest release of Juice for Ubuntu
`2022-11-03-2240-dcac5cd9`

Your use of Juice is governed by these [Terms and Conditions](https://github.com/Juice-Labs/juice-hub/wiki/Terms-and-Conditions).

***

## Juice Server (Ubuntu with NVIDIA GPU)
### Setting up a GPU Host (Server)
Any machine that houses a physical GPU and is intended to provide remote GPU service to clients should be set up as a GPU Host (Server):
1. Install NVIDIA driver 515.65
    * `sudo add-apt-repository ppa:graphics-drivers/ppa`
    * `sudo apt install nvidia-driver-515`
1. Reboot
1. Install CUDA toolkit 11.7
    * `wget https://developer.download.nvidia.com/compute/cuda/11.7.1/local_installers/cuda_11.7.1_515.65.01_linux.run`
    * `sudo sh cuda_11.7.1_515.65.01_linux.run --silent --toolkit`
1. Allow access to port `43210`
    * `sudo ufw allow 43210`
1. `wget << _update here_ >>`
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

1. `cd <<path to the downloaded zip>>`
1. `unzip <<path>>/JuiceClient-ubuntu-22.zip -d JuiceClient`
1. In `JuiceClient`, edit `juice.cfg`:
   1. Set `host` to the GPU Host (Server) IP address
   1. Set `logFile` to a local path of your choice

### Running an application with Juice on an Application Host (Client)
_Charles: should we make a shell script so this doesn't have to happen explicitly?  That way Juicify matches Windows_
Open a shell and add the following environment variables:
```
export VK_DRIVER_FILES=<<path>>/JuiceVlk.json
export VK_ICD_FILENAMES=<<path>>/JuiceVlk.json
export LD_PRELOAD=<<path>>/libjuicejuda.so
```
_clarify, and use examples here - Charles merged ResNet and YOLO so they will appear in the Client dir in future builds_ Any application executed from here will be run through Juice: `<<application>> <<args>>`

**On the Application Host (Client), there will be a `juice.log` file stored in the location you set for the `logFile` parameter.**
***
For help or feedback, hit us up on the [Juice Labs Discord Server](https://discord.gg/xWHXNX8b3V).