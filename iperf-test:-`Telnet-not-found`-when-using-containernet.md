Symptom: When running `net.iperf((d1,d2))` an error is encountered of the form: `Telnet not found`. 

This is requires two changes work-around. 

The first is that the containers must have `iperf`, `telnet` and `telnetd` installed.

The second is that the `inetd` service must be started manually on each container.

An example of this for `ubuntu:xenial` is below:

Dockerfile:
```
FROM ubuntu:xenial

RUN apt update && apt install -y \
        net-tools \
        iputils-ping \
        iproute2 \
        telnet telnetd \
        iperf
```

Example test code:
```
from mininet.net import Containernet
from mininet.node import Controller
from mininet.cli import CLI
from mininet.link import TCLink
from mininet.log import info, setLogLevel
setLogLevel('info')

net = Containernet(controller=Controller)
info('*** Adding controller\n')
net.addController('c0')
info('*** Adding docker containers\n')
d1 = net.addDocker('d1', ip='10.0.0.251', dimage="cjen1/iperf")
d2 = net.addDocker('d2', ip='10.0.0.252', dimage="cjen1/iperf")

d1.cmd("service openbsd-inetd start")
d2.cmd("service openbsd-inetd start")

info('*** Adding switches\n')
s1 = net.addSwitch('s1')
s2 = net.addSwitch('s2')
info('*** Creating links\n')
net.addLink(d1, s1)
net.addLink(s1, s2, cls=TCLink, delay='100ms', bw=1)
net.addLink(s2, d2)
info('*** Starting network\n')
net.start()
info('*** Testing connectivity\n')
net.ping([d1, d2])

net.iperf((d1,d2), port=23)

info('*** Stopping network')
net.stop()
```

The other thing to note is that by default the test uses port 5001, which is not open by default, however port 23 does work.