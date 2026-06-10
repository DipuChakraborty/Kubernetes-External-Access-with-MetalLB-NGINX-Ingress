# Project Report: Kubernetes External Access System

## Objective

Design a production-like Kubernetes networking system on bare metal infrastructure.

---

## Problem Statement

Kubernetes clusters without cloud providers lack LoadBalancer support.

---

## Solution

Implemented:

- MetalLB for external IP allocation
- NGINX Ingress for routing
- Kubernetes services for internal networking

---

## Challenges Solved

- No cloud LB dependency
- Pod-to-service communication
- External traffic routing

---

## Result

Fully working external-access Kubernetes architecture.

---

## Skills Demonstrated

- Kubernetes networking
- Cluster debugging
- YAML configuration
- Infrastructure design