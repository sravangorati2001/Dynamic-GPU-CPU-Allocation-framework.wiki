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


#### Step-by-Step Instructions

#### Step 1: Set Up Edge Device

1.  **Install Docker, Minikube, and kubectl:** On the edge device (cloud VM), I installed Docker, Minikube, and `kubectl` to manage the Kubernetes cluster.
    
    Commands:
    
    -   Install Docker:
    
        
        `sudo apt-get update
        sudo apt-get install -y docker.io` 
        
    -   Install Minikube:
        
        `curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
        chmod +x minikube
        sudo mv minikube /usr/local/bin/` 
        
    -   Install `kubectl`:
        
     
        
        `curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
        chmod +x kubectl
        sudo mv kubectl /usr/local/bin/` 
        
2.  **Start Minikube:** Initialize Minikube on the edge device:
    

    
    `minikube start --driver=docker` 
    
3.  **Create Namespace on Edge Device:** I created a specific namespace `edge-device` to isolate the resources on the edge device:
    

    
    `kubectl create namespace edge-device` 
    
4.  **Create Pods on Edge Device:** I created two pods on the edge device in the `edge-device` namespace:
    

    
    `kubectl run mypod1 --image=nginx --restart=Never --namespace=edge-device
    kubectl run mypod2 --image=nginx --restart=Never --namespace=edge-device` 
    
5.  **Verify Pod Creation:** I checked that the pods were running correctly:

    
    `kubectl get pods --namespace=edge-device` 
    

#### Step 2: Set Up On-Premises System

1.  **Clone the Repository:** On the on-premises system, I cloned the repository for the Dynamic GPU/CPU Allocation Framework:
    

    
    `git clone https://github.com/sravangorati2001/Dynamic-GPU-CPU-Allocation-framework` 
    
2.  **Run the Frontend:**
    
    -   Navigate to the `frontend` directory and start the frontend:
        

        
        `cd frontend &&
        npm install
        npm run start` 
        
    
    This will start the frontend UI where I can select between "On-premises," "Edge Device," or "Both."
    
3.  **Run the Backend:**
    
    -   Navigate to the `backend` directory and run the backend server:
        

        
        `cd backend &&
        go run main.go` 
        
    
    The backend server fetches pod details from the on-premises or edge device based on the selection in the UI.
    
4.  **Add Server Link for Edge Device:** In the backend, I configured the server to communicate with the edge device and retrieve its pod information. This setup ensures that when "Edge Device" is selected in the UI, the system fetches the pods from the `edge-device` namespace running on the edge device.
    

#### Step 3: Retrieving Pod Details from Edge Device

1.  **Select "Edge Device" in UI:** In the frontend UI on the on-premises system, I selected "Edge Device" from the dropdown. This sends a request to the backend to fetch pod details from the `edge-device` namespace on the edge device.
    
2.  **Pod Details Displayed:** The pod details (like pod name, status, and resources) from the edge device are displayed in the UI.

Demo: https://drive.google.com/file/d/1QWtbE5GvyD0zRRSA5FEYizCTjPCvu1UU/view?usp=sharing

![image](https://github.com/user-attachments/assets/d54e4fbd-f304-4bd4-b952-1e3a573ad0b8)
![image](https://github.com/user-attachments/assets/49cf80f8-4bdf-497c-aef7-36cb4db5150a)
![image](https://github.com/user-attachments/assets/b67faae4-6104-44f8-a366-21f20931ae4b)


