# Kubernetes Course Tasks

Hands-on Kubernetes labs from **MLOps MENA**. The first lab explores how containers cooperate inside a Pod. The next three follow a FastAPI guestbook from a single MySQL server to a replicated database and GitOps-managed releases.

**[Start with the first lab](Kubernetes-Course-Tasks/Task-1/)** · **[Explore the final deployment](Kubernetes-Course-Tasks/Task-5/)** · **[View the GitOps repository](https://github.com/lamabarhoom/webapp-gitops)**

## Lab guide

Each directory includes a README with setup instructions and verification steps. The links follow the task numbers in this repository.

| Lab | What changes | What to check |
| --- | --- | --- |
| [01 · Multi-container Pods](Kubernetes-Course-Tasks/Task-1/) | An init container runs before NGINX starts. A sidecar updates the page every five seconds. | Check the init container logs and refresh the page to see the timestamp change. |
| [02 · FastAPI and MySQL](Kubernetes-Course-Tasks/Task-2/) | Two API Pods share a MySQL database. Ingress routes traffic, and storage keeps guestbook entries across Pod restarts. | Submit a message, restart the database Pod, and check that the message survives. |
| [03 · Replication and Helm](Kubernetes-Course-Tasks/Task-3/) | The app separates reads from writes. Helm packages the stack, with RBAC and network policies controlling access. | Write through the primary and check that the message reaches both read replicas. |
| [05 · Releases and GitOps](Kubernetes-Course-Tasks/Task-5/) | Health probes, rolling updates, a disruption budget, and Argo CD manage changes to the running application. | Watch requests during a rollout, test drift correction, and roll back through Git. |

## How a guestbook request travels

```mermaid
flowchart LR
    Client[Browser] --> Ingress[NGINX Ingress]
    Ingress --> API[FastAPI service]
    API -->|"POST /api/messages"| W[mysql-write]
    API -->|"GET /api/messages"| R[mysql-read]
    W --> Primary[(MySQL primary)]
    R --> A[(Replica 1)]
    R --> B[(Replica 2)]
    Primary -.->|Replication| A
    Primary -.->|Replication| B
```

The API sends writes to the primary and reads to one of two replicas. Replication can take time, so a successful write may not appear immediately on a subsequent read.

**Why two health endpoints?** The [FastAPI application](Kubernetes-Course-Tasks/Task-5/webapp/app/main.py) answers two different questions. Startup and liveness probes use `/health` to check the process. Readiness uses `/ready` to check the database paths too. A database outage can therefore take a Pod out of traffic without triggering a restart of an otherwise healthy process.

## Release and recovery tests

The final lab ran on a three-node Minikube cluster with Calico and NGINX Ingress. These results describe the recorded lab runs.

| Scenario | Configuration and observed result |
| --- | --- |
| [Rolling update](Kubernetes-Course-Tasks/Task-5/screenshots/09-zero-downtime-rolling-release.png) | With `maxSurge: 1` and `maxUnavailable: 0`, the move from `task3` to `task5` recorded **0 failed HTTP requests**. |
| [Configuration drift](Kubernetes-Course-Tasks/Task-5/screenshots/10-argocd-self-healing.png) | Argo CD reconciled a manual change back to the desired state in Git. |
| [Rollback](Kubernetes-Course-Tasks/Task-5/screenshots/11-gitops-rollback-to-task3.png) | A Git change restored the earlier `task3` release. |
| [Node drain](Kubernetes-Course-Tasks/Task-5/screenshots/12-node-drain-with-pdb.png) | The disruption budget required at least one available API Pod. The drain test recorded **0 failed HTTP requests** while the evicted Pod was rescheduled. |

## Inspect the final chart locally

With Git and Helm installed, run these commands to check and render the chart without deploying anything to a cluster.

```bash
git clone https://github.com/lamabarhoom/Kubernetes-Course-Tasks.git
cd Kubernetes-Course-Tasks/Kubernetes-Course-Tasks/Task-5

helm lint ./webapp-stack -f ./environments/dev/values.yaml
helm template webapp ./webapp-stack \
  --namespace webapp-stack \
  -f ./environments/dev/values.yaml \
  --show-only templates/webapp.yaml
```

The rendered Deployment should show the probe paths and rolling update limits above. The repeated directory name in the command reflects the repository layout.

### Run the labs on your own cluster

1. Start with [Task 3](Kubernetes-Course-Tasks/Task-3/) for the replicated guestbook. Check your node names with `kubectl get nodes` and adapt `storage.nodeName` to your environment. Use your own lab credentials.
2. Follow [Task 5](Kubernetes-Course-Tasks/Task-5/) to build and load the new image and migrate to Argo CD. Use a disposable lab cluster for the rollout and node drain exercises.
3. Before applying the [Argo CD Application](Kubernetes-Course-Tasks/Task-5/argocd/application.yaml), point `repoURL` to your own copy of [webapp-gitops](https://github.com/lamabarhoom/webapp-gitops). Review the destination and automated sync settings, including pruning and self-healing.

**Which repository controls deployment?** This repository preserves the course exercises. Argo CD tracks `charts/webapp-stack` and `environments/dev/values.yaml` on the `main` branch of the GitOps repository. Editing this local lab chart alone will not change the running deployment.
