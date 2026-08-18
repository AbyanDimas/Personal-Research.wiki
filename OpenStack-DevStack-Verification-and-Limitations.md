# OpenStack DevStack Lab: Verification and Limitations

## Post stack verification

Once both nodes finish stack.sh, run this from node01.

```
source /opt/stack/devstack/openrc admin admin
openstack compute service list
openstack network agent list
openstack hypervisor list
```

compute service list and hypervisor list should both show node02 as an active, up hypervisor. network agent list should show the L2 agent from node02 sitting alongside node01 L3 and DHCP agents.

If node02 does not show up in either output, the usual suspects are a typo in RABBIT_HOST or MYSQL_HOST in node02 local.conf, node01 firewall blocking port 5672 for RabbitMQ or port 3306 for MySQL from the LAN, or stack.sh on node02 starting before node01 fully finished.

## A note on SSH between the nodes

Worth calling out for anyone coming from a Kolla ansible or OpenStack Ansible background. There is no SSH keygen dance between the nodes. Ansible based deployments need passwordless SSH from a deploy host to every target because Ansible pushes configuration over SSH. DevStack does not work that way. Each node runs its own stack.sh locally, and the nodes only talk to each other over the network, through the host variables set in local.conf, SERVICE_HOST, RABBIT_HOST, and MYSQL_HOST.

SSH only becomes relevant later, when actually connecting into a running instance, and that is an OpenStack keypair, created through:

```
openstack keypair create --public-key ~/.ssh/id_rsa.pub mykey
```

not a host level ssh keygen between the two lab nodes.

## Known limitations of this setup

This setup is not persistent across reboot. DevStack does not manage its services with systemd unit files the way a production install would, so a reboot typically means re running or manually restarting services.

It runs below the documented minimum spec. 4GB per node sits under the stated floor for DevStack, so there is OOM risk without swap, and generally slower stack runs even with swap in place.

It has a single point of failure. All control plane services live on node01. If it goes down, node02 cannot schedule or manage instances even if its own compute resources are perfectly healthy.

It is not intended for production. The official documentation describes DevStack plainly as a tool designed for development and testing. It is flexible, but explicitly not meant for production use. Plaintext passwords in local.conf, wide open service ports, and no TLS by default all reflect that.

## Where to go from here

For understanding how OpenStack components talk to each other, how Nova hands off to Neutron for port creation, how Glance images get pulled during a boot, how the message bus ties everything together, this setup is enough. Hitting resource walls and restarting stack.sh more than once is not a failure state, it is part of the process.

For something meant to keep running and get poked at for months, 4GB is not enough. Bump to at least 8GB per node, or accept that DevStack itself, source installed, no HA, not meant to survive a reboot cleanly, was never going to be that thing anyway. For production adjacent patterns, Kolla ansible is the more realistic next step once the concepts click.

See the References page for the official sources used throughout this lab.