# Containernet: libvirt support

Containernet 2.0 adds support to run full-featured VMs as hosts inside an emulated Containernet network. This is done by interfacing with `libvirt` to control the deployment of Qemu-based VMs. These features are available in a dedicated branch (`libvirt_support`) and are documented on this wiki page. VM integration should be considered as an experimental feature and feedback as well as contributions are very welcome.

---

## Example

```python
#!/usr/bin/env python2
"""
This example shows how to create a simple network with Libvirt-based hosts.
"""

from mininet.net import Containernet
from mininet.node import Controller
from mininet.cli import CLI
from mininet.log import setLogLevel, info

def topology():
    """Create a network with different node types, also utilizing Libvirt"""

    net = Containernet(controller=Controller)
    net.addController("c0")

    # normal Mininet host
    n1 = net.addHost("h1", ip='10.0.0.1')
    # Docker-based host
    n2 = net.addDocker('d1', ip='10.0.0.3', dimage="ubuntu:trusty")
    # Libvirt-based host (VM)
    n3 = net.addLibvirthost("vm1", ip='10.0.0.4', disk_image="/var/lib/images/ubuntu16.04.qcow2")

    info('*** Starting Switches and Links\n')
    s1 = net.addSwitch("s1")
    net.addLink(n1, s1)
    net.addLink(n2, s1)
    net.addLink(n3, s1)

    info('*** Starting network\n')
    net.start()

    CLI(net)

    info('*** Stopping network')
    net.stop()


if __name__ == '__main__':
    setLogLevel('info')
    topology()
```

---

## Installation

The installation process is similar to that of the default version of Containernet. The git
repository is available at and the `libvirt_support` branch has to be checked out:
<https://github.com/containernet/containernet/tree/libvirt_support>.

### Manual Installation on Ubuntu 16.04

This section describes the manual installation process of
Containernet 2.0 if you don't want to use the automated versions
described below. The last steps installs the package in the system. If
you want to develop for Containernet 2.0 change the last step to "make
develop\".

    ~# curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    ~# add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
    ~# apt-get -qq update
    ~# apt-get install apt-transport-https ca-certificates curl python-setuptools python-dev build-essential python-pip iptables software-properties-common qemu-kvm libvirt-bin libvirt-dev python-paramiko python-libvirt docker-ce
    ~# pip install pytest
    ~# pip install docker==2.0.2
    ~# pip install python-iptables
    ~# git clone https://github.com/containernet/containernet.git
    ~# cd containernet
    ~# git checkout -b libvirt_support origin/libvirt_support
    ~# make install

If you have a running installation of Containernet you only need to run
these commands.

    ~# apt-get install qemu-kvm libvirt-bin libvirt-dev python-paramiko python-libvirt
    ~# cd containernet
    ~# git pull origin master
    ~# git checkout -b libvirt_support origin/libvirt_support
    ~# make install

### Ansible

Ansible will create a basic installation of Containernet 2.0 on the bare
metal system. It automates the manual installation.

    ~# sudo apt-get install ansible git aptitude
    ~# git clone https://github.com/containernet/containernet.git
    ~# git checkout -b libvirt_support origin/libvirt_support
    ~# cd containernet/ansible
    ~# sudo ansible-playbook -i "localhost," -c local install.yml

### Vagrant

Vagrant will create a virtual machine that provides basic
Containernet 2.0 functionality. Keep in mind that this VM will run using
2GB of memory, so setups with multiple running VMs should not be
feasible. Also, hardware acceleration is turned off in the Vagrant VM,
and has to be enabled manually, so expect slow guest VMs.

    ~# git clone https://github.com/containernet/containernet.git
    ~# git checkout -b libvirt_support origin/libvirt_support
    ~# cd containernet
    ~# vagrant up
    ~# vagrant ssh

### Nested Docker Deployment

Using Containernet 2.0 in a Docker container is not supported, as there
can only be one hypervisor per running kernel. If you insist on
virtualizing Containernet 2.0 use the ansible installation for a VM that
provides similar functionality.

### AppArmor Specifics

Ubuntu 16.04 uses apparmor to provide enhanced security for its
processes. This interferes with Containernet 2.0 attaching interfaces to
running VMs. The following commands will completely disable apparmor for
libvirt! Only do this if you know what implications this will cause for
your system and never run these commands on productive systems!

    ~# sudo ln -s /etc/apparmor.d/usr.sbin.libvirtd /etc/apparmor.d/disable/usr.sbin.libvirtd 
    ~# sudo apparmor_parser -R usr.sbin.libvirtd

