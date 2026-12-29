# k3s cluster provisioning

Deploy and upgrade **k3s** with Ansible code maintained in this repository. No external Ansible k3s Galaxy project.

Out of scope: OS installation and hardening, DHCP/firewalls, Proxmox, and applications. Hosts must already have SSH, sudo, networking, and the required k3s kernel settings.

> **Status:** the server and both agents are `Ready` on `v1.37.4+k3s1` (verified 2026-12-28). Automation is still inventory-only; deployment playbooks are not implemented yet.

## Cluster

| Node | Address | Role | Architecture |
|---|---|---|---|
| `k3s-control-plane` | `192.168.11.30` | server | amd64 |
| `home-lab-k3s-cluster-prod-penguin` | `192.168.11.52` | agent | arm64 |
| `home-lab-k3s-cluster-prod-shark` | `192.168.11.53` | agent | arm64 |

`eagle` (`.50`) and `lion` (`.51`) are commented out in `inventory.yml` and temporarily excluded.

- **Version:** `v1.37.4+k3s1`, identical on servers and agents.
- **Server:** one control plane with embedded SQLite; tainted `node-role.kubernetes.io/control-plane=true:NoSchedule`.
- **Agents:** labelled `hardware=rpi4`.
- **Join:** `https://192.168.11.30:6443`; the token is supplied at deployment time and never committed.
- **Defaults:** Flannel VXLAN, pod CIDR `10.42.0.0/16`, service CIDR `10.43.0.0/16`, CoreDNS, Traefik, ServiceLB, metrics-server, and `local-path` storage.
- **Storage:** `local-path` volumes are node-local and not replicated. Losing a node loses its volumes.
- **Images:** workloads must support arm64 because all workloads run on the agents.

## Configuration

`inventory.yml` is the source of truth for hosts, version, endpoint, and k3s configuration.

The server writes its kubeconfig with mode `0600` and includes `192.168.11.30` in `tls-san`. Agent configuration adds the `hardware=rpi4` label; join settings and the token stay on the agents.

## Operations

1. **Install:** deploy the server first, verify the API, then join agents and wait for every node to become `Ready`.
2. **Upgrade:** change `k3s_version` in one place. Upgrade the server first, then each agent separately: drain, upgrade, uncordon, and wait for `Ready`.
3. **Remove an agent:** drain it, delete the Kubernetes node, and run the k3s agent uninstall script. Its local volumes are lost.
4. **Backup:** control-plane state is protected by the Proxmox backup of VM 100. Workloads are managed separately by [Argo CD](../argocd/README.md).
