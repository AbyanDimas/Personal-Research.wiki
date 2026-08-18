# OpenStack DevStack Lab: Prerequisites and Environment Setup

Before touching local.conf on either node, three things need to be in place. Swap, a non root stack user, and a local clone of DevStack. All three steps below run identically on both nodes unless noted.

## Pre flight network check

Confirm the network layout on each node first.

```
ip a
ip route
cat /etc/netplan/*.yaml
```

Confirm the interface name, the gateway, and that no second NIC is available. This determines whether br ex needs to share the management interface. In this lab it does, since both nodes only expose ens3.

## Swap configuration

4GB per node is below the recommended minimum of 8GB for DevStack. This is not a soft suggestion. RabbitMQ, MySQL, and the neutron server process alone can use more than 2GB during the initial stack.sh run, before a single instance has even been created. Without swap, the OOM killer picks a victim mid stack, usually nova conductor or neutron server, leaving a partially initialized environment that looks broken in ways that have nothing to do with the actual configuration.

For context, official OpenStack hardware guidance for a bare proof of concept environment lists a floor of one processor, 4GB memory, and 5GB storage for a controller node, and one processor, 2GB memory, and 10GB storage for a compute node. That is for OpenStack services alone. Running DevStack itself on top of that same budget, with git clones, pip installs, and source built services, leaves no margin, which is why swap is non negotiable here.

```
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

It is not elegant, and swap thrashing will slow everything down, but it is the difference between a stack that finishes and one that dies halfway through with a cryptic error fifteen minutes in.

## Non root stack user

DevStack refuses to run as root on purpose. It makes substantial, system altering changes, and the project deliberately forces a dedicated non root account so it cannot accidentally be pointed at a machine that matters. The official documentation is explicit that DevStack should be run as a non root user with sudo enabled, and recommends creating a separate stack user if not using a cloud image that already has one.

```
sudo useradd -s /bin/bash -d /opt/stack -m stack
echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack
sudo chmod 0440 /etc/sudoers.d/stack
sudo chmod 755 /opt/stack
```

That last chmod matters more on Ubuntu than it looks. Recent Ubuntu releases create the home directory with 750 permissions instead of world readable, which causes obscure failures later in the run if left alone.

## Clone DevStack

```
git clone https://opendev.org/openstack/devstack /opt/stack/devstack
sudo chown -R stack:stack /opt/stack/devstack
```

Once this is done on both nodes, move on to the Installation and Configuration page to write the local.conf files and run stack.sh.