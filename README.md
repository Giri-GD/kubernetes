# kubernetes# Kubernetes Deployment Project

## Architecture

Docker Image → Kubernetes Deployment → Pods → NodePort Service → Users

## Components

Deployment
- 3 replicas
- Auto-healing pods

Service
- NodePort exposure
- External access to application

## Commands Used

Create deployment

kubectl apply -f deployment.yaml

Expose service

kubectl apply -f service.yaml

Check pods

kubectl get pods

Scale application

kubectl scale deployment devops-app --replicas=5

Test self healing

kubectl delete pod <pod-name>

Kubernetes automatically recreates the pod.