### Getting a Base Image

Sadly most automatic installation processes for Ubuntu 16.04 images are
flawed, and do not provide an automatically generated image. This may
change in future versions of Ubuntu, where this call should work:

    ~# apt-get install ubuntu-vm-builder
    ~# ubuntu-vm-builder kvm xenial --domain ubuntu16.04 --dest ubuntu16.04.qcow2 --user root --pass containernet --addpkg ifupdown2 --addpkg apache2 --addpkg openssh-server --addpkg iperf3 --libvirt qemu:///system

### Modifications for Ubuntu 16.04 Guests

This section describes which modifications are needed for guest to run
in a default environment. For Containernet 2.0 to work without
specifying credentials and specific interfaces the following has to be
set up. Either the VM needs SSH login for user 'root' with password
'containernet' or the SSH public key for user 'root' has to be added to
the VMs authorized\_keys file.

Also, modify the contents of */etc/network/interfaces* to include a
defined *ens31* interface, as Containernet will add this as management
interface. You should also remove other interface definitions, as this
could interfere with attaching emulated links. If you have disabled
predictable network interface naming then you have to define the
interface *eth0*.

    auto ens31
    iface ens31 inet dhcp

These changes also work with the OpenStack *cirros* images. These are
very small test images which can be used to run lightweight VMs.

### Running Containernet 2.0 on non-ubuntu Hosts

This section is given as a list of hints for problems you might face
when running Containernet 2.0 on non-ubuntu systems. You should not use
the provided install script by Mininet, as this can break your system.
Try to work through the Ubuntu manual installation and find the required
packages for your distribution. In addition to those packages you should
install open-vswitch, and depending on distribution the
ovs-testcontroller package. On some distributions it is needed that you
create a symlink for the ovs-controller, as Mininet is expecting this at
a fixed location.

``` {language="Bash"}
~# ln -s /usr/bin/ovs-controller /usr/bin/ovs-testcontroller
```

For the final installation step run:

``` {language="Bash"}
~# make mnexec
~# make develop
```

If you want to use different controllers you need to install them. The
Mininet installation script would install pox, nox, and floodlight.

### Containernet Custom Parameters

This section describes the custom parameters that can be passed to the
instantiation of the Containernet class. The parameters are used as
defaults for the instantiation of *LibvirtHost* nodes that need to be
set up using DHCP. With a custom name, the nodes will be instantiated in
the specified libvirt network, this network will not be set up for the
user.

\centering
  Parameter                     Type     Description                                                    Default
  ----------------------------- -------- -------------------------------------------------------------- --------------------
  **cmd\_endpoint**             String   Specifies the libvirt endpoint to use.                         "qemu:///system\"
  **mgmt\_dict**                Dict     Dict containing the configuration for the management network   
  **mgmt\_dict\['name'\]**      String   Name of the libvirt management network                         "mn.libvirt.mgmt\"
  **mgmt\_dict\['ip'\]**        String   IP address of the bridge of the libvirt management network.    "192.168.134.1\"
  **mgmt\_dict\['mac'\]**       String   MAC address of the bridge of the libvirt management network.   None
  **mgmt\_dict\['netmask'\]**   String   Netmask of the libvirt management network.                     "255.255.255.0\"

  : All parameters added to the instantiation of Containernet. Mininet
  parameters are also available.[]{label="tab:containernet-params"}

### LibvirtHost Custom Parameters

These are the possible parameters that can be passed to a *LibvirtHost*
in addition to the Mininet node parameters.

