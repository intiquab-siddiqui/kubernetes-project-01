# 03 — Kubernetes Installation

**Project:** Kubernetes Project 01  
**Author:** Intiquab Siddiqui

## Kubernetes Components

The following Kubernetes components were installed on all three nodes:

- kubeadm
- kubelet
- kubectl

### kubeadm

`kubeadm` is used to create and configure the Kubernetes cluster.

### kubelet

`kubelet` is the Kubernetes node agent. It runs on every node and communicates with the Kubernetes control plane.

### kubectl

`kubectl` is the command-line tool used to communicate with the Kubernetes API Server.

---

## Verify kubeadm

```bash
kubeadm version




Expected version:

v1.37.0
Verify kubelet
kubelet --version

Expected:

Kubernetes v1.37.0
Verify kubectl
kubectl version --client

Expected:

Client Version: v1.37.0
Enable kubelet

Run on all nodes:

sudo systemctl enable kubelet

Check the service:

sudo systemctl status kubelet

The kubelet service is enabled so that it starts automatically with the system.

Kubernetes Version Used

The final cluster was running:

Kubernetes v1.37.0

All three nodes used the same Kubernetes version:

k8s-master    v1.37.0
k8s-worker1   v1.37.0
k8s-worker2   v1.37.0
Installation Complete

At this stage:

kubeadm    → Cluster administration
kubelet    → Node agent
kubectl    → Kubernetes CLI

were installed and ready for cluster initialization.
