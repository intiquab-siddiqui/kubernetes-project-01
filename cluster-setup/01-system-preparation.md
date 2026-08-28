# 01 — System Preparation

**Project:** Kubernetes Project 01  
**Author:** Intiquab Siddiqui

## Environment

This project was built using three AWS EC2 instances.

| Node | Role | Private IP |
|---|---|---|
| k8s-master | Control Plane | 172.31.33.247 |
| k8s-worker1 | Worker Node | 172.31.35.101 |
| k8s-worker2 | Worker Node | 172.31.39.215 |

## Operating System

Ubuntu 26.04.1 LTS

## Architecture

x86_64 / amd64

## Verify Operating System

```bash
cat /etc/os-release






Or:

cat /etc/os-release | grep -E 'PRETTY_NAME|VERSION_ID|VERSION_CODENAME'

Expected:

PRETTY_NAME="Ubuntu 26.04.1 LTS"
VERSION_ID="26.04"
VERSION_CODENAME=resolute
Verify CPU Architecture
uname -m

Expected:

x86_64
Verify Hostname
hostname

Expected:

k8s-master

or:

k8s-worker1

or:

k8s-worker2
Enable IP Forwarding

Kubernetes networking requires IP forwarding.

Check:

cat /proc/sys/net/ipv4/ip_forward

The value must be:

1

During the first kubeadm init attempt, the following error occurred:

[ERROR FileContent--proc-sys-net-ipv4-ip_forward]:
/proc/sys/net/ipv4/ip_forward contents are not set to 1

IP forwarding was enabled before continuing with Kubernetes initialization.

Node Preparation Complete

At this stage all three EC2 instances were prepared for:

containerd installation
Kubernetes installation
control-plane initialization
worker-node joining


