# 🚀 Kubernetes Practice Repository

This repository contains all the hands-on practice and manifests created while following **Shubham Londh's (TWS) Kubernetes One Shot Course**. The goal of this repository is to serve as a complete reference for learning Kubernetes from scratch by practicing every concept covered in the video.

> **Note:** This repository is intended for learning purposes and contains examples, YAML manifests, Helm charts, and Kubernetes configurations used throughout the course.

---

# 📚 Topics Covered

The repository covers the following Kubernetes concepts:

- ✅ Kubernetes Architecture
- ✅ Installing Kubernetes using **Kind (Kubernetes IN Docker)**
- ✅ kubectl Basics
- ✅ Namespaces
- ✅ Pods
- ✅ Labels & Selectors
- ✅ ReplicaSets
- ✅ Deployments
- ✅ Rolling Updates & Rollbacks
- ✅ Services
  - ClusterIP
  - NodePort
  - LoadBalancer
- ✅ ConfigMaps
- ✅ Secrets
- ✅ Volumes
- ✅ StatefulSets
- ✅ DaemonSets
- ✅ Jobs & CronJobs
- ✅ Ingress
- ✅ Ingress Controller (NGINX)
- ✅ Resource Requests & Limits
- ✅ Horizontal Pod Autoscaler (HPA)
- ✅ Vertical Pod Autoscaler (VPA)
- ✅ RBAC (Role-Based Access Control)
- ✅ Service Accounts
- ✅ Helm
- ✅ Dashboard Installation
- ✅ MySQL Deployment
- ✅ Apache Deployment
- ✅ Django Notes Application Deployment
- ✅ Kubernetes Best Practices

---

# ⚙️ Prerequisites

Before starting, install the following tools:

- Docker
- kubectl
- Kind
- Helm

---

# 🚀 Creating a Kind Cluster

Create a Kubernetes cluster using the provided Kind configuration.

```bash
kind create cluster --name practice-cluster --config kind-config.yaml
```

Verify the cluster:

```bash
kubectl cluster-info
kubectl get nodes
```

---

# 📌 Practice Flow

The learning journey in this repository follows this order:

1. Install Kind Cluster
2. Explore kubectl Commands
3. Create Namespaces
4. Create Pods
5. ReplicaSets
6. Deployments
7. Services
8. ConfigMaps
9. Secrets
10. Volumes
11. Persistent Volumes & PVC
12. StatefulSets
13. DaemonSets
14. Jobs & CronJobs
15. Ingress & NGINX Ingress Controller
16. RBAC
17. Service Accounts
18. Dashboard Installation
19. HPA
20. VPA
21. Helm Charts
22. Deploy Sample Applications

---

# 🧪 Sample Applications

This repository includes deployments for:

- 🌐 NGINX
- 🌐 Apache HTTP Server
- 📝 Django Notes Application
- 🛢️ MySQL

These applications were used to understand real-world Kubernetes deployments.

---

# 📖 Useful Commands

### View Pods

```bash
kubectl get pods
```

### View Deployments

```bash
kubectl get deployments
```

### View Services

```bash
kubectl get svc
```

### View Namespaces

```bash
kubectl get ns
```

### Describe Resource

```bash
kubectl describe pod <pod-name>
```

### View Logs

```bash
kubectl logs <pod-name>
```

### Execute Inside Pod

```bash
kubectl exec -it <pod-name> -- /bin/bash
```

---

# 🎯 Learning Outcome

After completing all the exercises in this repository, you should be comfortable with:

- Kubernetes fundamentals
- Managing workloads
- Networking in Kubernetes
- Storage concepts
- Scaling applications
- Access control using RBAC
- Stateful applications
- Helm package management
- Production deployment basics

---

# 🙏 Credits

This repository was created by following and practicing concepts from the **Kubernetes One Shot Course by Shubham Londhe  (Train With Shubham)**.

Special thanks to the creator for providing an excellent beginner-to-intermediate Kubernetes learning resource.

---

# ⭐ If you found this repository helpful

Feel free to star ⭐ the repository and use it as a reference while learning Kubernetes.

Happy Learning! 🚀