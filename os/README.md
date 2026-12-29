# OS operations (planned)

OS patching, upgrades and safe shutdown/reboot for every host: the Raspberry Pi k3s agents (Debian 13), the Arch
Linux control-plane VM, and the Proxmox nodes (Debian 13).

> **Status: planned, not created yet.** This directory documents the intended scope; the inventory and playbooks
> are not implemented. Ask the operator before building it out (see the root
> [`AGENTS.md`](../AGENTS.md)).

## Scope

| Playbook | Purpose |
|---|---|
| `patch.yml` | Package updates on all hosts (dry-run first, staged apply) |
| `upgrade.yml` | Full upgrade + reboot + health check |
| `reboot.yml` | Ordered, drain-aware reboot of a host |
| `shutdown.yml` | Safe shutdown: drain k3s agents → stop the control-plane VM → migrate/down Proxmox guests → down the nodes |

Host inventory (not yet written) follows the address plan in [`docs/`](../docs/README.md#network-plan). The
shutdown sequence spans layers: per-layer primitives live in [`k3s/`](../k3s/README.md) and
[`proxmox/`](../proxmox/README.md), orchestrated from here.

## TODO

- [ ] `inventory.yml` grouping the Pis, the control-plane VM and the Proxmox nodes
- [ ] `playbooks/patch.yml`, `playbooks/upgrade.yml`, `playbooks/reboot.yml`, `playbooks/shutdown.yml`
- [ ] `roles/` for the shared `common`, `upgrade` and `shutdown` logic
