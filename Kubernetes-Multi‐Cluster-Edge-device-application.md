## Overview

In this research project, I implemented a distributed system composed of multiple clusters on both local and edge devices, then centralized them using Karmada, an open-source tool designed for managing multi-cluster Kubernetes environments. My approach involved setting up clusters on local devices, which are easier to control and monitor, and edge devices, which are closer to data sources and provide faster response times for specific services. By using Karmada, I was able to coordinate and manage all clusters centrally, creating a unified system that reduces the complexity of working with individual clusters and simplifies scaling and resource allocation across various devices.

For usability, I developed an integrated user interface (UI) that allows users to choose a target cluster for service deployment with a few clicks, bypassing the need to individually configure each cluster. This UI also includes a cluster-selection option, enabling users to pick specific clusters for specialized tasks, maximizing flexibility. Additionally, I created a dashboard to display the status of each cluster, including the services deployed and their status. 

Next, I will be integrating all the clusters with Prometheus and Grafana to monitor the metrics of each service and cluster. Ml Algorithm to use the data and predict the next deployments after checking available resources and all the devices to distribute the load. And after that, I will add test cases and validate their performance.

## Features

* **Multi-Cluster Management:** Centralized control with Karmada for multiple clusters on local and edge devices.
* **Cluster Distribution:** Supports both local and edge clusters for flexible deployments.
* **Integrated UI:** User-friendly interface for selecting clusters and deploying services.
* **Real-Time Dashboard:** Monitors cluster health, version, and node details.
* **Service Health Monitoring:** Tracks service status, IPs, ports, and uptime within each cluster.
* P**erformance Evaluation:** Measures deployment speed, response time, and system reliability.



## Architecture Overview:

The architecture of this system consists of multiple clusters deployed across both local and edge devices. These clusters are categorized into "Cluster-1," "Cluster-2," and "Edge-Cluster." The central component of the architecture is a centralized management system (using Karmada), which allows unified control and coordination of the clusters, regardless of their location.

On the local system, "Cluster-1" and "Cluster-2" are established, each containing multiple pods (individual units of deployment within a cluster). "Cluster-1" hosts two pods (Pod1 and Pod2), while "Cluster-2" contains a single pod (Pod1). On the edge device, the system includes both the "Edge-Cluster" and a second instance of "Cluster-2," each with one pod. This setup allows the centralized system to deploy, manage, and monitor services across all clusters, leveraging the advantages of both local and edge resources for flexible, distributed computing.

