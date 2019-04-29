Containernet is backward compatible to Mininet and can thus be used together with MaxiNet. However, this use cases is not continuously tested and we do not have any documentation available right now.

Thanks to the GitHub user [emersonbarea](https://github.com/emersonbarea) we start to collect some inputs to build a better documentation of the use case on this wiki page.

## Inputs from [emersonbarea](https://github.com/emersonbarea)

First of all, you need to edit maxinet.py file to import Docker from mininet.node class to MaxiNet support Containernet Docker objects:

```vi  /usr/local/lib/python2.7/dist-packages/MaxiNet-1.2-py2.7.egg/MaxiNet/Frontend/maxinet.py```
original code:
```from mininet.node import RemoteController, UserSwitch```
edited code:
```from mininet.node import RemoteController, UserSwitch, Docker```

Then you need convert the ```cls``` string value parameter received from Mininet API to object to be called by method addHost in ```Worker``` class:

```vi  /usr/local/lib/python2.7/dist-packages/MaxiNet-1.2-py2.7.egg/MaxiNet/Frontend/maxinet.py```
original code:
```    
        class Worker(object):
            def addHost(self, name, cls=None, **params):
                return self.mininet.addHost(name, cls, **params)
```
edited code:
```    
        class Worker(object):
            def addHost(self, name, cls=None, **params):
                if cls == 'Docker':
                    cls = eval(cls)
                return self.mininet.addHost(name, cls, **params)
```

and create a Docker container in Mininet API.

Here I put an example:

```
#!/usr/bin/python2

from mininet.topo import Topo
from mininet.node import OVSSwitch

from MaxiNet.Frontend import maxinet
from MaxiNet.tools import Tools

# create topology
topo = Topo()

# start cluster
cluster = maxinet.Cluster(minWorkers=1, maxWorkers=1)

# start experiment on cluster
exp = maxinet.Experiment(cluster, topo, switch=OVSSwitch)
exp.setup()

print('****Setting up topology part 1')

print('Creating switches s1 (on worker1) and s2 (on worker2) ...')
exp.addSwitch("s1", dpid="00:00:00:00:00:00:00:01", wid=0)
exp.addSwitch("s2", dpid="00:00:00:00:00:00:00:02", wid=0)

print('Adding hosts h1 in s1 (MaxiNetWorker 0) and h2 in s2 (MaxiNetWorker 2...')
exp.addHost('h1', cls='Docker', ip=Tools.makeIP(1), max=Tools.makeMAC(1), dimage='ubuntu:trusty', pos='s1')
exp.addHost('h2', cls='Docker', ip=Tools.makeIP(2), max=Tools.makeMAC(2), dimage='ubuntu:trusty', pos='s2')

print('Connecting h1 - s1 and h2 - s2 ...')
exp.addLink("h1", "s1", autoconf=True)
exp.addLink("h2", "s2", autoconf=True)

print('Connecting s1 - s2 ...')
exp.addLink("s1", "s2", autoconf=True)

maxinet.Experiment.CLI(exp, None, None)

print('****Closing all')
exp.stop()
```

but, unfortunately, I'm having problems with commands link ping in Mininet API. When I try to use ```h1 ping 10.0.0.2``` the terminal brakes and I need to use ctrl + c to kill Mininet execution. To test my topology I need to use docker console (```docker exec -it mn.h1 bash```) to ping.

## Further inputs

