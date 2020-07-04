Containers that should be executed within containernet need to fulfill the following requirements:

* `bash` installed (for Alpine Linux based images, `apk add bash`)
* ~~`ifconfig` installed (e.g., Ubuntu `net-tools` package)~~
  * 2019-03: **Attention!** Containernet now uses the `ip` command. To list all addresses  `ip addr`
* `ip` installed (e.g., Ubuntu `iproute` package)
* `ping` installed (e.g., Ubuntu `iputils-ping` package)
* The main entry point script **must not** block the shell.

~~The container should **not** have an `ENTRYPOINT` definition. This would break Containernet's runtime configuration mechanisms. The process that should be started after the emulator has configured everything can be defined in a custom entry point script.~~

- [PR#104](https://github.com/containernet/containernet/pull/104) adds support for `ENTRYPOINT` fields in the Dockerfile.

An example Dockerfile to build a `alpine:latest`, compatible container:

```Dockerfile
FROM alpine:latest
  
RUN apk add --update --no-cache \
        bash \
        tcpdump \
        iperf \
        busybox-extras \
        iproute2 \
        iputils

CMD /bin/bash
~             
```        

To build a Dockerfile image run 
```
docker build . -t your_custom_image_name
```

An example Dockerfile to build a `ubuntu:xenial`-based, compatible container:

```Dockerfile
FROM ubuntu:xenial
MAINTAINER manuel.peuster@uni-paderborn.de

RUN apt-get update && apt-get install -y \
    net-tools \
    iputils-ping \
    iproute

CMD ./my_entry_point.sh
```

my_entry_point.sh:
```bash
#!/bin/bash

echo "Starting the actual process ... "
my-server-process &  # Mind the '&'
echo "...done."

```

## Container image compatibility

There are plenty [example Dockerfiles](https://github.com/containernet/containernet/tree/master/examples/example-containers) for different base images that are compatible with Containernet. The compatibility of the containers is checked with [this](https://github.com/containernet/containernet/blob/master/examples/containernet_container_test.py) script.

The following base images have been tested with Containernet:

| name | status | additional packages required
|---|---|---|
| [`ubuntu:trusty`](https://github.com/containernet/containernet/blob/master/examples/example-containers/Dockerfile.ubuntu1404) | works | |
| [`ubuntu:xenial`](https://github.com/containernet/containernet/blob/master/examples/example-containers/Dockerfile.ubuntu1604) | works | net-tools, iproute, iputils-ping |
| [`ubuntu:bioinic`](https://github.com/containernet/containernet/blob/master/examples/example-containers/Dockerfile.ubuntu1804) | works | net-tools, iproute2, iputils-ping |
| [`centos:6`](https://github.com/containernet/containernet/blob/master/examples/example-containers/Dockerfile.centos6)| works | net-tools, iputils |
| [`centos:7`](https://github.com/containernet/containernet/blob/master/examples/example-containers/Dockerfile.centos7) | works | net-tools, iputils-ping |
| `cirros:latest` | incompatible (bash missing) |  |

### Call for contributions

We are always looking for example container images that use other base images, e.g., other distributions or versions. To  test and contribute your example container image, follow these steps:

1. Create `Dockerfile.distro.version` in this [folder](https://github.com/containernet/containernet/tree/master/examples/example-containers).
1. Extend your Dockerfile to automatically install everything needed to make the created image compatible to Containernet, e.g., install `net-tools, iproute, iputils-ping`. The Dockerfile has to end with `CMD /bin/bash`.
1. Add your Dockerfile to [`build.sh`](https://github.com/containernet/containernet/blob/master/examples/example-containers/build.sh) and run it.
1. Add your Dockerfile to the test topology [`containernet_container_test.py`](https://github.com/containernet/containernet/blob/master/examples/containernet_container_test.py) (`addDocker`, `addLink`, `net.ping`).
1. Run `sudo python containernet_container_test.py` to finally check your image.
1. Create a pull request with your changes.
1. (Ask me for a beer if we meet at a conference or workshop ;-))