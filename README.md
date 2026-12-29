# home-lab-gitops

A single repository for the home lab: infrastructure-as-code, GitOps workloads and the lab-wide documentation.

Everything is organised by concern. For the lab-wide facts (network plan, service catalog, hardware, energy,
security) start in [`docs/`](docs/README.md). For how to work in this repo (and as an agent), see
[`AGENTS.md`](AGENTS.md).

## Directories

| Directory | Owns | Status |
|---|---|---|
| [`docs/`](docs/README.md) | Lab-wide facts: CIDR/network plan, `*.begoodguys.ovh` catalog, hardware, energy, security | docs |
| [`mikrotik/`](mikrotik/README.md) | MikroTik RB2011 gateway: interfaces, DHCP, DNS, firewall/NAT, WireGuard | docs (Terraform planned) |
| [`proxmox/`](proxmox/README.md) | Proxmox VE cluster (`panda`, `octopus`): nodes, HA, storage, backups, guests | docs (Ansible planned) |
| [`k3s/`](k3s/README.md) | k3s cluster provisioning: control-plane VM + Raspberry Pi agents | inventory (playbooks planned) |
| [`argocd/`](argocd/README.md) | Workloads on k3s, deployed GitOps-style with Argo CD | live |
| [`os/`](os/README.md) | OS patching + safe shutdown/reboot for every host | planned |

## Secrets

SOPS (age) encryption rules live in [`.sops.yaml`](.sops.yaml); encrypted manifests under `argocd/` are decrypted
by KSOPS inside Argo CD. The age private key is never committed.

## History

This repository was consolidated from the individual `home-lab-*` repositories (briefing, mikrotik-gateway-iac,
proxmox-ansible, k3s-ansible, k3s-argocd); each directory carries its full commit history.
