Welcome to the Containernet Wiki. 

# Container Requirements

Containers that should be executed within Containernet should fulfill the following requirements:

* `bash` installed (for Alpine Linux based images, `apk add bash`)
* `ip` installed (e.g., Ubuntu `iproute` package)
* `ping` installed (e.g., Ubuntu `iputils-ping` package)
* The main entry point script **must not** block the shell.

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

## Tested Images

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

We are always looking for example container images that use other base images, e.g., other distributions or versions. To test and contribute your example container image, follow these steps:

1. Create `Dockerfile.distro.version` in this [folder](https://github.com/containernet/containernet/tree/master/examples/example-containers).
2. Extend your Dockerfile to automatically install everything needed to make the created image compatible to Containernet, e.g., install `net-tools, iproute, iputils-ping`. The Dockerfile has to end with `CMD /bin/bash`.
3. Add your Dockerfile to [`build.sh`](https://github.com/containernet/containernet/blob/master/examples/example-containers/build.sh) and run it.
4. Add your Dockerfile to the test topology [`containernet_container_test.py`](https://github.com/containernet/containernet/blob/master/examples/containernet_container_test.py) (`addDocker`, `addLink`, `net.ping`).
5. Run `sudo python containernet_container_test.py` to finally check your image.
6. Create a PR with your changes.

# Exposing and mapping ports

You can simply expose and map network ports to the host machine using Docker's management network. The format to pass port bindings is opposite to that of the Docker CLI. For example, to open the container port `80` and map it to the host port `3000`, you should use:

```python
d1 = net.addDocker(dimage="ubuntu:trusty",
                   ports=[80],
                   port_bindings={80: 3000})
```

The `ports` parameter tells Docker to open port `80` of the container and the `port_bindings` parameter provides the actual mapping.

For more granular options such as specifying the port protocol, refer to the corresponding [section in the Docker SDK for Python reference](https://docker-py.readthedocs.io/en/stable/api.html#docker.api.container.ContainerApiMixin.create_container).

# API

## Method `Containernet.addDocker`

| argument | Description | Type | Default | Possible Values
|---|---|---|---|---|
| name | hostname of the container | str | No default, Argument is required |
| ip | IP of the default inteface `hostname-eth0` | str | `'10.0.0.0'` and counting up after every function call | e. g. `"10.0.0.251"`
| mac | mac address of the default inteface | str | does not exist, see below | e. g.<br>`"00:00:00:00:00:01"`
| cores | | str | does not exist, see below  |
| dcmd | containers CMD command | str | ```"/bin/bash"``` | e. g.<br>```"python run_server.py"```
| dimage | Docker image | str | No default, Argument is required | tag or image ID
| cpu_quota | Limit CPU CFS (Completely Fair Scheduler) quota | int | ```-1``` |
| cpu_period | Limit CPU CFS (Completely Fair Scheduler) period | int | ```None``` |
| cpu_shares | CPU shares (relative weight) | int | ```None``` |
| cpuset_cpus | CPUs in which to allow execution | str | ```None``` |
| mem_limit | Memory limit | str or int | ```None``` |
| memswap_limit | Total memory (memory + swap), -1 to | str or int | ```None``` |
| environment | Set environment variables | dict | ```{}``` | `{"var1": "value1", "var2": 5}`
| storage_opt | Storage driver options for the container (require [storage drivers](https://docs.docker.com/storage/storagedriver/select-storage-driver/)) | dict | `{}` | ```{"size": "2G"}```
| volumes | See [Docker: Volumes](https://docs.docker.com/storage/volumes/) and [CN-Wiki: Getting Started: Volumes](https://github.com/containernet/containernet/wiki/Tutorial:-Getting-Started#volumes). | list of strs | ```[]``` | e. g. ```["/home/user1/:/mnt/vol2:rw"]```, ```["volume1:/mnt/vol2:rw"]``` 
| tmpfs | Temporary filesystems to mount, as a dictionary mapping a path inside the container to options for that path | list | ```[]``` | e. g. ```["/home/vol1/:size=3G,uid=1000"]```
| network_mode | -``bridge`` Create a new network stack for the container on the bridge network.<br>- ``none`` No networking for this container.<br>- ``container:<name\|id>`` Reuse another container's network stack.<br>- ``host`` Use the host network stack. | str | ```None``` | `bridge`,<br>`none`,<br>`container:<name\|id>` and<br>`host`
| publish_all_ports | Publish all ports to the host. | bool | ```True``` | `True` or `False`
| port_bindings | key-value-pair represents a containers outer port binded to a port inside | dictionary | ```{}``` - no port_bindings | e. g. {80: 8000, 5001:5001} 
| ports | port numbers to use | list of integers | ```[]``` - no ports | e. g. [80, 5001]
| dns | Set custom DNS servers. | list | ```[]``` |
| ipc_mode | Set the IPC mode for the container. | str | ```None``` | See [Docker Reference](https://docs.docker.com/engine/reference/run/#ipc-settings---ipc).
| devices | Expose host devices to the container, as a list of strings in the form `<path_on_host>:<path_in_container>:<cgroup_permissions>`. | list | `[]` | See [Docker Reference](https://docs.docker.com/engine/reference/run/#runtime-privilege-and-linux-capabilities).
| cap_add | Add kernel capabilities. | list | `[]` | e.g. `["sys_admin", "mknod"]`
| sysctls | Kernel parameters to set in the container. | dict | `{}` | See [Docker Reference](https://docs.docker.com/engine/reference/commandline/run/#configure-namespaced-kernel-parameters-sysctls-at-runtime).
| build_params | Passed to build function of the Docker-Low-level-API. Any parameters of that function can be set in this dict. See https://docker-py.readthedocs.io/en/stable/api.html#module-docker.api.build | dict | ```{}``` | ```{"dockerfile": "Dockerfile.server", <br> "path": example_containers/image1/}```

Note for arguments `mac` and `cores`:
* macs can be set automaticaly, if `Containernet_obj.autoSetMacs == True` (which is by default False). Otherwise attribute does not exist if not set explitcitly
* cores can be set automaticaly, if `Containernet_obj.autoPinCpus == True` (which is by default False). Otherwise attribute does not exist

Note for argument `build_params`:
* if `"path"` is not set `build_params` will be ignored, as it is not set
* `build_params["tag"]` is not set, it is set to `dimage`
* in current version it works only with tags, not with image IDs, so either `dimage` or `build_params["tag"]` must be set, otherwise an error will be raised
* `build_params["tag"]` overwrites `dimage`
* if the Dockerfile is not named just `Dockerfile`, `build_params["dockerfile"]` must be set

## Other methods

Please see the [Mininet Documentation](https://github.com/mininet/mininet/wiki/Introduction-to-Mininet#creating) for information on `addLink`, `addSwitch` and other methods.