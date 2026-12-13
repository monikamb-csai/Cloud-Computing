# EXPERIMENT 3 : Kubernetes Cluster Setup and Deployment using Kind on Windows

A practical implementation of a multi-node Kubernetes cluster using Docker Desktop, Kind, and kubectl on Windows. The experiment demonstrates cluster creation, application deployment, service exposure, replica scaling, and Kubernetes self-healing.

## Table of Contents

1. Project Overview
2. Problem Statement
3. Project Objectives
4. Technologies Used
5. Experimental Environment
6. System Architecture
7. Project Structure
8. Kubernetes Cluster Configuration
9. Experimental Procedure
10. Cluster Verification
11. NGINX Deployment
12. Service Configuration
13. Scaling Experiment
14. Self-Healing Experiment
15. Final Results
16. Applications of Kubernetes
17. Conclusion
18. Final Output Screenshot
19. GitHub Workflow
20. Author

## 1. Project Overview

Kubernetes is an open-source container orchestration platform used to deploy, manage, and scale containerized applications.

This experiment demonstrates the creation of a multi-node Kubernetes cluster on Windows using Kind (Kubernetes in Docker).

The cluster consists of:

- One Control Plane Node
- Two Worker Nodes
- Six NGINX Application Pods

The experiment covers cluster creation, application deployment, service exposure, scaling, and self-healing.

## 2. Problem Statement

Managing containerized applications manually becomes difficult when multiple containers need to be deployed, monitored, and scaled.

There is a need for an orchestration platform that can manage application deployment, distribute workloads, maintain the required number of replicas, and automatically recover from failures.

Problem Statement:

To create and manage a multi-node Kubernetes cluster using Kind and demonstrate container deployment, service exposure, replica scaling, and automatic recovery of failed application Pods.

## 3. Project Objectives

The major objectives are:

- To install and configure WSL2 and Docker Desktop.
- To install kubectl and Kind.
- To create a Kubernetes cluster with three nodes.
- To understand the roles of control plane and worker nodes.
- To deploy an NGINX application using Kubernetes.
- To verify the status of application Pods.
- To expose the application using a Kubernetes Service.
- To scale the application from three to six replicas.
- To demonstrate Kubernetes self-healing by deleting a Pod.
- To verify that Kubernetes automatically creates a replacement Pod.

## 4. Technologies Used

Technology: Windows
Purpose: Host operating system

Technology: WSL2
Purpose: Linux environment support

Technology: Docker Desktop
Purpose: Container runtime

Technology: Kind
Purpose: Local Kubernetes cluster creation

Technology: kubectl
Purpose: Kubernetes command-line management

Technology: Kubernetes
Purpose: Container orchestration

Technology: NGINX
Purpose: Sample web application

Technology: PowerShell
Purpose: Command execution

Technology: Git
Purpose: Version control

Technology: GitHub
Purpose: Project repository

## 5. Experimental Environment

The experiment was performed using the following environment.

- Host OS: Windows
- Container Platform: Docker Desktop
- Linux Support: WSL2
- Kubernetes Tool: Kind
- Cluster Name: kind
- Kubernetes Version: v1.37.0
- Number of Nodes: 3
- Control Plane: 1
- Worker Nodes: 2
- Application: NGINX
- Initial Replicas: 3
- Final Replicas: 6

## 6. System Architecture

The overall architecture of the Kubernetes experiment is:

                KUBERNETES CLUSTER
                        |
                +-------+-------+
                |               |
          CONTROL PLANE      WORKER NODES
                |               |
          Cluster Management   +----------------+
                               |                |
                         WORKER NODE 1    WORKER NODE 2
                               |                |
                           NGINX PODS       NGINX PODS
                               |                |
                               +-------+--------+
                                       |
                               KUBERNETES SERVICE
                                       |
                                  WEB ACCESS
                                       |
                              NGINX WELCOME PAGE

Architecture Components

Control Plane Node:

Manages the Kubernetes cluster and controls scheduling and application deployment.

