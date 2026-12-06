# Infrastructure API | GitOps

Kubernetes deployment configuration for the Infrastructure API course project. This repository is the source of truth for the desired application state. Jenkins publishes a versioned container image and generates Kubernetes manifests; Argo CD reconciles those manifests with the local Kubernetes cluster.

**Related repositories**

- [Application source, Jenkins pipeline and Helm chart](https://github.com/IlayGueta/DevopsProject-containerized-infrastructure-app)
- [Docker Hub image](https://hub.docker.com/r/ilaygueta/ilay-infrastructure-api)
- [Terraform infrastructure](https://github.com/IlayGueta/DevopsProject-infrastructure-Terraform) — separate AWS EC2 builder environment.

## Repository layout

```text
ApplicationSet/
├── project.yaml
└── systems-manifests.yaml
systems/
└── hr/
    ├── dev/ilay-infrastructure-api.yaml
    ├── qa/ilay-infrastructure-api.yaml
    └── prd/ilay-infrastructure-api.yaml
README.md
```

| Path | Responsibility |
| --- | --- |
| `ApplicationSet/project.yaml` | Defines the Argo CD project `my-project`, the allowed Git repository and the `hr` destination in the local cluster. |
| `ApplicationSet/systems-manifests.yaml` | Generates Argo CD Applications from development manifests. |
| `systems/hr/dev/` | Desired state of the active development deployment, updated by Jenkins. |
| `systems/hr/qa/` and `systems/hr/prd/` | Stored manifests for future environments. |

Application manifests contain a Deployment, Service and Ingress. The Helm chart and its values remain in the application repository; this repository stores rendered Kubernetes YAML, not a Helm release.

## Delivery workflow

```mermaid
flowchart LR
    A[Application repository] --> B[Jenkins CI]
    B -->|Publish versioned image| C[Docker Hub]
    B -->|Render Helm chart| D[GitOps main branch]
    D -->|Desired state| E[Argo CD]
    E -->|Reconcile| F[Kubernetes]
    C -->|Pull image| F
```

1. Jenkins checks out the application code, builds the Docker image and runs Trivy, SonarQube and a smoke test.
2. The successful image is pushed to Docker Hub with the Jenkins build number as its tag.
3. Jenkins renders the Helm chart using that image reference and updates `systems/hr/dev/ilay-infrastructure-api.yaml`.
4. The pipeline commits the manifest to `main` if its content has changed. Argo CD detects the revision and applies the desired state to Kubernetes.

For reference, the rendering step uses the following command from the application repository (with Jenkins-provided environment variables and the GitOps repository cloned into `gitops/`):

```sh
helm template "$APP_NAME" ./chart \
  --namespace hr \
  --set-string image.repository="$IMAGE_REPO" \
  --set-string image.tag="$IMAGE_TAG" \
  > "gitops/systems/hr/dev/$APP_NAME.yaml"
```

The pipeline writes to DEV only. Credentials are supplied by Jenkins, not stored in the manifests. `helm template` generates YAML without installing resources; application deployment is handled by Argo CD.

## Environments

| Setting | DEV | QA | PRD |
| --- | --- | --- | --- |
| Argo CD discovery | Enabled | Disabled | Disabled |
| Destination namespace | `hr` | Not deployed | Not deployed |
| Manifest updates | Jenkins | Retained in Git | Retained in Git |
| Replicas in manifest | 1 | 1 | 1 |
| Ingress host | `infrastructure.local` | `infrastructure.local` | `infrastructure.local` |

Only DEV is active in the single-cluster lab. QA and PRD are prepared as manifest files, but no automated promotion or deployment is configured for them. Before activating additional environments, configure isolation (separate namespaces or clusters), permitted Argo CD destinations and distinct ingress routing.

## Argo CD configuration

The Git files generator discovers `systems/*/dev/*.yaml` on `main`. Each matching file produces an Application named after its department, environment and manifest filename. For this project, the generated Application is `hr-dev-ilay-infrastructure-api`.

The generated Application uses the department as its destination namespace and `directory.include` to select only its own manifest. The configured AppProject permits the `hr` namespace and the creation of Namespace resources.

| Sync setting | Effect |
| --- | --- |
| Automatic sync | Reconciles changes committed to Git. |
| `selfHeal: true` | Corrects drift in managed resources. |
| `prune: true` | Removes managed resources that are no longer declared in Git. |
| `CreateNamespace=true` | Creates the destination namespace if required and permitted. |

### Bootstrap

With Argo CD installed, the GitOps repository accessible and the correct Kubernetes context selected, run from this repository:

```sh
kubectl apply -f ApplicationSet/project.yaml
kubectl apply -f ApplicationSet/systems-manifests.yaml
kubectl -n argocd get applicationsets,applications
```

These commands configure Argo CD itself. Subsequent application updates are applied by Argo CD, not by manually applying the generated application manifest. Changes to the bootstrap files must be applied separately.

## Application access

The active Deployment runs one replica of `ilaygueta/ilay-infrastructure-api` with a build-numbered tag. The container listens on port `5000`. A ClusterIP Service exposes port `80` and routes to port `5000`; the NGINX Ingress routes `infrastructure.local` to that Service. Readiness and liveness probes use `/health`.

Check the deployed resources and the image reference:

```sh
kubectl -n hr get deployments,pods,svc,ingress
kubectl -n hr get deployment ilay-infrastructure-api -o jsonpath='{.spec.template.spec.containers[0].image}'
```

To open the Argo CD UI, keep this command running and visit `https://localhost:8081`:

```sh
kubectl -n argocd port-forward svc/argocd-server 8081:443
```

For local application testing without DNS configuration, use a separate terminal:

```sh
kubectl -n hr port-forward svc/ilay-infrastructure-api 8082:80
```

From another terminal (Windows PowerShell):

```powershell
curl.exe --fail http://localhost:8082/health
curl.exe --fail http://localhost:8082/machines
```

Direct access through `infrastructure.local` requires a reachable Ingress controller and local hostname resolution. Service port-forwarding bypasses the Ingress and does not validate its routing.

## Rollback

Restore a previously working DEV manifest in Git and commit the change to `main`. Ensure the referenced image tag is still available in Docker Hub. Argo CD will reconcile the restored desired state; verify the Application status and the health endpoint. A direct `helm rollback` is not the rollback mechanism for this GitOps deployment.

## Validation

Verified in the local lab on 6 December 2026:

- Helm lint and template rendering passed after correcting duplicate resource names in the Helm helper.
- Jenkins build #9 completed successfully, and the DEV Application reached **Synced** and **Healthy** in Argo CD. The renamed resources were present, with one Ready Pod and zero restarts at inspection.
- `/health` and `/machines` responded through the Service port-forward. Direct hostname access was not revalidated because `infrastructure.local` did not resolve locally.
