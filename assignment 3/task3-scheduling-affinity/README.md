# Task 3: Scheduling, Affinity and Failure Recovery

## Objective
To understand Kubernetes Pod scheduling, node labels, node affinity, resource management and node recovery.

## 1. Deployment Configuration

Created a Deployment named `hello-deployment` with three replicas using the Nginx image.

```bash
kubectl apply -f hello-deployment.yaml
kubectl get pods -o wide -l app=hello
