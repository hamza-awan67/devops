# Task 7: Kubernetes Troubleshooting

## Objective
To identify and fix a Kubernetes Deployment configuration error.

## 1. Problem Identification
Created a Deployment with an incorrect API version:

`apiVersion: apps/v2`

When applying the YAML file, Kubernetes returned an error:

`no matches for kind "Deployment" in version "apps/v2"`

## 2. Troubleshooting
Identified that the Deployment API version was incorrect.

The correct API version for Kubernetes Deployments is:

`apiVersion: apps/v1`

## 3. Solution
Updated the API version in `broken-deployment.yaml` from `apps/v2` to `apps/v1`.

Applied the corrected file:

`kubectl apply -f broken-deployment.yaml`

## 4. Verification
Checked the Pod:

`kubectl get pods -l app=troubleshooting-demo`

Result: Pod Running, 1/1 Ready.

Checked the Deployment:

`kubectl get deployment troubleshooting-demo`

Result: Deployment 1/1 Ready and Available.

## 5. Conclusion
Successfully identified and resolved an invalid Kubernetes API version error. The corrected Deployment was created successfully, and its Pod reached the Running state.

## Screenshots
- 01-broken-deployment.png
- 02-fixed-deployment.png
