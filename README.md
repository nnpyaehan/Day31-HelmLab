# Kubernetes Application Deployment with Helm and NGINX Ingress

## Project Overview

This project demonstrates a production-style Kubernetes deployment using Helm and NGINX Ingress on a local Minikube cluster.

The goal was to move beyond manually applying Kubernetes manifests and adopt Helm-based package management, release versioning, and Ingress-based traffic routing.

The application is deployed through a Helm chart and exposed through a custom local domain using the NGINX Ingress Controller.

---

## Technologies Used

- Kubernetes
- Minikube
- Helm
- NGINX Ingress Controller
- Docker
- Linux (Ubuntu)
- GitHub

---

## Architecture

```text
Client Browser
      │
      ▼
 http://myapp.local
      │
      ▼
NGINX Ingress Controller
      │
      ▼
Kubernetes Service
      │
      ▼
Application Pods
```

---

## Project Structure

```text
day31-helm-lab/
├── ingress/
│   └── myapp-ingress.yml
│
├── myapp-chart/
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── templates/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── ingress.yaml
│   │   └── ...
│   └── charts/
│
└── README.md
```

---

## Objectives

- Install and configure Helm
- Create and deploy a Helm chart
- Manage Kubernetes applications through Helm releases
- Perform Helm upgrades and rollbacks
- Install NGINX Ingress Controller
- Configure host-based routing
- Expose application through a custom domain

---

## Helm Installation

Verified Helm installation:

```bash
helm version
```

---

## Create Helm Chart

Generated a new chart:

```bash
helm create myapp-chart
```

This automatically created:

- Deployment template
- Service template
- Ingress template
- Values configuration
- Release metadata

---

## Deploy Application

Install the chart:

```bash
helm install myapp ./myapp-chart
```

Verify deployment:

```bash
helm list
kubectl get pods
```

---

## Helm Upgrade

Updated application configuration through:

```yaml
replicaCount: 5
```

Applied changes:

```bash
helm upgrade myapp ./myapp-chart
```

Benefits:

- No manual YAML edits
- Version-controlled deployments
- Consistent releases

---

## Helm Rollback

Checked release history:

```bash
helm history myapp
```

Rollback to previous revision:

```bash
helm rollback myapp 1
```

This demonstrates safe deployment recovery and release management.

---

## Install NGINX Ingress Controller

Enabled Ingress support:

```bash
minikube addons enable ingress
```

Verified installation:

```bash
kubectl get pods -n ingress-nginx
```

---

## Configure Ingress

Created Ingress resource:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  ingressClassName: nginx
  rules:
  - host: myapp.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: myapp-myapp-chart
            port:
              number: 80
```

---

## Configure Local DNS

Added Minikube IP to:

```text
/etc/hosts
```

Example:

```text
192.168.49.2 myapp.local
```

Application became accessible through:

```text
http://myapp.local
```

---

## Validation Commands

Check Helm releases:

```bash
helm list
```

Check release history:

```bash
helm history myapp
```

Check pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get svc
```

Check ingress:

```bash
kubectl get ingress
```

---

## Screenshots

### Helm Releases

![Helm List](screenshots/helm-list.png)

---

### Kubernetes Pods

![Kubernetes Pods](screenshots/kubectl-pods.png)

---

### Ingress Resource

![Ingress](screenshots/ingress.png)

---

### Application via Custom Domain

![Application](screenshots/myapplocal.png)

---

## Challenges Encountered

### Ingress Not Accessible

Issue:

- Custom domain could not be resolved.

Resolution:

- Installed NGINX Ingress Controller.
- Added local DNS entry in `/etc/hosts`.

### Service Discovery

Issue:

- Application reachable through Service but not through hostname.

Resolution:

- Configured Ingress resource with host-based routing.
- Verified Ingress Controller deployment.

### Helm Release Management

Issue:

- Understanding release revisions and upgrades.

Resolution:

- Used Helm history and rollback commands to manage deployments safely.

---

## Skills Demonstrated

- Kubernetes Administration
- Helm Package Management
- Helm Release Lifecycle
- Application Deployment Automation
- NGINX Ingress Configuration
- Kubernetes Networking
- Linux System Administration
- Troubleshooting and Debugging

---

## Key Learning Outcomes

- Helm simplifies Kubernetes application management.
- Ingress provides production-style traffic routing.
- Release versioning enables safer deployments.
- Rollback functionality improves operational reliability.
- Kubernetes applications can be packaged and managed consistently using Helm charts.

---

## Result

Successfully deployed a Kubernetes application using Helm and exposed it through NGINX Ingress with a custom local domain.

The project demonstrates practical experience with Kubernetes package management, release automation, and production-style application exposure techniques commonly used in modern cloud-native environments.
