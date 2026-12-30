---
title: FrikServer build and application migration
status: active
owners: [Allen Taylor]
last_reviewed: 2026-12-30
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

**2026-12-30 — infrastructure phase 1:** Verified Ryzen 9 9900X (24 threads), 29 GiB usable RAM, ~874 GiB available disk, wired LAN DHCP and only SSH among relevant listeners; no existing Docker or Tailscale packages. Root authentication required in Allen's own terminal; no admin password retained or unrestricted sudo access granted. Staged `~/Downloads/frikserver-infra-bootstrap.sh` using official Docker and Tailscale signed apt repositories for Ubuntu 26.04, installs Docker Engine/Compose/Buildx, Tailscale, jq, rsync, tmux and unzip. Script checks host/release, does not overwrite differing repo config or remove conflicting packages, does not run containers, expose public ports, enroll VPN, or alter firewall rules. Allen ran bootstrap successfully; Docker Engine 29.10.2, Compose 5.8.1 and Tailscale 1.106.6 verified active/enabled along with containerd. Docker `hello-world` pulled and ran successfully, container removed. Allen authorized the Tailscale device, backend Running and online with private address, no exit node or advertised routes. No public application listeners. Off-LAN access from another authorized device not yet verified. Coolify official installer downloaded and verified; `~/Downloads/frikserver-coolify-private.sh` staged, with validated Compose override binding only 127.0.0.1:8000/6001/6002, Docker pool 172.30.0.0/16, explicit auto-update disable, key-only root policy prerequisite, and service-key subnet restriction after install. Initial guard false negative fixed in `~/Downloads/frikserver-coolify-private-v2.sh`, after Allen verified `permitrootlogin prohibit-password` and `passwordauthentication no`. Allen authorized and ran v2; Coolify v4.7.13 healthy and generated SSH service key restricted to actual Docker subnet. Verified localhost `/api/health` OK, ports 8000/6001/6002 bound only to 127.0.0.1, LAN connections to those ports fail. Installer also started application proxy listening on wildcard ports 80/443; default HTTP response is 503 (no routes). No router port-forwarding or production DNS changed; internet exposure not independently verified. Stop unused proxy until public ingress is designed and verified; actual listeners also include wildcard port 8080. Allen explicitly approved stopping unused application proxy at 18:59 UTC; Coolify UI confirmed Start Proxy available (stopped); verified wildcard TCP 80/443/8080 and UDP 443 listeners absent, dashboard and private nginx still HTTP-healthy. No domain routes configured. Re-enable proxy only with reviewed public ingress and firewall plan. Separate Coolify admin registration confirmed; Chrome 159 default and browser automation extension connected; Coolify onboarding completed and localhost server validated Ready, including scoped SSH key. First disposable Coolify test deployed via Docker Compose: `frikserver-smoke-nonproduction`, official `nginx:alpine`, 128 MiB/0.25 CPU, healthcheck, no domains or secrets, localhost-only `127.0.0.1:18080:80`. Dashboard shows Running (healthy); local HTTP returned Welcome to nginx; LAN/Tailscale port checks failed as intended. Configured Coolify instance database backup daily at midnight UTC, backup-before-update enabled, and manual first execution verified Success. Staged `~/Downloads/frikserver-coolify-backup.sh` to bundle captured instance dump, `.env`, scoped SSH recovery material, Compose override, and Docker daemon configuration into a passphrase-encrypted, integrity-checked archive without printing secret material. Allen ran the script with sudo and entered a private recovery passphrase at 19:27 UTC; script confirmed decryption and archive integrity. At 19:28 UTC, Anna copied only the encrypted 79,461-byte archive `coolify-recovery-20261230T192737Z.tar.gz.gpg` through existing verified key-only LAN SSH to `~/FrikServerBackups/` on Allen's personal Mac, directory mode 0700 and file mode 0600. SHA-256 matched both copies and Allen's script output (`d30c75ec61ba77695279c339499a36f9db054f0a94cf4a31b08ba1b534c6ea01`). Passphrase never accessed; keep in Allen's own password manager. Database restore rehearsal and automated off-host backup rotation remain pending. Staged `~/Downloads/frikserver-coolify-restore-check.sh` (SHA-256 `852d1997e5964b9ea492c270de5975d0ea037b2246b1ce767d39e6ccce21f426`): exact captured custom-format dump, existing PostgreSQL image ID, root-only invocation, `--network none`, no ports, isolated temporary PostgreSQL data in tmpfs, no source database access except verifying container identity, restore into disposable DB with error output suppressed, count schema tables and verify users/projects/servers exist, remove only disposable test and recheck live Coolify health. Awaiting Allen's local sudo run. This is instance recovery, not application or database volume backups. Never put credentials in Git. No production cutover. Keep existing production on MacBook.

