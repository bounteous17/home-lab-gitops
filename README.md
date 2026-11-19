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
>
> **Update 2026-11-19:** CT 104 `jellyfin` was deployed on `panda` and VM 103 `nfs` (already running) was recorded.
> Live state was re-read through the API and read-only SSH; sections 2, 3, 4 and 6 and the Roadmap were adjusted.
> The full plan and deployment record is in [`jellyfin-lxc-plan.md`](jellyfin-lxc-plan.md).

## Cluster at a glance

| Item | Value |
|---|---|
| Cluster name | `homelab` (2 nodes, quorate) |
| Nodes | `panda` (192.168.11.100, node id 1), `octopus` (192.168.11.101, node id 2) |
| Software | Proxmox VE 9.2.2 on Debian 13 (trixie), kernel 7.0.2-6-pve, both nodes identical |
| Quorum | 1 vote per node, 2 votes total, **no QDevice** configured |
| Corosync | one link (`ring0`) on the LAN addresses above, `link_mode: passive`, `secauth: on` |
| HA | enabled; 4 resources (`vm:100`, `vm:103`, `ct:101`, `ct:102`), all on `octopus`; no HA rules (groups); 3 ZFS replication jobs `octopus` → `panda` every 5 min (applied 2026-11-15; none for VM 103). **HIGH risk, see below** |
| Guests | 2 VM + 3 LXC: VM 100, VM 103, CT 101, CT 102 on `octopus`; CT 104 `jellyfin` on `panda` (not yet HA-managed or replicated) |
| Backups | 1 daily job (02:00, all guests) to the node-local `local` directory, retention `keep-weekly=1`, no off-site copy |
| Subscription | none |
| Time / DNS | timezone Europe/Madrid, chrony, DNS `1.1.1.1`, search domain `home.lab` |

