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
3. Jenkins renders the Helm chart using `chart/values-dev.yaml` and that image reference, then updates `systems/hr/dev/ilay-infrastructure-api.yaml`.
4. The pipeline commits the manifest to `main` if its content has changed. Argo CD detects the revision and applies the desired state to Kubernetes.

For reference, the rendering step uses the following command from the application repository (with Jenkins-provided environment variables and the GitOps repository cloned into `gitops/`):

```sh
helm template "$APP_NAME" ./chart \
  -f ./chart/values-dev.yaml \
  --namespace hr \
  --set-string image.repository="$IMAGE_REPO" \
  --set-string image.tag="$IMAGE_TAG" \
  > "gitops/systems/hr/dev/$APP_NAME.yaml"
```

The pipeline writes to DEV only. Credentials are supplied by Jenkins, not stored in the manifests. `helm template` generates YAML without installing resources; application deployment is handled by Argo CD.

## Environments

| Setting | DEV | QA | PRD |
| --- | --- | --- | --- |
| Helm values override | `chart/values-dev.yaml` | `chart/values-qa.yaml` | `chart/values-prd.yaml` |
| Resource name and application label | `ilay-infrastructure-api` | `ilay-infrastructure-api-qa` | `ilay-infrastructure-api-prd` |
| Replicas | 1 | 2 | 3 |
| CPU request / limit per container | 100m / 500m | 150m / 600m | 200m / 1000m |
| Memory request / limit per container | 128Mi / 256Mi | 192Mi / 384Mi | 256Mi / 512Mi |
| Ingress host | `dev.infrastructure.local` | `qa.infrastructure.local` | `prd.infrastructure.local` |
| Manifest updates | Jenkins | Manual rendering | Manual rendering |
| Argo CD deployment | Active (`hr`) | Not configured | Not configured |

The chart loads `values.yaml` by default. Each environment file overrides only its own settings, and Jenkins supplies the DEV image repository and build-number tag through `--set-string`. All environments share the container port `5000`, Service port `80`, ClusterIP Service type and `/health` probes.

QA and PRD manifests are rendered manually from the application chart using their respective values files and environment-specific release names. Their existing image tag (`18`) was retained when regenerating the manifests; the tag's availability and runtime behavior were not verified. There is no automated promotion pipeline for these environments.

Only DEV is active in the single-cluster lab. Before activating QA or PRD, configure separate namespaces or clusters and permitted Argo CD destinations. Their distinct resource names and ingress hosts reduce naming conflicts but do not provide environment isolation by themselves. Resource sizing is illustrative, not based on load testing. The API stores records in local JSON files, so multiple replicas would not share a consistent data store without additional storage/application changes.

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

The active Deployment runs one replica of `ilaygueta/ilay-infrastructure-api` with a build-numbered tag. The container listens on port `5000`. A ClusterIP Service exposes port `80` and routes to port `5000`; the NGINX Ingress routes `dev.infrastructure.local` to that Service. Readiness and liveness probes use `/health`.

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

Service port-forwarding bypasses the Ingress and does not validate its routing.

### Test Ingress routing

The local lab uses the NGINX Ingress Controller in namespace `nginx-ingress`. Its Service, `nginx-ingress-controller`, is a NodePort Service exposing HTTP on Service port `80` and NodePort `31080`. The application has its own ClusterIP Service in `hr` (port `80` to container port `5000`).

To test actual Ingress routing without changing local DNS, keep this command running in one terminal:

```powershell
kubectl -n nginx-ingress port-forward svc/nginx-ingress-controller 8083:80
```

In another terminal (Windows PowerShell):

```powershell
curl.exe --fail -H "Host: dev.infrastructure.local" http://localhost:8083/health
```

The explicit HTTP Host header selects the DEV Ingress rule. Browser access using the hostname requires local name resolution and a reachable Ingress endpoint; the port-forward test does not validate DNS or direct NodePort reachability.

## Rollback

Restore a previously working DEV manifest in Git and commit the change to `main`. Ensure the referenced image tag is still available in Docker Hub. Argo CD will reconcile the restored desired state; verify the Application status and the health endpoint. A direct `helm rollback` is not the rollback mechanism for this GitOps deployment.

## Validation

Verified in the local lab on 7 December 2026:

- Helm lint and template rendering succeeded for the three environment values files.
- QA and PRD manifests were rendered and pushed to Git; the Jenkins pipeline completed successfully and published the updated DEV manifest with `dev.infrastructure.local`.
- The DEV `/health` endpoint responded through the NGINX Ingress Controller port-forward with the matching HTTP Host header.

QA and PRD were not deployed or runtime-tested. Local hostname resolution was not verified.
