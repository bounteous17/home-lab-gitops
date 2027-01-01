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
| `k3s-node-onboard.yml` | Longhorn prereq, hostname referencing animal name, mikrotik static ip, boot kernel options |

## TODO

- [ ] `inventory.yml` grouping the Pis, the control-plane VM and the Proxmox nodes
