# Linkwarden

Self-hosted bookmark manager at `https://linkwarden.malloc.es`, managed by Argo CD as the `linkwarden` Application in the `apps` project.

- Namespace: `linkwarden`
- Linkwarden `ghcr.io/linkwarden/linkwarden:v2.18.0` + PostgreSQL 16 + Meilisearch `v1.13.3`
- PVCs: all on Longhorn (`linkwarden-data` `10Gi`, `linkwarden-postgres` `5Gi`, `linkwarden-meilisearch` `2Gi`)
- Secrets: `manifests/linkwarden-secrets.sops.yaml` (SOPS/KSOPS) containing `AUTH_SECRET`, `POSTGRES_PASSWORD`, `DATABASE_URL`, and `MEILI_MASTER_KEY`

The first account registered in the UI becomes the administrator. `AUTH_URL` is set to `https://linkwarden.malloc.es`; the ingress accepts plain HTTP on Traefik's `web` entrypoint because NPM terminates TLS.

## Edit encrypted secrets

```bash
SOPS_AGE_KEY_FILE=/path/to/age-keys.txt sops \
  apps/linkwarden/manifests/linkwarden-secrets.sops.yaml
```

## NPM

Add a proxy host `linkwarden.malloc.es` forwarding HTTP to `192.168.11.30:80` with the wildcard `*.malloc.es` certificate and Force SSL enabled.
