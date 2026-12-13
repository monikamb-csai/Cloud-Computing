# Verify Kubernetes Cluster
kubectl get nodes -o wide

# Check Node Resource Utilization
kubectl top nodes

# Check Metrics Server
kubectl get deployment metrics-server -n kube-system

# Create Deployment File
notepad deployment.yaml

# Apply Deployment
kubectl apply -f deployment.yaml

# Verify Deployment
kubectl get deployments

# Check Pods
kubectl get pods -o wide

# Check Kubernetes Events
kubectl get events --sort-by=.metadata.creationTimestamp

# Describe Nodes
kubectl describe nodes

# Check Pod Resource Utilization
kubectl top pods

# Scale Deployment to 12 Replicas
kubectl scale deployment resource-demo --replicas=12

# Verify Scaling
kubectl get deployments
kubectl get pods -o wide

# Create Service File
notepad service.yaml

# Apply Service
kubectl apply -f service.yaml

# Verify Services
kubectl get services

# Check Service Endpoints
kubectl get endpoints nginx-service

# Check EndpointSlices
kubectl get endpointslices

# Access Application
http://NODE-IP:30080

# Check Node Resource Utilization Again
kubectl top nodes

# Check Pod Resource Utilization Again
kubectl top pods

# Inspect Pending Pods
kubectl get pods -o wide

# Describe a Pod
kubectl describe pod POD-NAME

# Delete Service
kubectl delete service nginx-service

# Delete Deployment
kubectl delete deployment resource-demo