\centering
  Parameter                        Type      Description                                                                                                                                                                                                                            Default
  -------------------------------- --------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ------------
  **disk\_image**                  String    Path to the disk image to be used for the LibvirtHost. If empty a domain with name *name* will be used, unless domain\_name is set                                                                                                     "\"
  **domain\_name**                 String    If this is set, then an existing domain with the specified name will be used.                                                                                                                                                          None
  **use\_existing\_vm**            Boolean   Switch to override automatic detection of a defined domain should be used or a generated one. Not needed in most cases.                                                                                                                False
  **type**                         String    Used for the domain format string.                                                                                                                                                                                                     "kvm\"
  **login**                        Dict      This will be passed to paramiko for authentication. If SSH-keys are setup properly this is not needed.                                                                                                                                 
  **domain\_xml**                  String    If this is defined the used XML description will be used to instantiate the domain. If this is a path in the filesystem, the contents of the corresponding file will be used. Python string formatting placeholders can be utilized.   None
  **disk\_target\_dev**            String    Disk device string for the domain generation.                                                                                                                                                                                          "sda\"
  **disk\_target\_driver\_name**   String    Disk device driver name.                                                                                                                                                                                                               "qemu\"
  **disk\_target\_driver\_type**   String    Disk device type string.                                                                                                                                                                                                               "qcow2\"
  **os\_arch**                     String    Architecture of the domain.                                                                                                                                                                                                            "x86\_64\"
  **os\_machine**                  String    Type of machine in libvirt context.                                                                                                                                                                                                    "pc\"
  **os\_type**                     String    Defines hardware acceleration.                                                                                                                                                                                                         "hvm\"
  **emulator**                     String    Path to the QEMU emulator binary for the used architecture.                                                                                                                                                                            
  **memory**                       String    Amount of maximum memory dedicated to this domain in MB.                                                                                                                                                                               "1024\"
  **currentMemory**                String    Amount of memory currently assigned to this domain in MB.                                                                                                                                                                              "1024\"
  **features**                     String    Contains possible other features as an XML-string. Will be included in the domain features tag.                                                                                                                                        "\"
  **additional\_devices**:         String    Contains other devices as an XML-string. Will be included in the domain devices tag.                                                                                                                                                   "\"
  **vcpu**                         String    Currently assigned vCPUs. Max. vCPUs are detected by Containernet.                                                                                                                                                                     "1\"

\centering
  Parameter                         Type      Description                                                                                                                                                                                                        Default
  --------------------------------- --------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ ----------
  **transient\_disk**               Boolean   Disabled snapshotting and uses a transient disk instead. Currently not supported by qemu through libvirt.                                                                                                          "\"
  **snapshot**                      Boolean   If True, will snapshot the domain before modifying it in any way.                                                                                                                                                  True
  **restore\_snapshot**             Boolean   If True, will restore the snapshot that was made before the domain was integrated into the network.                                                                                                                True
  **snapshot\_disk\_image\_path**   String    The path where the snapshot will be stored. If not defined it will be stored next to the disk image.                                                                                                               None
  **use\_sudo**                     Boolean   Will call \"sudo -s\" when starting a shell in the VM. This needs sudo properly setup to preserve the environment and be without password.                                                                         False
  **keep\_running**                 Boolean   Will not terminate a domain when it is removed from the network.                                                                                                                                                   False
  **no\_check**                     Boolean   If True, Containernet will not check if the XML definition of the domain contains all needed features.                                                                                                             False
  **mgmt\_net\_at\_start**          Boolean   This option specifies if the management interface should be attached after the VM is started or already included in the original domain definition. If it is True, it will be included in the domain definition.   True
  **mgmt\_network**                 String    Name used for the management network inside libvirt.                                                                                                                                                               
  **mgmt\_ip**                      String    This option specifies the ip of the host in the mangement network. If you specify this IP it is assumed that the host is using a static address.                                                                   None
  **mgmt\_mac**                     String    This option specifies the mac address of the host in the mangement network. Usually not needed.                                                                                                                    None
  **mgmt\_net\_attached**           Boolean   This option specifies if the management network is already attached. This will only work in combination with *mgmt\_ip*                                                                                            False
  **mgmt\_pci\_slot**               String    Set a custom PCI slot for the management network. Max: \"0x1F\".                                                                                                                                                   \"0x1F\"

  : Custom parameters for the instantiation of a *LibvirtHost*. Mininet
  node parameters are also available.[]{label="tab:libvirthost-params"}

Examples for the parameters are provided in the following sections as
well as in
Section [\[sec:instantiation-methods\]](#sec:instantiation-methods){reference-type="ref"
reference="sec:instantiation-methods"}.

### Creating a new Node Type

If you want to add a new node type, for example to support *LXC*, you
can do this by utilizing inheritance. Create a child class of
*LibvirtHost* and change the constructor to your desired defaults. For
LXC, you should also overwrite the definition of the management
interface as shown and disable the snapshot feature. The described
configuration will only work if the *LXC* container that is instantiated
creates a SSH server that is reachable from the host.

