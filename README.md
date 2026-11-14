# home-lab-proxmox-ansible

Documentation of the Proxmox VE cluster that runs my home lab. This phase is **documentation only**: no
Ansible/IaC code yet.

Global context lives in the briefing repo, [`bounteous17/home-lab-briefing`](https://github.com/bounteous17/home-lab-briefing)
(CIDR plan, `*.begoodguys.ovh` service catalog, hardware/energy summary, security posture). Router details are in
[`bounteous17/home-lab-mikrotik-gateway-iac`](https://github.com/bounteous17/home-lab-mikrotik-gateway-iac). This
repo does not duplicate them.

> **Snapshot taken 2026-11-02** through the Proxmox API (read-only calls only), plus hardware facts the operator
> confirmed over SSH. Things not visible through the API are marked *(briefing)* or *(operator)*. Nothing in this
> file was changed on the cluster.
>
> **Address update 2026-11-14:** the LAN was re-addressed (see the address plan in the briefing). Guest and node
> addresses below were re-checked against the Proxmox guest configs on that date; the rest of the snapshot is
> unchanged.

## Cluster at a glance

| Item | Value |
|---|---|
| Cluster name | `homelab` (2 nodes, quorate) |
| Nodes | `panda` (192.168.11.100, node id 1), `octopus` (192.168.11.101, node id 2) |
| Software | Proxmox VE 9.2.2 on Debian 13 (trixie), kernel 7.0.2-6-pve, both nodes identical |
| Quorum | 1 vote per node, 2 votes total, **no QDevice** configured |
| Corosync | one link (`ring0`) on the LAN addresses above, `link_mode: passive`, `secauth: on` |
| HA | enabled; 3 resources, all on `octopus`; no HA rules (groups); no replication jobs. **HIGH risk, see below** |
| Guests | 1 VM + 2 LXC, all running on `octopus`; `panda` is empty |
| Backups | 1 daily job (02:00, all guests) to the node-local `local` directory, no retention limit, no off-site copy |
| Subscription | none |
| Time / DNS | timezone Europe/Madrid, chrony, DNS `1.1.1.1`, search domain `home.lab` |

> **HIGH RISK: a single node failure takes all HA guests down, including the k3s control plane.**
> The cluster has 2 votes, no QDevice and no replication. Losing `panda` makes `octopus` lose quorum and
> self-fence (watchdog), and losing `octopus` leaves guests whose disks exist nowhere else. Details in
> [section 1](#quorum-design-and-what-it-means); the fix plan is in the [Roadmap](#roadmap).

```mermaid
flowchart TB
    inet([Internet]) -->|80/443| mt["MikroTik 192.168.11.1<br/>gateway, dst-nat 80/443 (briefing)"]
    mt --> npm
    subgraph cluster["Proxmox VE 9.2 cluster 'homelab' (2 votes, no QDevice)"]
        direction LR
        subgraph panda["panda 192.168.11.100<br/>N95, 4 cores, 8 GB<br/>no guests"]
            p_zfs[("rpool 256 GB SSD<br/>local + local-zfs")]
        end
        subgraph octopus["octopus 192.168.11.101<br/>N95, 4 cores, 8 GB"]
            npm["CT 101 npm<br/>192.168.11.10"]
            vw["CT 102 vaultwarden<br/>192.168.11.11"]
            k3s["VM 100 k3s-control-plane<br/>192.168.11.30 (DHCP reservation)"]
            o_zfs[("rpool 256 GB SSD<br/>local + local-zfs<br/>+ nightly vzdump files")]
            npm --- o_zfs
            vw --- o_zfs
            k3s --- o_zfs
        end
        panda <-. "corosync ring0 on vmbr0 (shared with guest traffic)" .-> octopus
    end
    npm -->|"reverse proxy"| vw
    npm -->|"reverse proxy"| k3s
```

The proxy edges are from the briefing (NPM fronts the catalog); the API cannot show proxy targets.

## 1. Nodes

| | `panda` | `octopus` |
|---|---|---|
| IP / bridge | 192.168.11.100/24 on `vmbr0` | 192.168.11.101/24 on `vmbr0` |
| CPU | Intel N95, 4 cores / 4 threads, 1 socket | same |
| RAM | 7.5 GiB (no swap) | 7.5 GiB (no swap) |
| Boot | UEFI, Secure Boot off | same |
| System SSD | 256 GB SATA (`G537N`); ZFS `rpool` 253 GB, healthy | 256 GB SATA (`RS256GSSD310`); ZFS `rpool` 253 GB, healthy |
| Second SSD | Kingston SA400 960 GB, XFS, **not a Proxmox storage**; SMART PASSED | same model; SMART PASSED |
| Uptime at snapshot | 1.8 days | 1.8 days |
| 7-day average CPU* | 0.5 % | 0.9 % |
| RAM in use | 2.1 GB (26 %) | 3.8 GB (47 %) |

Node addresses are unchanged by the 2026-11-14 re-addressing and sit in the Proxmox host range `.100`-`.109` (convention in [section 5](#5-networking)).

\* The week graph only has data since the last boot (about 42 hours), so this is an average over that window.

Both nodes were installed around 2026-10-30; `octopus` joined the cluster on 2026-10-31 21:17 UTC (task log).

### Quorum design and what it means

**Risk level: HIGH.** The cluster has exactly two votes and no QDevice. Consequences:

- Losing **either** node leaves the other without quorum (`/etc/pve` becomes read-only, no HA actions possible).
- All three HA resources live on `octopus`. With HA active on a node, the Proxmox watchdog resets that node when
  it loses quorum. So if `panda` dies or is cut off, `octopus` loses quorum and is expected to **fence itself,
  taking all three guests down** until `panda` returns or quorum is forced by hand (`pvecm expected 1`).
- If `octopus` dies, `panda` cannot restart the guests anyway: there is no replication, so their disks only exist
  on `octopus`.
- Net effect: any single node failure takes every HA guest down (reverse proxy, password manager and the k3s
  control plane, so every k3s app too) until the node is repaired or the survivor is manually forced.

## 2. High availability

| Item | Value |
|---|---|
| HA resources | `vm:100`, `ct:101`, `ct:102`; all requested state `started`, all running on `octopus` |
| HA rules / groups | none (`/cluster/ha/rules` empty; `list_ha_groups` errors on PVE 9) |
| CRM master | `panda`; its local resource manager is idle (`wait_for_agent_lock`, nothing placed there) |
| Balance | imbalance 0 |
| Fencing | watchdog-based (default); watchdog device not inspected through the API |
| Replication jobs | none |

Because storage is node-local ZFS with no replication, HA here can only **restart a guest on the same node**.
It cannot recover a guest from a dead node.

## 3. Storage

| Storage | Type | Content | Shared | Node | Size | Used |
|---|---|---|---|---|---|---|
| `local` | dir (`/var/lib/vz`) | ISO, import, backup, container templates | no | `panda` | 227 GiB | ~0 |
| `local` | dir | same | no | `octopus` | 222 GiB | 8.7 GiB |
| `local-zfs` | zfspool (`rpool/data`, thin) | VM disks, container volumes | no | `panda` | 227 GiB | ~0 |
| `local-zfs` | zfspool | same | no | `octopus` | 218 GiB | 5.1 GiB |

- `local` and `local-zfs` share the same `rpool` on the small SSD, so **backups and live guests sit on the same
  pool and the same physical disk**.
- ZFS pools: `rpool` on each node, 253 GB, ONLINE, 0 % fragmentation, apparently a single disk (no mirror).
  Allocated: `panda` 2.0 GiB, `octopus` 15.8 GiB (includes the VM's 20 GB zvol, `zd0`).
- Content of `octopus:local`: 3 backup sets (each 2 runs), an Arch Linux ISO, the Debian 13 container template.
- The 960 GB SSDs on both nodes carry an XFS filesystem but are not configured as storage in Proxmox. **They
  will be removed from the mini PCs** and reused in an external NFS storage (see [Roadmap](#roadmap)).
  After that, each node has only its 256 GB SSD.

## 4. Backups

| Item | Value |
|---|---|
| Job | `backup-fd83ad98-7fa1`, enabled |
| Schedule | daily 02:00 (node local time), missed runs not repeated |
| Scope | all guests in the cluster (`all=1`) |
| Mode / compression | snapshot / zstd |
| Target | storage `local` of the node running each guest (so `octopus:/var/lib/vz/dump`) |
| Retention | **not set** on the job; vzdump default is `keep-all=1`, so nothing is ever pruned |
| Notification | notification system, default matcher sends everything to the built-in target `mail-to-root` (sendmail). **Not relayed *(operator)*, so backup results and failures reach nobody** |
| PBS | none configured |
| Last runs | 2026-11-01 22:39 (manual, as the filenames show) and 2026-11-02 02:00, both OK |

Backup sizes per run: VM 100 about 1.7 GiB, CT 101 about 1.3 GiB, CT 102 about 0.7 GiB (about 3.7 GiB/night).
At that rate `keep-all` fills the 218 GiB pool in roughly 2 months, and the pool also holds the guests.

Gaps: no off-node copy, no off-site copy, no pruning, no restore test on record, and no working notifications
(mail to root is not relayed, so a failed backup would go unnoticed). The plan to close them is in the
[Roadmap](#roadmap).

## 5. Networking

| Item | Value |
|---|---|
| Bridge | `vmbr0` on `nic0`, static address, gateway 192.168.11.1, STP off, forward delay 0, **not VLAN-aware** |
| Other interfaces | `nic1` configured but no link; `wlp2s0` Wi-Fi unused |
| Bonds | none |
| SDN | only the default `localnetwork` zone; no vnets |
| Cluster firewall | no options set (disabled by default) and **no rules**; guest NICs have `firewall=1` but that has no effect while the cluster firewall is off |
| Node firewall | no rules |
| Services | `proxmox-firewall`, `pve-firewall` running |
| Cluster traffic | corosync shares `vmbr0` with guest traffic; no dedicated link |

LAN plan and the MikroTik side are in the briefing and gateway repos.

Address convention (the plan itself is the "Network plan" in the
[briefing repo](https://github.com/bounteous17/home-lab-briefing)): Proxmox host machines use `.100`-`.109`,
LXCs `.10`-`.29` and VMs `.30`-`.49`, each allocated from the lowest free address.

## 6. Guests

| vmid | Name | Type | Node | vCPU | RAM | Disk | IP | OS | HA | Role | Catalog |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 100 | `k3s-control-plane` | VM (QEMU, `x86-64-v2-AES`, virtio) | `octopus` | 1 | 2 GiB | 20 G on `local-zfs` | 192.168.11.30 *(MikroTik DHCP reservation, not a static IP in the VM config; guest agent not available)* | Arch Linux *(operator)* | yes | k3s control plane | k3s apps are served through k3s, see below |
| 101 | `npm` | LXC (unprivileged, nesting, keyctl) | `octopus` | 1 | 512 MiB + 512 MiB swap | 8 G on `local-zfs` | 192.168.11.10 (static) | Debian 13, Docker inside | yes | Nginx Proxy Manager: TLS and reverse proxy for `<service>.begoodguys.ovh` | all subdomains |
| 102 | `vaultwarden` | LXC (unprivileged, nesting, keyctl) | `octopus` | 1 | 512 MiB + 512 MiB swap | 8 G on `local-zfs` | 192.168.11.11 (static) | Debian 13, Docker inside | yes | Vaultwarden password manager | `vaultwarden` |
| tbd | `immich` | LXC + Docker | tbd | tbd | tbd | tbd | tbd | tbd | tbd | photo library | `immich` |
| tbd | `jellyfin` | LXC + Docker | tbd | tbd | tbd | tbd | tbd | tbd | tbd | media server | `jellyfin` |

**Vaultwarden configuration:** Docker Compose project in `/opt/vaultwarden` inside CT 102
(`vaultwarden/server:1.37.4-alpine`, container port 80 published on 8080, data in `/opt/vaultwarden/data`). Since
2026-11-02 sign-ups are **disabled** (`SIGNUPS_ALLOWED: "false"`); new accounts can only come from organization
invitations (`INVITATIONS_ALLOWED` is left at its default, `true`). The admin panel is off (`ADMIN_TOKEN` unset), so
no `config.json` overrides these environment variables. The NPM proxy host for Vaultwarden forwards to
`192.168.11.11:8080` *(operator, updated 2026-11-14)*.

The `immich` and `jellyfin` rows are documented per the operator as LXC + Docker guests like `vaultwarden`.
They were **not visible in the API on 2026-11-02** (only vmids 100 to 102 exist), so vmid, node, sizing and IP are
`tbd` and must be filled in once the containers are confirmed.

All guests start on boot and use `vmbr0`. 7-day average CPU (guests only exist since 2026-11-01, so about one
day of data): VM 100 about 1.3 %, CT 101 about 0.2 %, CT 102 about 0.2 %. Memory in use: VM 100 0.5 GiB of 2 GiB,
CT 101 0.18 GiB, CT 102 0.15 GiB.

### Nginx Proxy Manager proxy hosts

Catalog names follow `<service>.begoodguys.ovh`; the old `*.home-lab.begoodguys.ovh` names are deprecated. The
authoritative URL list is the catalog in the [briefing repo](https://github.com/bounteous17/home-lab-briefing).
Proxy hosts documented as live *(operator)*, by backend type:

| Backend | Services |
|---|---|
| LXC + Docker (this cluster) | `vaultwarden`, `immich`, `jellyfin` |
| Infrastructure UIs | `proxmox` (the node web UI), `npm` (NPM admin UI) |
| k3s ingress (VM 100 and the k3s cluster) | `qbittorrent`, `linkwarden`, `nextcloud`, `argocd` |

The API cannot show NPM's configuration, so backend addresses and ports are not recorded here. k3s apps are
served by the k3s cluster and are not Proxmox guests.

## 7. Access and operations

| Item | Value |
|---|---|
| Realms | `pam`, `pve` |
| Users | `root@pam` only (enabled, no expiry) |
| API tokens | `root@pam!mcp`, privilege separation **off** (root-equivalent), no expiry. Security note: use a dedicated `PVEAuditor` token for read-only tooling instead (see section 8) |
| Groups / pools / custom roles | none |
| ACME / certificates | no ACME account; self-signed cluster CA (valid until 2036) and node certificates (valid until 2028-10-29, SANs: node name, `<node>.home.lab`, node IP) |
| Notifications | built-in `mail-to-root` target and default matcher only; root has an email address set (not recorded here). **Gap: mail is not relayed *(operator)*, so no alert is delivered** (see Roadmap) |
| apt repositories | Debian trixie + trixie-updates + trixie-security enabled; **PVE enterprise and Ceph enterprise repositories enabled**; no-subscription repository **not** enabled |
| Subscription | none |
| Pending updates | none reported by the API on either node |
| Update policy | OS and package updates of the nodes are to be run through Ansible from the planned repo `home-lab-os-ansible` (**planned, not created yet**). Until then they are manual (last `apt update` tasks ran on 2026-10-31 and 2026-11-01) |
| Time sync | chrony on both nodes |
| Management | web UI / SSH on each node (192.168.11.100 and .101) |

## 8. Known issues and recommendations

Observations only; nothing was changed.

1. **HIGH: two-node cluster without QDevice, with HA active.** A single node failure takes all HA guests down,
   including the k3s control plane (section 1). A QDevice gives the third vote; see the [Roadmap](#roadmap).
2. **HA cannot move guests.** No replication and no shared storage, so HA is restart-in-place only. ZFS replication
   `octopus → panda` (it needs identical pool/storage names, which already match: `local-zfs`) would make HA useful.
3. **All guests on one node.** `panda` is idle (0.5 % CPU, 26 % RAM). Spreading guests, or replicating to it, uses it.
4. **Backups live on the same disk and pool as the guests**, with no pruning (`keep-all`) and no off-site copy.
   Typical baseline: retention (e.g. keep-daily 7, weekly 4, monthly 3), a second target (the idle 960 GB SSD, a
   NAS, or PBS on a Pi), and an off-site/cloud copy for the vaultwarden data. A restore test should be done once.
5. **The 256 GB `rpool` is small** and will be all each node has once the 960 GB SSDs leave (roadmap). Keep guest
   disks lean and move bulk data (backups, media) to the future NFS storage.
6. **apt repositories.** Enterprise repos are enabled without a subscription, which makes `apt update` report
   authorization errors. Usual home-lab fix: disable them and enable `pve-no-subscription` (and the Ceph one only if
   Ceph is ever used).
7. **Firewall is effectively off.** No rules at cluster, node or guest level. At least restrict 8006/22 to the LAN
   once the structure is settled; the briefing owns the overall posture.
8. **Security: the MCP token is root-equivalent.** `root@pam!mcp` has privilege separation off, so it holds every
   privilege including `Permissions.Modify`. Recommendation: create a dedicated user with a token, role
   `PVEAuditor` on `/` and privilege separation on, use that for read-only tooling, and delete `root@pam!mcp`.
9. **Single corosync link on the guest bridge.** `nic1` is unused; a second link on a direct cable between nodes
   makes the cluster tolerant of a congested or flapping LAN.
10. **Node DNS is only `1.1.1.1`**; name resolution of `*.home.lab` hosts relies on `/etc/hosts` or the gateway.
11. **Power loss.** A UPS exists, but the mini PCs do not power on after an outage (manual start) while the Raspberry
    Pis do. Setting the BIOS option "restore on AC power loss" to "power on" would bring the cluster back by itself;
    after a cold start both nodes must come up so that quorum exists.
12. **Thin VM sizing.** The k3s control plane has 1 vCPU and 2 GiB. It is fine at today's load (1 % CPU) but leaves
    little headroom.

## Roadmap

Planned by the operator; none of this exists yet.

**High availability (fixes the HIGH risk above)**

1. **QDevice** on an always-on device, e.g. one of the Raspberry Pis (it already stays up after a power outage),
   giving 3 votes so one node can fail without losing quorum.
2. **ZFS replication `octopus` ↔ `panda`** for every HA guest (storage names already match, `local-zfs`), on a
   short schedule, so HA can restart a guest on the surviving node.
3. **Spread guests across both nodes** (today all run on `octopus`) so one node failure affects half the guests.

**Storage**

4. The two **960 GB Kingston SSDs will be removed** from the mini PCs and become part of an **external NFS storage**
   the operator does not own yet. Planned uses: backup target, and media/data for `immich` and `jellyfin`.

**Backups**

| Step | Item |
|---|---|
| Now | Set a retention policy on the job (e.g. keep-daily 7, keep-weekly 4, keep-monthly 3) instead of `keep-all` |
| With NFS | Add the NFS share as a Proxmox storage and point the job at it (off-node copy, off the guest pool) |
| Later | Off-site copy (at least the `vaultwarden` data and the k3s control plane) |
| Once | Restore test of a VM and an LXC backup, then repeat periodically |

**Access**

5. Create a dedicated `PVEAuditor` user and token for read-only tooling and remove the root-equivalent `mcp` token.

**Operations**

6. **Working notifications.** Configure a real notification target (SMTP relay, Gotify or ntfy) in Proxmox and
   route at least backup and HA events to it, replacing the unrelayed `mail-to-root`.
7. **Node updates via Ansible** from the planned `home-lab-os-ansible` repo (not created yet). The enterprise-repo
   issue (recommendation 6) remains a known issue until that is done; the repo setup is a natural first task for it.

## Not retrieved

| Tool | Result |
|---|---|
| `get_vm_agent_info` (`vm_agent_get_info`, VM 100) | error; the QEMU guest agent is not enabled/reachable, so the VM's address comes from the MikroTik DHCP reservation and the Proxmox config has no static IP for it |
| `list_ha_groups` | error (the endpoint is gone in PVE 9; `/cluster/ha/rules` returned `[]` instead) |
| `get_node_hardware_pci`, SMART detail, journal, ceph | not requested; no Ceph in use |
| `immich` and `jellyfin` containers | not present in the API on 2026-11-02; their vmid, node and IP are `tbd` |
| Mount point of the 960 GB XFS disks (being removed), NPM proxy host targets | not exposed by the API |

Everything else in the brief was retrieved successfully.
