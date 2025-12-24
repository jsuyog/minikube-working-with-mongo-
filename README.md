# Minikube MongoDB Practice Project

This is a practice project for deploying MongoDB and Mongo Express on Minikube using Kubernetes manifests.

## Overview

The project includes the following Kubernetes resources:
- **Secret**: Stores MongoDB root username and password (base64 encoded).
- **ConfigMap**: Contains the MongoDB service URL.
- **MongoDB Deployment and Service**: Deploys MongoDB with authentication.
- **Mongo Express Deployment and Service**: Deploys Mongo Express web interface for MongoDB management.

## Prerequisites

- [Minikube](https://minikube.sigs.k8s.io/docs/start/) installed and running.
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed and configured to use Minikube.

## Setup Instructions

1. **Start Minikube**:
   ```bash
   minikube start
   ```

2. **Apply the Kubernetes manifests**:
   ```bash
   kubectl apply -f secret.yaml
   kubectl apply -f mongo-configmap.yaml
   kubectl apply -f mongo.yaml
   kubectl apply -f mongo-express.yaml
   ```

3. **Verify deployments**:
   ```bash
   kubectl get pods
   kubectl get services
   ```

## Accessing Mongo Express

Mongo Express is exposed via a NodePort service on port 30001.

- **URL**: `http://<minikube-ip>:30001`
- **Credentials**:
  - Username: `username` (decoded from secret)
  - Password: `password` (decoded from secret)

To get the Minikube IP:
```bash
minikube ip
```

## Usage

- Use Mongo Express to manage your MongoDB databases, collections, and documents through a web interface.
- Connect to MongoDB directly from within the cluster using the service `mongo-internal-service` on port 27017.

## Cleanup

To remove all resources:
```bash
kubectl delete -f secret.yaml
kubectl delete -f mongo-configmap.yaml
kubectl delete -f mongo.yaml
kubectl delete -f mongo-express.yaml
```

Stop Minikube:
```bash
minikube stop
```

## Notes

- This is a basic setup for learning purposes. In production, consider using persistent volumes, proper security, and resource limits.
- The MongoDB root password is set to `password` for simplicity; change it in the secret for real use.