Codex CLI 0.180.0 installed using official OpenAI installer as unprivileged user, available in login shell and authenticated using ChatGPT. Created disposable `~/src/frikserver-smoke` directory with empty Git repo and README; actual ephemeral read-only Codex CLI smoke test returned hostname `frikserver`, working directory in smoke project, user `allen`, Git 2.53.0. No real repository touched. This proves Anna can invoke Codex on FrikServer; Mac desktop remote SSH project, off-LAN/iPhone, persistent unattended routing, writes approval boundaries and production remain separate tests.


**2026-12-30 — base build complete:** Allen assembled, powered on, reassembled the case and booted Ubuntu Server 26.04.1 LTS, then installed the full Ubuntu desktop (GNOME) for browser automation, remote administration and media creation. Initial no-power triage identified the missing PSU-side 10-pin half of the original 24-pin ATX harness and an unseated F_PANEL connection; both corrected. Idle CPU temperature reported ~44–46°C. LVM root volume expanded; live read-only SSH check confirms 936G root filesystem, 880G available, 29GiB OS-visible RAM (original parts allocation was 16GB; physical DIMM configuration not independently verified), wired network up, SSH/Avahi/GDM active. Ubuntu Pro reports ESM Apps, ESM Infra and Livepatch enabled; no pending apt updates at check. Chrome stable installed. Passwordless SSH confirmed; LAN mDNS `frikserver.local` resolves despite DHCP lease change. Do not store IPs, MAC addresses, SSH keys or credentials in this context repository.

**Resume here:** Media tools installed and verified via SSH: FFmpeg 8.0.1, GIMP 3.2.2, Inkscape 1.4.3, Audacity 3.7.7, OBS Studio 32.1.0, Kdenlive 25.12.3. Root filesystem 878 GiB available. Native ChatGPT/Codex Linux desktop is available in public preview for Ubuntu 26.04; official amd64 package 26.1218.102019 installed and verified via dpkg, `/usr/bin/chatgpt`, GNOME launcher and APT update-source file. Allen signed into the native desktop app and explicitly connected FrikServer to Anna on Dec. 30, 18:35 UTC. Direct environment attachment verified with read-only local commands: hostname `frikserver`, user `allen`, cwd `/home/allen`, x86_64, Ubuntu 26.04.1, ChatGPT executable, Git 2.53.0, root free space ~874 GiB, no SSH relay. This proves direct Anna shell execution from connected desktop, not unrestricted write permissions, a standalone remote Codex project, iPhone steering, or autonomous cross-assistant routing. Test those separately. Muse Linux desktop installer not yet verified; web app is fallback. Coolify private dashboard, admin account, private nginx smoke deployment, nightly instance backup and verified encrypted off-host recovery snapshot are now complete. Next: connect personal Mac/iPhone through Tailscale and validate private management access, then rehearse CI/GHCR deployment and isolated restore. Confirm DHCP reservation on actual router and cold boot/headless operation before production migration. No production migration yet.


- 2026-12-25: hardware inventory and production migration goal recorded. Physical assembly beginning; no components yet confirmed installed.
- Original step 1 instructions (completed): unplug RM850x, connect original 24-pin ATX, two CPU EPS 4+4-pin and SATA power for fan hub, mount PSU fan downward toward bottom filter, secure with four screws; route CPU cables behind tray. No AC power until wiring and cooling are checked.
- Original next step (completed): prepare motherboard on its cardboard box (CPU, RAM, M.2 SSD, cooler mounting hardware); install board and cooler per manuals, then connect front panel, fans, ATX/EPS power; inspect before first boot.

