Containers that should be executed within containernet need to fulfill the following requirements:

* `ifconfig` installed (e.g., Ubuntu `net-tools` package)
* `ip` installed (e.g., Ubuntu `iproute` package)
* `ping` installed (e.g., Ubuntu `iputils-ping` package)
* The main entry point script **must not** block the shell.

The container should **not** have an entrypoint that _blocks_ e.g. that directly starts a server process in foreground. This would break Containernet's runtime configuration mechanisms. The process that should be started after the emulator has configured everything can be defined in a custom entry point script.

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

There are plenty [example Dockerfiles]() for different base images that are compatible with Containernet. The compatibility of the containers is checked with [this] script.

The following base images have been tested with Containernet:

| name | status | additional packages required
|---|---|---|
| `ubuntu:trusty` | works | |
| `ubuntu:xenial` | works | net-tools, iproute, iputils-ping |
| `ubuntu:bioinic` | works | net-tools, iproute2, iputils-ping |
| `centos:6`| works | net-tools, iputils |
| `centos:7` | works | net-tools, iputils-ping |
| `cirros:latest` | incompatible (bash missing) |  |

### Call for contributions

We are always looking for example container images that use other base images, e.g., other distributions or versions. To  test and contribute your example container image, follow these steps:

1. Create `Dockerfile.distro.version` [here]()
1. Extend your Dockerfile to automatically install everything needed to make the created image compatible to Containernet, e.g., install `net-tools, iproute, iputils-ping`. The Dockerfile has to end with `CMD /bin/bash`.
1. Add your Dockerfile to [`build.sh`]() and run it
1. Add your Dockerfile to the test topology [`containernet_container_test.py`]() (`addDocker`, `addLink`, `net.ping`)
1. Run `sudo python containernet_container_test.py` to finally check your image
1. Create a pull request with your changes
1. (and ask me for a beer if we meet at a conference or workshop ;-))