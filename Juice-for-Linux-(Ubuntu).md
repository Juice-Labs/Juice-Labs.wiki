For help or feedback, hit us up on [Juice Labs Discord](https://discord.gg/xWHXNX8b3V).

### Latest release of Juice for Ubuntu
`2022-11-03-2240-dcac5cd9`

#### Download:

The Juice Client software: [JuiceClient-ubuntu-22.zip](https://s3.console.aws.amazon.com/s3/object/juice-artifacts?region=us-east-2&prefix=builds/2022-11-03-2240-dcac5cd9/JuiceClient-ubuntu-20.zip)

The Juice Server software: [JuiceServer-ubuntu-22.zip](https://s3.console.aws.amazon.com/s3/object/juice-artifacts?region=us-east-2&prefix=builds/2022-11-03-2240-dcac5cd9/JuiceServer-ubuntu-20.zip)

***

## Juice Server (Ubuntu with NVIDIA GPU)
### Setting up a GPU Host (Server)
Any machine that houses a physical GPU and is intended to provide remote GPU service to clients should be set up as a GPU Host (Server):
1. Make sure that NVIDIA driver version `515.48`, is installed
    * `sudo ubuntu-drivers install nvidia-driver-515` or if you are running the server variant of Ubuntu `sudo ubuntu-drivers install nvidia-driver-515-server`
    * or from NVIDIA - [download the 515.48 driver here](https://www.nvidia.com/Download/driverResults.aspx/189809/en-us/).
1. Allow access to port `43210`
1. Open a shell in the directory that contains `JuiceServer-ubuntu-22.zip`
1. `sudo apt install -y unzip`
1. `unzip JuiceServer-ubuntu-22.zip -d JuiceServer`
1. `cd JuiceServer`
1. `sudo ./llvm.sh 13 all`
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

Install libstdc++-10
1. `add-apt-repository ppa:ubuntu-toolchain-r/test`
1. `apt install -y libstdc++-10-dev`

Extract JuiceClient-ubuntu-22.zip
1. `cd <<path to the downloaded zip>>`
1. `unzip <<path>>/JuiceClient-ubuntu-22.zip`

Add Juice path to `LD_LIBRARY_PATH`
1. `export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:<<path>>`

Edit `juice.cfg`
1. Set `host` to the GPU Host (Server) IP address
1. Set `logFile` to a local path of your choice

### Running an application with Juice on an Application Host (Client)
1. `export LD_PRELOAD=<<path>>/libjuicejuda.so`
1. Any application executed from here will be run through Juice: `<<application>> <<args>>`

**On the Application Host (Client), there will be a `juice.log` file stored in the location you set for the `logFile` parameter.**
***
For help or feedback, hit us up on [Juice Labs Discord](https://discord.gg/xWHXNX8b3V).