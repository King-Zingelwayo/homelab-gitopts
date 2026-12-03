# Homelab GitOps

This repository is the desired-state GitOps configuration for the homelab Kubernetes cluster. Argo CD uses an app-of-apps model: `bootstrap/root-app.yaml` watches `apps/` and creates the platform `Application` resources in this repository.

The public repository is published as:

```text
https://github.com/King-Zingelwayo/homelab-gitopts.git
```

## Repository layout

```text
bootstrap/
  root-app.yaml          # App-of-apps entry point
apps/                    # Argo CD Application manifests
platform/
  arcade/                # Main Engineer Arcade portal
  territory/             # Kubernetes Territory flagship game
  snake/                 # Modernized Snake game
  incident-response/     # Incident response simulation
  gitops-heist/          # GitOps drift simulation
  metallb-config/        # MetalLB address pool and L2 advertisement
  podinfo/               # Podinfo Deployment, Service, and Ingress
  reclaim-nukeui/        # Reclaim AWS Nuke UI resources
```

Argo CD creates platform workloads in their own namespaces and applies changes when this repository's `main` branch changes.

## Platform applications

| Application | Source | Revision | Namespace |
|---|---|---|---|
| cert-manager | Jetstack Helm chart | `v1.21.3` | `cert-manager` |
| kube-prometheus-stack | Prometheus Community Helm chart | `94.4.0` | `monitoring` |
| local-path-provisioner | Containeroo Helm chart | `0.0.38` | `local-path-storage` |
| metrics-server | Metrics Server Helm chart | `3.14.0` | `kube-system` |
| MetalLB | MetalLB Helm chart | `0.16.2` | `metallb-system` |
| Traefik | Traefik Helm chart | `43.0.0` | `traefik` |
| Podinfo | This repository | `main` | `demo` |
| MetalLB configuration | This repository | `main` | `metallb-system` |
| Reclaim AWS Nuke UI | This repository | `main` | `reclaim-nuke` |
| Engineer Arcade portal | This repository | `main` | `demo` |
| Kubernetes Territory | This repository | `main` | `demo` |
| Modern Snake | This repository | `main` | `demo` |
| Incident Response | This repository | `main` | `demo` |
| GitOps Heist | This repository | `main` | `demo` |

Cilium is intentionally installed during the kubeadm bootstrap and is not currently managed by this repository.

## Network and storage

- MetalLB assigns LoadBalancer addresses from `192.168.100.200-192.168.100.220`.
- Traefik is exposed as a MetalLB `LoadBalancer` Service.
- Podinfo is available through Traefik at `http://podinfo.lab`.
- Reclaim AWS Nuke UI is available through Traefik at `http://reclaim-nuke.lab`.
- The local-path provisioner is configured as the default StorageClass.
- Prometheus retains metrics for 3 days.

For local DNS testing, resolve `podinfo.lab` and `reclaim-nuke.lab` to the Traefik LoadBalancer IP, for example in `/etc/hosts`:

```text
192.168.100.2XX podinfo.lab reclaim-nuke.lab
```

Replace `192.168.100.2XX` with the actual external IP reported for the Traefik Service.

Public arcade routes:

- Engineer Arcade: `https://games.essaempire.co.za/`
- Kubernetes Territory: `https://games.essaempire.co.za/territory`
- Modern Snake: `https://games.essaempire.co.za/snake`
- Incident Response: `https://games.essaempire.co.za/incident-response`
- GitOps Heist: `https://games.essaempire.co.za/gitops-heist`

## Deployment

Argo CD is bootstrapped once by pointing it at the root application:

```bash
kubectl apply -f bootstrap/root-app.yaml
```

The root application recursively discovers and creates the manifests in `apps/`. Once installed, application changes are reconciled automatically with pruning and self-healing enabled.

Confirm deployment state with:

```bash
kubectl -n argocd get applications
kubectl -n argocd get application homelab-root
kubectl -n traefik get service
kubectl -n traefik get pods
```

## Reclaim AWS Nuke UI secret

The Reclaim AWS Nuke UI workload expects an existing Secret named `reclaim-aws-nukeui-aws` in the `reclaim-nuke` namespace:

```text
reclaim-nukeui.yaml  ->  /home/nonroot/.aws
```

Create the Secret outside Git. Do not commit AWS credentials or kubeconfig data.

## Security and operations

- External Helm chart revisions are pinned where chart versions are known.
- Keep AWS credentials, tokens, and kubeconfigs outside this repository.
- Review changes before merging them into `main` because Argo CD is configured for automated sync.
- The kube-prometheus-stack default Grafana password is not suitable for production and must be replaced through a secure secret-based configuration.
- Use server-side apply for the kube-prometheus-stack because it installs large CRDs.
- Verify MetalLB resources after changing the address pool or networking configuration.
