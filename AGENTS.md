# AGENTS.md

Entry point for LLM agents working on the home lab. Everything lives in this one repository
(`home-lab-gitops`), organised into top-level directories. Start every task here, decide which directory owns
the change, then read that directory's `README.md` (and `AGENTS.md` if it has one) before acting.

## Directory map

| Directory | Scope | Source of truth for | Live system |
|---|---|---|---|
| `docs/` | Hub / briefing | CIDR plan and per-range address allocation (`README.md` "Network plan"), `*.begoodguys.ovh` service catalog, hardware inventory, energy cost, lab-wide security posture | — |
| `mikrotik/` | MikroTik RB2011 gateway (RouterOS 7) | Interfaces & bridges, port map, DHCP servers & reservations, DNS, firewall filter, NAT & hairpin NAT, WireGuard, router management | `ssh bounteous@192.168.11.1` |
| `proxmox/` | Proxmox VE cluster (`panda`, `octopus`) | Nodes, quorum, HA, storage, replication, backups, Proxmox networking, every VM/LXC (incl. Nginx Proxy Manager proxy hosts and LXC apps) | `proxmox` MCP server; `ssh root@192.168.11.100/.101` |
| `k3s/` | k3s cluster provisioning | Control-plane VM and Raspberry Pi agents: OS prep, k3s install/upgrade, node config | `ssh bounteous@<pi-ip>` |
| `argocd/` | Workloads on k3s (GitOps) | Argo CD and the k3s-hosted catalog apps (qBittorrent, Linkwarden, Nextcloud): sync policy, secrets (SOPS + age), app backups | Argo CD / `kubectl` |
| `os/` *(planned, not created yet)* | OS patching | Package/OS upgrades and safe shutdown/reboot for the Pis, the Arch control-plane VM and the Proxmox nodes | — |

### Where does a change go?

| If the task is about… | Work in |
|---|---|
| A new subnet, a new service name, hardware added/removed, power cost | `docs/` |
| Port forwards, hairpin NAT, firewall rules, DHCP reservation, VPN peer | `mikrotik/` |
| A new LXC/VM, NPM proxy host, backups, HA, Proxmox storage | `proxmox/` |
| Adding/replacing a Pi, k3s version upgrades, control-plane VM config | `k3s/` |
| Deploying or changing an app on k3s | `argocd/` |
| OS/package updates or safe shutdown on any host | `os/` (planned — ask the operator before building it) |

A new catalog service usually touches two directories: the one that runs it, plus the catalog table in `docs/`.

## Rules

1. **One fact, one home.** Write a fact only in the directory that owns it (table above); elsewhere link to it.
   Do not copy CIDRs, IP tables, or the catalog into other directories.
2. **Read-only by default on live systems.** Inspect the router, Proxmox and hosts with read-only commands.
   Any change to live infrastructure needs the operator's explicit approval for that specific change.
3. **Proxmox data comes from the `proxmox` MCP server** (single source of truth for HA, backups, storage,
   networking and guests). Use SSH to hosts only for what the API does not expose (hardware, OS, power).
4. **Public repo.** Never commit secrets, API tokens, WireGuard keys, passwords, the public WAN IP or DDNS
   hostname, serial numbers, or full MAC addresses. Private RFC1918 addresses are fine.
5. **Ask before adding a top-level directory.** New concerns follow the existing short-named directories.
6. **Docs before code.** The `mikrotik/`, `proxmox/`, `k3s/` and `os/` directories currently document the existing
   setup; don't add IaC code unless the task explicitly asks for it.
7. **Per-directory work runs in its own agent session** started in that directory, coordinated from this file.
8. **Push over SSH.** The `origin` is `git@github.com:bounteous17/home-lab-gitops.git`; use a plain `git push`
   with the operator's SSH key. Do not switch remotes to HTTPS, embed tokens in URLs, or use credential-helper
   workarounds. Commit locally by default and push only when the operator asks; never force-push.

## Access cheat-sheet

| Target | How |
|---|---|
| MikroTik | `ssh bounteous@192.168.11.1` (key auth; read-only by default; see `mikrotik/AGENTS.md`) |
| Proxmox API | `proxmox` MCP server (node 192.168.11.100, read-only audit token) |
| Proxmox nodes | `ssh root@192.168.11.100` (`panda`), `ssh root@192.168.11.101` (`octopus`) |
| Raspberry Pis | `ssh bounteous@192.168.11.{50,51,52,53}` (`eagle`, `lion`, `penguin`, `shark`) |

SSH keys are provided by the operator's environment; they are never stored in this repo. Their file
permissions are set deliberately by the operator, so do not change them.
