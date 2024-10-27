#### Overview

In this task, I integrated an on-premises system (acting as a master) with a cloud VM (edge device). Two pods were created on the edge device, and the on-premises system is now able to retrieve the details of these pods. The integration allows for selecting a device from a dropdown (on-premises, edge device, or both) and fetching the corresponding pod details.

#### Architecture

-   **On-Premises System:** Acts as the master, controlling and monitoring the overall Kubernetes setup.
-   **Edge Device (Cloud VM):** Runs the actual workloads (pods). The pods are created on the edge device, but the on-premises system retrieves their details.

#### Key Tasks

1.  **Pod Creation on Edge Device:**
    
    -   I created two pods directly on the edge device using the Kubernetes command.
    -   The pods are isolated in the `edge-device` namespace, while the on-premises system remains the controller.
2.  **Pod Retrieval Based on Device Selection:**
    
    -   The frontend includes a dropdown to select the device: "On-premises", "Edge Device", or "Both".
    -   Based on the selection, the API fetches pod details from the appropriate namespace.

#### Challenges

1.  **Integrating Cloud and On-Premises:**
    -   Establishing smooth communication between the on-premises system and the cloud edge device was challenging due to differences in environments.
2.  **Fetching Pods Based on Selected Device:**
    -   Ensuring that the system fetches pods correctly based on the device selected in the dropdown required synchronizing namespaces and contexts between the systems.


# Karmada Multi-cluster Management Setup Guide

This guide provides step-by-step instructions for setting up Karmada with multiple Kubernetes clusters, including edge cluster integration.

## Prerequisites
- Ubuntu Linux system (tested on Ubuntu 24.04)
- Sufficient permissions to install system packages
- AWS EC2 instances in the same VPC (for multi-cluster setup)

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

### 1.3 Start Minikube and Initialize Karmada
```bash
# Start Minikube
minikube start --kubernetes-version=v1.24.0 --driver=docker

# Initialize Karmada
sudo karmadactl init --kubeconfig=$HOME/.kube/config
![image](https://github.com/user-attachments/assets/9d1c71c2-17fb-4e19-bcbb-c80013a64f88)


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
cat <<EOF > ~/edge-config/config
apiVersion: v1
kind: Config
clusters:
- cluster:
    server: http://EDGE_PRIVATE_IP:8443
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

This How it Joins all the clusters to Main System
![image](https://github.com/user-attachments/assets/9ae5fd64-88e1-44b6-b9ce-7f7a73ee9064)


# Verify cluster registration
sudo kubectl --kubeconfig /etc/karmada/karmada-apiserver.config get clusters
```
Minikube -> local device
Edge Cluster -> Edge Device
![image](https://github.com/user-attachments/assets/4fc8ef14-f5ac-4fc8-b3cd-05d99ccb0ac0)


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

## Important Notes
- Ensure all instances are in the same VPC for proper network connectivity
- Keep the kubectl proxy running on the edge instance
- For production environments, consider setting up proper security groups and network policies
- Replace `EDGE_PRIVATE_IP` with your actual edge instance private IP

## Troubleshooting
1. If cluster shows "Unknown" status:
   - Verify kubectl proxy is running on edge instance
   - Check network connectivity between instances
   - Verify security group settings

2. If deployment fails:
   - Check PropagationPolicy is correctly configured
   - Verify namespace exists in both clusters
   - Check Karmada controller logs

## Next Steps
- Set up monitoring
- Configure network policies
- Implement cross-cluster service discovery
- Set up load balancing
- Configure high availability

## Maintenance
Remember to maintain the kubectl proxy on the edge instance. Consider creating a systemd service for automatic restart:
```bash
cat <<EOF | sudo tee /etc/systemd/system/kubectl-proxy.service
[Unit]
Description=Kubectl Proxy Service
After=network.target

[Service]
User=ubuntu
ExecStart=/usr/local/bin/kubectl proxy --port=8443 --address='0.0.0.0' --accept-hosts='.*'
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable kubectl-proxy
sudo systemctl start kubectl-proxy
```

#### Step 3: Retrieving Pod Details from Edge Device

1.  **Select "Edge Device" in UI:** In the frontend UI on the on-premises system, I selected "Edge Device" from the dropdown. This sends a request to the backend to fetch pod details from the `edge-device` namespace on the edge device.
    
2.  **Pod Details Displayed:** The pod details (like pod name, status, and resources) from the edge device are displayed in the UI.

Demo: https://drive.google.com/file/d/1QWtbE5GvyD0zRRSA5FEYizCTjPCvu1UU/view?usp=sharing

![image](https://github.com/user-attachments/assets/d54e4fbd-f304-4bd4-b952-1e3a573ad0b8)
![image](https://github.com/user-attachments/assets/49cf80f8-4bdf-497c-aef7-36cb4db5150a)
![image](https://github.com/user-attachments/assets/b67faae4-6104-44f8-a366-21f20931ae4b)


