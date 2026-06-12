# Kubernetes Pods - Init Containers Demo

This directory contains a manifest demonstrating how Kubernetes **Init Containers** work using the [init-container.yml](init-container.yml) file.

## About Init Containers

**Init Containers** are specialized containers that run to completion before the main application containers in a Pod start. They are commonly used to perform setup tasks, such as:
- Waiting for external dependencies or services (e.g., database, API) to become ready.
- Performing database migrations or configurations.
- Downloading required files, assets, or secrets.
- Setting up specific system settings or file permissions.

### Key Behaviors:
1. **Sequential Execution**: If multiple init containers are defined, they run one after another in the order they are specified in the manifest.
2. **Pre-requisite for App Containers**: App containers only start after all init containers have successfully exited with a `0` status code.
3. **Restart on Failure**: If an init container fails (non-zero exit code), Kubernetes restarts the Pod repeatedly until the init container succeeds (unless `restartPolicy` is set to `Never`).

### Demo Setup in this Folder
In [init-container.yml](init-container.yml):
- **Init Container (`init-container`)**: Runs `busybox` and sleeps for 10 seconds to simulate setup work.
- **Main Container (`main-container`)**: Runs `busybox` and outputs a message. It will not start until `init-container` completes its 10-second sleep.

## Step-by-Step Guide

### 1. Deploy the Pod
Apply the manifest to your Kubernetes cluster:
```bash
kubectl apply -f init-container.yml
```

### 2. Verify the Pod Status
List the pods to see the startup progress. You should see the status transition from `Init:0/1` to `PodInitializing` and finally to `Completed` (or `Running` depending on the container commands):
```bash
kubectl get pods
```

---

### 3. Modifying and Re-applying (Immutability Error)
If you edit [init-container.yml](init-container.yml) (for example, to change the sleep duration or command) and try to run:
```bash
kubectl apply -f init-container.yml
```
You will receive an error similar to:
> `Error from server (Invalid): ... field is immutable`

**Why?** Most fields in a Pod specification (except for `spec.containers[*].image` and a few others) are immutable once the pod is created.

#### Solution: Recreate the Pod
To apply changes, delete the existing pod first and then apply the updated file:
```bash
kubectl delete -f init-container.yml
kubectl apply -f init-container.yml
```

---

### 4. Viewing Logs for Multi-Container Pods
Since this pod contains both an **init container** and a **main container**, viewing logs requires specifying the container name using the `-c` flag.

* **To view logs for the init container:**
  ```bash
  kubectl logs init-test -c init-container
  ```

* **To view logs for the main container:**
  ```bash
  kubectl logs init-test -c main-container
  ```

* **To view logs for all containers at once:**
  ```bash
  kubectl logs init-test --all-containers
  ```
