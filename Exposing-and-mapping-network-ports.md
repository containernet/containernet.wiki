If you want to expose and map network ports to the host machine using the Docker's management network, do:

```python
d1 = net.addDocker('d1',
                   ip='10.0.0.251',
                   dimage="ubuntu:trusty",
                   ports=[80, 9999],
                   port_bindings={80:80, 9999:9999},
                   publish_all_ports=True)
```

Note:
> You have to publish and expose the ports when using docker-py. (When you publish with docker run, the ports are implicitly exposed)


Result:
```bash
docker ps
ee2f5c41173d        ubuntu:trusty             "/bin/bash"              7 seconds ago       Up 6 seconds        0.0.0.0:9999->9999/tcp   mn.d1
```

One more note: There seems to be a small bug in docker-py (at least in the used version) that can cause the ordering of the port mapping to be mixed up. So you might need to try:

```python
 port_bindings={80:8888}
```

and

```python
 port_bindings={8888:80}
```

More complex examples (using UDP):

```python
ports=[(1111, 'udp'), 2222]

port_bindings={'1111/udp': 4567, 2222: None}
```

see also: https://docker-py.readthedocs.io/en/1.7.0/port-bindings/