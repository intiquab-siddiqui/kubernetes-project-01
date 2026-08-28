# 05 — Worker Node Setup

**Project:** Kubernetes Project 01  
**Author:** Intiquab Siddiqui

## Worker Nodes

Two worker nodes were created using AWS EC2:

| Node | Private IP | Role |
|---|---|---|
| k8s-worker1 | 172.31.35.101 | Worker |
| k8s-worker2 | 172.31.39.215 | Worker |

Both nodes were running:

```text
Ubuntu 26.04.1 LTS
x86_64
Kubernetes v1.37.0
containerd




Generate Worker Join Command

On the control-plane node:

kubeadm token create --print-join-command

This generates a command similar to:

sudo kubeadm join <MASTER-IP>:6443 \
--token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH>

The real token and hash are not stored in this GitHub repository.

Join Worker 1

On k8s-worker1:

sudo kubeadm join <MASTER-IP>:6443 \
--token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH>

After successful registration, verify from the control plane:

kubectl get nodes

Worker 1 appeared as:

k8s-worker1   Ready
Join Worker 2

On k8s-worker2:

sudo kubeadm join <MASTER-IP>:6443 \
--token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH>

After successful registration:

kubectl get nodes

Worker 2 appeared as:

k8s-worker2   Ready
Troubleshooting Worker 2

During the worker-node setup, kubeadm join initially appeared to remain at:

[preflight] Running pre-flight checks

Connectivity to the Kubernetes API Server was checked using:

nc -vz <MASTER-IP> 6443

After resolving the connectivity/setup issue, the worker successfully joined the cluster.

Verify Worker Nodes

Run on the control plane:

kubectl get nodes -o wide

Final result:

NAME          STATUS   ROLES           VERSION
k8s-master    Ready    control-plane   v1.37.0
k8s-worker1   Ready    <none>          v1.37.0
k8s-worker2   Ready    <none>          v1.37.0
Worker Node Setup Complete

The Kubernetes cluster now contains:

                Kubernetes Cluster
                       |
                 k8s-master
                Control Plane
                       |
          +------------+------------+
          |                         |
    k8s-worker1               k8s-worker2
      Worker                    Worker

Both worker nodes successfully registered with the Kubernetes control plane.
