# Task 4: MySQL and phpMyAdmin with Persistent Storage

## Objective
Deploy MySQL and phpMyAdmin in Kubernetes and configure persistent storage using PersistentVolume (PV) and PersistentVolumeClaim (PVC).

## 1. Deployment
MySQL and phpMyAdmin were deployed in the `phpmyadmin-lab` namespace.

- MySQL image: `mysql:5.7`
- phpMyAdmin image: `phpmyadmin`
- MySQL replicas: 1
- phpMyAdmin replicas: 1

## 2. Persistent Storage
A PersistentVolume named `mysql-pv` was configured with:
- Capacity: 1Gi
- Access mode: ReadWriteOnce
- Storage class: manual
- Reclaim policy: Retain
- Storage type: hostPath (`/data/mysql`)

A PersistentVolumeClaim named `mysql-pvc` was created and successfully bound to the PV.

## 3. Database Testing
Created database table `assignment_test` inside `demo_db` and inserted:

`Kubernetes persistent storage test`

Verified using:

```sql
USE demo_db;
SHOW TABLES;
SELECT * FROM assignment_test;
```

## 4. Persistence Testing and Troubleshooting
After deleting the original MySQL Pod, Kubernetes created a replacement Pod on `minikube-m02`. The table appeared missing because the hostPath directory on the worker node was different from the original node.

The original database files remained on `minikube`.

### Solution
Added this nodeSelector to the MySQL Deployment:

```yaml
nodeSelector:
  kubernetes.io/hostname: minikube
```

The replacement Pod then ran on the original node, and the original table and record became accessible again.

## 5. Services

| Service | Type | Port |
|---|---|---|
| MySQL | ClusterIP | 3306 |
| phpMyAdmin | NodePort | 30080 |

## 6. Concepts Learned
- PV provides storage to a Kubernetes workload.
- PVC requests storage from a PV.
- hostPath uses storage local to a specific node; it is not shared between nodes.
- nodeSelector constrains a Pod to a particular node.

## 7. Conclusion
MySQL and phpMyAdmin were deployed successfully. PV and PVC were bound, database records were inserted, and the original data was verified after Pod replacement and node correction.

**Note:** This lab uses a MySQL Deployment and node-local hostPath storage, not a multi-node shared storage solut
