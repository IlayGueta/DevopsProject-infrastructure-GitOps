# Infrastructure API GitOps

This repository holds rendered Kubernetes manifests for the Infrastructure API and the Argo CD configuration that will deploy them. The Python application, Dockerfile, Jenkinsfile, and Helm chart remain in the separate code repository.

## Repository structure

```text
ApplicationSet/
  project.yaml
  systems-manifests.yaml
systems/hr/
  dev/ilay-infrastructure-api.yaml
  qa/ilay-infrastructure-api.yaml
  prd/ilay-infrastructure-api.yaml
```

Each application file is the output of `helm template`, containing a Service, Deployment, and Ingress. It is not a Helm values file. Resource names derive from the Helm release name through the existing chart helper.

## Environments

| Environment | Image tag | Replicas | Ingress host | Automatic deployment |
| --- | --- | --- | --- | --- |
| dev | 18 | 1 | infrastructure.local | Configured in the ApplicationSet |
| qa | 18 | 1 | infrastructure.local | Disabled in the single-cluster lab |
| prd | 18 | 1 | infrastructure.local | Disabled in the single-cluster lab |

All environments currently share the same baseline configuration. The department `hr` is the Kubernetes namespace. Only dev is selected by `systems/*/dev/*.yaml`. Deploying these identical environment files together into hr would cause resource collisions. Separate clusters or a revised isolation design are required before enabling additional environments.

## Render manifests

Run from the code repository with Helm installed. Use an image tag that has already been pushed to Docker Hub; replace 18 with the intended build number.

```sh
helm lint ./chart
helm template ilay-infrastructure-api ./chart --namespace hr --set-string image.tag=18 > ../DevopsProject-infrastructure-GitOps/systems/hr/dev/ilay-infrastructure-api.yaml
```

Render qa and prd to their respective paths when preparing or promoting a release. Environment differences can be supplied with `-f` values files while rendering; the committed application files remain plain Kubernetes YAML.

## Argo CD configuration

`ApplicationSet/project.yaml` permits only this GitOps repository and the hr namespace in the local cluster. `ApplicationSet/systems-manifests.yaml` uses that `my-project`, selects dev application files, and configures automatic sync, pruning, self-healing, and namespace creation. The expected Application name is `hr-dev-ilay-infrastructure-api`.

After local tests, review and approve the Git commit and push before applying the following configuration. Argo CD reads remote main, so local files alone do not make applications available to its Git generator.

```sh
kubectl --context docker-desktop -n argocd apply -f ApplicationSet/project.yaml
kubectl --context docker-desktop -n argocd apply -f ApplicationSet/systems-manifests.yaml
kubectl --context docker-desktop -n argocd get applications,applicationsets
```

The local trial application currently exists in hr from direct kubectl apply. Review its resources before transferring management to Argo CD, and do not leave two Applications managing the same resources.

## Local validation results

Validated on 2026-11-29 using Docker Desktop Kubernetes v1.34.3:

- Helm 3.17.3 lint and rendering passed.
- Server dry-run passed for dev, qa, prd, AppProject, and ApplicationSet.
- Image `ilaygueta/ilay-infrastructure-api:18` was available for Linux amd64.
- A direct trial deployment of dev reached Ready 1/1 with zero restarts at inspection.
- GET /health returned HTTP 200 with status healthy; GET /machines and GET / returned HTTP 200 through a temporary Service port-forward.
- The same endpoints returned HTTP 200 through the Ingress controller using Host infrastructure.local.

The Ingress test used the F5 NGINX Ingress Controller chart 2.9.1, with the ClusterIP service and `controller.enableCustomResources=false`. Its `nginx` IngressClass matches the approved application chart. This is a different controller from the retired Kubernetes ingress-nginx project. The controller chart was rendered with Helm and applied with kubectl, so it is not a Helm-managed release.

Reproduce the Ingress test with the installed controller:

```sh
kubectl --context docker-desktop -n nginx-ingress port-forward --address 127.0.0.1 service/nginx-ingress-controller 18081:80
```

In another terminal:

```sh
curl -H "Host: infrastructure.local" http://127.0.0.1:18081/health
curl -H "Host: infrastructure.local" http://127.0.0.1:18081/machines
```

Temporary test port-forwards were stopped after validation. The trial application and controller remain running. Argo CD v3.6.3 is installed in argocd, but the project ApplicationSet has not been applied.

## Remaining integration checks

- Implement the Jenkins GitOps stage: clone this repository, render with the current BUILD_NUMBER, commit only the application file, and push after approval. The current Jenkinsfile still deploys directly with Helm.
- After an approved push and ApplicationSet activation, verify that the generated Application is Synced and Healthy and deploys only its own file into hr.
- Verify that a subsequent CI build changes the image tag and Argo CD updates the running workload automatically.
- Capture rollout, application status, and health-check evidence for submission.

Server dry-run validates resource schemas and admission; it does not run ApplicationSet generation or prove Git synchronization. No automatic CI-to-GitOps update has been validated yet.

## References

- Code repository: https://github.com/IlayGueta/DevopsProject-containerized-infrastructure-app
- GitOps repository: https://github.com/IlayGueta/DevopsProject-infrastructure-GitOps
- Argo CD setup: https://argo-cd.readthedocs.io/en/stable/getting_started/
- NGINX controller: https://docs.nginx.com/nginx-ingress-controller/install/helm/open-source/
