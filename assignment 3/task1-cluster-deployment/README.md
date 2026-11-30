# Task 1: Kubernetes Cluster Deployment and Investigation

## 1. Objective
The objective of this task is to create a two-node Kubernetes cluster using Minikube and deploy an Nginx application with three replicas.

## 2. Cluster Configuration
- Tool: Minikube
- Driver: Docker
- Nodes: 2
- Application: Nginx
- Replicas: 3

## 3. Deployment Configuration
The deployment.yaml file creates an Nginx Deployment with three replicas.

Container Image: nginx:latest
Container Port: 80

## 4. Kubernetes Commands

### Check cluster nodes
```bash
kubectl get nodes -o wide
