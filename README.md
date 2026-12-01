# Infrastructure API GitOps

This repository holds rendered Kubernetes manifests for the Infrastructure API and its Argo CD configuration. Jenkins builds and publishes the application image, renders the Helm chart with the build tag, and commits the dev manifest here. Argo CD automatically deploys that Git revision. The Python application, Dockerfile, Jenkinsfile, and Helm chart remain in the separate code repository.

The complete flow was validated on 2026-12-01: Jenkins build 7 updated dev from image tag 6 to 7, and Argo CD deployed it without a manual refresh or sync. The Application reached Synced and Healthy, and the application endpoints returned HTTP 200 through Ingress.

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

| Environment | Image tag at validation | Replicas | Ingress host | Automatic deployment |
| --- | --- | --- | --- | --- |
| dev | 7 | 1 | infrastructure.local | Enabled through the ApplicationSet |
| qa | 18 | 1 | infrastructure.local | Disabled in the single-cluster lab |
| prd | 18 | 1 | infrastructure.local | Disabled in the single-cluster lab |

The table records the validated snapshot; Jenkins changes the dev tag on subsequent successful builds. qa and prd retain the initial tag 18 and have not been promoted by this pipeline.

The environments currently share the same replica count, resources, ports, and Ingress host. The department `hr` is the Kubernetes namespace. Only dev is selected by `systems/*/dev/*.yaml`. Deploying these environment files together into hr would cause resource collisions. Separate clusters or a revised isolation design are required before enabling additional environments.

## Pipeline updates

The Jenkins job named `Jenkinsfile` reads the code repository's `Jenkinsfile` from main. Its Deploy stage:

1. Clones this GitOps repository on main into the agent workspace.
2. Runs Helm against the chart checked out from the code repository, with the application name as the release and BUILD_NUMBER as image.tag.
3. Writes directly to `gitops/systems/hr/dev/ilay-infrastructure-api.yaml`.
4. Stages that application file and skips the commit if there is no change.
5. Commits and pushes automatically using the Jenkins credential with ID `github` and Git tool `Default`.

Git operations run in the jnlp container and rendering runs in the helm container; they share the Pod workspace. The github credential is Username with password, with the GitHub personal access token in the password field. Its repository permissions must allow writing contents to this repository. The pipeline also uses credentials named dockerhub and sonar-token for their respective stages. Keep tokens out of source control and renew them before expiration.

## Render manifests manually

For a manual render, run from the code repository with Helm installed. Replace 7 with an image tag that is already available in Docker Hub.

```sh
helm lint ./chart
helm template ilay-infrastructure-api ./chart --namespace hr --set-string image.tag=7 > ../DevopsProject-infrastructure-GitOps/systems/hr/dev/ilay-infrastructure-api.yaml
```

Render qa and prd to their respective paths when preparing or promoting a release. Environment differences can be supplied with `-f` values files while rendering; the committed application files remain plain Kubernetes YAML.

## Argo CD configuration

`ApplicationSet/project.yaml` restricts application sources to this GitOps repository and the destination to hr in the local cluster. Its clusterResourceWhitelist permits Namespace resources so that CreateNamespace=true can create the destination namespace on a fresh cluster. This permission is separate from the destination restriction.

`ApplicationSet/systems-manifests.yaml` uses `my-project`, selects dev application files with a Git files generator, and creates one Application per file. directory.include selects only that application's manifest. Automated synchronization, pruning, and self-healing are enabled. The generated Application is `hr-dev-ilay-infrastructure-api`.

With Argo CD installed and the reviewed GitOps files available on remote main, apply the bootstrap configuration from this repository:

```sh
kubectl --context docker-desktop -n argocd apply -f ApplicationSet/project.yaml
kubectl --context docker-desktop -n argocd apply -f ApplicationSet/systems-manifests.yaml
kubectl --context docker-desktop -n argocd get applications,applicationsets
kubectl --context docker-desktop -n hr get pods
```

Application manifests are managed by Argo CD after bootstrap. The AppProject and ApplicationSet themselves are applied separately; the generated application does not manage those bootstrap files. A later edit to project.yaml therefore also needs to be applied to the cluster.

