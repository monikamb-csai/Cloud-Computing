# Check Docker
docker --version
docker info

# Check Kind
kind version

# Check kubectl
kubectl version --client

# Check Docker Containers
docker ps

# Create Project Directory
mkdir CC-Experiment-3-Kubernetes
cd CC-Experiment-3-Kubernetes

# Create Configuration File
notepad kind-config.yaml

# Create Kubernetes Cluster
kind create cluster --name kind --config kind-config.yaml

# Verify Cluster Information
kubectl cluster-info --context kind-kind

# Check Kubernetes Nodes
kubectl get nodes -o wide

# Check System Pods
kubectl get pods -n kube-system

# Deploy NGINX Application
kubectl create deployment web --image=nginx --replicas=3

# Verify Deployment
kubectl get deployments

# Check Application Pods
kubectl get pods -o wide

# Describe Deployment
kubectl describe deployment web

# Expose NGINX Application
kubectl expose deployment web --type=NodePort --port=80

# Verify Service
kubectl get services

# Access Application
kubectl port-forward service/web 8080:80

# Open Browser
http://localhost:8080

# Scale Deployment to Six Replicas
kubectl scale deployment web --replicas=6

# Verify Scaling
kubectl get deployments
kubectl get pods -o wide

# Delete One Pod (replace with an actual Pod name)
kubectl delete pod <pod-name>

# Monitor Pod Status
kubectl get pods -w

# Verify Automatic Pod Replacement
kubectl get deployments
kubectl get pods -o wide

# Check Docker Containers
docker ps

# Check Git Status
git status

# Add Project Files
git add CC-Experiment-3-Kubernetes

# Commit Changes
git commit -m "Add Kubernetes Lab Experiment 3"

# Push to GitHub
git push origin main

# Delete Kubernetes Cluster (optional)
kind delete cluster --name kind
