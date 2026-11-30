# Task 5: Kubernetes ConfigMaps and Secrets

## 1. Objective

The objective of this task is to understand how Kubernetes stores and manages application configuration using ConfigMaps and Secrets.

## 2. Create ConfigMap

A ConfigMap stores non-sensitive configuration data separately from application code.

Created `configmap.yaml` with the following values:

- APP_NAME: Kubernetes Demo App
- APP_ENV: development
- APP_VERSION: 1.0
- WELCOME_MESSAGE: Welcome to Kubernetes

Applied the resource using:

```bash
kubectl apply -f configmap.yaml
```

## 3. Create Secret

A Secret stores sensitive information such as usernames, passwords, and API keys.

Created `secret.yaml` with:

- DB_USERNAME: demo_user
- DB_PASSWORD: DemoPass123!

Applied using:

```bash
kubectl apply -f secret.yaml
```

**Note:** The password is a dummy value for this lab. Kubernetes Secret values are Base64-encoded by default, which is not encryption by itself.

## 4. Use ConfigMap and Secret as Environment Variables

Created a Pod named `config-secret-pod` using the Nginx image.

Used:
- `configMapKeyRef` to load ConfigMap values.
- `secretKeyRef` to load Secret values.

Verified the values using:

```bash
kubectl exec config-secret-pod -- printenv APP_NAME APP_ENV DB_USERNAME
kubectl exec config-secret-pod -- printenv DB_PASSWORD
```

The Pod successfully displayed the expected configuration values.

## 5. Mount ConfigMap as a Volume

Mounted
