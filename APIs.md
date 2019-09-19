| add_Docker argument | Description | Type | Default | Possible Values
|---|---|---|---|---|
| name | hostname of the container | str | No default, Argument is required |
| ip | Hosts IP. More accurate - IP of the default inteface `hostname-eth0` | str | `'10.0.0.0'` and counting up after every function call | e. g. `"10.0.0.251"`
| mac | mac address of the default inteface | str | macs can be set automaticaly, if Containernet_obj.autoSetMacs == True (which is by default False). Otherwise attribute does not exist - no default | e. g. `"00:00:00:00:00:01"`
| cores | | str | can be set automaticaly, if Containernet_obj.autoPinCpus == True (which is by default False). Otherwise attribute does not exist - no default |
| dcmd | containers CMD command | str | ```"/bin/bash"``` | e. g. ```"python run_server.py"```
| dimage | Docker image | str | No default, Argument is required | tag or image ID
| cpu_quota | | | ```-1``` |
| cpu_period | | | ```None``` |
| cpu_shares | | | ```None``` |
| cpuset_cpus | | | ```None``` |
| mem_limit | | | ```None``` |
| memswap_limit | | | ```None``` |
| environment | Set environment variables with a dict: key=<variablename:str>, values=<value of variable> | dict | ```{}``` | `{"var1": "value1", "var2": 5}`
| volumes | See [Docker: Volumes](https://docs.docker.com/storage/volumes/) and [CN-Wiki: Getting Started: Volumes](https://github.com/containernet/containernet/wiki/Tutorial:-Getting-Started#volumes). | list of strs | ```[]``` | e. g. ```["/home/user1/:/mnt/vol2:rw"]```, ```["volume1:/mnt/vol2:rw"]``` 
| tmpfs | | | ```[]``` | e. g. ```["/home/vol1/:size=3G,uid=1000"]```
| network_mode | | | ```None``` |
| publish_all_ports | | bool | ```True``` | `True` or `False`
| port_bindings | key-value-pair represents a cointainers outer port binded to a port inside | dictionary | ```{}``` - no port_bindings |
| ports | port numbers to use | list of integers | ```[]``` - no ports |
| dns | | | ```[]``` |