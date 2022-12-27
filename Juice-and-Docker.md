
The Juice server and client can both be run from within a Docker container.  The Juice server must run on a Linux host as Windows hosts don't support graphics APIs from within Docker.  The Juice client can run from Docker on both Linux and Windows hosts.

## Juice Server in Docker

The Juice server docker image is available on [DockerHub](https://hub.docker.com/r/juicelabs/server/tags) at [juicelabs/server](https://hub.docker.com/r/juicelabs/server).

Images are tagged with `<release>-<os>` replacing `<release>`with a release timestamp and Git hash from [Juice-Labs/releases](https://github.com/Juice-Labs/Juice-Labs/releases) and `<os>` with `ubuntu-18`, `ubuntu-20`, or `ubuntu-22` as necessary.  Once you have a Docker host setup and able to run `nvidia-smi` successfully then you should be able to run a Juice server.

Pull the Juice server release `2022-12-13-2258-fb13d0cc` for Ubuntu 18:

~~~
docker pull juicelabs/server:2022-12-13-2258-fb13d0cc-ubuntu-18
~~~

Run the Juice server release `2022-12-13-2258-fb13d0cc`:

~~~
docker run -it --rm --gpus all -v 43210:43210 juicelabs/server:2022-12-13-2258-fb13d0cc-ubuntu-18
~~~

The [juicelabs/server](https://hub.docker.com/r/juicelabs/server) Docker image is built from [server/ubuntu/Dockerfile](../blob/master/server/ubuntu/Dockerfile) in this repositiory.  Use this as an example for building your own Docker images containing the Juice server.

### Setting TCP Port

The Juice server accepts connections on TCP port 43210 by default.  To use a different port pass `-e PORT=<port>` and `-p <port>` to `docker run` replacing `<port>` with the port to listen on, e.g. `-e PORT=12345 -p 12345:12345`.  These options configure the Juice server to listen on a different port and expose that port inside the container respectively.

### Log Files

Log files are stored in `/home/juice/agent/log`.  Add a volume at that path to preserve logs between container runs.

## Juice Client in Docker

The Juice client can be extracted and used to provide GPU acceleration to applications running within a Docker container.  For example a simple Ubuntu 22.04 based Dockerfile that installs the Juice client and PyTorch and can run ResNet image inference:

~~~
FROM ubuntu:jammy

RUN \
    apt-get update && \
    apt-get install -y libvulkan1 libgl1 libglib2.0-0 wget

RUN \
    wget https://github.com/Juice-Labs/Juice-Labs/releases/latest/download/JuiceClient-ubuntu-18.tar.gz && \
    mkdir JuiceClient && \
    tar -xf ../JuiceClient-ubuntu-18.tar.gz -C JuiceClient

RUN \
    apt-get install -y python3 python3-pip && \
    pip3 install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu117

WORKDIR /JuiceClient
~~~

An example Juice client Docker image can be built built from [client/Dockerfile](../blob/master/client/Dockerfile).

Build the Juice client Docker image:

~~~
docker build . -t juicelabs/client
~~~

Run the Juice client Docker image:

~~~
docker run --rm -it juicelabs/client
~~~

From within the Docker container run the PyTorch ResNet example setting the `JUICE_CFG_OVERRIDE` environment variable to the host, running the Juice server, to connect to:

~~~sh
JUICE_CFG_OVERRIDE='{"host": "192.168.1.2"}' /bin/sh ./juicify python3 pytorch/resnet.py
~~~
