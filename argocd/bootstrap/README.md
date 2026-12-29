# Bootstrap Argo CD manually

This directory contains the one-time bootstrap configuration for Argo CD.
Argo CD is installed by hand with Helm; after the root app is applied, Argo CD
manages itself through Git.

Request path for the UI:

```text
client --HTTPS argocd.malloc.es--> Nginx Proxy Manager (192.168.11.10)
       --HTTP 192.168.11.30:80--> Traefik ingress
       --HTTP--> argocd-server:8080
```

TLS is terminated at NPM. The link between NPM and the k3s node is plain HTTP
on the home-lab network, matching the other k3s apps.

## 1. Prerequisites

- k3s is running and Traefik/ServiceLB is listening on `192.168.11.30:80`.
- DNS resolves `argocd.malloc.es` to NPM at `192.168.11.10` (directly or via
  the public DNS / router path already used by the other lab services).
- `helm`, `kubectl`, `sops`, and `age` are installed locally and configured
  with access to the k3s cluster.

## 2. Create the SOPS age Secret

Create an age key once (private key stays out of Git; back it up offline):

```bash
age-keygen -o /path/to/keys.txt
```

Add its public key (`age1...`) to `.sops.yaml`. The Helm values mount the
`sops-age` Secret into the KSOPS-enabled repo server, so create the namespace
and Secret before installing Argo CD:

```bash
kubectl create namespace argocd
kubectl -n argocd create secret generic sops-age \
  --from-file=keys.txt=/path/to/keys.txt
```

## 3. Install Argo CD

From the `argocd/` directory:

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  -f bootstrap/argocd/values.yaml \
  --wait
```

The values file enables the `argocd.malloc.es` Traefik ingress, sets
`server.insecure: true` (plain HTTP behind NPM), sets the external URL to
`https://argocd.malloc.es` for OAuth/Dex callbacks, and installs KSOPS into
`argocd-repo-server` (init container copying `ksops`/`kustomize`, exec plugins
enabled, `SOPS_AGE_KEY_FILE` pointing at the mounted `sops-age` Secret).

Verify the ingress and pods:

```bash
kubectl -n argocd get pods
kubectl -n argocd get ingress
```

Check Traefik routing directly before involving NPM:

```bash
curl -I -H 'Host: argocd.malloc.es' http://192.168.11.30/
```

It should return an Argo CD response (for example a `200` or redirect), not a
Traefik `404`.

Apply the projects and app manifests (for example `kubectl apply -f projects/apps.yaml -f apps/qbittorrent/application.yaml`)
and let Argo CD sync the workloads.

## 4. Configure Nginx Proxy Manager

In NPM (`192.168.11.10`, managed by the [`proxmox/`](../../proxmox/README.md) module), add a Proxy
Host:

### Details

| Field | Value |
|---|---|
| Domain Names | `argocd.malloc.es` |
| Scheme | `http` |
| Forward Hostname / IP | `192.168.11.30` |
| Forward Port | `80` |
| Cache Assets | Off |
| Block Common Exploits | Optional (recommended on) |
| Websockets Support | On |

NPM preserves the original `Host` header by default. Do not rewrite it: Traefik
uses `Host: argocd.malloc.es` to match the Ingress.

### SSL

| Field | Value |
|---|---|
| SSL Certificate | Certificate covering `argocd.malloc.es` (Let's Encrypt or wildcard `*.malloc.es`) |
| Force SSL | On |
| HTTP/2 Support | On |
| HSTS Enabled | Optional |

No custom NPM advanced configuration is required for the web UI.

> If using the `argocd` CLI through NPM, login may need `--grpc-web` because
> the CLI uses gRPC. The web UI and normal HTTPS access work without it.

## 5. Verify

From a LAN or WireGuard client:

```bash
curl -I https://argocd.malloc.es/
```

Open `https://argocd.malloc.es/` and confirm the Argo CD login page loads over
a valid NPM certificate.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Traefik `404` | NPM Host header or Ingress hostname does not match `argocd.malloc.es` |
| `502 Bad Gateway` | Check the Argo CD pods/Service and that `server.insecure` is `"true"` |
| Redirect to `https://argocd.malloc.es:8080` or HTTPS loop | `configs.params.server.insecure` is not applied; re-check Helm values and restart `argocd-server` |
| OAuth/Dex redirect goes to the wrong host | `configs.cm.url` is not `https://argocd.malloc.es` |
| Ingress stays on HTTPS/redirects from HTTP | Ensure the Ingress has `traefik.ingress.kubernetes.io/router.entrypoints: web` and NPM forwards to port `80` |