## 2026-12-30 — private remote access and CI pilot

- Personal Mac key-only SSH verified (strict known-host identity) and temporary localhost-only SSH forwarding tested: Coolify health and nginx smoke both HTTP 200; tunnel closed after test. Mac did not have Tailscale installed. Downloaded official Tailscale 1.106.7 macOS installer to personal Mac Downloads; vendor SHA-256 matched and Apple notarization/Developer ID Tailscale Inc. verified. Allen to install and join existing tailnet personally; no network settings changed on Mac, no new account or permissions created. iPhone/off-LAN private access not yet verified.
- Created dedicated **private** [frikserver-smoke](https://github.com/aktfrikshun/frikserver-smoke) GitHub repository (nonproduction-only), local checkout on personal Mac at `~/src/frikserver-smoke-ci`. First commit `f957cea9ee452ee951f9574557f36950ae982d6c` contains pinned official nginx Alpine base, commit-identifying HTTP health endpoint, Actions workflow on `main` and `develop`, GitHub-hosted ubuntu-24.04 runner, immutable checkout action, narrow repository GITHUB_TOKEN rights (contents read/packages write), build plus local HTTP test before pushing GHCR full commit tag. No deploy credentials, SSH private keys, public access, custom runners or application changes. [First push workflow](https://github.com/aktfrikshun/frikserver-smoke/actions/runs/52824050952) remains queued as of 19:34 UTC. Private GHCR pull credentials and a scoped private trigger from passing CI to Coolify are next design/approval points; do not expose the dashboard or attach unrestricted runner access.
- First read-only personal Mac launchd inventory (labels and status only; config secrets not read): active SmartList production web/worker and preview web/worker, shared ingress, SmartList release/backup/preview update jobs; FrikFan web/tunnel and repair job; Creator web/tunnel and metrics job; Wayfinder web/tunnel; Chloe Live process; One Chloe service; Fathom auth/origins/parcels. Confirm ownership and suitability of Fathom and any connected work/client services before including them; no migration of employer or client data without explicit authority. Creator fan-comments plist present but no active launchd job observed. Rails repositories have differing Ruby versions (SmartList/FrikFan/Wayfinder 3.4.13; Chloe Live 3.4.1), Creator Python dependencies. Existing FrikFan and Wayfinder Dockerfiles and CI workflows; Chloe Live README identifies a loopback-only prototype, likely a low-risk first real-app staging candidate after the disposable CI pilot. SmartList and Wayfinder contain private user/family records; FrikFan has Stripe integration. Creator and archive share a Postgres 16 infrastructure dependency per docs. Do not copy real data or use live third-party credentials in pilot staging. Mac listener inventory confirms all observed app endpoints bind loopback, shared ingress is Caddy, SmartList has both preview and production workers. Inspect build details, environment keys (names only), database and storage backup needs, tunnel routes and dependencies for each before choosing migration order. SmartList production currently remains on Mac. No processes restarted or configuration changed.

### Recommended private CI-to-deployment design (not installed)

Prefer an outbound-only, pull-based deployment reconciler on FrikServer, rather than exposing Coolify or SSH to cloud runners. GitHub Actions tests and builds a commit-tagged image; only passing runs may publish a branch-specific deployment-candidate pointer. The reconciler will resolve that pointer to its content digest, verify the expected image and branch/commit provenance, and configure Coolify to deploy that exact immutable image digest/tag. Never deploy an unverified mutable `latest` tag. Use distinct staging/main pointers, serialization and newer-commit checks, health gating and explicit rollback to prior digest. Reconciler runs as a dedicated minimally privileged local account with no Docker socket or unrestricted sudo; narrowly scoped, expiring Coolify read/write/deploy token for the exact pilot resource only where supported, secrets stored locally with restrictive permissions. Private registry pulls require a GHCR read:packages credential for the Coolify deployment server; prefer a dedicated registry identity restricted to necessary package access, no repo/write/delete scopes, and user personally enters credentials without sharing them in chat. For robust provenance, verify successful workflow for the intended commit, using repo-scoped read-only authentication if required. No production deployment token or user credential generated yet; Allen must authorize new security-sensitive access. Alternative: Tailscale GitHub Action workload identity federation (GitHub OIDC, ephemeral tagged CI runner, repository/branch claims and narrow tailnet policy); would require new trust/ACL design and a private API route. No public management listener, general SSH, self-hosted runner or public package assumed. References: [Coolify GitHub Actions](https://coolify.io/docs/applications/sources/github/actions), [Coolify API tokens](https://coolify.io/docs/core/security/credentials/api-tokens), [GHCR authentication](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry), [Tailscale workload identity federation](https://tailscale.com/docs/features/workload-identity-federation).

## Reusable assembly checklist and handoff

Allen requested a resumable build log on 2026-12-25: "continue build" resumes at the first unconfirmed step. Mark completed only after Allen confirms or evidence verifies completion. Record date, observed result, issues and resolution, and tips for the next builds. Use this as a starting checklist for Zammy and Maks; confirm each machine's actual hardware and adapt slot, connector, and cooling instructions from its own manuals.

| Step | Milestone | FrikServer | Zammy | Maks |
| --- | --- | --- | --- | --- |
| 1 | Prepare case, fit PSU and route EPS cables | Complete | Not verified | Hardware TBD |
| 2 | Install AM5 CPU on motherboard | Complete | Not verified | TBD |
| 3 | Install RAM in correct slot(s) | Complete | Not verified | TBD |
| 4 | Fit NVMe SSD and motherboard heatsink | Complete | Not verified | TBD |
| 5 | Prepare cooler mount, apply paste, secure cooler | Complete | Not verified | TBD |
| 6 | Check ATX standoffs and install motherboard | Complete | Not verified | TBD |
| 7 | Connect CPU/ATX power, case I/O, fan hub/fans | Complete | Not verified | TBD |
| 8 | Inspect wiring/cooling and first POST | Complete | Not verified | TBD |
| 9 | Check UEFI hardware recognition and temperatures | Complete | Not verified | TBD |
| 10 | Boot installer, verify target SSD, install OS | Complete | Not verified | TBD |
| 11 | Verify stability, thermals, storage and network | Initial checks complete; load/stability test pending | Not verified | TBD |

Physical order may change to accommodate component access; follow manufacturer instructions and document the actual sequence. FrikServer then proceeds to secure remote access and application migration. Do not assume all sibling builds share the same components or operating system.

### Findings log

- 2026-12-25, step 1: recommend plugging in necessary original modular PSU cables and routing EPS cables before motherboard installation for easier access. No actual installation result confirmed yet.

### Ubuntu installation media and first boot

- Download Ubuntu Server 26.04.1 LTS AMD64 (not Desktop or ARM64) from [Canonical](https://ubuntu.com/download/server).
- On Mac, use [balenaEtcher](https://etcher.balena.io/) to flash the ISO to the 32GB SanDisk USB. Verify the target device carefully; imaging erases the USB. Eject after flash verification.
- After successful hardware POST/UEFI checks, connect display, keyboard and Ethernet. Use MSI F11 boot menu to choose UEFI USB. Select Ubuntu Server, DHCP initially, and verify the blank Acer FA300 1TB SSD is the intended install target before confirming any disk changes.
- Hostname: `frikserver`. Create administrator account; install OpenSSH server. Reboot and remove installer USB. Verify login, network and installed hardware; set up private SSH access and updates next.
- 2026-12-25: installation instructions issued; ISO download, USB flash, physical assembly and installation are not yet confirmed.

## References

- [Lian Li LANCOOL 216](https://lian-li.com/product/lancool-216/) (manual download)
- [MSI motherboard manual](https://download.msi.com/archive/mnu_exe/mb/MAGX870ETOMAHAWKWIFI_English.pdf)
- [Corsair RMx 2024 cable compatibility](https://www.corsair.com/uk/en/explorer/diy-builder/power-supply-units/rmx-atx-31-psus-cable-compatibility/)
- [Ubuntu Server downloads](https://ubuntu.com/download/server)
- [Coolify GitHub Actions integration](https://coolify.io/docs/applications/sources/github/actions)

## Open decisions

Confirm exact application inventory, branch/environment conventions, private deployment trigger, public ingress, database/backup strategy, and migration order after hardware passes acceptance testing. No production services, repository workflows or DNS modified by this document.
