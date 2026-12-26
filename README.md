<p align="center">
  <img src="docs/assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Flux CD</h1>

<p align="center">
  <a href="#deploy-and-reconcile"><img src="https://img.shields.io/badge/GitOps-Flux_CD-5468FF?style=flat-square" alt="GitOps · Flux CD"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License MIT"></a>
</p>

Deploy Flux CD with Helmfile and manage environment stacks using the Argo CD App of Apps conventions.

```mermaid
flowchart TD
    User -->|HTTPS 443| ALB[Internal ALB]
    ALB -->|HTTP 9080| Web[Flux Web UI]
    User -->|Run| Helmfile
    Helmfile -->|Install first| Controllers[Flux controllers]
    Helmfile -->|Install web UI| Web
    Helmfile -->|Create parent| Parent[dev-stack]
    Parent -->|Read from Git| Inventory[apps/environments/dev.yaml]
    Parent -->|Stack sync| Child[dev-microservice-one]
    Child -->|Read from Git| Chart[microservice-one/deploy/chart]
    Child -->|Application sync| Workload[Workload in dev namespace]
```

Each stack is a HelmRelease that installs the apps chart. Each application has a GitRepository and HelmRelease.

## Before you deploy

Flux 2.10 requires Kubernetes 1.35.2+, 1.36.1+, or 1.37.0+. When upgrading from 2.9, review the [Flux upgrade procedure](https://github.com/fluxcd/flux2/discussions/5572), especially notification API migration and object-identity RBAC.

Use Helm, Helmfile and the Helm Diff plugin. Select the target Kubernetes context and run commands from the repository root.

1. Set `repoURL` and choose stacks in [stack/values.yaml](stack/values.yaml). All environments are selected by default. Use `selectedEnvironment` or `region` with per-stack `regions` to filter.
2. Replace mock Git URLs, chart paths and namespaces in [apps/environments/](apps/environments/). [apps/values.yaml](apps/values.yaml) provides a default dev inventory.
3. Publish `apps/` and its inventories to the configured Git revision. Configure [credentials](#private-git-repositories) for private repositories.
4. Configure [server/values.yaml](server/values.yaml) for the controllers and web UI. See [OIDC and ingress](#oidc-and-ingress) for external access.

## Deploy and reconcile

| Scope | Command |
| --- | --- |
| Install or update the controllers, web UI and stacks | `helmfile apply` |
| Update the stack release after the controllers are installed | `helmfile -l name=fluxcd-stack apply` |
| Inspect stack and workload reconciliation | `flux get helmreleases -n flux-system` |
| Inspect Git sources | `flux get sources git -n flux-system` |
| Reconcile a parent immediately | `flux reconcile helmrelease dev-stack -n flux-system --with-source` |

For local web UI access, run the command below and open `http://localhost:9080`.

```sh
kubectl -n flux-system port-forward svc/fluxcd-web 9080:9080
```

**Keep `selectedEnvironment: all` for multi-stack upgrades.** Filtering or removing stacks can delete their workloads.

## Manage applications

| Parent | Inventory | Example workload branch | Target namespace |
| --- | --- | --- | --- |
| `platform-stack` | [platform.yaml](apps/environments/platform.yaml) | `main` | `monitoring` |
| `dev-stack` | [dev.yaml](apps/environments/dev.yaml) | `develop` | `dev` |
| `qa-stack` | [qa.yaml](apps/environments/qa.yaml) | `qa` | `qa` |
| `uat-stack` | [uat.yaml](apps/environments/uat.yaml) | `uat` | `uat` |
| `prod-stack` | [prod.yaml](apps/environments/prod.yaml) | `main` | `prod` |

Edit the environment inventory and commit it. Flux syncs application changes automatically. Each inventory replaces the default application list. Set `applications: []` to empty a stack.

- `targetRevision` selects a branch. Use `ref` to pin a tag or commit.
- `valueFiles` paths are relative to the chart. Its `values.yaml` is included first. Later files override earlier files, followed by `valuesObject`. Use `valuesFrom` for Secret or ConfigMap references.
- Resource and release names default to `<env>-<name>`. Custom `releaseName` values must be unique within their `storageNamespace`.
- `destination.namespace` sets the default target. Each application can override `namespace`. Use `kubeConfig` for remote clusters and create the remote storage namespace first.
- Lower `syncWave` values become dependencies of higher waves. Use `dependsOn` for explicit HelmRelease dependencies.

## Sync policies

Automatic sync, pruning and self-healing are enabled for all environments, including production. Configure `rootSyncPolicy` for stacks and `workloadSyncPolicy` for applications in [stack/values.yaml](stack/values.yaml).

`automated: false` suspends reconciliation. `selfHeal: false` disables drift correction. Helm handles resource removal, so `prune: false` is rejected. Resume suspended releases before deleting them to allow workload cleanup.

## Optional integrations

### OIDC and ingress

The internal ALB ingress example uses ACM and ExternalDNS. Ingress is disabled by default.

1. Set the hostname, ACM certificate ARN, ingress class and ALB group in [server/values.yaml](server/values.yaml). Match the ExternalDNS hostname to the ingress host.
2. Register the Flux web client with your OIDC provider using the redirect URI `https://<web-hostname>/oauth2/callback`.
3. Set the matching hostname, OIDC issuer, client ID, secret store, reader group and ALB subnet CIDRs in [examples/oidc-resources.yaml](examples/oidc-resources.yaml). The reader role grants cluster-wide read access, including Secrets.
4. Install External Secrets Operator and the configured ClusterSecretStore. Uncomment both OIDC values files in [helmfile.yaml](helmfile.yaml), then run `helmfile apply`.

To supply the web configuration yourself, create `flux-web-config` in `flux-system` with a `config.yaml` key and omit the example ExternalSecret. Use the [Web UI Config API](https://fluxoperator.dev/docs/web-ui/web-config-api/).

### Private Git repositories

Set `git.secretName` for stacks and `workloadGit.secretName` for applications. Each entry can override `git`. Keep Secrets in the Flux control namespace.

For GitHub Apps, add [examples/github-app.yaml](examples/github-app.yaml) to the stack release values. Supply `flux-github-app` with `githubAppID`, `githubAppInstallationID` and `githubAppPrivateKey`. To create it through External Secrets Operator, enable `repositoryCredentials` and set the store, remote key and property mappings in the stack values.

### Slack notifications

Add [examples/notifications.yaml](examples/notifications.yaml) to the stack release values. Supply the referenced Secret with the webhook URL in its `address` key, or set `notifications.remoteKey` and `externalSecrets.storeName`. Alerts default to production.

## References

- [Flux HelmRelease API](https://fluxcd.io/flux/components/helm/helmreleases/)
- [Flux GitRepository API](https://fluxcd.io/flux/components/source/gitrepositories/)
- [MIT License](LICENSE)
