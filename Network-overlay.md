In this task, I focused on creating a network overlay to enable communication between pods across different nodes.

-   **Created Two Nodes:** Set up two distinct Kubernetes nodes to host the pods.
-   **Used CNI (Container Network Interface):** Employed a CNI plugin for advanced network configuration, improving connectivity across nodes.
-   **Implemented Pod Communication:** Enabled seamless communication between pods running on different nodes through the network overlay.

### Detailed Instructions: Network Overlay  with Jupyter Notebooks

1.  **Create Two Nodes:**
    
    -   Set up two nodes in the Kubernetes cluster, either using Minikube or a managed service.
    -   Verify nodes:
        

        
        `kubectl get nodes` 
        
2.  **Install CNI Plugin:**
    
    -   Apply a CNI plugin (Calico or Flannel) for network configuration:
        
   
        `kubectl apply -f CNI-plugin.yaml` 
        
3.  **Deploy Jupyter Notebooks on Separate Nodes:**
    
    -   Deploy Jupyter notebooks on the two different nodes:
        

        
        `kubectl run jupyter1 --image=jupyter/minimal-notebook --nodeName=node1
        kubectl run jupyter2 --image=jupyter/minimal-notebook --nodeName=node2` 
        
4.  **Establish Pod Communication:**
    
    -   Enable communication between the two Jupyter notebook pods across the nodes.