``` {.python language="Python"}
class LXC(LibvirtHost):
    def __init__(self, name, **kwargs):
        DOMAIN_XML = """
        <domain type='{type}'>
            <name>{name}</name>
            <memory unit="MiB">{memory}</memory>
            <os>
                <type>{os_type}</type>
                <init>/bin/sh</init>
            </os>
            <vcpu current="{vcpu}">{cpumax}</vcpu>
            <clock offset='utc'/>
            <on_poweroff>destroy</on_poweroff>
            <on_reboot>restart</on_reboot>
            <on_crash>destroy</on_crash>
            <devices>
                <emulator>{emulator}</emulator>
                {mgmt_interface}
                <console type='pty' />
                {additional_devices}
            </devices>
        </domain>
        """
        self.INTERFACE_XML_MGMT = """
        <interface type="network">
            <mac address="{mgmt_mac}"/>
            <source network="{mgmt_network}"/>
        </interface>
        """
        LibvirtHost.__init__(self, name, domain_xml=DOMAIN_XML, snapshot=False, no_check=True, **kwargs)
```

This will only add the bare minimum of functionality and specifics like
snapshots should be turned off for *LXC*. Also, add the *no\_check*
parameter, or override the check\_domain method of *LibvirtHost*. For
libvirt related problems check <https://libvirt.org/drvlxc.html>.

### Adding a running VM that is reachable via SSH

If domain *vm2* is already defined and is reachable via SSH over, for
example, IP address "192.168.122.103\" you can use the following pattern
to add it to Containernet. This can drastically increase the speed of
domain integration.

``` {.python language="Python"}
net.addLibvirtHost("mn.vm2", domain_name="vm2", ip='192.168.10.4', mgmt_ip="192.168.122.103", mgmt_net_attached=True)
```

For even faster integration, avoid using snapshots as described in the
next section.

### Avoiding Snapshots

If you don't want to create snapshots of your domain, but still want the
original image to be unchangeable by a run of Containernet, you can
define a backingfile for a domain in libvirt. This example creates a new
image file for a disk at */srv/images/ubuntu16.04.qcow2*. All changes
will be written to */srv/images/vm1.img*.

``` {language="Bash"}
qemu-img create -f qcow2 -o backing_file=/srv/images/ubuntu16.04.qcow2 /srv/images/vm1.img
```

And in Containernet use this call.

``` {.python language="Python"}
net.addLibvirtHost("vm1", ip='192.168.10.4', disk\_image="/srv/images/vm1.img", snapshot=False)
```

This basically creates the snapshot preemptively. If you still want to
use snapshots you can omit the *snapshot=False*. Remember that using
this setup or snapshots can dramatically decrease disk performance on
non-SSD disks. Even with SSDs this can reduce throughput as multiple
layers have to be traversed for disk access. If you opt to use this
pattern, maybe you should utilize the *keep\_running* parameter, or else
Containernet will shut down the VM at termination.

### "Mapping\" Folders into Guests

As VMs do not provide an easy[^1] way to map folders into them,
Containernet 2.0 supplies such a function. It is not a mapping, but a
simple function to move files into a VM and later extract them. For
example, to move the files from */tmp/vm1)* to the */home/vm1* folder on
the guest, you have to setup the guest like this.

``` {.python language="Python"}
net.addLibvirtHost("vm1", ip="192.168.10.4", privateDirs=[("/tmp/vm1", "/home/vm1")])
```

Not existing directories will be created for you. At termination of a
guest, all files will be copied out of the guest onto your host file
system.

### Applying Resource Limits

Resource limit should be applied through the *updateCpuLimit* method of
*LibvirtHost*. The switch *use\_libvirt* can be used to apply the limits
by settings cgroups manually or utilizing libvirt. This switch will be
deprecated once a newer version of libvirt is supported that supports
limiting the global quota.

The following snippet utilizes the compatibility switch for Ubuntu 16.04
that enables a global limit. It sets the CPU quota to 150%.

``` {.python language="Python"}
v1 = net.addLibvirtHost("vm1")
v1.updateCpuLimit(cpu_quota=150000, cpu_period=100000, use_libvirt=False)
```

[^1]: A general setup for CIFS/NFS is out of scope for this thesis. If
    you want to use such a feature you have to set it up yourself.
