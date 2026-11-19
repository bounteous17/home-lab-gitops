# Plan: Jellyfin as an LXC guest on the Proxmox cluster

**Status: partly applied, see the [deployment record](#deployment-record-2026-11-19).** Every step changes the live cluster and needs the
operator's explicit approval (briefing `AGENTS.md`, rule 2). No IaC is proposed (rule 6).

> **Data sources, 2026-11-19, read-only.** Cluster data from the `proxmox` MCP server (nodes, guests, storage, HA,
> replication, backups, PCI devices, next VMID). Hardware facts not in the API (`/dev/dri`, group ids, kernel
> modules) from read-only SSH to both nodes. Router facts from read-only SSH to the MikroTik (DHCP leases and ARP
> only). Global context (CIDR plan, catalog) is in the
> [briefing repo](https://github.com/bounteous17/home-lab-briefing); router details in
> [home-lab-mikrotik-gateway-iac](https://github.com/bounteous17/home-lab-mikrotik-gateway-iac). This repo has no
> `AGENTS.md`; the briefing one applies.

## Deployment record (2026-11-19)

Applied on the operator's request ("deploy the LXC, reusing the NFS export"). **Done:** NFS mount on both nodes, CT
104 on `panda`, Docker + Jellyfin, GPU check. **Not done (still need decisions or approval):** HA resource,
replication job `104-0`, NPM proxy host, Jellyfin setup wizard, VM 103 replication.

| Item | Applied |
|---|---|
| Export reused | VM 103 serves NFSv4 only, and the real path is `192.168.11.31:/mnt/nfs/media` (not `/media`; `showmount` does not work against it). Currently empty, `root:root` `0775`, so world-readable |
| Host mount | `/etc/fstab` on `panda` and `octopus`: `ro,vers=4.2,_netdev,nofail,x-systemd.automount` at `/mnt/media` |
| Template | `debian-13-standard_13.6-1` downloaded to `panda:local` (newer than the 13.1-2 used by CT 101/102) |
| CT 104 | as in section 2: unprivileged, `nesting,keyctl`, 4 cores, 2 GiB, no swap, 20 G on `local-zfs`, `192.168.11.12/24`, `onboot=1`, `mp0` bind mount of `/mnt/media` at `/media` (ro, shared), `dev0: /dev/dri/renderD128,gid=992`. No root password or SSH key set; access with `pct exec 104` from `panda` |
| Render gid | **992 inside the CT** (993 on the hosts), as the plan predicted |
| Jellyfin | Docker (`docker.io` 26.1 + `docker-compose` 2.26 from Debian) in `/opt/jellyfin`, image `jellyfin/jellyfin:12.4` (server 12.4.0), port 8096, config and cache under `/opt/jellyfin`, `/media` read-only, render node passed through with `group_add: 992`. Healthy; `http://192.168.11.12:8096` answers, `StartupWizardCompleted: false` |
| GPU | `vainfo` inside the image (iHD driver 26.3.5) lists the render node with H.264 decode/encode including low-power encode. A real transcode in the Jellyfin UI is still to be tested, so `i915.enable_guc=3` was not needed so far |

Deviations from the plan: NFS export path above; template point release; Docker from Debian's repos rather than
Docker's; the `intel-media-va-driver-non-free` package is not installable (no non-free repo) and not needed, since the
Jellyfin image ships its own drivers.

## 0. Findings that differ from the README

The live cluster has moved on since the README was last updated. These matter for the plan and need fixing in the
README (see [section 8](#8-changes-needed-per-repo)):

| Topic | README says | Live (2026-11-19) |
|---|---|---|
| NFS VM | planned, not built | **VM 103 `nfs` exists**, running on `octopus`, HA-managed (`vm:103`), 1 vCPU / 2 GiB, OS disk 16 G on `local-zfs`, data disk 680 G on `mpool`. The Debian installer ISO is still attached (`ide2`). |
| Replication | 3 jobs (100, 101, 102) | Still 3 jobs. **VM 103 has no replication job** although it is in HA. |
| Backup retention | not set, `keep-all` | `prune-backups: keep-weekly=1` is set on the job. |
| `jellyfin` / `immich` | not in the API | Still absent: only vmids 100 to 103 exist; next free VMID is **104**. |
| NFS VM address | `192.168.11.31` | Seen in the router's ARP table; there is **no DHCP reservation**, so it is presumably static inside the guest (not verifiable through the API, no guest agent). |

## 1. Target node: `panda`

| | `panda` | `octopus` |
|---|---|---|
| Guests | none | CT 101, CT 102, VM 100, VM 103 |
| RAM in use | 2.3 GB of 7.5 GiB | 4.8 GB of 7.5 GiB |
| CPU | 0.5 % | 1.5 % |
| iGPU | Intel Alder Lake-N UHD (`0000:00:02.0`), `i915` bound | identical device, `i915` bound |
| `/dev/dri` | `card0` (group `video` 44), `renderD128` (group `render` 993) | identical, same group ids |

**Recommendation: `panda`.**

- It is idle, and the Roadmap (item 3) already wants guests spread across both nodes.
- Transcoding is the heaviest workload in the lab; keeping it off the node that carries the k3s control plane, NPM,
  Vaultwarden and the NFS VM protects them.
- Both nodes have the same iGPU at the same path with the same group ids, so HA can restart the container on either
  node and hardware transcoding still works.

Cost: media is read over the LAN from the NFS VM on `octopus` (1 Gbit/s port shared with corosync, see risks).
The alternative, `octopus`, would make the NFS traffic stay inside the node but pushes `octopus` to about 7 GiB of
its 7.5 GiB and leaves `panda` empty; not recommended.

## 2. LXC spec

| Item | Proposal | Why |
|---|---|---|
| VMID / hostname | `104` / `jellyfin` | next free VMID from the API; matches the catalog name |
| Template | `debian-13-standard_13.1-2_amd64.tar.zst` | same as CT 101/102. It is on `octopus:local` only; `panda:local` has no templates, so download it there (or pick a newer 13.x point release) |
| Type | unprivileged | same as 101/102; no need for a privileged container (NFS is mounted on the host, see section 3) |
| Features | `nesting=1,keyctl=1` | Docker inside, same as 101/102 |
| Runtime | Docker Compose in `/opt/jellyfin`, official `jellyfin/jellyfin` image, tag pinned at deploy time | catalog and operator say "LXC + Docker"; native `.deb` is the alternative (open question 8) |
| CPU | 4 cores, no `cpulimit` | `panda` is otherwise idle; GPU does the transcoding, CPU is for scans, subtitles, audio |
| RAM / swap | 2048 MiB / 0 | on failover to `octopus` it must fit next to 4.4 GiB already in use (7.5 GiB total); the nodes have no swap, so a swap value is meaningless |
| Root disk | 20 GiB on `local-zfs`, thin | config, SQLite DB, metadata and image cache, plus transcode temp (`/cache`). ZFS subvol grows later with `pct resize`; it cannot shrink |
| Network | `vmbr0`, static `192.168.11.12/24`, gw `192.168.11.1`, `firewall=1`, DNS from the node | LXC convention (section 5) |
| Start | `onboot=1`, HA-managed | like 101/102 |
| Passthrough | `dev0: /dev/dri/renderD128,gid=<render gid inside the CT>` | PVE device passthrough; see section 4 |
| Mounts | `mp0: /mnt/media,mp=/media,ro=1,shared=1,backup=0` | see section 3 |

Resulting config (illustrative, not applied):

```
arch: amd64
ostype: debian
hostname: jellyfin
unprivileged: 1
features: keyctl=1,nesting=1
cores: 4
memory: 2048
swap: 0
onboot: 1
rootfs: local-zfs:subvol-104-disk-0,size=20G
net0: name=eth0,bridge=vmbr0,firewall=1,gw=192.168.11.1,ip=192.168.11.12/24,type=veth
dev0: /dev/dri/renderD128,gid=<render gid in CT>
mp0: /mnt/media,mp=/media,ro=1,shared=1,backup=0
```

The transcode directory stays on the replicated root disk on purpose: a separate non-replicated volume would not
exist on the other node, and the container could not start there after a failover. Segments are deleted as streams
end, so the write load on the 256 GB system SSD is modest; a Docker `tmpfs` (counts against the 2 GiB) is the
alternative.

## 3. Storage: config on `local-zfs`, media on the NFS VM

- **Config / metadata:** root disk on `local-zfs` (see above). Replicated and backed up like the other guests.
- **Media library:** lives on VM 103's data disk (680 G zvol on `mpool`, 888 GiB pool on the 960 GB SSD), exported
  by NFS as `/media` (Roadmap item 4: it serves `immich` and `jellyfin` only and is not a backup target).
- **How the container reaches it:** mount the NFS export **on each Proxmox host**, then bind-mount it into the CT.
  - On both `panda` and `octopus`: a read-only NFSv4 mount at `/mnt/media` from `192.168.11.31:/media`, as a systemd
    automount with `nofail` so a host never blocks boot if the NFS VM is down.
  - The container gets `mp0` as a bind mount, `ro=1`, `shared=1` (tells Proxmox the path exists on every node, which
    migration and HA need), `backup=0` (bind mounts are not in vzdump anyway; stated for clarity).
  - On the NFS VM, export `/media` read-only to `192.168.11.100` and `192.168.11.101` only, not to the container.
- **Why not mount NFS inside the LXC:** an unprivileged container cannot mount NFS; a privileged one with
  `mount=nfs` weakens isolation for a service that is Internet-facing (section 6). Rejected.
- **UID mapping:** in an unprivileged CT the `jellyfin` user is `100000+uid` on the host. Reads work if the media
  files are world-readable (`0644` files, `0755` directories) or the export squashes to a fixed uid. This needs a
  decision on who owns the files (open question 4).
- **Read-only consequence:** Jellyfin cannot write `.nfo` files or artwork next to media; keep "save artwork /
  metadata into media folders" off. Metadata is stored in the container's own config volume.
- **Prerequisite:** VM 103 must be finished first (installer ISO is still attached, replication missing). Jellyfin
  depends on it (risks 2 and 3).

## 4. Hardware transcoding feasibility: feasible

Verified read-only on both nodes:

- iGPU: Intel Alder Lake-N UHD Graphics, PCI `0000:00:02.0`, IOMMU group 0, on both nodes.
- `/dev/dri/card0` (`root:video`, gid 44) and `/dev/dri/renderD128` (`root:render`, gid 993), same on both nodes.
- Kernel 7.0.2-6-pve with `i915` loaded and in use (`xe` is also loaded but unused; the device is driven by `i915`).
- Nothing in the cluster uses the GPU today (no PCI mappings, no passthrough, the host console is the only user).

Approach: **device passthrough of the render node into the LXC** (container sharing, not PCI passthrough). The host
keeps the GPU, several containers can use it at once (Immich can share it later), and no IOMMU setup or reboot is
needed.

1. Look up the `render` group gid **inside** the Debian 13 CT (it is not 993; 993 is the host's).
2. `dev0: /dev/dri/renderD128,gid=<that gid>` in the CT config.
3. In the compose file: `devices: ["/dev/dri/renderD128:/dev/dri/renderD128"]` and `group_add: ["<render gid in CT>"]`.
4. Verify inside the container: `vainfo` (or `ffmpeg -init_hw_device vaapi`) lists the render node and H.264/HEVC
   profiles. In Jellyfin: Dashboard, Playback, set hardware acceleration to VAAPI (or QSV), enable the codecs the
   N95 supports, force a transcode and confirm `-hwaccel` in the transcode log.
5. On failover to `octopus` repeat step 4 once (same device path, same host gids, so it should work unchanged).

Expected capability (N95 Gen12 iGPU): hardware decode of H.264, HEVC 8/10-bit, VP9, AV1; hardware encode of H.264
and HEVC; **no AV1 encode**. HDR to SDR tone mapping works through the VAAPI/QSV path with the compute runtime that
the official image ships. Several 1080p streams are realistic; 4K HDR tone mapping of more than one stream at a time
is the likely ceiling. These are general expectations for this hardware class, **not measured here**; step 4 is the
test.

Possible host change (only if needed, needs a reboot and approval): QSV low-power encode can require GuC/HuC
firmware loading (`i915.enable_guc=3` on the kernel command line). Try VAAPI first.

## 5. IP address and DHCP

- Plan: LXC range `.10`-`.29`, allocated from the lowest free address. `.10` (NPM) and `.11` (Vaultwarden) are
  used, so the next free LXC address is **`192.168.11.12`**. Confirmed free in the router's ARP table and DHCP
  leases on 2026-11-19 (the DHCP pool starts at `.200`, so it cannot be handed out dynamically).
- If Immich is deployed first it takes `.12` and Jellyfin `.13`; the order is the operator's call (question 1).
- **No DHCP reservation is needed.** LXCs use a static IP set in the Proxmox CT config, as `npm` and `vaultwarden`
  do. Only VM 100 uses a reservation, because its config has no static IP. No MikroTik firewall or NAT change is
  needed either: dst-NAT already sends 80/443 to NPM, and NPM reaches `.12` on the same bridge.
- Related gap: VM 103 (`.31`) has no reservation and the VM config carries no static IP. If it is static inside the
  guest, document that; if it is meant to be a reservation like VM 100, it needs one. Jellyfin's media path depends
  on that address staying stable.

## 6. Nginx Proxy Manager proxy host for `jellyfin.begoodguys.ovh`

The README lists a `jellyfin` proxy host as already live *(operator)*, although no backend exists. **Edit the
existing host rather than creating a duplicate**, and record what it pointed to before changing it (the API cannot
show NPM; this is done in the NPM admin UI, read first).

| Setting | Value |
|---|---|
| Domain | `jellyfin.begoodguys.ovh` |
| Scheme / target | `http` / `192.168.11.12` / `8096` |
| Websockets support | **on** (Jellyfin uses them for sessions and remote control) |
| Block common exploits | on |
| Cache assets | off (would cache streams) |
| SSL | Let's Encrypt certificate, Force SSL, HTTP/2; HTTP-01 works because WAN 80 is dst-NATed to NPM, and DNS is the existing `*.begoodguys.ovh` wildcard, so no DNS change |
| Advanced | `proxy_buffering off;` and generous `proxy_read_timeout` / `proxy_send_timeout` for long streams |
| Jellyfin side | Dashboard, Networking: add NPM `192.168.11.10` as a known proxy so client IPs are real; no base URL |
| Access control | decision needed, see below |

**Exposure.** Per the briefing, every NPM-published service is reachable from the Internet because of the DMZ
design. Jellyfin has no built-in second factor, so password strength is the only barrier. Options, all the
operator's call (question 2): leave public with strong passwords and rate limiting; add an NPM access list limited to
LAN and VPN (`192.168.11.0/24`, `10.255.255.0/24`; first check which source address NPM sees for hairpinned LAN
clients, it may be the router); or fix the router-level restriction the briefing already lists as a known gap.
Local clients can also use `http://192.168.11.12:8096` directly and skip NPM, which keeps streams off the 1-vCPU
NPM container. Public streaming also consumes the ISP uplink.

## 7. Backups, HA and replication fit

- **Backups:** the existing job (`all=1`, daily 02:00, snapshot, zstd, `prune-backups keep-weekly=1`) includes the new
  CT automatically. Its target is the `local` storage **of the node running the guest**, so backups of CT 104 land on
  `panda:/var/lib/vz/dump`, on the same disk as the guest (the existing gap). Expect roughly 1 to 5 GiB per run
  (config, DB, images; no media). Snapshot backups of the SQLite DB are crash-consistent. **Media is not backed up
  by anything** (question 5).
- **HA:** add `ct:104` as an HA resource, state `started`, and a PVE 9 HA rule preferring `panda` (same intent as
  README failover Step 3, which suggested `ct:102` for `panda`; revisit that split). On failure HA restarts it on
  `octopus` from the last replica, about a minute of downtime, **but only once quorum exists**: without a QDevice
  that still needs `pvecm expected 1` by hand, and if `panda` dies `octopus` self-fences. Jellyfin inherits the
  cluster's HIGH risk; it does not make it worse.
- **Replication:** one job `104-0`, source `panda`, target `octopus`, `local-zfs` on both (storage names match). The
  existing jobs run `octopus` to `panda`; this one is the opposite direction. Proposed schedule `*/15` (config
  changes slowly; `*/5` like the others is also fine). First full sync is about 2 to 3 GiB, quick on the 1 Gbit/s port.
  Bind mounts (media) are not replicated.
- **Failover prerequisites checked:** same storage names, same `/dev/dri` path and gids on both nodes, `/mnt/media`
  mounted on both nodes (section 3). The NFS VM itself must also be replicated and HA-ready, or Jellyfin restarts
  onto a library that is not there.

## 8. Changes needed per repo

All edits are documentation, committed locally and not pushed (rule 8). Any live change in the sequence below is
separate and needs its own approval.

**`home-lab-proxmox-ansible` (this repo, owner of the guest)**
- Guests table: fill the `jellyfin` row (104, `panda`, 4 vCPU, 2 GiB, 20 G, `192.168.11.12`, Debian 13 + Docker, HA
  yes). Add the Jellyfin configuration paragraph (compose project, device passthrough, mounts) after deployment.
- Add VM 103 `nfs` to the guests table and fix the guest count, HA resources and "Not retrieved" rows.
- Replication: add `104-0` (`panda` to `octopus`); note that VM 103 has no job yet.
- Backups: update retention to `keep-weekly=1` (live) or whatever the operator sets.
- Storage: document the `/mnt/media` NFS mount on both nodes.
- NPM proxy host: record the Jellyfin target and websocket/advanced settings (no secrets).
- Roadmap, Step 3 (HA placement): add the `panda` preference rule for `ct:104`.
- Remove the `jellyfin` line from the "Not retrieved" table once it exists. This plan file is meant to be folded
  into the README or deleted once the work is applied (commit `badd5c7` made the README the only file; this file
  exists only because the task asked for a separate plan).

**`home-lab-mikrotik-gateway-iac`**
- No router change. Documentation only: add `192.168.11.12` (`jellyfin`) to the note listing LXCs that are static
  inside the container and not router reservations. If the operator decides VM 103 (`.31`) should be a reservation,
  that is a separate, approved change there.

**`home-lab-briefing`**
- Network plan: add `.12` `Jellyfin` to the LXC row; add `.31` `nfs` to the VM row (it is missing there).
- Catalog: the Jellyfin row already exists and needs no change.
- Hardware section still says the 960 GB SSDs will leave the mini PCs for an external NFS box; that changed on
  2026-11-15 (they stay in the nodes and back VM 103).

## 9. Proposed sequence (each step needs approval)

0. Read-only prerequisites: confirm the NFS VM export, its address and ownership scheme; look at the existing NPM
   proxy host; settle the open questions.
1. Finish VM 103: detach the installer ISO, export `/media` read-only to the two node IPs, add its replication job
   and confirm HA.
2. Mount `/mnt/media` on both nodes (automount, read-only, `nofail`).
3. Download the Debian 13 template on `panda`; create CT 104 with the spec above (static `.12`).
4. Inside the CT: Docker, compose project with the render-node device, start Jellyfin, create the admin user (the
   password is not recorded anywhere in the repos).
5. Verify hardware transcoding (section 4) and media playback.
6. Add the HA resource, the `panda` preference rule and replication job `104-0`; confirm `pvesr status` shows
   `FailCount` 0.
7. Edit the NPM proxy host and Jellyfin known-proxy setting; test from outside the network (check-host.net).
8. Run the next backup, then a restore test of CT 104 to a spare VMID.
9. Update the three READMEs (section 8).

**Rollback:** remove the HA resource and replication job, `pct destroy 104` (also destroys its replica on
`octopus`), restore the previous NPM proxy host settings, remove the `/mnt/media` mounts. Nothing else is touched.

## 10. Risks and open questions

**Risks**

1. **Public exposure.** Jellyfin would be Internet-facing through the DMZ with no second factor (section 6).
2. **NFS VM is a single point of failure for the library:** one node, one disk (`mpool` has no mirror), VM not yet
   replicated, media not backed up. If `octopus` dies, Jellyfin on `panda` starts but has no library.
3. **VM 103 is unfinished** (installer ISO attached, no replication job, address not documented).
4. **Network contention can cause a fence.** Media streaming, replication and corosync all share one 1 Gbit/s port on
   `vmbr0`; with HA active, a saturated or flapping link can drop corosync and fence a node. Mitigations: replication
   `--rate` limit, a second corosync link on the unused `nic1` (README issue 9).
5. **Memory on failover.** `octopus` has 7.5 GiB and uses about 4.4 GiB today; a 2 GiB Jellyfin plus Immich later
   will not all fit if everything lands on one node.
6. **HA still needs quorum** (no QDevice): failover is manual until Roadmap Step 1 is done.
7. **GPU specifics.** Render gid differs inside the CT; kernel updates can change driver behaviour; QSV low-power
   mode may need a host kernel parameter and reboot; Immich sharing the render node can contend with transcodes.
8. **Read-only NFS and uid mapping** can surprise: no sidecar files, and permissions must allow uid `100000+`.

**Questions for the operator**

1. Deploy order and IP: Jellyfin before Immich (`.12`) or after (`.13`)? VMID 104 as proposed?
2. Exposure: stay public, restrict to LAN/VPN through an NPM access list, or accept the briefing's known gap?
3. What does the existing `jellyfin.begoodguys.ovh` proxy host in NPM currently point to?
4. Who writes the media (qBittorrent on k3s? manual copy?), with which uid, and should Jellyfin ever write to the
   library (NFO/artwork, deleting from the UI)? That decides `ro` versus `rw` and the export squash settings.
5. Is losing the media acceptable (re-obtainable) or does it need a backup/second copy? It is outside every current
   backup job.
6. Is VM 103's `192.168.11.31` static inside the guest, or should it become a router reservation?
7. Replication schedule `*/15` or `*/5`; and should the `panda` HA preference rule be added now or wait for the
   QDevice?
8. Docker (matches catalog and the other LXCs) or the native Jellyfin package (one layer less, simpler GPU access)?
9. Expected concurrency (how many simultaneous transcodes and whether 4K HDR matters), to confirm 2 GiB / 4 cores.
