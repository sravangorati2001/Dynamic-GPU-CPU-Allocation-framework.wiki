## Overview

In this project, I set up multiple clusters, some on a local device and others on edge devices (remote devices located close to data sources). I used a tool called Karmada to bring all these clusters together into one centralized system. This setup lets me manage all clusters as a single unit, even though they are spread across different devices. I can coordinate the clusters easily and deploy specific services (or applications) to whichever cluster I choose.

To make the system more user-friendly, I built a simple interface where users can select a cluster to deploy a service directly from the UI, avoiding the need to access each cluster manually. I also developed a dashboard that shows a summary of each cluster, displaying the services running on each one. This dashboard helps users quickly monitor the status of all clusters in one place, making it easier to manage deployments and track service health across the system.



## Architecture Overview

![Centralized-system](https://github.com/user-attachments/assets/1a539eab-16fb-45a6-aab5-44d03648a1ee)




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


