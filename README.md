# Voting App on Kubernetes (Minikube)

A microservices-based voting application deployed on a local Kubernetes cluster using **Minikube**. This project demonstrates core Kubernetes concepts — Deployments, Services, inter-pod networking, and multi-container application architecture — by running a vote-and-result pipeline backed by Redis and PostgreSQL.

## Architecture

```
                ┌─────────────┐
   User ──────► │  Vote App   │───────┐
                └─────────────┘       │
                                       ▼
                                 ┌───────────┐
                                 │   Redis   │  (vote queue)
                                 └───────────┘
                                       │
                                       ▼
                                 ┌───────────┐
                                 │  Worker   │  (processes votes)
                                 └───────────┘
                                       │
                                       ▼
                                 ┌───────────┐
                                 │ PostgreSQL│  (stores results)
                                 └───────────┘
                                       ▲
                                       │
                ┌─────────────┐       │
   User ◄────── │ Result App  │───────┘
                └─────────────┘
```

- **Vote** — Web frontend where users cast a vote. Pushes votes to Redis.
- **Redis** — In-memory queue that temporarily holds incoming votes.
- **Worker** — Background service that consumes votes from Redis and persists them to PostgreSQL.
- **PostgreSQL** — Stores the final vote counts.
- **Result** — Web frontend that reads from PostgreSQL and displays live results.

## Tech Stack

- **Kubernetes** (Minikube) — container orchestration
- **Docker / Docker Hub** — image build and distribution
- **Redis** — message queue
- **PostgreSQL** — persistent data store
- Application images: [`dockersamples/examplevotingapp_vote`](https://hub.docker.com/r/dockersamples/examplevotingapp_vote), `dockersamples/examplevotingapp_worker`, `dockersamples/examplevotingapp_result`

## Repository Structure

```
.
├── redis-deployment.yaml     # Redis Deployment
├── redis-service.yaml        # Redis Service (ClusterIP)
├── db-deployment.yaml        # PostgreSQL Deployment
├── db-service.yaml           # PostgreSQL Service (ClusterIP)
├── vote-deployment.yaml      # Vote app Deployment + Service (NodePort)
├── worker-deployment.yaml    # Worker Deployment (no Service — background consumer)
├── result-deployment.yaml    # Result app Deployment + Service (NodePort)
└── README.md
```

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Getting Started

### 1. Start Minikube

```bash
minikube start
```

### 2. Deploy Redis

```bash
kubectl apply -f redis-deployment.yaml
kubectl apply -f redis-service.yaml
```

### 3. Deploy PostgreSQL

```bash
kubectl apply -f db-deployment.yaml
kubectl apply -f db-service.yaml
```

### 4. Deploy the Vote app

```bash
kubectl apply -f vote-deployment.yaml
```

### 5. Deploy the Worker

```bash
kubectl apply -f worker-deployment.yaml
```

### 6. Deploy the Result app

```bash
kubectl apply -f result-deployment.yaml
```

### 7. Verify everything is running

```bash
kubectl get pods
kubectl get svc
```

All pods should show `Running` with full readiness (e.g. `1/1`).

## Accessing the Application

Open the Vote app:

```bash
minikube service vote-service
```

Open the Result app:

```bash
minikube service result-service
```

Cast a vote in the Vote app, then refresh the Result app — the vote count should update within a few seconds once the Worker processes it.

## Useful Commands

Check logs for a specific pod (helpful for debugging connectivity issues):

```bash
kubectl logs <pod-name>
```

Describe a pod to see events (image pull issues, crash reasons, etc.):

```bash
kubectl describe pod <pod-name>
```

Scale a deployment up or down:

```bash
kubectl scale deployment <deployment-name> --replicas=<n>
```

Delete all resources created by this project:

```bash
kubectl delete -f .
```

Stop the Minikube cluster:

```bash
minikube stop
```

## What I Learned

- Building and pushing custom Docker images to Docker Hub
- Writing Kubernetes Deployment and Service manifests
- Service discovery via Kubernetes DNS (pods referring to each other by Service name, e.g. `redis`, `db`)
- Debugging common issues: `ImagePullBackOff`, pods stuck in `ContainerCreating`, pods stuck `Terminating`
- Difference between `ClusterIP` (internal-only) and `NodePort` (externally accessible) Services
- Scaling Deployments and cleaning up cluster resources

## Future Improvements

- [ ] Move PostgreSQL credentials into a Kubernetes `Secret` instead of plain environment variables
- [ ] Add a `PersistentVolumeClaim` for PostgreSQL so data survives pod restarts
- [ ] Add an `Ingress` controller for cleaner routing instead of NodePort
- [ ] Add resource limits/requests to each Deployment
- [ ] Set up a CI/CD pipeline to auto-build and push images on commit

## License

This project is for educational purposes, built while learning Docker and Kubernetes fundamentals.