> **HIGH RISK: a single node failure takes all HA guests down, including the k3s control plane.**
> The cluster has 2 votes and no QDevice. Losing `panda` makes `octopus` lose quorum and self-fence (watchdog),
> and losing `octopus` leaves `panda` without quorum until it is forced by hand (`pvecm expected 1`). Replication
> (applied 2026-11-15) now gives `panda` a copy of every guest disk, at most 5 minutes old. Details in
> [section 1](#quorum-design-and-what-it-means); the fix plan is in the [Roadmap](#roadmap).

```mermaid
flowchart TB
    inet([Internet]) -->|80/443| mt["MikroTik 192.168.11.1<br/>gateway, dst-nat 80/443 (briefing)"]
    mt --> npm
    subgraph cluster["Proxmox VE 9.2 cluster 'homelab' (2 votes, no QDevice)"]
        direction LR
        subgraph panda["panda 192.168.11.100<br/>N95, 4 cores, 8 GB"]
            jf["CT 104 jellyfin<br/>192.168.11.12<br/>iGPU /dev/dri"]
            p_zfs[("rpool 256 GB SSD<br/>local + local-zfs")]
            jf --- p_zfs
        end
        subgraph octopus["octopus 192.168.11.101<br/>N95, 4 cores, 8 GB"]
            npm["CT 101 npm<br/>192.168.11.10"]
            vw["CT 102 vaultwarden<br/>192.168.11.11"]
            k3s["VM 100 k3s-control-plane<br/>192.168.11.30 (DHCP reservation)"]
            nfs["VM 103 nfs<br/>192.168.11.31<br/>data disk on mpool"]
            o_zfs[("rpool 256 GB SSD<br/>local + local-zfs<br/>+ nightly vzdump files")]
            npm --- o_zfs
            vw --- o_zfs
            k3s --- o_zfs
        end
        panda <-. "corosync ring0 on vmbr0 (shared with guest traffic)" .-> octopus
    end
    npm -->|"reverse proxy"| vw
    npm -->|"reverse proxy"| k3s
    npm -.->|"reverse proxy (to be set)"| jf
    jf -->|"NFSv4 read-only, via host mount /mnt/media"| nfs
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
- If `octopus` dies, `panda` holds replicas of all three guests (since 2026-11-15) but has no quorum, so HA cannot
  start them until quorum is forced by hand (`pvecm expected 1`).
- Net effect: any single node failure still takes every HA guest down (reverse proxy, password manager and the k3s
  control plane, so every k3s app too) until the node is repaired or the survivor is manually forced. Replication
  only means the forced path now has data to start from; a QDevice is still needed to make it automatic.

## 2. High availability

| Item | Value |
|---|---|
| HA resources | `vm:100`, `vm:103`, `ct:101`, `ct:102`; all requested state `started`, all running on `octopus`. `ct:104` (on `panda`) is **not** an HA resource yet |
| HA rules / groups | none (`/cluster/ha/rules` empty; `list_ha_groups` errors on PVE 9) |
| CRM master | `panda`; its local resource manager is idle (`wait_for_agent_lock`, nothing placed there) |
| Balance | imbalance 0 |
| Fencing | watchdog-based (default); watchdog device not inspected through the API |
| Replication jobs | 3, applied 2026-11-15: `100-0`, `101-0`, `102-0`, `octopus` → `panda`, schedule `*/5`, all enabled, `FailCount` 0 |

Storage is node-local ZFS, replicated to `panda` every 5 minutes (first full syncs took 235 s for VM 100, 282 s for
CT 101 and 176 s for CT 102, while the nodes were still on a 100 Mbit/s port; incremental runs take about 2.3 to 2.5 s). HA can now start a guest on `panda` from its
last replica, but **without a QDevice that only happens after quorum is forced by hand** (`pvecm expected 1`), and if
`panda` dies `octopus` still self-fences.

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
  After that, each node has only its 256 GB SSD. *Plan changed 2026-11-15:* the SSDs stay in the nodes. Both were
  wiped and now hold a ZFS pool `mpool` (ONLINE, 888 GiB, empty, ashift 12, lz4), added as thin-provisioned storage
  `mpool` on both nodes *(operator; inspected read-only over SSH)*. `autotrim` is on for both (fixed on
  `octopus` the same day). The NFS VM on it (VM 103) now exists (see section 6); it is HA-managed but **not yet
  replicated**.

**NFS media mount on the nodes (2026-11-19).** VM 103 serves NFSv4 only, and the exported path is
`192.168.11.31:/mnt/nfs/media` (not `/media`; `showmount` does not work against an NFSv4-only server). Both nodes
mount it read-only at `/mnt/media` through this `/etc/fstab` line (the same on `panda` and `octopus`), so an
unreachable NFS VM never blocks a node's boot:

```
192.168.11.31:/mnt/nfs/media /mnt/media nfs4 ro,vers=4.2,_netdev,nofail,x-systemd.automount,x-systemd.idle-timeout=600,x-systemd.mount-timeout=15 0 0
```

The nodes mount it, not the containers, because an unprivileged LXC cannot mount NFS; guests get it as a bind mount.
The share is currently empty, `root:root` `0775`.

## 4. Backups

| Item | Value |
|---|---|
| Job | `backup-fd83ad98-7fa1`, enabled |
| Schedule | daily 02:00 (node local time), missed runs not repeated |
| Scope | all guests in the cluster (`all=1`) |
| Mode / compression | snapshot / zstd |
| Target | storage `local` of the node running each guest (so `octopus:/var/lib/vz/dump`) |
| Retention | `prune-backups: keep-weekly=1` (seen live 2026-11-19; it was not set at the 2026-11-02 snapshot) |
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
| 103 | `nfs` | VM (QEMU, `x86-64-v2-AES`, virtio) | `octopus` | 1 | 2 GiB | 16 G on `local-zfs` + 680 G on `mpool` (`backup=0`) | 192.168.11.31 *(seen in the router's ARP table; no DHCP reservation, so presumably static inside the guest; not verifiable, no guest agent)* | Debian 13 *(installer ISO still attached)* | yes | NFSv4 media export for `jellyfin` and later `immich`; not a backup target | none |
| 104 | `jellyfin` | LXC (unprivileged, nesting, keyctl) | `panda` | 4 | 2 GiB, no swap | 20 G on `local-zfs` | 192.168.11.12 (static) | Debian 13, Docker inside | **no (yet)** | Jellyfin media server | `jellyfin` |
| tbd | `immich` | LXC + Docker | tbd | tbd | tbd | tbd | tbd | tbd | tbd | photo library | `immich` |

### Jellyfin (CT 104), how it was set up on 2026-11-19

Plan and decisions: [`jellyfin-lxc-plan.md`](jellyfin-lxc-plan.md). Steps as applied, all on `panda` unless noted:

1. **NFS mount** on both nodes (section 3).
2. **Template:** `pveam download local debian-13-standard_13.6-1_amd64.tar.zst` (`panda:local` had none).
3. **Container:** `pct create 104` from that template with `--unprivileged 1 --features nesting=1,keyctl=1 --cores 4
   --memory 2048 --swap 0 --onboot 1 --rootfs local-zfs:20`, `net0` on `vmbr0` with static `192.168.11.12/24` via
   gateway `192.168.11.1`, DNS `1.1.1.1`, and `mp0: /mnt/media,mp=/media,ro=1,shared=1,backup=0`. No root password or
   SSH key was set; access is `pct exec 104` from `panda`.
4. **GPU passthrough:** the node's `/dev/dri/renderD128` (group `render`, gid 993 on the hosts; both nodes have the
   same Intel Alder Lake-N iGPU) is passed with `pct set 104 --dev0 /dev/dri/renderD128,gid=992`. **992 is the
   `render` gid inside the Debian 13 container**, found with `getent group render` after the first start. The
   container was rebooted afterwards. This is device sharing, not PCI passthrough: the host keeps the GPU and no
   IOMMU change or host reboot was needed.
5. **Docker:** `docker.io` 26.1 and `docker-compose` 2.26 from Debian's repos. (`intel-media-va-driver-non-free` is
   not installable without the non-free repo and is not needed: the Jellyfin image ships its own drivers.)
6. **Jellyfin:** Docker Compose project in `/opt/jellyfin` (image `jellyfin/jellyfin:12.4`, server 12.4.0, port 8096
   published, config in `/opt/jellyfin/config`, cache and transcodes in `/opt/jellyfin/cache`, `/media` mounted
   read-only, the render node passed as a device with `group_add: "992"`).

   ```yaml
   services:
     jellyfin:
       image: jellyfin/jellyfin:12.4
       container_name: jellyfin
       restart: unless-stopped
       ports: ["8096:8096"]
       volumes:
         - /opt/jellyfin/config:/config
         - /opt/jellyfin/cache:/cache
         - /media:/media:ro
       devices: ["/dev/dri/renderD128:/dev/dri/renderD128"]
       group_add: ["992"]
   ```
7. **Checks:** the container reports healthy, `http://192.168.11.12:8096/System/Info/Public` answers (setup wizard not
   completed at that point), and `vainfo` inside the image (iHD driver) lists the render node with H.264 decode and
   encode, including low-power encode. A real transcode through the UI was **not** tested yet.

