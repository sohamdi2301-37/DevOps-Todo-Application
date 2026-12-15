# Dockerized ToDo Application on AWS EKS Using ArgoCD GitOps

## Project Overview

This project demonstrates the deployment of a Dockerized web application on Amazon Elastic Kubernetes Service (EKS), using Kubernetes for container orchestration and ArgoCD to implement GitOps-based continuous delivery.

The project uses a GitHub repository as the source of truth for Kubernetes deployment manifests. ArgoCD continuously monitors the repository and synchronizes the desired application state with the Kubernetes cluster.

## Objectives

- Containerize the frontend application using Docker.
- Store the Docker image in Amazon Elastic Container Registry (ECR).
- Deploy and manage application workloads on Amazon EKS.
- Define application resources using Kubernetes YAML manifests.
- Implement GitOps-based continuous delivery using ArgoCD.
- Enable automated synchronization, pruning, and self-healing.

## Architecture

```text
        Developer
            |
            v
      GitHub Repository
       (Source of Truth)
            |
            v
          ArgoCD
      (GitOps Controller)
            |
      Automated Sync
            |
            v
       Amazon EKS
      Kubernetes Cluster
            |
       +----+----+
       |         |
       v         v
    Pod 1      Pod 2
       |         |
       +----+----+
            |
            v
    Kubernetes Service
       (LoadBalancer)
            |
            v
       Web Application
```

## Technologies and Tools

| Technology | Purpose |
|---|---|
| AWS EKS | Managed Kubernetes service |
| AWS ECR | Docker image registry |
| Docker | Application containerization |
| Kubernetes | Container orchestration |
| ArgoCD | GitOps continuous delivery |
| Git | Version control |
| GitHub | Source code and manifest repository |
| YAML | Kubernetes and ArgoCD configuration |
| Nginx | Frontend web server |
| Node.js | Frontend build environment |
| React | Frontend application framework |
| Vite | Frontend build tool |

## Project Structure

```text
DevOps-Todo-Application/
|
|-- argocd/
|   |-- application.yaml
|
|-- k8s/
|   |-- deployment.yaml
|   |-- service.yaml
|
|-- frontend/
|   |-- src/
|   |-- public/
|   |-- package.json
|   |-- package-lock.json
|
|-- Dockerfile
|-- .dockerignore
|-- .gitignore
|-- README.md
```

## Implementation

### 1. Application Containerization

A multi-stage Dockerfile is used to build the frontend application and serve the generated production files using Nginx.

Build the Docker image:

```bash
docker build -t devops-todo-capstone:v2 .
```

Run the container locally:

```bash
docker run -d -p 8080:80 --name todo-app devops-todo-capstone:v2
```

Verify the running container:

```bash
docker ps
```

Open the application:

```text
http://localhost:8080
```

### 2. Amazon ECR

Amazon Elastic Container Registry is used to store the Docker image.

Authenticate Docker with ECR:

```bash
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com
```

Tag the image:

```bash
docker tag devops-todo-capstone:v2 <AWS_ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/devops-todo-capstone:v2
```

Push the image:

```bash
docker push <AWS_ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/devops-todo-capstone:v2
```

### 3. Amazon EKS

The application is deployed to an Amazon EKS cluster in the Mumbai region (`ap-south-1`).

Configure kubectl:

```bash
aws eks update-kubeconfig --region ap-south-1 --name todo-eks-demo
```

Verify cluster connectivity:

```bash
kubectl get nodes
```

Check application pods and services:

```bash
kubectl get pods
kubectl get services
kubectl get deployments
```

### 4. Kubernetes Deployment

The `k8s/deployment.yaml` manifest defines the application deployment, container image, and replica configuration.

The `k8s/service.yaml` manifest exposes the application through a Kubernetes LoadBalancer service.

These manifests are stored in GitHub and managed through ArgoCD.

### 5. ArgoCD GitOps

ArgoCD is deployed in the EKS cluster and configured to monitor this GitHub repository.

The `argocd/application.yaml` manifest defines:

- GitHub repository URL.
- Target branch: `main`.
- Kubernetes manifest directory: `k8s`.
- Destination Kubernetes cluster and namespace.
- Automated synchronization.
- Automatic pruning of removed resources.
- Self-healing to correct configuration drift.

Apply the ArgoCD Application manifest:

```bash
kubectl apply -f argocd/application.yaml
```

Check the application:

```bash
kubectl get applications -n argocd
```

Check synchronization and health:

```bash
kubectl describe application todo-app -n argocd
```

## GitOps Workflow

1. Kubernetes configuration is maintained in the GitHub repository.
2. A developer commits and pushes changes to the `main` branch.
3. ArgoCD detects the repository changes.
4. ArgoCD compares the desired state in Git with the live Kubernetes state.
5. Automated synchronization applies the required changes.
6. ArgoCD continuously monitors the application and can self-heal configuration drift.

## Verification Commands

```bash
kubectl get nodes
kubectl get pods -o wide
kubectl get deployments
kubectl get services
kubectl get applications -n argocd
kubectl rollout status deployment/todo-app
```

The ArgoCD dashboard can also be used to inspect application health, synchronization status, Kubernetes resources, and deployment history.

## Key Learnings

- Docker image creation and container management.
- Multi-stage Docker builds.
- AWS ECR image management.
- Amazon EKS cluster interaction.
- Kubernetes deployments, pods, and services.
- Writing and managing YAML manifests.
- GitOps principles and desired-state management.
- ArgoCD automated synchronization and self-healing.
- Troubleshooting application deployment and Kubernetes resources.

## Future Improvements

- Integrate a CI pipeline to automate image builds and security scanning.
- Introduce Helm charts for reusable Kubernetes deployments.
- Implement Prometheus and Grafana for monitoring.
- Configure centralized logging and alerting.
- Add automated image version updates to the GitOps repository.

## AWS Cost Considerations

Amazon EKS, EC2 worker nodes, load balancers, and related networking resources may incur charges.

Stop or delete resources when they are no longer required, after confirming that project demonstrations and recordings are complete. Check AWS billing regularly.

## Author

**Soham**

Computer Science Engineering Graduate | Aspiring Cloud & DevOps Engineer

GitHub: https://github.com/sohamdi2301-37

---
