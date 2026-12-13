
# KUBERNETES HEALTH CHECKS USING LIVENESS AND READINESS PROBES

# 1. Check Docker
docker --version
docker info

# 2. Check Minikube
minikube version
minikube status

# 3. Start Minikube
minikube start --driver=docker

# 4. Check Kubernetes
kubectl version --client
kubectl cluster-info
kubectl get nodes

# 5. Create Project Directory
mkdir Kubernetes-Health-Checks
cd Kubernetes-Health-Checks

# 6. Create Application Files
notepad app.py
notepad Dockerfile
notepad deployment.yaml
notepad service.yaml

# 7. Build Docker Image
docker build -t student-management:latest .

# 8. Load Image into Minikube
minikube image load student-management:latest

# 9. Apply Kubernetes Deployment
kubectl apply -f deployment.yaml

# 10. Apply Kubernetes Service
kubectl apply -f service.yaml

# 11. Check Deployment
kubectl get deployments
kubectl get pods
kubectl get services

# 12. Describe Pod
kubectl describe pod <pod-name>

# 13. Check Pod Logs
kubectl logs <pod-name>

# 14. Check Liveness and Readiness Probes
kubectl describe pod <pod-name>

# 15. Check Deployment Status
kubectl rollout status deployment/<deployment-name>

# 16. Access Application
minikube service <service-name>

# 17. Test Application
kubectl get pods -w

# 18. Delete Kubernetes Resources
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml

# 19. Stop Minikube
minikube stop