Library paths for the Jellyfin wizard are under `/media` (for example `/media/movies`, `/media/tv`). The mount is
read-only, so artwork/NFO saving into the media folders must stay off.

**Not done yet:** HA resource and `panda` preference rule for `ct:104`, replication job `104-0` (`panda` →
`octopus`), a replication job for VM 103, the NPM proxy host for `jellyfin.begoodguys.ovh` (target
`192.168.11.12:8096`, websockets on), a decision on public exposure, and a restore test. Until `ct:104` and VM 103
are replicated, a node failure leaves Jellyfin without its container disk or its library.

**Vaultwarden configuration:** Docker Compose project in `/opt/vaultwarden` inside CT 102
(`vaultwarden/server:1.37.4-alpine`, container port 80 published on 8080, data in `/opt/vaultwarden/data`). Since
2026-11-02 sign-ups are **disabled** (`SIGNUPS_ALLOWED: "false"`); new accounts can only come from organization
invitations (`INVITATIONS_ALLOWED` is left at its default, `true`). The admin panel is off (`ADMIN_TOKEN` unset), so
no `config.json` overrides these environment variables. The NPM proxy host for Vaultwarden forwards to
`192.168.11.11:8080` *(operator, updated 2026-11-14)*.

The `immich` row is documented per the operator as an LXC + Docker guest like `vaultwarden`. It is **not visible in
the API** (2026-11-19), so vmid, node, sizing and IP stay `tbd` until it is built. The next free address in the LXC
range is now `192.168.11.13`.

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
2. **HA failover still needs quorum.** ZFS replication `octopus → panda` is applied (2026-11-15), so `panda` has a
   recent copy of every HA guest, but without a QDevice a node failure leaves the survivor without quorum, so HA
   does not act on its own (see the [failover plan](#failover-and-recovery-plan)).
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

Planned by the operator; only item 2 (ZFS replication) is applied, the rest does not exist yet.

**High availability (fixes the HIGH risk above)**

1. **QDevice** on an always-on device, e.g. one of the Raspberry Pis (it already stays up after a power outage),
   giving 3 votes so one node can fail without losing quorum.
2. **ZFS replication `octopus` ↔ `panda`** for every HA guest (storage names already match, `local-zfs`), on a
   short schedule, so HA can restart a guest on the surviving node. **Applied 2026-11-15**: 3 jobs `octopus` →
   `panda` every 5 min, `FailCount` 0.
3. **Spread guests across both nodes** (today all run on `octopus`) so one node failure affects half the guests.

**Storage**

4. **NFS storage on the 960 GB Kingston SSDs.** Originally the SSDs were to be removed and moved into an external
   NFS storage. *Changed 2026-11-15:* they stay in the nodes and back a **Debian NFS VM** (vmid 103,
   `192.168.11.31`; OS disk on `local-zfs`, data disk on the ZFS "media pool" `mpool`), replicated `panda` →
   `octopus`, with HA. It serves one export, `/mnt/nfs/media`, for `immich` and `jellyfin` only; it is **not** a
   backup target (see Step 4 of the failover plan). *Status 2026-11-19:* the VM is built and HA-managed, and
   `jellyfin` reads the export; **replication of VM 103 is still missing** and its installer ISO is still attached.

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

## Failover and recovery plan

Detail for Roadmap items 1 to 3. **Step 2 (ZFS replication) is applied (2026-11-15); Steps 1, 3 and 4 are still
planned.** Verified live on 2026-11-15 after Step 2: `pvesr status` shows 3 enabled jobs with `FailCount` 0,
`__replicate_*` snapshots exist on both nodes, the cluster is still quorate with 2 votes and no QDevice, and
`ha-manager status` still shows `ct:101`, `ct:102` and `vm:100` started on `octopus`.

Goal: when one node dies, the survivor restarts every HA guest with at most one replication interval of data
loss. Backups cover what replication cannot (corruption, deletion, losing both nodes).

| Layer | Protects against | Data loss (RPO) | Mechanism |
|---|---|---|---|
| QDevice | The survivor losing quorum | none (enables the rest) | Third corosync vote on a Raspberry Pi |
| ZFS replication | One node dying | replication interval (proposed 5 min) | `pvesr` job per guest, `octopus` to `panda` |
| `vzdump` backups | Corruption, deletion, both nodes lost | up to 24 h (daily job) | Existing backup job, with retention (see [Backups](#4-backups)) |
| Off-site copy | Site loss | per copy schedule | Roadmap, "Later" |

Replication is **not** a backup: it copies a bad write or a deletion to the other node within minutes.

### Step 1: QDevice

1. On the chosen Pi (operator picks which): `apt install corosync-qnetd`.
2. On both Proxmox nodes: `apt install corosync-qdevice`.
3. From one node: `pvecm qdevice setup <pi-ip>` (the node needs root SSH to the Pi during setup only).
4. Check: `pvecm status` reports 3 total votes and a `Qdevice` entry; quorum survives stopping one node.

The Pi must stay on the UPS and keep a fixed address (see the range plan in the briefing).

### Step 2: ZFS replication (applied 2026-11-15)

One job per HA guest, source `octopus`, target `panda`, schedule `*/5`:

```
pvesr create-local-job 100-0 panda --schedule '*/5'
pvesr create-local-job 101-0 panda --schedule '*/5'
pvesr create-local-job 102-0 panda --schedule '*/5'
```

(run on `octopus`; the `<vmid>-<n>` job id is the guest plus a per-guest counter.)

- **Incremental.** The first run sends a full copy of each guest disk (about 5 GiB in total today, so minutes
  on the LAN). Later runs send only blocks changed since the previous `__replicate_<jobid>_<time>__` snapshot
  (`zfs send -i`) and drop the old snapshot. Do not delete those snapshots by hand; a broken chain forces a full
  resend.
- **Prerequisites already met:** ZFS on both nodes, same storage name (`local-zfs`), free space on `panda`
  (`rpool` is almost empty).
- **LXC failover is a restart**, not a live migration, so expect about a minute of downtime per container. VM 100
  can live-migrate only while both nodes are up.
- **Crash-consistent only.** A replica equals the guest's disk at the snapshot instant, as after a power cut.
  Vaultwarden's SQLite data survives that, but the `vzdump` backups remain the consistent copy.
- **After a failover** HA reverses the replication direction by itself once the dead node returns. Check with
  `pvesr status` (`FailCount` must be 0).
- Optional `--rate <MB/s>` throttle; not needed for the small incremental runs on the LAN.

Result, created one at a time on `octopus` (CT 102, then CT 101, then VM 100), guests running throughout:

| Job | First full sync | Incremental run | `FailCount` |
|---|---|---|---|
| `102-0` (CT 102) | 176 s | 2.5 s | 0 |
| `101-0` (CT 101) | 282 s | 2.5 s | 0 |
| `100-0` (VM 100) | 235 s | 2.3 s | 0 |

`panda`'s `rpool/data` now holds the three guest datasets (5.09 GiB, 221 GiB still free) with one
`__replicate_<jobid>_<time>__` snapshot each, matching `octopus`. The first syncs were slow for the amount of data
(about 1 GiB in roughly 3 minutes) because the nodes were connected through a 100 Mbit/s port at the time. The
operator has since moved them to 1 Gbit/s ports, so a recreated job should full-sync several times faster (not
re-measured).

Without the QDevice (Step 1) the failover still is **not automatic**: replication only provides the data. See the
runbooks below.

### Step 3: HA placement

Add HA rules (PVE 9 replaced HA groups) so guests spread across both nodes, for example `vm:100` and `ct:101`
preferring `octopus` and `ct:102` preferring `panda`, so one failure hits fewer guests. HA still moves
a guest to the surviving node when its preferred node is down.

### Step 4: off-node backups (low priority)

Not needed for node failover; Steps 1 to 3 cover that. Meanwhile, only set a retention policy on the existing
backup job (`keep-daily=7,keep-weekly=4,keep-monthly=3`). When the external NFS storage exists (Roadmap, Storage),
add it with content type `backup` only (**never guest disks**), move the job there, and do one restore test.

The SSDs no longer go into an external NFS box (Roadmap item 4, changed 2026-11-15): they back a media-only NFS
VM, which is **not** used for backups. This step therefore still needs its own off-node target (a NAS, or PBS on
a Pi).

### Runbooks

**A. One node dies (Steps 1 and 2 in place; Step 1 is not done yet, so this does not work today).** Nothing to do. The survivor keeps quorum, the dead node is fenced
after the HA timeout, and HA starts the guests from their last replica. Check `ha-manager status`, then
`pvesr status`. When the node returns, replication reverses; move guests back only if wanted.

**B0. `octopus` dies today (Step 2 applied, no QDevice).** `panda` has the replicas but no quorum, so quorum has to
be forced by hand:
1. Confirm `octopus` is really off (power, not just network), or forcing quorum risks split-brain.
2. On `panda`: `pvecm expected 1`. `/etc/pve` becomes writable and HA can start the three guests from their last
   replica (at most 5 minutes old). Check `ha-manager status`, then the guests.
3. If HA does not start a guest, check `pvesr status` for its last `LastSync`, and fall back to B below.
4. When `octopus` is repaired and rejoins, check `pvecm status` shows 2 nodes and 2 expected votes, and that
   replication reversed (`pvesr status`, `FailCount` 0). If `panda` dies instead, `octopus` self-fences and needs
   the same manual step once it is back up.

**B. `octopus` dies and the replicas are unusable.** Same first two steps as B0, then restore from backup:
1. Confirm `octopus` is really off (power, not just network), or forcing quorum risks split-brain.
2. On `panda`: `pvecm expected 1`.
3. Restore from the newest backup that is reachable. Today the only backups are on `octopus`' own disk, so
   they are lost with it; this runbook only works once the backups sit off that node (Step 4).
4. `pct restore <vmid> <storage>:backup/<file> --storage local-zfs` for CT 101 and 102,
   `qmrestore <file> 100 --storage local-zfs` for VM 100, then start them. Data since the last backup is lost.
5. When the dead node is repaired and rejoins, check `pvecm status` shows both nodes and 2 expected votes again.

**C. Both nodes lost or a bad write replicated.** Rebuild or repair a node, then restore from backup as in B.4.

### Verification

| When | Test | Expected |
|---|---|---|
| After Step 1 | Stop one node on purpose | The other stays quorate (`pvecm status`) |
| After Step 2 (done 2026-11-15) | `pvesr status` | `LastSync` recent, `FailCount` 0 for all three jobs (observed) |
| After Steps 1 and 2 | Planned shutdown of `octopus` | HA starts all three guests on `panda` |
| After Step 4 | Restore one LXC and the VM to a spare vmid | Guests boot and data is intact |

Every step changes the live cluster, so each one needs the operator's explicit approval (briefing `AGENTS.md`,
rule 2). Failover tests cause downtime of the guests, so schedule them.

## Not retrieved

| Tool | Result |
|---|---|
| `get_vm_agent_info` (`vm_agent_get_info`, VM 100) | error; the QEMU guest agent is not enabled/reachable, so the VM's address comes from the MikroTik DHCP reservation and the Proxmox config has no static IP for it |
| `list_ha_groups` | error (the endpoint is gone in PVE 9; `/cluster/ha/rules` returned `[]` instead) |
| `get_node_hardware_pci`, SMART detail, journal, ceph | not requested; no Ceph in use |
| `immich` container | not present in the API (2026-11-19); its vmid, node and IP are `tbd` (`jellyfin` now exists as CT 104) |
| Mount point of the 960 GB XFS disks (being removed), NPM proxy host targets | not exposed by the API |

Everything else in the brief was retrieved successfully.
