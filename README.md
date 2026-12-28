# home-lab-k3s-argocd

GitOps for the home-lab k3s cluster: Argo CD watches this repo and reconciles the workloads.
No secrets in Git — only SOPS/age-encrypted files; the age private key lives only in the `argocd` namespace (KSOPS) and offline backup.

Owned elsewhere: cluster → [`home-lab-k3s-ansible`](https://github.com/bounteous17/home-lab-k3s-ansible); NPM → [`home-lab-proxmox-ansible`](https://github.com/bounteous17/home-lab-proxmox-ansible); catalog/network/security → [`home-lab-briefing`](https://github.com/bounteous17/home-lab-briefing).

## First-time install (manual)

Prereqs: k3s running with Traefik/ServiceLB on `192.168.11.30:80`; DNS `argocd.malloc.es` → NPM `192.168.11.10`.

1. Install Argo CD with Helm. The chart creates the `argocd.malloc.es` Traefik ingress; `server.insecure: true` because NPM terminates TLS:

   ```bash
   helm repo add argo https://argoproj.github.io/argo-helm
   helm repo update
   helm upgrade --install argocd argo/argo-cd \
     --namespace argocd --create-namespace \
     -f bootstrap/argocd/values.yaml --wait
   ```

2. Create the KSOPS age key Secret out-of-band (never from Git):

   ```bash
   kubectl -n argocd create secret generic sops-age \
     --from-file=keys.txt=/path/to/age-keys.txt
   ```

3. In NPM, add Proxy Host `argocd.malloc.es` → HTTP `192.168.11.30:80`, Websockets on; SSL certificate for `argocd.malloc.es`, Force SSL on. Full NPM details: [`bootstrap/README.md`](bootstrap/README.md).

4. Apply the root app; Argo CD adopts itself and syncs child apps. Log in via GitHub SSO and disable local `admin`.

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
| qBittorrent | https://qbittorrent.malloc.es | Kustomize | `qbittorrent` | Downloads on NFS |
| Linkwarden | https://linkwarden.malloc.es | Kustomize | `linkwarden` | Dedicated PostgreSQL |
| Nextcloud | https://nextcloud.malloc.es | Official Nextcloud Helm chart | `nextcloud` | Dedicated PostgreSQL; data on `local-path` |

TLS terminates at NPM; Traefik forwards HTTP to each app. Storage uses `local-path` unless noted, with backups to NFS.

## Repository layout

| Path | Purpose |
|---|---|
| `bootstrap/README.md` | Detailed manual install, NPM SSL termination, verification |
| `bootstrap/argocd/values.yaml` | Argo CD Helm values for `argocd.malloc.es` behind NPM |
| `apps/` | Per-workload definitions (Helm/Kustomize, SOPS-encrypted secrets) |
| `projects/` | Argo CD `AppProject` definitions |
