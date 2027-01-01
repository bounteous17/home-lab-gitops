## First-time install (manual)

1. Create the age key Secret. The Helm values mount it into the KSOPS-enabled repo server, so it must exist before installing Argo CD:

   ```bash
   age-keygen -o /path/to/keys.txt   # keep private key offline; public age1... goes in .sops.yaml
   kubectl create namespace argocd
   kubectl -n argocd create secret generic sops-age \
     --from-file=keys.txt=/path/to/keys.txt
   ```

2. Install Argo CD with Helm. The chart creates the `argocd.malloc.es` Traefik ingress, sets `server.insecure: true` because NPM terminates TLS, and installs KSOPS into `argocd-repo-server`:

   ```bash
   helm repo add argo https://argoproj.github.io/argo-helm
   helm repo update
   helm upgrade --install argocd argo/argo-cd \
     --namespace argocd \
     -f bootstrap/argocd/values.yaml --wait
   ```

3. In NPM, add Proxy Host `argocd.malloc.es` → HTTP `<k3s-control-plane>:80`, Websockets on; SSL certificate for `argocd.malloc.es`, Force SSL on. Full NPM details: [`bootstrap/README.md`](bootstrap/README.md).

4. Apply the project and the qBittorrent Application; Argo CD syncs the workload. Log in via GitHub SSO and disable local `admin`:

   ```bash
   kubectl apply -f projects/apps.yaml
   kubectl apply -f apps/qbittorrent/application.yaml
   ```

Secrets workflow: encrypt with `sops` using the age public key in `.sops.yaml`, commit only encrypted files, and let KSOPS decrypt them during Argo CD rendering. See [`bootstrap/README.md`](bootstrap/README.md).

Verify:

```bash
curl -I -H 'Host: argocd.malloc.es' http://192.168.11.30/   # Argo CD response, not Traefik 404
curl -I https://argocd.malloc.es/
```
