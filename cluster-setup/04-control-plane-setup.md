# 04 — Control Plane Setup

**Project:** Kubernetes Project 01  
**Author:** Intiquab Siddiqui

## Control Plane Node

The Kubernetes control plane was created on:

```text
k8s-master
Private IP: 172.31.33.247



Initialize the Kubernetes Control Plane

Run on k8s-master:

sudo kubeadm init --pod-network-cidr=192.168.0.0/16

The --pod-network-cidr option defines the IP address range used for Kubernetes Pods.

Pod network configured:

192.168.0.0/16

After successful initialization:

Your Kubernetes control-plane has initialized successfully!
Configure kubectl

Create the kubeconfig directory:

mkdir -p $HOME/.kube

Copy the administrator configuration:

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

Set ownership:

sudo chown $(id -u):$(id -g) $HOME/.kube/config

Verify:

kubectl get nodes

Initially the master showed:

k8s-master   NotReady   control-plane

This was expected because the Pod network had not yet been installed.

Verify Kubernetes Version
kubectl version

The cluster was running:

Client Version: v1.37.0
Server Version: v1.37.0
Check Pod CIDR

Run:

kubectl get node k8s-master \
-o jsonpath='{.spec.podCIDR}{"\n"}'

Result:

192.168.0.0/24

The cluster Pod network was configured as:

192.168.0.0/16

Kubernetes assigned the master:

192.168.0.0/24
Check System Pods

Run:

kubectl get pods -A

Initially, the control-plane components were running:

etcd
kube-apiserver
kube-controller-manager
kube-scheduler
kube-proxy

However, CoreDNS was:

0/1   Pending

Example:

coredns   0/1   Pending
Why Was CoreDNS Pending?

The Kubernetes cluster did not yet have a Pod network.

Kubernetes requires a CNI (Container Network Interface) plugin to provide networking between Pods and nodes.

Therefore:

Kubernetes Control Plane
        ↓
No CNI
        ↓
Pod networking unavailable
        ↓
CoreDNS Pending
        ↓
Node NotReady
Install Calico CNI

Calico was selected as the CNI for this project.

Apply the Calico installation manifest:

kubectl apply -f <CALICO-MANIFEST-URL>

Verify Calico:

kubectl get pods -n calico-system

The Calico components included:

calico-kube-controllers
calico-node
calico-typha
csi-node-driver

Wait until the Calico components become ready.

Verify CoreDNS

After Calico was installed:

kubectl get pods -A

CoreDNS changed from:

Pending

to:

Running

Example:

coredns   1/1   Running
Verify Control Plane

Run:

kubectl get nodes

The control-plane node became:

k8s-master   Ready   control-plane
Verify Calico
kubectl get pods -n calico-system

Final Calico components were running:

calico-kube-controllers   1/1 Running
calico-node               1/1 Running
calico-typha              1/1 Running
csi-node-driver           2/2 Running
Control Plane Setup Complete

At this point the Kubernetes control plane was successfully initialized.

Control Plane       ✅
API Server          ✅
etcd                ✅
Scheduler           ✅
Controller Manager  ✅
kube-proxy          ✅
CoreDNS             ✅
Calico CNI          ✅
k8s-master          Ready ✅

The cluster was now ready for worker nodes to join.
