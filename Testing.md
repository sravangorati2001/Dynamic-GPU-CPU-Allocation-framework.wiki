Overview
This repository includes unit tests to validate the functionality of utility functions used in a Kubernetes environment. The test suite is designed to ensure the correctness of key operations like token extraction, pod deletion handling, and label-based pod classification for on-premises and edge devices. The tests utilize the testing package from Go, along with the mock library from github.com/stretchr/testify for mocking Kubernetes API interactions.

**Demo:**

[https://drive.google.com/file/d/1_qbRFCs8HZ_4bqDuoJ7XHNgJqoH3Qw21/view?usp=sharing](https://drive.google.com/file/d/1_qbRFCs8HZ_4bqDuoJ7XHNgJqoH3Qw21/view?usp=sharing)

**Tools and Libraries Used**
1. Go Testing (testing)
The testing package is a built-in Go library for writing and running tests. It provides a simple framework to organize test cases into functions and run them with go test.
2. Testify (github.com/stretchr/testify/mock)
Testify is a popular Go library for writing tests. It includes tools for creating mocks and making assertions.
The mock package is used to simulate Kubernetes API interactions without needing a live Kubernetes cluster.
3. Kubernetes Client Libraries
k8s.io/api/core/v1: Defines Kubernetes Pod and metadata structures used in tests.
k8s.io/apimachinery/pkg/apis/meta/v1: Provides helper methods and structures for Kubernetes metadata.
k8s.io/apimachinery/pkg/util/wait: Used for polling and retrying operations.
4. Error Handling
The k8s.io/apimachinery/pkg/api/errors library is used to simulate Kubernetes-specific errors like NotFound.
How the Testing Works
Mocking Kubernetes API Calls
A MockPodGetter struct is implemented using the mock.Mock type to simulate Kubernetes API calls. This avoids the need for an actual Kubernetes cluster during testing.
The mocked methods return predefined responses based on the test scenario, allowing fine-grained control over the test behavior.
Unit Testing
Each test function focuses on a specific utility function. The tests cover various edge cases, ensuring the utility functions behave as expected under different conditions.

## Test Functions Explained

**1. TestExtractJupyterToken**
Purpose: Tests the extractJupyterToken function, which parses log strings to extract a Jupyter Notebook token.
How It Works:
The function takes a log string and extracts the token using predefined logic.
The test cases include scenarios for valid tokens, missing tokens, and empty logs.
Assertions: Compares the extracted token with the expected token for each test case.

![image](https://github.com/user-attachments/assets/4f72c4ad-f559-40f2-a70b-303313af834b)


**2. TestWaitForPodDeletion**
Purpose: Tests the logic for polling a Kubernetes Pod to verify its deletion.
How It Works:
A MockPodGetter simulates Kubernetes API calls to check for a Pod's existence.
The test uses wait.PollImmediate to repeatedly query the mocked API until the Pod is deleted or a timeout occurs.
Assertions:
Confirms that the polling logic correctly identifies when the Pod is deleted.
Ensures no unexpected errors occur during polling.

![image](https://github.com/user-attachments/assets/b5f96a0e-1012-4d68-973c-b365c45c6ff9)


**3. TestIsOnPremises**
Purpose: Tests the isOnPremises function, which determines if a Pod is running on-premises based on its labels.
How It Works:
The function checks the Pod's location label for the value on-premises.
The test cases cover Pods with different labels and missing labels.
Assertions: Verifies that the function correctly identifies Pods as on-premises or not.

![image](https://github.com/user-attachments/assets/a753a4c5-cc7c-4d82-a43a-3af677cac131)


**4. TestIsEdgeDevice**
Purpose: Tests the isEdgeDevice function, which determines if a Pod is running on an edge device based on its labels.
How It Works:
Similar to isOnPremises, but the function checks for the location label value edge.
The test cases cover Pods with different labels and missing labels.
Assertions: Verifies that the function correctly identifies Pods as edge devices or not.

![image](https://github.com/user-attachments/assets/8c00c372-a324-47c3-8cf2-62e49b0a6522)



**Run tests:**

`go test -v`


**Output:**

![image](https://github.com/user-attachments/assets/9043104b-2c8b-4b6c-a624-65a9cba2e5ab)
