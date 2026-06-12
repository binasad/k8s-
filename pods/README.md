# Kubernetes Pods - Container Patterns Demo

This directory contains manifests demonstrating advanced Kubernetes Pod container patterns, specifically **Init Containers** and **Sidecar Containers**.

---

## 1. Init Containers Demo

### About Init Containers
**Init Containers** are specialized containers that run to completion before the main application containers in a Pod start. They are commonly used to perform setup tasks, such as waiting for dependencies, performing migrations, or downloading configurations.

### Key Behaviors:
- **Sequential Execution**: If multiple init containers are defined, they run sequentially in the specified order.
- **Pre-requisite for App Containers**: The main app containers only start after all init containers have successfully exited with a `0` status code.
- **Restart on Failure**: If an init container fails, Kubernetes restarts the Pod repeatedly until it succeeds (unless `restartPolicy` is set to `Never`).

### Configuration
In [init-container.yml](file:///home/saad/Desktop/k8s/pods/init-container.yml):
- **Init Container (`init-container`)**: Runs `busybox` and sleeps for 10 seconds to simulate setup work.
- **Main Container (`main-container`)**: Runs `busybox` and outputs a message. It starts only after the init container completes successfully.

### How to Run and Verify

1. **Deploy the Pod:**
   ```bash
   kubectl apply -f init-container.yml
   ```

2. **Verify Pod Status:**
   You should see the status transition from `Init:0/1` to `PodInitializing` and finally to `Completed`:
   ```bash
   kubectl get pods
   ```

3. **Check Logs:**
   - For the init container:
     ```bash
     kubectl logs init-test -c init-container
     ```
   - For the main container:
     ```bash
     kubectl logs init-test -c main-container
     ```

---

## 2. Sidecar Containers Demo

### About Sidecar Containers
A **Sidecar Container** is a utility container that runs alongside the main application container within the same Pod. They share the same lifecycle, network namespace, and can share storage volumes. Common use cases include:
- Shipping/collecting logs (e.g., Fluentd, Logstash).
- Proxying network traffic (e.g., Envoy, Service Mesh sidecars).
- Syncing configuration files or secrets.
- Monitoring and exporting metrics.

### Configuration
In [sidecar-container.yml](file:///home/saad/Desktop/k8s/pods/sidecar-container.yml):
- **Shared Volume (`shared-logs`)**: An `emptyDir` volume mounted by both containers.
- **Main Container (`main-container`)**: Runs `busybox` and appends a message (`'hello dosto'`) to `/var/log/app.log` every 5 seconds.
- **Sidecar Container (`sidecar-container`)**: Runs `busybox` and tails the log file (`tail -f /var/log/app.log`) in real-time.

### How to Run and Verify

1. **Deploy the Pod:**
   ```bash
   kubectl apply -f sidecar-container.yml
   ```

2. **Verify Pod Status:**
   Since both containers run indefinitely, the Pod should remain in the `Running` state:
   ```bash
   kubectl get pods
   ```

3. **Check Logs:**
   View the logs of the sidecar container to see the messages produced by the main container:
   ```bash
   kubectl logs sidecar-test -c sidecar-container
   ```

---

## General Kubernetes Pod Management

> [!IMPORTANT]
> **Pod Immutability**
> Most fields in a Pod specification (except for `spec.containers[*].image` and a few others) are immutable once the pod is created. If you modify [init-container.yml](file:///home/saad/Desktop/k8s/pods/init-container.yml) or [sidecar-container.yml](file:///home/saad/Desktop/k8s/pods/sidecar-container.yml) and try to `kubectl apply` them again, you will get an immutability error.
> 
> **Solution:** Recreate the Pod by deleting and re-applying:
> ```bash
> kubectl delete -f <filename>.yml
> kubectl apply -f <filename>.yml
> ```

### Multi-Container Log Options
Since these pods contain multiple containers, you can view logs for all containers at once using:
```bash
kubectl logs <pod-name> --all-containers
```
