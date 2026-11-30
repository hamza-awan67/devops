flowchart TD
    A[User] --> B[Kubernetes Cluster]
    B --> C[Control Plane Node<br/>minikube]
    B --> D[Worker Node<br/>minikube-m02]

    C --> E[Nginx Pod 3]
    D --> F[Nginx Pod 1]
    D --> G[Nginx Pod 2]

    H[Nginx Service<br/>ClusterIP: 10.107.171.218] --> E
    H --> F
    H --> G
