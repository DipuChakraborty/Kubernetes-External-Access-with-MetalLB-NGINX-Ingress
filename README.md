# Kubernetes External Access using MetalLB + Ingress Controller

## 🚀 Project Goal

Expose a Kubernetes-deployed application to external users in a bare-metal cluster using:

- MetalLB (LoadBalancer for bare metal)
- NGINX Ingress Controller
- Kubernetes Services
- Sample Web Application

---

## 🧠 Why this project matters

Kubernetes on bare metal does NOT have cloud LoadBalancers.

This project solves:

❌ No external IP  
❌ No cloud LB  
❌ No direct access to services  

✔️ Adds real LoadBalancer behavior using MetalLB  
✔️ Adds routing layer using Ingress  
✔️ Simulates production architecture  

---

## 🏗️ Architecture Flow

Client → MetalLB IP → Ingress Controller → Service → Pod

---

## 📦 Tech Stack

- Kubernetes (kubeadm cluster)
- MetalLB v0.13+
- NGINX Ingress Controller
- Linux (Ubuntu 20+)
- YAML manifests

---

## ⚙️ Installation Steps

### 1. Install MetalLB

```bash
kubectl apply -f metallb/metallb-install.yaml