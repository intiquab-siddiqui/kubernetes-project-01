# 02 — Containerd Setup

**Project:** Kubernetes Project 01  
**Author:** Intiquab Siddiqui

## Why Containerd?

Kubernetes needs a container runtime to run containers on worker and control-plane nodes.

For this project, I used:

```text
containerd



Verify Containerd Installation

Run on all three nodes:

containerd --version

The Kubernetes cluster later reported the runtime as:

containerd://2.2.2
Enable Containerd
sudo systemctl enable containerd
Restart Containerd
sudo systemctl restart containerd
Check Containerd Status
sudo systemctl status containerd

Or:

sudo systemctl is-active containerd

Expected:

active
Containerd Verification

Containerd was successfully installed and running on:

k8s-master
k8s-worker1
k8s-worker2
Kubernetes Runtime

After the Kubernetes cluster was created, the runtime was verified with:

kubectl get nodes -o wide

The final output showed:

CONTAINER-RUNTIME
containerd://2.2.2

This confirmed that Kubernetes was using containerd as its container runtime.


