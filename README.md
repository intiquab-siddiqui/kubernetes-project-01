# Kubernetes Project 01 — Build a 3-Node Kubernetes Cluster on AWS EC2

**Author:** Intiquab Siddiqui

---

## 📌 Project Overview

In this project, I built a Kubernetes cluster from scratch on AWS EC2 using:

- Kubernetes v1.37.0
- kubeadm
- kubelet
- kubectl
- containerd
- Calico CNI
- Ubuntu 26.04 LTS
- AWS EC2

The cluster contains:

- 1 Control Plane node
- 2 Worker nodes

This project was built manually to understand how a Kubernetes cluster is created, configured, networked, and verified.

---

# 🏗️ Final Cluster Architecture

```text
                         AWS EC2
                            |
                  Kubernetes Cluster
                            |
                  +---------+---------+
                  |                   |
            CONTROL PLANE          WORKERS
                  |                   |
          +-------+-------+       +---+---+
          |               |       |       |
     k8s-master       API Server  worker1 worker2
     172.31.33.247              172.31.35.101
                                172.31.39.215

             Kubernetes Pod Network
                    192.168.0.0/16

                      Calico CNI
                          |
             +------------+------------+
             |                         |
          Worker 1                  Worker 2
             |                         |
           Pods                      Pods








🖥️ EC2 Infrastructure

I created three AWS EC2 instances.


| Node        | Role          | Private IP    |
| ----------- | ------------- | ------------- |
| k8s-master  | Control Plane | 172.31.33.247 |
| k8s-worker1 | Worker        | 172.31.35.101 |
| k8s-worker2 | Worker        | 172.31.39.215 |
| Node        | Role          | Private IP    |
| ----------- | ------------- | --------------


Operating System:

Ubuntu 26.04.1 LTS

Architecture:

x86_64



1️⃣ Verify Operating System

On each node:

cat /etc/os-release

For a shorter output:

cat /etc/os-release | grep -E 'PRETTY_NAME|VERSION_ID|VERSION_CODENAME'

Expected:

PRETTY_NAME="Ubuntu 26.04.1 LTS"
VERSION_ID="26.04"
VERSION_CODENAME=resolute

Check CPU architecture:

uname -m

Expected:

x86_64

Check hostname:

hostname

Expected:

k8s-master

or:

k8s-worker1

or:

k8s-worker2
2️⃣ Install Container Runtime — containerd

Kubernetes requires a container runtime to run containers.

I used:

containerd

After installation, verify:

containerd --version

Verify the service:

sudo systemctl status containerd

Enable it at boot:

sudo systemctl enable containerd

Start/restart it:

sudo systemctl restart containerd

Verify:

sudo systemctl is-active containerd

Expected:

active

Container runtime used by the cluster:

containerd://2.2.2
3️⃣ Install Kubernetes Components

The Kubernetes components installed on all three nodes were:

kubeadm
kubelet
kubectl

Verify kubeadm:

kubeadm version

Verify kubelet:

kubelet --version

Verify kubectl:

kubectl version --client

Final versions:

kubeadm  v1.37.0
kubelet  v1.37.0
kubectl  v1.37.0

Enable kubelet:

sudo systemctl enable kubelet

Check kubelet:

sudo systemctl status kubelet

At this stage kubelet may show:

inactive (dead)

This is normal before the node has been configured/joined through kubeadm.

After Kubernetes initialization/joining, verify:

sudo systemctl is-active kubelet
4️⃣ Prepare Kubernetes Networking

Kubernetes requires IP forwarding for networking.

During the first attempt:

sudo kubeadm init

I received:

[ERROR FileContent--proc-sys-net-ipv4-ip_forward]:
/proc/sys/net/ipv4/ip_forward contents are not set to 1

This was fixed by enabling IP forwarding.

Verify:

cat /proc/sys/net/ipv4/ip_forward

Expected:

1
5️⃣ Initialize Kubernetes Control Plane

On:

k8s-master

I initialized the Kubernetes control plane using:

sudo kubeadm init --pod-network-cidr=192.168.0.0/16

The important option was:

--pod-network-cidr=192.168.0.0/16

This defines the address range available for Kubernetes Pods.

After successful initialization:

Your Kubernetes control-plane has initialized successfully!
6️⃣ Configure kubectl on the Master

After kubeadm init, configure kubectl for the normal Ubuntu user.

Create the kubeconfig directory:

mkdir -p $HOME/.kube

Copy the Kubernetes administrator configuration:

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

Set ownership:

sudo chown $(id -u):$(id -g) $HOME/.kube/config

Test:

kubectl get nodes

Initially:

k8s-master   NotReady

This was expected because the CNI had not yet been installed.

7️⃣ Verify the Pod CIDR

Check the Pod CIDR assigned to the master:

kubectl get node k8s-master \
-o jsonpath='{.spec.podCIDR}{"\n"}'

Result:

192.168.0.0/24

The overall Kubernetes Pod network is:

192.168.0.0/16

Kubernetes allocates individual Pod CIDRs to nodes from this range.

8️⃣ Check Kubernetes System Pods

Run:

kubectl get pods -A

Before installing the CNI, the cluster looked approximately like:

etcd                         Running
kube-apiserver               Running
kube-controller-manager      Running
kube-scheduler               Running
kube-proxy                   Running
CoreDNS                      Pending

CoreDNS was pending because Pod networking was not yet available.

9️⃣ Install Calico CNI

I used Calico as the Kubernetes CNI.

Calico provides networking between Kubernetes Pods and nodes.

The Calico components were installed using the official Calico manifests.

After installation, verify:

kubectl get pods -n calico-system

Expected components include:

calico-kube-controllers
calico-node
calico-typha
csi-node-driver

Verify:

kubectl get pods -n calico-system

Final result on the master:

calico-kube-controllers   1/1 Running
calico-node               1/1 Running
calico-typha              1/1 Running
csi-node-driver           2/2 Running
🔟 Verify Control Plane After CNI

Run:

kubectl get nodes

The master changed from:

NotReady

to:

Ready

At this point:

k8s-master   Ready   control-plane

CoreDNS also became:

1/1 Running

This confirmed that Kubernetes networking was working.

1️⃣1️⃣ Generate Worker Join Command

On the control-plane node:

kubeadm token create --print-join-command

This generates a command similar to:

kubeadm join <MASTER-IP>:6443 \
--token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH>

Example format:

sudo kubeadm join 172.31.33.247:6443 \
--token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH>

⚠️ Never commit the real token or discovery hash to GitHub.

1️⃣2️⃣ Join Worker 1

SSH into:

k8s-worker1

Run the generated join command:

sudo kubeadm join <MASTER-IP>:6443 \
--token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH>

After successful joining, the worker registered with the control plane.

1️⃣3️⃣ Join Worker 2

SSH into:

k8s-worker2

Run the same generated join command:

sudo kubeadm join <MASTER-IP>:6443 \
--token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH>

Worker 2 initially showed:

NotReady

After Calico networking initialized, it became:

Ready
1️⃣4️⃣ Verify All Kubernetes Nodes

Run on the master:

kubectl get nodes

Final result:

NAME          STATUS   ROLES           VERSION
k8s-master    Ready    control-plane   v1.37.0
k8s-worker1   Ready    <none>          v1.37.0
k8s-worker2   Ready    <none>          v1.37.0

Detailed information:

kubectl get nodes -o wide

Final cluster:

NAME          STATUS   ROLES           INTERNAL-IP
k8s-master    Ready    control-plane   172.31.33.247
k8s-worker1   Ready    <none>          172.31.35.101
k8s-worker2   Ready    <none>          172.31.39.215
1️⃣5️⃣ Verify All System Pods

Run:

kubectl get pods -A

This verifies:

API Server
etcd
Scheduler
Controller Manager
kube-proxy
CoreDNS
Calico
Tigera Operator

For detailed placement:

kubectl get pods -A -o wide
1️⃣6️⃣ Final Calico Verification

Run:

kubectl get pods -n calico-system -o wide

This verifies that Calico networking components are running on the cluster nodes.

🔍 Useful Kubernetes Verification Commands

Check cluster information:

kubectl cluster-info

Check nodes:

kubectl get nodes

Detailed nodes:

kubectl get nodes -o wide

Check all namespaces:

kubectl get pods -A

Check Pods with node placement:

kubectl get pods -A -o wide

Check a particular node:

kubectl describe node k8s-master

Check Calico:

kubectl get pods -n calico-system

Check Kubernetes version:

kubectl version

Check kubelet:

sudo systemctl status kubelet

Check containerd:

sudo systemctl status containerd
🧠 Kubernetes Components Used
Control Plane
kube-apiserver

The central API endpoint of Kubernetes.

kubectl
   |
   v
API Server
etcd

Stores Kubernetes cluster state and configuration.

kube-scheduler

Decides which worker node should run a Pod.

kube-controller-manager

Maintains the desired state of Kubernetes resources.

👷 Worker Node Components
kubelet

Agent running on every node.

It communicates with the API Server and ensures Pods are running.

kube-proxy

Provides networking rules needed for Kubernetes Services.

containerd

Container runtime responsible for running containers.

Calico

Provides Kubernetes Pod networking.

🌐 Networking
AWS VPC Network

The EC2 nodes communicate using private IP addresses such as:

172.31.x.x
Kubernetes Pod Network

The Kubernetes Pod network was configured as:

192.168.0.0/16

The master received:

192.168.0.0/24

Calico provides networking between Pods and nodes.

🧪 Troubleshooting During the Project
Issue 1 — IP Forwarding Error
Error
[ERROR FileContent--proc-sys-net-ipv4-ip_forward]:
/proc/sys/net/ipv4/ip_forward contents are not set to 1
Cause

Linux IP forwarding was disabled.

Solution

Enable IP forwarding and verify:

cat /proc/sys/net/ipv4/ip_forward

Expected:

1
Issue 2 — Master NotReady

After kubeadm init:

k8s-master   NotReady
Cause

No CNI had been installed.

Solution

Install Calico.

After Calico was running:

k8s-master   Ready
Issue 3 — CoreDNS Pending

Initially:

coredns   0/1   Pending
Cause

Pod networking was not configured.

Solution

Install the CNI.

After Calico installation:

coredns   1/1   Running
Issue 4 — Worker Initially NotReady

After joining Worker 2:

k8s-worker2   NotReady
Cause

The node was still initializing and Calico networking had not completely started.

Solution

Wait for the Calico node component to become ready.

Verify:

kubectl get pods -n calico-system -o wide

After Calico became ready:

k8s-worker2   Ready
📊 Final Cluster Health
Kubernetes Control Plane       ✅
k8s-master                     ✅ Ready
k8s-worker1                    ✅ Ready
k8s-worker2                    ✅ Ready
containerd                     ✅
kubelet                        ✅
kube-proxy                     ✅
Calico CNI                     ✅
CoreDNS                        ✅
Pod Networking                 ✅
🎯 What I Learned

Through this project I learned how to:

Create EC2 infrastructure for Kubernetes
Prepare Linux nodes
Install containerd
Install Kubernetes components
Initialize a Kubernetes control plane
Configure kubectl
Configure Pod CIDR
Install a CNI
Understand Calico
Join worker nodes
Verify cluster health
Troubleshoot NotReady nodes
Troubleshoot CoreDNS Pending state
Understand Kubernetes networking
Understand the relationship between AWS networking and Kubernetes networking
🔮 Next Phase

Now that the Kubernetes cluster is working, the next stage is to deploy applications.
