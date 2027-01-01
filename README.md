# home-lab-gitops

A single repository for the home lab: infrastructure-as-code, GitOps workloads and the lab-wide documentation.

Everything is organised by concern. For the lab-wide facts (network plan, service catalog, hardware, energy,
security) start in [`docs/`](docs/README.md). For how to work in this repo (and as an agent), see
[`AGENTS.md`](AGENTS.md).

## Physical manifestation

![Home lab shelf](docs/img/home-lab-rack.jpg)

## Software catalog

| App | URL | Source | Namespace | Notes |
|---|---|---|---|---|
| Argo CD | https://argocd.malloc.es | Official Argo CD Helm chart | `argocd` | Manages itself via root app; GitHub SSO |
| Longhorn | https://longhorn.malloc.es | Helm chart (`longhorn` 1.13.1) | `longhorn-system` | Replicated block storage on penguin/shark SSDs; 2 replicas |
| qBittorrent | https://qbittorrent.malloc.es | Kustomize | `qbittorrent` | Downloads on NFS (`192.168.11.31:/mnt/nfs/media`); config Secret via SOPS/KSOPS |
| Linkwarden | https://linkwarden.malloc.es | Kustomize | `linkwarden` | Dedicated PostgreSQL + Meilisearch; Longhorn PVCs; SOPS/KSOPS secrets |
| Nextcloud | https://nextcloud.malloc.es | Official Nextcloud Helm chart | `nextcloud` | Dedicated PostgreSQL; data on `local-path` |