![Centralized-system](https://github.com/user-attachments/assets/1a539eab-16fb-45a6-aab5-44d03648a1ee)




## Application:

**Demo:** https://drive.google.com/file/d/1xtdbjU5dxJklM54R9kdw-grq9jSGesrf/view?usp=sharing

* This is the dashboard to list all the clusters and to see the status.

![image](https://github.com/user-attachments/assets/8b3b24c7-3c00-4661-9f6d-2903d7c319ec)


* This is the page to see all the deployments in each cluster 

![image](https://github.com/user-attachments/assets/849660a8-a1ba-4fa9-a691-e11effab028b)



## 1. Host Cluster Setup

### 1.1 Install Docker
```bash
# Update package list
sudo apt-get update

# Install required packages
sudo apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common

# Add Docker's GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Add Docker repository
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io

# Configure Docker user permissions
sudo usermod -aG docker $USER
sudo systemctl start docker
sudo systemctl enable docker

# Log out and log back in for group changes to take effect
```

### 1.2 Install Required Tools
```bash
# Install Minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/kubectl



# Install Karmada CLI
curl -s https://raw.githubusercontent.com/karmada-io/karmada/master/hack/install-cli.sh | sudo INSTALL_CLI_VERSION=1.8.1 bash
```


![image](https://github.com/user-attachments/assets/3ceb243e-e6df-4ef4-9816-23147e12458e)

### 1.3 Start Minikube and Initialize Karmada
```bash
# Start Minikube
minikube start --kubernetes-version=v1.24.0 --driver=docker
```

![image](https://github.com/user-attachments/assets/c87eee71-22d7-4490-92de-1be5e2f30ec7)


```
# Initialize Karmada
sudo karmadactl init --kubeconfig=$HOME/.kube/config
```

![image](https://github.com/user-attachments/assets/9d1c71c2-17fb-4e19-bcbb-c80013a64f88)

```
# Join the main cluster to Karmada
MEMBER_CLUSTER_NAME=$(cat ~/.kube/config | grep current-context | sed 's/: /\n/g'| sed '1d')
sudo karmadactl --kubeconfig /etc/karmada/karmada-apiserver.config join ${MEMBER_CLUSTER_NAME} --cluster-kubeconfig=$HOME/.kube/config

# Verify cluster registration
sudo kubectl --kubeconfig /etc/karmada/karmada-apiserver.config get clusters
```

## 2. Edge Cluster Setup

### 2.1 Install Required Tools on Edge Instance
```bash
# Install Docker (follow section 1.1)
# Install Minikube and kubectl (follow section 1.2)
# Install Karmada CLI
curl -s https://raw.githubusercontent.com/karmada-io/karmada/master/hack/install-cli.sh | sudo INSTALL_CLI_VERSION=1.8.1 bash
```

### 2.2 Start Edge Cluster
```bash
# Start Minikube with API server port
EDGE_PRIVATE_IP=$(hostname -i | awk '{print $1}')
minikube start --kubernetes-version=v1.24.0 --driver=docker --apiserver-port=8443

# Start kubectl proxy for Karmada connectivity
kubectl proxy --port=8443 --address='0.0.0.0' --accept-hosts='.*' &
```

## 3. Join Edge Cluster to Karmada

### 3.1 On Karmada Host
```bash
# Create edge cluster config
mkdir -p ~/edge-config

# replace EDGE_DEVICE_IP
cat <<EOF > ~/edge-config/config
apiVersion: v1
kind: Config
clusters:
- cluster:
    server: http://EDGE_DEVICE_IP:8443
    insecure-skip-tls-verify: true
  name: edge-cluster
contexts:
- context:
    cluster: edge-cluster
    user: edge-admin
  name: edge-cluster
current-context: edge-cluster
users:
- name: edge-admin
EOF

# Join edge cluster to Karmada
sudo karmadactl --kubeconfig /etc/karmada/karmada-apiserver.config join edge-cluster \
  --cluster-kubeconfig=/home/ubuntu/edge-config/config

# Verify cluster registration
sudo kubectl --kubeconfig /etc/karmada/karmada-apiserver.config get clusters
```
This How it Joins all the clusters to the Main System

**All the Clusters:**

![image](https://github.com/user-attachments/assets/9ae5fd64-88e1-44b6-b9ce-7f7a73ee9064)


**Make sure all services are running**

![image](https://github.com/user-attachments/assets/5cdf4d2b-63cf-4123-a294-b622050c0e4c)



## 4. Test Multi-cluster Deployment

### 4.1 Create Test Namespace and Policy
```bash
# Create namespace
sudo kubectl --kubeconfig /etc/karmada/karmada-apiserver.config create namespace edge-test

# Create PropagationPolicy
cat <<EOF | sudo kubectl --kubeconfig /etc/karmada/karmada-apiserver.config apply -f -
apiVersion: policy.karmada.io/v1alpha1
kind: PropagationPolicy
metadata:
  name: edge-deployment-policy
  namespace: edge-test
spec:
  resourceSelectors:
    - apiVersion: apps/v1
      kind: Deployment
  placement:
    clusterAffinity:
      clusterNames:
        - edge-cluster
EOF
```

### 4.2 Deploy Test Application
```bash
cat <<EOF | sudo kubectl --kubeconfig /etc/karmada/karmada-apiserver.config apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-edge
  namespace: edge-test
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-edge
  template:
    metadata:
      labels:
        app: nginx-edge
    spec:
      containers:
      - name: nginx
        image: nginx:latest
EOF
```
Check deployment on Edge Device:

![image](https://github.com/user-attachments/assets/68c7a5c0-466e-4398-b8c6-dbb00302eb74)


### References & Documentation

## Karmada Documentation

> Main Documentation: https://karmada.io/docs/

> Quick Start Guide: https://karmada.io/docs/quick-start/

> Installation Guide: https://karmada.io/docs/installation/

> Architecture Overview: https://karmada.io/docs/core-concepts/architecture/



## Kubernetes Documentation

> Minikube Documentation: https://minikube.sigs.k8s.io/docs/

> kubectl Commands: https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands

> Multi-cluster Concepts: https://kubernetes.io/docs/concepts/cluster-administration/federation/


## Docker Documentation

> Installation Guide: https://docs.docker.com/engine/install/ubuntu/

> Post-installation Steps: https://docs.docker.com/engine/install/linux-postinstall/

## Next : still working on Centralized Web UI for all the clusters to create, deploy and manage services

#### Step 3: Retrieving Pod Details from Edge Device

1.  **Select "Edge Device" in UI:** In the frontend UI on the on-premises system, I selected "Edge Device" from the dropdown. This sends a request to the backend to fetch pod details from the `edge-device` namespace on the edge device.
    
2.  **Pod Details Displayed:** The pod details (like pod name, status, and resources) from the edge device are displayed in the UI.

Demo: https://drive.google.com/file/d/1QWtbE5GvyD0zRRSA5FEYizCTjPCvu1UU/view?usp=sharing

![image](https://github.com/user-attachments/assets/d54e4fbd-f304-4bd4-b952-1e3a573ad0b8)
![image](https://github.com/user-attachments/assets/49cf80f8-4bdf-497c-aef7-36cb4db5150a)
![image](https://github.com/user-attachments/assets/b67faae4-6104-44f8-a366-21f20931ae4b)


