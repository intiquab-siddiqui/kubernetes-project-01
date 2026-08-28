# 06 — Cluster Verification

**Project:** Kubernetes Project 01  
**Author:** Intiquab Siddiqui

## Final Cluster

The Kubernetes cluster was successfully built using:

- 1 Control Plane
- 2 Worker Nodes
- Kubernetes v1.37.0
- containerd
- Calico CNI
- Ubuntu 26.04.1 LTS

---

## 1. Verify Kubernetes Version

```bash
kubectl version



Expected:

Client Version: v1.37.0
Server Version: v1.37.0
2. Verify All Nodes
kubectl get nodes

Expected:

NAME          STATUS   ROLES           VERSION
k8s-master    Ready    control-plane   v1.37.0
k8s-worker1   Ready    <none>          v1.37.0
k8s-worker2   Ready    <none>          v1.37.0

All three nodes must show:

Ready
3. Detailed Node Information
kubectl get nodes -o wide

This verifies:

Node IP addresses
Kubernetes version
Operating system
Kernel version
Container runtime

The cluster used:

containerd://2.2.2
4. Verify Kubernetes System Pods
kubectl get pods -A

Important system components:

etcd
kube-apiserver
kube-controller-manager
kube-scheduler
kube-proxy
coredns

These components should be running.

5. Verify Calico
kubectl get pods -n calico-system

Expected Calico components:

calico-kube-controllers
calico-node
calico-typha
csi-node-driver

All should eventually report Running and the appropriate containers should be Ready.

6. Verify CoreDNS
kubectl get pods -n kube-system

CoreDNS should show:

1/1   Running

CoreDNS initially remained Pending because the cluster did not yet have a CNI.

After installing Calico, CoreDNS became Running.

7. Verify Cluster Information
kubectl cluster-info

This confirms that the Kubernetes control plane and cluster services are accessible.

8. Verify Pod CIDR
kubectl get node k8s-master \
-o jsonpath='{.spec.podCIDR}{"\n"}'

The master was assigned:

192.168.0.0/24

The cluster Pod network was configured with:

192.168.0.0/16
9. Final Cluster Verification

Final node state:

                Kubernetes Cluster
                       |
                 k8s-master
                Control Plane
                172.31.33.247
                       |
              +--------+--------+
              |                 |
        k8s-worker1       k8s-worker2
        172.31.35.101     172.31.39.215
          Worker             Worker

Final status:

k8s-master    → Ready
k8s-worker1   → Ready
k8s-worker2   → Ready
Project 01 Complete ✅

The 3-node Kubernetes cluster was successfully created on AWS EC2.

Technologies Used
AWS EC2
Ubuntu 26.04.1 LTS
containerd
Kubernetes v1.37.0
kubeadm
kubelet
kubectl
Calico CNI