Worker Nodes:

Run the application Pods assigned by Kubernetes.

Pods:

The smallest deployable units in Kubernetes. Each Pod runs the NGINX container.

Deployment:

Maintains the desired number of application replicas.

Service:

Provides a stable network endpoint to access the application.

## 7. Project Structure

CC-Experiment-3-Kubernetes/
|
|-- README.md
|
|-- kind-config.yaml
|
|-- screenshots/
    |-- 01-docker-desktop.png
    |-- 02-docker-version.png
    |-- ...
    |-- 20-self-healing.png

The screenshots directory contains the experimental screenshots. The final output screenshot is displayed in this README.

## 8. Kubernetes Cluster Configuration

Kind was used to create a multi-node Kubernetes cluster.

The configuration file kind-config.yaml defines one control plane and two worker nodes.

Configuration:

kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

nodes:
  - role: control-plane
  - role: worker
  - role: worker

Create Cluster:

kind create cluster --name kind --config kind-config.yaml

This command creates a Kubernetes cluster with three nodes using Docker containers.

## 9. Experimental Procedure

The experiment was performed in the following sequence:

             START
                |
                v
       Install Required Tools
                |
                v
        Start Docker Desktop
                |
                v
       Create Kind Configuration
                |
                v
       Create Kubernetes Cluster
                |
                v
        Verify Cluster Nodes
                |
                v
        Deploy NGINX Application
                |
                v
        Create Kubernetes Service
                |
                v
        Scale Application Replicas
                |
                v
         Delete One Application Pod
                |
                v
       Verify Automatic Recovery
                |
                v
               END

## 10. Cluster Verification

After creating the cluster, the following commands were used to verify the Kubernetes environment.

Check Cluster Information:

kubectl cluster-info --context kind-kind

Check Nodes:

kubectl get nodes -o wide

Check Docker Containers:

docker ps

Check System Pods:

kubectl get pods -n kube-system

The cluster was successfully created with three Ready nodes:

- kind-control-plane
- kind-worker
- kind-worker2

## 11. NGINX Deployment

An NGINX application was deployed using a Kubernetes Deployment.

Create Deployment:

kubectl create deployment web --image=nginx --replicas=3

Verify Deployment:

kubectl get deployments

Check Application Pods:

kubectl get pods -o wide

Describe Deployment:

kubectl describe deployment web

The Deployment initially created three NGINX Pods and maintained the desired replica count.

## 12. Service Configuration

A Kubernetes NodePort Service was created to expose the NGINX application.

Create Service:

kubectl expose deployment web --type=NodePort --port=80

Verify Service:

kubectl get services

Access Application:

kubectl port-forward service/web-service 8080:80

Open the following URL in a browser:

http://localhost:8080

The NGINX welcome page confirms that the application is accessible.

## 13. Scaling Experiment

Kubernetes allows applications to be scaled by increasing or decreasing the number of replicas.

Initially, the application was deployed with three replicas.

The deployment was then scaled to six replicas.

Scale Deployment:

kubectl scale deployment web --replicas=6

Verify Scaling:

kubectl get deployments

Check Pods:

kubectl get pods -o wide

Observation:

- Initial replicas: 3
- Final replicas: 6
- All six Pods reached the Running state.
- The Pods were scheduled across the two worker nodes.

## 14. Self-Healing Experiment

Kubernetes provides a self-healing mechanism to maintain the desired number of application replicas.

In this experiment, one running NGINX Pod was manually deleted to test the automatic recovery mechanism.

Delete a Pod:

The following command was executed to delete one running NGINX Pod:

kubectl delete pod web-5fc9f4bf66-4mxkh

Output:

pod "web-5fc9f4bf66-4mxkh" deleted from default namespace

Monitor Pod Status:

The following command was used to continuously monitor the Pods:

kubectl get pods -w

The output showed that the deleted Pod disappeared and Kubernetes automatically created a replacement Pod.

Verify Final Deployment:

kubectl get deployments

Output:

NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    6/6     6            6           8d

Verify All Running Pods:

kubectl get pods -o wide

The replacement Pod appeared with the following details:

Property: Deleted Pod
Value: web-5fc9f4bf66-4mxkh

Property: Replacement Pod
Value: web-5fc9f4bf66-q6jq6

Property: Pod Status
Value: Running

Property: Ready
Value: 1/1

Property: Pod IP
Value: 10.244.1.5

Property: Assigned Node
Value: kind-worker2

Property: Restarts
Value: 0

Observation:

- One existing NGINX Pod was manually deleted.
- Kubernetes detected that the number of replicas was below the desired count of six.
- The ReplicaSet controller automatically created a replacement Pod.
- The replacement Pod received a new name and IP address.
- The replacement Pod reached the Running state.
- The Deployment restored its desired replica count to six.

Final Result:

The Deployment successfully maintained six running NGINX Pods even after one Pod was manually deleted.

This demonstrates the self-healing capability of Kubernetes.

## 15. Final Results

The experiment was successfully completed.

Experiment: Docker Desktop Setup
Result: Successful

Experiment: Kind Cluster Creation
Result: Successful

Experiment: Three-Node Cluster
Result: Successful

Experiment: NGINX Deployment
Result: Successful

Experiment: Service Creation
Result: Successful

Experiment: Browser Access
Result: Successful

Experiment: Scaling from 3 to 6 Replicas
Result: Successful

Experiment: Pod Deletion
Result: Successful

Experiment: Automatic Pod Replacement
Result: Successful

Experiment: Final Running Replicas
Result: 6

Final Observation:

The Kubernetes cluster successfully maintained six NGINX application replicas across two worker nodes.

During the self-healing experiment, one NGINX Pod (web-5fc9f4bf66-4mxkh) was manually deleted.

Kubernetes automatically created a replacement Pod (web-5fc9f4bf66-q6jq6) on kind-worker2 with a new IP address of 10.244.1.5.

The Deployment successfully restored and maintained the desired replica count of 6/6.

Thus, the experiment demonstrated Kubernetes application deployment, scaling, service exposure, and automatic Pod recovery.

## 16. Applications of Kubernetes

Kubernetes is commonly used in:

- Containerized application deployment
- Microservices architecture
- Cloud-native applications
- Application scaling
- Load distribution
- Automatic recovery of failed containers
- Continuous deployment
- Distributed application management

## 17. Conclusion

This experiment demonstrated the practical implementation of a multi-node Kubernetes cluster using Kind on Windows.

A cluster containing one control plane and two worker nodes was successfully created. An NGINX application was deployed and exposed using a Kubernetes Service.

The application was scaled from three to six replicas. The self-healing experiment demonstrated that Kubernetes automatically replaces a deleted Pod and maintains the desired number of replicas.

Thus, the experiment provided practical knowledge of Kubernetes cluster management, application deployment, scaling, service exposure, and self-healing.

## 18. Final Output Screenshot

The following screenshot shows the final Kubernetes output after deleting one NGINX Pod and verifying that Kubernetes automatically created a replacement.

## Screenshots

**Docker-Desktop.png**

![Docker_Desktop.png](1.png)

**Docker hello world.png**

![ Docker hello world.png](2.png)

**Docker Containers.png**

![Docker Containers.png](3.png)


**Nginx Browser Output.png**

![Nginx Browser Output.png](4.png)

**Self Healing.png**

![Self Healing.png](5.png)



## 19. GitHub Workflow

The experiment is maintained in the existing GitHub repository.

Repository: 5th-sem-labs

Project Directory: CC-Experiment-3-Kubernetes

Check Git Status:

git status

Add Project Files:

git add CC-Experiment-3-Kubernetes

Commit Changes:

git commit -m "Add Kubernetes Lab Experiment 3"

Push to GitHub:

git push origin main

## 20. Author

Monika.M.B
CSE (Artificial Intelligence) Student



