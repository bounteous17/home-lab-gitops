# Longhorn

Replicated block storage for k3s PVCs, managed by Argo CD as the `longhorn` Application in the `infra` project.

## Node prerequisites (both `penguin` and `shark`)

- Dedicated SSD formatted ext4/XFS and persistently mounted at `/var/lib/longhorn` (`/etc/fstab`).
- `open-iscsi` installed and `iscsid` enabled/running:
  ```bash
  sudo systemctl enable --now iscsid
  ```
- `nfs-common` installed (needed for Longhorn RWX volumes).

## Layout / settings

- Chart `longhorn` `1.13.1` from `https://charts.longhorn.io`, namespace `longhorn-system`.
- Two storage nodes (`penguin`, `shark`), so `defaultReplicaCount` and the `longhorn` StorageClass use **2 replicas**.
  This survives one node loss but is degraded with no third node to rebuild onto until it returns.
  A third disk-backed node is recommended for proper HA.
- `persistence.defaultClass: false` keeps `local-path` as the default StorageClass; request Longhorn explicitly:
  ```yaml
  storageClassName: longhorn
  ```
- The Longhorn UI is exposed at `https://longhorn.malloc.es` through NPM → Traefik (`longhorn-system` Ingress `longhorn-ingress`). The Longhorn UI has no built-in authentication; protect it with an NPM Access List and/or Basic Auth.

## Install

Only after both SSDs are mounted and `iscsid` is active on both nodes:

```bash
kubectl apply -f projects/infra.yaml
kubectl apply -f apps/longhorn/application.yaml
```

Check:

```bash
kubectl -n longhorn-system get pods
kubectl -n longhorn-system get nodes.longhorn.io
```
