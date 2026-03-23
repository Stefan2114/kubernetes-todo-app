# Cloud-Native TODO Stack: Kubernetes Orchestration & Observability

A production-ready, full-stack application migrated from Docker Compose to a fully orchestrated **Kubernetes (K8s)** environment.

## Architecture Overview

The application is deployed on a **Minikube** cluster using a microservices approach:

* **Frontend**: React (Vite) application served via Nginx.
* **Backend**: Go (Gin) REST API handling JWT authentication and database migrations.
* **Database**: PostgreSQL cluster (Bitnami) featuring **Master-Slave Replication**.
* **Ingress**: Nginx Ingress Controller managing SSL termination and path-based routing.

---

## Observability Stack
Managed via **Helm**, the industry-standard package manager:
* **Prometheus**: Collects real-time metrics from the cluster and applications.
* **Grafana**: Visualizes CPU/RAM usage and system health via automated dashboards.

---

## 🚦 Getting Started

### Prerequisites
* Arch Linux (or similar Linux distro)
* Docker & Minikube
* Helm & Kubectl

### Setup
1.  **Start the Cluster**:
    ```bash
    minikube start --driver=docker
    minikube addons enable ingress
    ```
2.  **Build Images**:
    ```bash
    eval $(minikube docker-env)
    docker build -t todo-server ./todo-server
    docker build -t todo-frontend ./todo-frontend
    ```
3.  **Deploy Secrets & Manifests**:
    ```bash
    kubectl create secret generic todo-secrets --from-literal=...
    kubectl apply -f k8s/
    ```
4.  **Install Monitoring**:
    ```bash
    helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring
    ```