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