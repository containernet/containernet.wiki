# Vagrant-based VM creation

## There are two different ways to use Vagrant.

### 1. in the Containernet directory

If you run the following commands in the cloned repository.
```bash
$ vagrant up
$ vagrant ssh
```
You will get a VM that has the full directory structure sync with `/home/ubuntu/containernet`. If you want to contribute to the Containernet project. This is probably what you want.

### 2. in a separate directory

If you want to use Containernet as a dependancy in your own project. You can use:
```bash
$ curl https://raw.githubusercontent.com/containernet/containernet/master/StandaloneVagrantfile -o Vagrantfile
```
to download the `StandaloneVagrantfile`, which is automatically renamed to `Vagrantfile` by the curl command. This `Vagrantfile` will download all required parts needed to get up and running. This means your project structure stays slim.

To start the VM just run
```bash
$ vagrant up
```
After the VM has started, you can use the following command to login as `root`.
```bash
$ vagrant ssh
```
This is needed because mininet needs full access. If you use PyCharm Professional you can use the created VM as a remote interpreter.