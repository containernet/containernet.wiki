### What is the purpose of this page?

This page contains a collection of questions and answers that appeared, e.g., in the project's [Gitter support channel](https://gitter.im/containernet/Lobby). It is a try to make the results more persistent and easier to find for other users.

---

### How do I manually set MAC addresses?

#### For the first (default) interface of a container?

```python
d2 = net.addDocker('d2', ip='10.0.0.252', mac="00:00:00:00:00:02", dimage="ubuntu:trusty")
```

#### For additional interfaces of a container?

```python
net.addLink(d1, s2, params1={"ip": "192.168.1.1/24"}, addr1="00:00:00:00:00:01”)
```

---

### How do I expose multiple ports of a container?

Say you want to export `2222/TCP` and `4567/UDP` mapped to `1111/UDP`, do:

```python
d1 = net.addDocker('d1', ip='10.0.0.251', dimage="ubuntu:trusty",
                   ports=[(1111, 'udp'), 2222],
                   port_bindings={
                       '1111/udp': 4567,
                       2222: 2222
})
```

Also see [this page](https://github.com/containernet/containernet/wiki/Exposing-and-mapping-network-ports).

---

### How do I add shared volumes to my experiment's containers?

```python
d1 = net.addDocker('d1', ip='10.0.0.251', dimage="ubuntu:trusty",
                   volumes=["/host/directory:/container/directory”)
```

---

### How to limit the max. memory of containers?

```python
d1 = net.addDocker('d1', 
    ip='10.0.0.251’,
    dimage="ubuntu:trusty”,
    mem_limit='512m', 
    memswap_limit='1024m')
```

---

### How do I pass environment variables to containers?

```python
d1 = net.addDocker('d1', 
        ip='10.0.0.251’,
        dimage="ubuntu:trusty”,
        environment={"var1": "value1", "var2": 5})
```


### How to set IPC/devices properties in the containers?

see [this example](https://github.com/containernet/containernet/blob/ce836643841db23b977d2699da74983f61f0f15d/examples/containernet_example_ipc.py#L17).

```python
d1 = net.addDocker(
    'd1', ip='10.0.0.251',
    dimage="ubuntu:trusty",
    ipc_mode="shareable",
    devices=["/dev/net/tun"])  # share IPC
d2 = net.addDocker(
    'd2', ip='10.0.0.252',
    dimage="ubuntu:trusty",
    ipc_mode="container:mn.d1",
    devices=["/dev/net/tun"])  # use IPC of other container
```