# Day 5 – Kubernetes Deployment with Auto-Scaling (Minikube)

This project demonstrates deploying a simple Node.js application on a **Minikube Kubernetes cluster**, exposing it through a **NodePort service**, and enabling **Horizontal Pod Autoscaling (HPA)**.  

The process also documents the troubleshooting of common issues (such as `ImagePullBackOff`) and how they were resolved.

---

## **1. Project Structure**

/EL-t5
├── src/
│ └── index.js # Node.js application entrypoint
├── package.json
├── package-lock.json
├── Dockerfile # Multi-stage build for Node.js app
├── deployment.yaml # Kubernetes Deployment manifest
├── service.yaml # Kubernetes Service manifest
├── hpa.yaml # Horizontal Pod Autoscaler manifest
├── screenshots/ # All verification screenshots
└── README.md # Documentation


---

## **2. Process Overview**

### Step 1 – Start Minikube
Check Minikube status and start if stopped:
minikube status
minikube start

### Step 2 – Build Docker Image Inside Minikube Environment
eval $(minikube docker-env)
docker build -t el-t5-node:latest .

> **Why this?**  
> Building inside Minikube’s Docker engine ensures the cluster can use the image without needing to push to Docker Hub.

---

### Step 3 – Kubernetes Manifests
We created:
- **deployment.yaml** – Defines pods, replicas, resource requests/limits, liveness and readiness probes, and sets `imagePullPolicy: IfNotPresent` to use local image.
- **service.yaml** – NodePort service exposing the app on port `31000`.
- **hpa.yaml** – Autoscaling config (`minReplicas=2`, `maxReplicas=6`, CPU target=50%).

---

### Step 4 – Deploy to Kubernetes
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml

Verify:
kubectl get pods
kubectl get svc
kubectl get hpa

---

### Step 5 – Troubleshooting Errors

#### Error: `ImagePullBackOff`
**Cause:**  
Kubernetes tried to pull `el-t5-node:latest` from Docker Hub instead of using the locally built image.

**Fix:**
1. Added `imagePullPolicy: IfNotPresent` in `deployment.yaml`.
2. Rebuilt image inside Minikube Docker:
eval $(minikube docker-env)
docker build -t el-t5-node:latest .

3. Deleted old pods to force reload:
kubectl delete pod -l app=el-t5-node

4. Reapplied manifests.

---

### Step 6 – Accessing the Application
minikube service el-t5-node-service --url

This opens the app in the browser or gives you the URL for `curl`.

---

### Step 7 – Enabling Metrics for HPA
minikube addons enable metrics-server

text
Wait 1–2 minutes and check HPA readings:
kubectl get hpa

---

### Step 8 – Testing Autoscaling
We generated load to push CPU usage:

**If `hey` not installed**:
sudo apt install hey


**Run load test**:
hey -n 1000 -c 50 <service-url THAT I NEED TO COPY>



Watch HPA scale:
kubectl get hpa -w
kubectl get pods -w


---

## **9. Commands Summary**
Minikube
minikube status
minikube start
eval $(minikube docker-env)

Docker
docker build -t el-t5-node:latest .

Kubernetes Apply
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml

Troubleshooting Image Issues
kubectl delete pod -l app=el-t5-node

Access Service
minikube service el-t5-node-service --url

HPA & Metrics
minikube addons enable metrics-server
kubectl get hpa
kubectl get hpa -w
kubectl get pods -w

Load Testing
sudo apt install hey
hey -n 1000 -c 50 <service-url>


---

## **10. Issues Faced & Fix Summary**

| Issue                      | Cause                                                | Solution |
|----------------------------|------------------------------------------------------|----------|
| ImagePullBackOff / ErrImagePull | Kubernetes tried to fetch from Docker Hub | Built image inside Minikube Docker, set `imagePullPolicy: IfNotPresent` |
| CPU not exceeding threshold | Requests too light / short test duration | Used `hey` tool with higher concurrency, ensured service URL used |
| HPA showing `<unknown>` CPU| Metrics server not reporting yet                      | Enabled `metrics-server` addon and waited for the metrics to become available |

---

## **11. Output & Screenshots**
![alt text](image.png) 
![alt text](image1.png)
![alt text](<image copy 2.png>) 
![alt text](<image copy.png>) 