| add_Docker argument | Description | Type | Default | Possible Values
|---|---|---|---|---|
| name | | str | No default, Argument is required |
| ip | | str | '10.0.0.0' and counting up after every function call |
| mac | | str | macs can be set automaticaly, if Containernet_obj.autoSetMacs == True (which is by default False). Otherwise attribute does not exist - no default |
| cores | | str | can be set automaticaly, if Containernet_obj.autoPinCpus == True (which is by default False). Otherwise attribute does not exist - no default |
| dcmd | containers CMD command | str | ```"/bin/bash"``` | e. g. ```"python run_server.py"```
| dimage | Docker image | str | No default, Argument is required | tag or image ID
| cpu_quota | | | ```-1``` |
| cpu_period | | | ```None``` |
| cpu_shares | | | ```None``` |
| cpuset_cpus | | | ```None``` |
| mem_limit | | | ```None``` |
| memswap_limit | | | ```None``` |
| environment | | | ```{}``` |
| volumes | | | ```[]``` | e. g. ```["/home/user1/:/mnt/vol2:rw"]```
| tmpfs | | | ```[]``` | e. g. ```["/home/vol1/:size=3G,uid=1000"]```
| network_mode | | | ```None``` |
| publish_all_ports | | bool | ```True``` |
| port_bindings | key-value-pair represents a cointainers outer port binded to a port inside | dictionary | ```{}``` - no port_bindings |
| ports | port numbers to use | list of integers | ```[]``` - no ports |
| dns | | | ```[]``` |