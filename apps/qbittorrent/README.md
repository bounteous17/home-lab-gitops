# qBittorrent

LinuxServer.io qBittorrent on k3s, exposed at `https://qbittorrent.malloc.es` via NPM/Traefik.

- Namespace: `qbittorrent`
- Workloads: `manifests/` (Kustomize)
- Argo CD app: `application.yaml` (project `apps`)
- Config/downloads: `local-path` PVCs (`1Gi` config, `10Gi` downloads)
- Password: `manifests/qbittorrent-config.sops.yaml` holds a Kubernetes Secret with
  `qBittorrent.conf` and a PBKDF2-hashed WebUI password. It is decrypted by KSOPS.

The init container seeds `/config/qBittorrent/qBittorrent.conf` on first start only.
Changing the encrypted Secret later updates the Kubernetes Secret, but the existing
PVC config is not overwritten; remove `/config/qBittorrent/qBittorrent.conf` from the
PVC (or change the password in the UI) to apply a new password.

## Edit the encrypted config

```bash
SOPS_AGE_KEY_FILE=/path/to/age-keys.txt sops \
  apps/qbittorrent/manifests/qbittorrent-config.sops.yaml
```

Generate a PBKDF2 hash for a new password with qBittorrent's format:
PBKDF2-HMAC-SHA512, 100000 iterations, 16-byte salt, 64-byte key,
`@ByteArray(<base64 salt>:<base64 key>)`.

## NPM

Add a proxy host `qbittorrent.malloc.es` forwarding HTTP to `192.168.11.30:80`
with Websockets enabled and the wildcard `*.malloc.es` certificate.
