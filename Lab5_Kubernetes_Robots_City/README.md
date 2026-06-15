# Lab 5 – Kubernetes: Robots City

## Objective

Learn the basics of Kubernetes using Minikube. Understand namespaces, pods, deployments, scaling, rolling updates, services, and port forwarding by deploying and managing containerized applications.

---

## Date Started

10 February 2026

## Date Completed

10 February 2026

---

## Technologies, Tools, or Software Used

* Minikube
* kubectl
* Docker
* Nginx
* YAML configuration files

---

## What I Implemented

* Started a local Kubernetes cluster using Minikube
* Created and managed namespaces
* Created and monitored pods
* Viewed pod logs and debugged crashing containers
* Used watch mode to observe live changes
* Created and managed deployments
* Scaled deployments up and down
* Performed rolling updates
* Built and deployed a custom Docker image
* Created Kubernetes Service objects
* Accessed the application using port forwarding
* Cleaned up resources after completion

---

## Steps I Followed

1. Started Minikube and verified the cluster.
2. Created two namespaces for the lab.
3. Switched the active namespace.
4. Created and inspected a pod.
5. Viewed logs from running and failing pods.
6. Used watch mode to monitor pod status.
7. Created a deployment.
8. Scaled the deployment to multiple replicas.
9. Performed a rolling update of the container image.
10. Created a custom HTML page.
11. Built a custom Docker image inside Minikube.
12. Created a deployment YAML file.
13. Deployed the custom image.
14. Created a Service for stable networking.
15. Used port forwarding to access the application.
16. Verified that the custom page loaded correctly.
17. Deleted namespaces to clean up the cluster.

---

## Project Structure

```text
PES1UG23AM099/
├── html/
│   └── index.html
├── Dockerfile
├── nginx-peslug23am099.yaml
└── peslug23am099-service.yaml
```

---

## Commands Used

```bash
# Start Minikube
minikube start
kubectl get nodes

# Namespaces
kubectl create namespace peslug23am099-alpha
kubectl create namespace peslug23am099-beta
kubectl get namespaces
kubectl config set-context --current --namespace=peslug23am099-alpha

# Pods
kubectl run citizen --image=nginx --restart=Never
kubectl get pods
kubectl describe pod citizen
kubectl logs citizen

kubectl run broken --image=busybox --restart=Never --command -- \
sh -c "echo CRASH: something went wrong >&2; exit 1"

kubectl logs broken

# Watch mode
kubectl get pods -w

# Deployments
kubectl create deployment peslug23am099 --image=nginx
kubectl scale deployment peslug23am099 --replicas=5
kubectl scale deployment peslug23am099 --replicas=3

# Rolling update
kubectl set image deployment/peslug23am099 nginx=nginx:1.25
kubectl rollout history deployment peslug23am099

# Build custom image
eval $(minikube docker-env)
docker build -t peslug23am099-nginx:1.0 .

# Apply YAML
kubectl apply -f nginx-peslug23am099.yaml
kubectl apply -f peslug23am099-service.yaml

# Port forwarding
kubectl port-forward deployment/nginx-peslug23am099 8080:80

# Cleanup
kubectl delete namespace peslug23am099-alpha
kubectl delete namespace peslug23am099-beta
```

---

## Problems I Faced

* Deployment name already existed.
* Kubernetes could not find the custom Docker image.
* Built the image outside Minikube by mistake.

---

## How I Solved Them

* Checked existing deployments before creating new ones.
* Added `imagePullPolicy: Never` to the deployment YAML.
* Used `eval $(minikube docker-env)` before building the image.

---

## Testing and Verification

* Verified pod status using `kubectl get pods`.
* Checked pod logs.
* Used watch mode to observe lifecycle changes.
* Confirmed scaling operations.
* Verified rolling updates.
* Accessed the application through port forwarding.
* Confirmed namespace cleanup after deleting resources.

---

## Results or Output

* Minikube cluster started successfully.
* Namespaces were created and managed.
* Pods and deployments worked correctly.
* Scaling and rolling updates completed successfully.
* Custom Docker image was deployed.
* Application was accessible through the browser.
* Kubernetes Service provided stable access to the application.

---

## Key Learnings

* Namespaces help organize Kubernetes resources.
* Pods are the smallest deployable units.
* Deployments manage scaling and updates.
* Services provide stable networking.
* Rolling updates minimize downtime.
* Minikube uses its own Docker environment.
* Port forwarding is useful for local testing.

---

## Things to Remember for the Future

* Check the active namespace before running commands.
* Use `-n <namespace>` when required.
* Build custom images inside Minikube.
* Use `imagePullPolicy: Never` for local images.
* Use rolling updates for safe deployments.
* Delete namespaces to remove all associated resources.

---

## Possible Improvements

* Use a LoadBalancer service.
* Add liveness and readiness probes.
* Use Helm charts for deployment management.
* Deploy on a cloud Kubernetes platform.
* Store configuration using ConfigMaps.
