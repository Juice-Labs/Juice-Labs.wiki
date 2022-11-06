For help or feedback, hit us up on [Juice Labs Discord](https://discord.gg/xWHXNX8b3V).

### Latest release of Juice for Windows
`2022-11-03-2240-dcac5cd9`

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
1. Extract `JuiceServer-windows.zip` to any directory, e.g. `JuiceServer`
1. Open a command prompt in that directory
1. Run `./setup.bat`
1. Wait for the setup to complete (3-5 minutes).
### Running a GPU Host (Server)
To make the GPU Host (Server) ready to serve remote GPU to Application Hosts (Clients):
1. Open a command prompt in the same directory, e.g. `JuiceServer`
1. Run `run.bat`
1. Leave the resulting window open
1. Note the IP address of the GPU Host (Server)

**On the GPU Host (Server), there will be one log file for each Application Host (Client) that connects, stored in `???`.**

## Juice Client (Windows)
### Setting up an Application Host (Client)
Any machine running applications that require acceleration by a remote GPU should be set up as an Application Host (Client).
1. Run `VC_redist.x64.exe` to install the Visual C++ runtime environment
1. Extract `JuiceClient-windows.zip` to an easily accessible directory, e.g. `JuiceClient`
1. Inside that directory, edit `juice.cfg` with a text editor (e.g. Notepad)
1. In `juice.cfg`, set the `host` parameter to the IP address of the GPU Host (Server)
1. Set `logFile` to a local path of your choice
1. Save `juice.cfg`

### Running an application with Juice on an Application Host (Client)
1. Find the full path of the application you want to launch via Juice, e.g. `C:\Users\Charles\Desktop\JuiceClient\vkcube.exe`
1. Open a command prompt in your `JuiceClient` directory
1. Run `juicify "[full application path]"`; e.g. `juicify "C:\Users\Charles\Desktop\JuiceClient\vkcube.exe"`

**On the Application Host (Client), there will be a `juice.log` file stored in the location you set for the `logFile` parameter.**

***
For help or feedback, hit us up on [Juice Labs Discord](https://discord.gg/xWHXNX8b3V).