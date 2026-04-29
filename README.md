# Kubernetes Flask App Deployment (Docker + Kubernetes)

## 📌 Overview
This project demonstrates deploying a containerized Python Flask application to a Kubernetes cluster using declarative YAML configuration.

The application is packaged using Docker and deployed with Kubernetes to simulate real-world DevOps workflows, including scaling and service exposure.

---

## 🚀 Technologies Used
- Docker
- Kubernetes (Minikube)
- Python (Flask)
- YAML (Infrastructure as Code)

---

## ⚙️ Deployment Architecture
- Docker image hosted on Docker Hub
- Kubernetes Deployment manages container lifecycle
- Multiple replicas (2 pods) for high availability
- NodePort service exposes the application externally

---

## 📂 Project Structure
kubernetes-flask-app/
└── deployment.yaml

---

## ▶️ How to Run

### 1. Start Kubernetes (Minikube)

minikube start

### 2. Deploy application

kubectl apply -f deployment.yaml

### 3. Verify pods

kubectl get pods

### 4. Expose service

kubectl expose deployment flask-app --type=NodePort --port=8080

### 5. Access the application

minikube service flask-app


---

## 🎯 Key Features
- Containerized Flask application deployment
- Kubernetes deployment and service configuration
- Horizontal scaling with multiple replicas
- External access via NodePort service

---

## 📌 Future Improvements
- Deploy to AWS EKS
- Add CI/CD pipeline for Kubernetes deployments
- Implement Ingress for advanced routing
