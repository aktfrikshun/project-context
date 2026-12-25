---
title: FrikServer build and application migration
status: active
owners: [Allen Taylor]
last_reviewed: 2026-12-25
tags: [infrastructure, ubuntu, deployment, ci-cd, hardware, frikserver]
---

# FrikServer

## Goal

**Decision (Allen, 2026-12-25):** Migrate FrikShun-owned production applications currently hosted on the personal MacBook to a dedicated always-on Ubuntu server. GitHub Actions will build and deploy applications on branch pushes in conjunction with an open-source deployment orchestrator. Keep existing deployments operational until each migration is verified.

## Purchased hardware and initial configuration

| Component | Selection |
| --- | --- |
| Case | Lian Li LANCOOL 216 RGB, black |
| PSU | Corsair RM850x 850W (2024) |
| Motherboard | MSI MAG X870E TOMAHAWK WIFI |
| CPU | AMD Ryzen 9 9900X, 12 cores / 24 threads |
| Cooler | Thermalright Phantom Spirit 120 SE Black |
| Memory | 16GB DDR5, one module from Acer Predator Vesta II RGB 32GB kit shared with Zammy's build |
| Boot/storage | Acer FA300 1TB PCIe Gen5 NVMe |
| Graphics | Integrated Radeon; no dedicated GPU needed |
| Network | Motherboard 5GbE; prefer wired |
| Installation media | Shared SanDisk Ultra 32GB USB drive |

Inventory based on purchased-component list reviewed November 30; confirm actual items during assembly. Original allocated server hardware cost: $1,231.42 before tax. Future memory upgrade: separate matched kit; return shared kit to Zammy's machine. UPS and independent backup storage are priorities before relying on the server for production.

## Commissioning and deployment plan

1. Assemble, first boot to UEFI, validate CPU/RAM/SSD/thermals. Install the single DIMM in A2 and the current NVMe in M2_1; leave EXPO off initially. Test hardware stability before enabling optional performance settings.
2. Install Ubuntu Server 26.04 LTS (26.04.1 available on 2026-12-25); enable system updates, secure SSH, wired networking, and private remote access through Tailscale. Validate cold boot without interactive login and access from iPhone over cellular. Use key-based authentication, least privilege, and avoid exposing management ports.
3. **Recommendation:** Self-host Coolify, previously discussed as a private Heroku-like orchestrator. GitHub-hosted Actions should test, build, scan and publish immutable commit-tagged container images to GHCR, then trigger deployments only after passing CI. Map develop to staging when applicable and main to production; confirm each repository's branching policy. Keep Coolify management private; determine a least-privilege secure trigger path from CI. Avoid overlapping raw push hooks and Actions-triggered deployments. No Kubernetes initially.
4. Inventory existing deployed MacBook applications, domains/TLS, runtime versions, workers/schedulers, secrets, persistent storage, databases, external services and dependencies. Do not record credentials here. Use environment-separated configuration and resource limits.
5. Pilot one low-risk app: rehearse backup/restore, data integrity, build and deploy, health check, logs, restart recovery and rollback. Keep production MacBook untouched until validated. Migrate remaining apps individually with a documented cutover and rollback plan. Preserve URLs and monitor after switching traffic. Database migrations must remain reversible or backward compatible.
6. Establish off-host backups with restore tests, monitoring, alerts, power-loss recovery and independent administration. Evaluate Codex CLI, persistent tmux sessions, Chloe Gateway and One Chloe integration separately; cloud-agent access must be explicitly authenticated and scoped.

## Build progress

- 2026-12-25: hardware inventory and production migration goal recorded. Physical assembly beginning; no components yet confirmed installed.
- Step 1 in progress: unplug RM850x, connect original 24-pin ATX, two CPU EPS 4+4-pin and SATA power for fan hub, mount PSU fan downward toward bottom filter, secure with four screws; route CPU cables behind tray. No AC power until wiring and cooling are checked.
- Next: prepare motherboard on its cardboard box (CPU, RAM, M.2 SSD, cooler mounting hardware); install board and cooler per manuals, then connect front panel, fans, ATX/EPS power; inspect before first boot.

## References

- [Lian Li LANCOOL 216](https://lian-li.com/product/lancool-216/) (manual download)
- [MSI motherboard manual](https://download.msi.com/archive/mnu_exe/mb/MAGX870ETOMAHAWKWIFI_English.pdf)
- [Corsair RMx 2024 cable compatibility](https://www.corsair.com/uk/en/explorer/diy-builder/power-supply-units/rmx-atx-31-psus-cable-compatibility/)
- [Ubuntu Server downloads](https://ubuntu.com/download/server)
- [Coolify GitHub Actions integration](https://coolify.io/docs/applications/sources/github/actions)

## Open decisions

Confirm exact application inventory, branch/environment conventions, private deployment trigger, public ingress, database/backup strategy, and migration order after hardware passes acceptance testing. No production services, repository workflows or DNS modified by this document.
