# k3s workloads (Argo CD)

> **Working directory:** the paths and commands in this directory are relative to `argocd/` (the GitOps root of
> this repository). Argo CD's own `spec.source.path` values are repo-root-relative (`argocd/apps/...`).

GitOps for the home-lab k3s cluster: Argo CD watches this repo and reconciles the workloads.
No secrets in Git — only SOPS/age-encrypted files; the age private key lives only in the `argocd` namespace (KSOPS) and offline backup.

Owned elsewhere: cluster → [`k3s/`](../k3s/README.md); NPM → [`proxmox/`](../proxmox/README.md); catalog/network/security → [`docs/`](../docs/README.md).

## First-time install (manual)

Prereqs: k3s running with Traefik/ServiceLB on `192.168.11.30:80`; DNS `argocd.malloc.es` → NPM `192.168.11.10`.

1. Create the age key Secret. The Helm values mount it into the KSOPS-enabled repo server, so it must exist before installing Argo CD:

   ```bash
   age-keygen -o /path/to/keys.txt   # keep private key offline; public age1... goes in .sops.yaml
   kubectl create namespace argocd
   kubectl -n argocd create secret generic sops-age \
     --from-file=keys.txt=/path/to/keys.txt
   ```

2. Install Argo CD with Helm. The chart creates the `argocd.malloc.es` Traefik ingress, sets `server.insecure: true` because NPM terminates TLS, and installs KSOPS into `argocd-repo-server`:

   ```bash
   helm repo add argo https://argoproj.github.io/argo-helm
   helm repo update
   helm upgrade --install argocd argo/argo-cd \
     --namespace argocd \
     -f bootstrap/argocd/values.yaml --wait
   ```

3. In NPM, add Proxy Host `argocd.malloc.es` → HTTP `192.168.11.30:80`, Websockets on; SSL certificate for `argocd.malloc.es`, Force SSL on. Full NPM details: [`bootstrap/README.md`](bootstrap/README.md).

4. Apply the project and the qBittorrent Application; Argo CD syncs the workload. Log in via GitHub SSO and disable local `admin`:

   ```bash
   kubectl apply -f projects/apps.yaml
   kubectl apply -f apps/qbittorrent/application.yaml
   ```

Secrets workflow: encrypt with `sops` using the age public key in `.sops.yaml`, commit only encrypted files, and let KSOPS decrypt them during Argo CD rendering. See [`bootstrap/README.md`](bootstrap/README.md).

Verify:

```bash
curl -I -H 'Host: argocd.malloc.es' http://192.168.11.30/   # Argo CD response, not Traefik 404
curl -I https://argocd.malloc.es/
```

## Software catalog

All workloads must support **arm64** and fit the Raspberry Pi 4 agents.

| App | URL | Source | Namespace | Notes |
|---|---|---|---|---|
| Argo CD | https://argocd.malloc.es | Official Argo CD Helm chart | `argocd` | Manages itself via root app; GitHub SSO |
| Longhorn | https://longhorn.malloc.es | Helm chart (`longhorn` 1.13.1) | `longhorn-system` | Replicated block storage on penguin/shark SSDs; 2 replicas |
| qBittorrent | https://qbittorrent.malloc.es | Kustomize | `qbittorrent` | Downloads on NFS (`192.168.11.31:/mnt/nfs/media`); config Secret via SOPS/KSOPS |
| Linkwarden | https://linkwarden.malloc.es | Kustomize | `linkwarden` | Dedicated PostgreSQL + Meilisearch; Longhorn PVCs; SOPS/KSOPS secrets |
| Nextcloud | https://nextcloud.malloc.es | Official Nextcloud Helm chart | `nextcloud` | Dedicated PostgreSQL; data on `local-path` |

TLS terminates at NPM; Traefik forwards HTTP to each app. Stateful PVCs use Longhorn unless noted, with backups to NFS.

## Repository layout

| Path | Purpose |
|---|---|
| `.sops.yaml` | SOPS encryption rules and age public key |
| `bootstrap/README.md` | Detailed manual install, SOPS/KSOPS setup, NPM SSL termination, verification |
| `bootstrap/argocd/values.yaml` | Argo CD Helm values (NPM ingress, `server.insecure`, KSOPS) |
| `apps/` | Per-workload definitions (Helm/Kustomize, SOPS-encrypted secrets) |
| `projects/` | Argo CD `AppProject` definitions |
