# Architecture Design

## Flow Diagram

User Request
   ↓
MetalLB External IP
   ↓
NGINX Ingress Controller
   ↓
Kubernetes Service (ClusterIP)
   ↓
Pod (Application Container)

---

## Components

### MetalLB
Provides external IP allocation in bare metal clusters.

### Ingress Controller
Handles HTTP routing and path-based access.

### Service
Internal abstraction layer for pods.

### Deployment
Runs and manages application pods.

---

## Traffic Flow Example

GET / → Ingress → Service → Pod → Response