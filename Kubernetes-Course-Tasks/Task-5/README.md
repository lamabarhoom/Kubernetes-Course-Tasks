# Task 5 — Health Checks, Zero-Downtime Releases & GitOps with Argo CD

## Overview

This task extends the Kubernetes infrastructure and Helm chart developed in Task 3 by introducing health checks, controlled rolling updates, graceful termination, PodDisruptionBudgets, and GitOps-based deployment management using Argo CD.

The application was successfully upgraded from `task3` to `task5` without failed requests, rolled back through Git, and tested during a Kubernetes node drain.

## GitOps Repository

[webapp-gitops](https://github.com/lamabarhoom/webapp-gitops)

## Environment

| Component | Configuration |
|---|---|
| Kubernetes | v1.37.0 |
| Minikube Profile | task-3 |
| Nodes | 3 |
| Container Runtime | containerd |
| CNI | Calico |
| Ingress | NGINX Ingress Controller |
| Argo CD | v3.6.6 |
| Argo CD Helm Chart | 10.20.12 |
| Application Namespace | webapp-stack |
| Argo CD Namespace | argocd |

## Architecture

```mermaid
flowchart TD
    Developer -->|Git Push| GitHub
    GitHub -->|Desired State| ArgoCD[Argo CD]
    ArgoCD -->|Automated Sync| Kubernetes

    Client --> Ingress[NGINX Ingress]
    Ingress --> Service[Webapp Service]
    Service --> Pod1[Webapp API Pod 1]
    Service --> Pod2[Webapp API Pod 2]

    Pod1 --> Write[MySQL Write]
    Pod1 --> Read[MySQL Read Replicas]
    Pod2 --> Write
    Pod2 --> Read

    Write --> PV[PersistentVolume]
    Read --> PV
```

## 1. Cluster Preparation

The existing three-node Task 3 cluster was restored instead of creating a new cluster.

The original Helm release, container images, and persistent MySQL data were verified.

![Cluster Verification](screenshots/01-task3-cluster-verification.png)

## 2. Build and Load the New Image

The new application image was built and loaded into Minikube.

```bash
docker build --network=host -t webapp-api:task5 ./webapp
minikube -p task-3 image load webapp-api:task5
```

Both application versions were retained to support the release and rollback tests.

- `webapp-api:task3`
- `webapp-api:task5`
- `webapp-mysql:task3`

![Image Verification](screenshots/02-task5-image-build-and-load.png)

## 3. Health Checks

Three types of Kubernetes probes were configured.

| Probe | Application Check |
|---|---|
| Startup | `/health` |
| Liveness | `/health` |
| Readiness | `/ready` |

The readiness path is configurable because the previous application version does not provide the `/ready` endpoint.

MySQL containers also use startup, liveness, and readiness probes with `mysqladmin ping` and `SELECT 1`.

## 4. Zero-Downtime Deployment Configuration

The Webapp Deployment uses:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Graceful shutdown was configured using a 30-second termination grace period and a five-second `preStop` hook.

## 5. PodDisruptionBudget

A PodDisruptionBudget was created to maintain at least one available application replica during voluntary disruptions.

```yaml
minAvailable: 1
```

The Helm chart was validated using `helm lint` and `helm template`.

![Helm Validation](screenshots/03-helm-probes-rollout-pdb-validation.png)

## 6. GitOps Repository

A separate GitOps repository was created to store the Helm chart, environment-specific values, and Argo CD Application manifest.

```text
webapp-gitops/
├── charts/
│   └── webapp-stack/
├── environments/
│   └── dev/
│       └── values.yaml
└── argocd/
    └── application.yaml
```

Environment-specific configuration allows deployment of different application versions without modifying the deployment templates.

![GitOps Repository](screenshots/04-gitops-repository-initial-commit.png)

## 7. Migration from Helm to Argo CD

The existing Task 3 Helm release was removed before transferring resource ownership to Argo CD.

The MySQL data directories and the `webapp-stack` namespace were preserved.

![Data Retention](screenshots/05-helm-release-removed-data-retained.png)

## 8. Argo CD Installation

Argo CD was installed using a pinned Helm chart version.

```bash
helm install argocd argo/argo-cd \
  -n argocd \
  --create-namespace \
  --version 10.20.12
```

![Argo CD Installation](screenshots/06-argocd-installation-verification.png)

## 9. Automated GitOps Deployment

An Argo CD Application named `webapp` was configured with automated synchronization.

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
```

The application successfully reached the `Synced` and `Healthy` states.

![Argo CD Application](screenshots/07-argocd-application-synced-healthy.png)

Before the new release, the application version and previously stored MySQL messages were verified.

![Task 3 Baseline](screenshots/08-task3-baseline-verification.png)

## 10. Zero-Downtime Release

The application version was upgraded through the GitOps repository by changing the image tag to `task5` and the readiness path to `/ready`.

Continuous HTTP requests were sent during the rolling update.

### Result

- Previous version: `task3`
- New version: `task5`
- Failed requests: **0**

![Zero Downtime Release](screenshots/09-zero-downtime-rolling-release.png)

## 11. Automated Self-Healing

The application Deployment was manually scaled from two to five replicas.

```bash
kubectl scale deployment webapp-api \
  -n webapp-stack --replicas=5
```

Argo CD automatically restored the desired replica count of two, demonstrating reconciliation with the Git source of truth.

![Self Healing](screenshots/10-argocd-self-healing.png)

## 12. Git-Based Rollback

The application release was reverted using Git rather than an imperative Kubernetes rollback.

```bash
git revert --no-edit HEAD
git push
```

The application successfully returned to version `task3`. The revert was subsequently reversed to redeploy `task5`.

### Git History

| Commit | Purpose |
|---|---|
| b8df579 | Release task5 |
| ccc5a58 | Rollback to task3 |
| fafb77c | Reapply task5 |

![Git Rollback](screenshots/11-gitops-rollback-to-task3.png)

## 13. Node Drain

The PodDisruptionBudget was tested by draining `task-3-m03`, while preserving the MySQL workloads on `task-3-m02`.

The Ingress Controller was relocated before the test to maintain the client connection.

```bash
kubectl drain task-3-m03 \
  --ignore-daemonsets \
  --delete-emptydir-data
```

The application Pod was successfully evicted and rescheduled while client requests continued.

### Result

- Minimum available replicas: 1
- Allowed disruptions before drain: 1
- Failed requests during the test: **0**

![Node Drain](screenshots/12-node-drain-with-pdb.png)

The drained node was then returned to service.

```bash
kubectl uncordon task-3-m03
```

![Node Recovery](screenshots/13-node-uncordoned-verification.png)

## Troubleshooting and Environment Recovery

Several infrastructure issues were identified and addressed during the task:

| Issue | Resolution |
|---|---|
| Docker network connectivity | Built the application image using the host network |
| Minikube external connectivity | Diagnosed incoming packets with TTL 1 and applied a temporary, scoped local-network workaround |
| Interrupted image downloads | Retried failed downloads and imported cached images into Minikube |
| CoreDNS unavailable | Restored the existing CoreDNS image and updated its pull policy |
| Calico Pod unavailable | Reloaded cached images and recreated the affected Pod |
| Argo CD startup failures | Restored cluster networking and restarted the affected components |
| Incorrect PV node affinity | Backed up data, corrected the environment configuration, and recreated the PV and PVC |
| Ingress node restriction | Relocated the Ingress Controller before the drain test |

The existing cluster and MySQL data were preserved throughout the recovery process.

## Final Verification

![GitOps Verification](screenshots/14-final-gitops-verification.png)

![Health Probes Verification](screenshots/15-final-health-probes-verification.png)

![Application and Data Verification](screenshots/16-final-application-and-data-verification.png)

## Results

| Requirement | Status |
|---|---|
| Health Probes | Passed |
| Graceful Shutdown Configuration | Completed |
| Rolling Update | Passed |
| PodDisruptionBudget | Passed |
| Automated GitOps Deployment | Passed |
| Zero-Downtime Release | 0 failed requests |
| Self-Healing | Passed |
| Git-Based Rollback | Passed |
| Node Drain | 0 failed requests |
| Persistent Data Retention | Passed |

## Conclusion

This task demonstrates how Kubernetes health checks, deployment strategies, PodDisruptionBudgets, and GitOps practices work together to improve application availability and operational reliability.

Argo CD now manages application deployments using Git as the source of truth, while automated synchronization and self-healing maintain the desired cluster state.
