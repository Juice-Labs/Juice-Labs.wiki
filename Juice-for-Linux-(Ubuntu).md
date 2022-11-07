For help or feedback, hit us up on [Juice Labs Discord](https://discord.gg/xWHXNX8b3V).

### Latest release of Juice for Ubuntu
`2022-11-03-2240-dcac5cd9`

***

## Juice Server (Ubuntu with NVIDIA GPU)
### Setting up a GPU Host (Server)
Any machine that houses a physical GPU and is intended to provide remote GPU service to clients should be set up as a GPU Host (Server):
1. _Add steps for getting CUDA_
1. _Add steps for getting ubuntu-drivers_
1. Make sure that NVIDIA driver version `515.48`, is installed
    * `sudo ubuntu-drivers install nvidia-driver-515` or if you are running the server variant of Ubuntu `sudo ubuntu-drivers install nvidia-driver-515-server`
    * or from NVIDIA - [download the 515.48 driver here](https://www.nvidia.com/Download/driverResults.aspx/189809/en-us/).
1. Allow access to port `43210`
1. Open a shell in the directory that contains `JuiceServer-ubuntu-22.zip`
1. `sudo apt install -y unzip`
1. `unzip JuiceServer-ubuntu-22.zip -d JuiceServer`
1. `cd JuiceServer`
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