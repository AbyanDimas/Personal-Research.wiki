# Personal Research Journal

Just a place for my personal study notes, commands, and random technical experiments

## Linux

### Monitoring & Processes

- [Monitoring System](Linux-Monitoring-System) - CPU, RAM, disk, network traffic, and CloudWatch vs OS metrics
- [Managing System Processes](Linux-Managing-Processes) - ps, journalctl, dmesg, kill/killall, and systemd units

### Users, Permissions & Links

- [Working with Users and Groups](Linux-Users-and-Groups) - /etc/passwd, sudo best practices, useradd, groupadd, and EC2 SSH access
- [Object Permissions & Symlinks](Linux-Permissions-and-Symlinks) - numeric chmod notation, chown, and symbolic links

### Security

- [Hardening Your Server](Linux-Server-Hardening) - patching, nmap port checks, Security Groups, AppArmor/SELinux, and auditd
- [Data Encryption](Linux-Data-Encryption) - AWS EBS/KMS encryption, LUKS cryptsetup, and GPG

### Labs

- [Linux Lab Scripts](Linux-Lab-Scripts) - bash scripts for health checks, user/group setup, and hardening audits

## OpenStack

### Overview

- [Architecture & Topology](Architecture-and-Topology) - multi-node DevStack topology, control-plane vs compute split, and AMQP/SQL RPC flow
- [Environment & Setup](Environment-and-Setup) - Ubuntu 24.04 LTS prep, 8GB swap sizing, stack user permissions, and local.conf specs
- [DevStack Lab Notes](DevStack-Lab-Notes) - real-world homelab notes on constrained hardware

### Core Services

- [Keystone](Keystone-Identity) - Fernet tokens, key rotation, system-scoped vs project-scoped RBAC, and service tokens
- [Nova & Placement](Nova-and-Placement-Compute) - instance boot workflow, scheduler filters, and Placement resource providers
- [Neutron & OVN](Neutron-and-OVN-Networking) - OVN software-defined networking, Geneve encapsulation, distributed routing, and single-NIC br-ex
- [Glance & Cinder](Glance-and-Cinder-Storage) - image formats (RAW vs QCOW2), block storage lifecycle, and LVM loopback driver

### Operations & Labs

- [Troubleshooting & Diagnostics](Troubleshooting-and-Diagnostics) - OOM prevention, AMQP heartbeat tuning, systemd services, and OVN DB sync
- [Kolla-Ansible](Kolla-Ansible-Multi-Node) - containerized multi-node deployment with Docker/Podman, HAProxy VIP, and Ansible
- [Lab Scripts & Configs](Lab-Automation-Assets) - DevStack bootstrap scripts and low-memory local.conf recipes
