# Task 1: Kubernetes Cluster Setup (v1.32 via kubeadm)

## Steps Executed
1. Disabled swap (`swapoff -a` and commented swap entry in `/etc/fstab`).
2. Loaded `overlay` and `br_netfilter` kernel modules and configured `sysctl` bridge/IPv4 forwarding parameters.
3. Configured `containerd` with `SystemdCgroup = true`.
4. Initialized single-node cluster (`v1.32.13`) using `kubeadm init --pod-network-cidr=10.244.0.0/16`.
5. Configured `$HOME/.kube/config` and deployed Flannel CNI.
6. Verified node status (`Ready`) and system pods (`kubectl get nodes`, `kubectl get pods -A`).
