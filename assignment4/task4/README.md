# Task 4: Kubernetes Cluster In-Place Upgrade (v1.32 -> v1.33)

## Steps Executed
1. Updated Kubernetes package repository URLs from `v1.32` to `v1.33`.
2. Upgraded `kubeadm` to `v1.33.13` and verified with `kubeadm version`.
3. Checked upgrade plan (`sudo kubeadm upgrade plan`) and applied (`sudo kubeadm upgrade apply v1.33.13`).
4. Upgraded `kubelet` and `kubectl` to `v1.33.13`, reloaded systemd daemon, and restarted `kubelet`.
5. Verified node version (`v1.33.13`) and confirmed all existing workloads (Guestbook, Prometheus, Grafana, Nginx Ingress) remained running without deletion.
