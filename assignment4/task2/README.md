# Task 2: Ingress Controller, Prometheus, Metrics Server & Grafana (via Helm)

## Components Deployed
1. **Nginx Ingress Controller (DaemonSet):** Installed via `nginx-stable/nginx-ingress` with `controller.kind=daemonset`.
2. **Prometheus Monitoring Stack:** Installed via `prometheus-community/prometheus` with persistent storage disabled for single-node VM compatibility.
3. **Metrics Server:** Installed via `metrics-server/metrics-server` with `--kubelet-insecure-tls` enabled (`kubectl top nodes` verified).
4. **Grafana & Dashboard:** Installed via `grafana/grafana`, connected to Prometheus datasource, and imported **Node Exporter Full (ID: 1860)**.
