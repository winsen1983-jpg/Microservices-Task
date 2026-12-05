# Microservices Kubernetes Deployment on Minikube

## Overview
This project deploys a containerized Node.js microservices application onto a local **Kubernetes** cluster using **Minikube**. It implements Kubernetes `Deployment` manifests with resource limits, environment variables, health probes, and labels/selectors, paired with `ClusterIP` `Service` resources for internal cluster-level service discovery.

---

## 1. Kubernetes Deployment & Service Specifications

| Microservice | Deployment File | Service File | Container Image | Port | Service Type | Key Configurations |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **User Service** | `deployments/user-service.yaml` | `services/user-service.yaml` | `user-service:v1` | `3000` | `ClusterIP` | CPU/Memory limits, `PORT` env, TCP Liveness/Readiness probes |
| **Product Service** | `deployments/product-service.yaml` | `services/product-service.yaml` | `product-service:v1` | `3001` | `ClusterIP` | CPU/Memory limits, `PORT` env, TCP Liveness/Readiness probes |
| **Order Service** | `deployments/order-service.yaml` | `services/order-service.yaml` | `order-service:v1` | `3002` | `ClusterIP` | CPU/Memory limits, `PORT` env, TCP Liveness/Readiness probes |
| **Gateway Service** | `deployments/gateway-service.yaml` | `services/gateway-service.yaml` | `gateway-service:v1` | `3003` | `ClusterIP` | Proxy URLs (`USER_SERVICE_URL`, `PRODUCT_SERVICE_URL`, `ORDER_SERVICE_URL`), Resource limits, Probes |

### Key Manifest Highlights
* **Resource Management:** Every container defines `requests` (`100m` CPU, `128Mi` memory) and `limits` (`250m` CPU, `256Mi` memory).
* **Health Checks:** `livenessProbe` and `readinessProbe` monitor container port availability (`tcpSocket`) before routing traffic.
* **Cluster-Level Service Discovery:** All four services use `type: ClusterIP` and matching `app` labels/selectors so the Gateway communicates with backend services via Kubernetes DNS (`http://user-service:3000`, `http://product-service:3001`, `http://order-service:3002`).

---

## 2. Minikube Setup & Image Preparation

1. **Start Minikube** using the Docker driver:
   ```bash
   minikube start --driver=docker
   ```

2. **Verify Cluster Status:**
   ```bash
   minikube status
   kubectl get nodes
   ```

3. **Build and Load Docker Images into Minikube:**
   ```bash
   docker build -t user-service:v1 ./Microservices/user-service
   docker build -t product-service:v1 ./Microservices/product-service
   docker build -t order-service:v1 ./Microservices/order-service
   docker build -t gateway-service:v1 ./Microservices/gateway-service

   minikube image load user-service:v1
   minikube image load product-service:v1
   minikube image load order-service:v1
   minikube image load gateway-service:v1
   ```

---

## 3. Deployment Process

1. **Deploy All Microservices and Services:**
   ```bash
   kubectl apply -f deployments/
   kubectl apply -f services/
   ```

2. **Verify Running Pods and Services:**
   ```bash
   kubectl get deployments
   kubectl get pods
   kubectl get svc
   ```

---

## 4. Service Testing & Validation

### A. Direct Inter-Service Discovery Test
Verify internal Kubernetes DNS resolution between services using a temporary `curl` pod:
```bash
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never -- curl -s http://user-service:3000/users
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never -- curl -s http://product-service:3001/products
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never -- curl -s http://order-service:3002/orders
```

### B. Testing via `kubectl port-forward`
1. Forward a local port (`8080`) to `gateway-service` (`3003`):
   ```bash
   kubectl port-forward svc/gateway-service 8080:3003
   ```

2. Open a second terminal and test the endpoints through the Gateway:
   ```bash
   curl http://localhost:8080/users
   curl http://localhost:8080/products
   curl http://localhost:8080/orders
   ```

3. **Check Service Logs:**
   ```bash
   kubectl logs -l app=gateway-service
   kubectl logs -l app=user-service
   ```


## 5. Submission Structure
```text
submission/
├── deployments/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── services/
│   ├── user-service.yaml
│   ├── product-service.yaml
│   ├── order-service.yaml
│   └── gateway-service.yaml
├── screenshots/
│   ├── pods.png
│   ├── logs.png
│   └── service-test.png
└── README.md
```