Changes are discovered by Argo CD's periodic reconciliation, so a Git push does not necessarily trigger an immediate rollout.

## Local Ingress setup

The validated setup uses F5 NGINX Ingress Controller chart 2.9.1, with custom resources disabled, a NodePort Service on HTTP port 31080, and IngressClass nginx. This is a different controller from the retired Kubernetes ingress-nginx project. The controller chart was rendered with Helm and applied with kubectl; it is not a Helm-managed release.

The controller's external-status-address is configured to the actual node InternalIP, obtained with `kubectl get nodes -o wide`. During validation that address was 172.19.0.3. Re-evaluate it when recreating the cluster. Reporting that address allows Argo CD to assess the Ingress as Healthy, while the NodePort provides the route on port 31080.

The Jenkins container was connected to the Docker network kind for the routing test. From a client that can reach that node network:

```sh
curl --fail -H "Host: infrastructure.local" http://172.19.0.3:31080/health
curl --fail -H "Host: infrastructure.local" http://172.19.0.3:31080/machines
```

For access from a host that cannot route directly to the node network, start a local port-forward:

```sh
kubectl --context docker-desktop -n nginx-ingress port-forward --address 127.0.0.1 service/nginx-ingress-controller 18081:80
```

In another terminal:

```sh
curl --fail -H "Host: infrastructure.local" http://127.0.0.1:18081/health
curl --fail -H "Host: infrastructure.local" http://127.0.0.1:18081/machines
```

Keep that terminal running while accessing the application and stop the port-forward afterward. The Host header selects the application's Ingress route.

## Validation results

The complete CI and GitOps flow was validated on 2026-12-01 using Docker Desktop Kubernetes v1.34.3, Argo CD v3.6.3, and Helm v3.17.3.

- Earlier Helm lint, rendering, and server dry-run checks passed for the manifests.
- Jenkins build 6 successfully published image :6 and committed its dev manifest. Argo CD subsequently deployed that revision after cluster bootstrap.
- With Argo CD already running on :6, [Jenkins build 7](http://localhost:8080/job/Jenkinsfile/7/) finished SUCCESS, including Docker build, Trivy, SonarQube, image push, and GitOps update. This confirms stage execution, not a separately configured quality gate.
- Jenkins created and pushed [commit 7f3fc76](https://github.com/IlayGueta/DevopsProject-infrastructure-GitOps/commit/7f3fc76e23b568e1f0d3039393460c470b0049ae), `Deploy ilay-infrastructure-api:7 to hr/dev`.
- Argo CD detected the new revision through periodic reconciliation, without a manual refresh or sync. Its sync operation was automated and Succeeded.
- Application hr-dev-ilay-infrastructure-api reached Synced and Healthy at that exact commit.
- The new Pod ran image ilaygueta/ilay-infrastructure-api:7, reached Ready 1/1, and had zero restarts at inspection.
- GET /health returned HTTP 200 with status healthy; GET /machines and GET / returned HTTP 200 through the NGINX Ingress NodePort from the Jenkins container.
- The Namespace permission was server-validated and applied. hr already existed at that point; automatic namespace creation with the updated permission has not been retested on another fresh cluster.

The Jenkins build link is local to the lab machine. Cluster state and controller installations must be restored if the Docker Desktop cluster is deleted and recreated. That includes Argo CD, the Ingress controller, the bootstrap files, and the jenkins-agents ServiceAccount/RBAC. Jenkins' Kubernetes connection token and CA certificate must also match the recreated cluster.

## Remaining improvements

The tested Jenkins-to-GitOps-to-Argo CD deployment flow is complete. Further improvements include environment-specific values for qa/prd, a deliberate promotion process, and an additional GitOps-managed application for the optional bonus.

## References

- Code repository: https://github.com/IlayGueta/DevopsProject-containerized-infrastructure-app
- GitOps repository: https://github.com/IlayGueta/DevopsProject-infrastructure-GitOps
- Argo CD setup: https://argo-cd.readthedocs.io/en/stable/getting_started/
- NGINX controller: https://docs.nginx.com/nginx-ingress-controller/install/helm/open-source/
