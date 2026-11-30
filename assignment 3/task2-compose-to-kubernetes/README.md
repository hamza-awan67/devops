# Task 2: Docker Compose to Kubernetes

## 1. Objective
Convert a Docker Compose application into Kubernetes resources using Kompose.

## 2. Tools
- Docker
- Docker Compose
- Kubernetes
- Minikube
- Kompose

## 3. Docker Image
Published Docker image:
hamza1975/getting-started:latest

The application uses port 3000.

## 4. Docker Compose Configuration
The Docker Compose file defines two services:

- Web: Application service using the published Docker image.
- Redis: Redis database/cache service.

Both services use restart: always.
Web port: 3000
Redis port: 6379

## 5. Kompose Conversion
Command:
kompose convert -f ../docker-compose.yaml

Generated Kubernetes files:

- web-deployment.yaml
- web-service.yaml
- redis-deployment.yaml
- redis-service.yaml

## 6. Kubernetes Resources

- Deployment: Manages application Pods and replicas.
- Service: Provides stable networking and access to Pods.
- Web Deployment: Runs the web application.
- Redis Deployment: Runs the Redis service.

## 7. Deployment

Command:
kubectl apply -f .

The Web and Redis deployments were created successfully.

## 8. Scaling

Command:
kubectl scale deployment web --replicas=3

The Web Deployment successfully reached 3/3 replicas.

The web-deployment.yaml manifest was also updated to specify three replicas.

## 9. Load Balancing Verification

Service:
ClusterIP: 10.105.16.162
Port: 3000

Verified endpoints:

- 10.244.0.7:3000
- 10.244.1.4:3000
- 10.244.1.6:3000

The Kubernetes Service provides a stable endpoint and distributes traffic among available Pods.

## 10. Docker Compose vs Kubernetes

| Docker Compose | Kubernetes |
|---|---|
| Uses Compose YAML | Uses Kubernetes YAML |
| Manages containers | Manages Pods |
| Simple local deployment | Cluster-based orchestration |
| Scaling through Compose commands | Scaling through replicas |
| Docker networking | Kubernetes Services |

## 11. Conclusion

The Docker Compose application was successfully converted into Kubernetes resources using Kompose. Web and Redis were deployed successfully. The Web application was scaled to three replicas, and its Service endpoints were verified.
