Containers that should be executed within containernet need to fulfill the following requirements:

* `ifconfig` installed (e.g., Ubuntu `net-tools` package)
* `ip` installed (e.g., Ubuntu `iproute` package)
* The main entry point script **must not** block the shell.

The container should **not** have an entrypoint that _blocks_ e.g. that directly starts a server process in foreground. This would break Containernet's runtime configuration mechanisms. The process that should be started after the emulator has configured everything can be defined in a custom entry point script, as follows:

Dockerfile:
```Dockerfile
FROM ubuntu:xenial
MAINTAINER manuel.peuster@uni-paderborn.de

RUN	apt-get update && apt-get install -y \
	net-tools \
	iproute

# set entry point for emulator gatekeeper
ENV SON_EMU_CMD "echo Hello World!"

CMD ./my_entry_point.sh
```

my_entry_point.sh
```bash
#!/bin/bash

my-server-process &  # Mind the '&'

```