# Changelog

All notable changes to the **Stratum Sovereign Architecture** specification and central hub are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [3.1.0] - 2026-11-22

### Added
- **Universal Organization Island Topology & Central NPM Multiplexer (`ADR-0006`):** Retired separate single-org (`unique-org*`, `applications/`, `stratum-apps-gatekeeper`, `stratum_applications`, `gateway_internal`) and `standalone` scenarios in favor of one universal pattern for both single- and multi-org hosts: isolated per-org `stratum-org/tunnel/` (`cloudflared` on `stratum_tunnel`), `/28` org ingress bays (`stratum_<org>_ingress`), Central NPM (`10.201.0.10`) merged via `COMPOSE_FILE=docker-compose.yml:docker-compose.bays.yml`, and dual-homed per-org routers (`nginx-org-boundary`).
- **Deterministic Plane & `/28` Daemon Pool (`ADR-0008`):** Fixed core infrastructure subnets inside `10.201.0.0/16` (`stratum_dmz` `10.201.0.0/26` with `ip_range: 10.201.0.32/27`, `stratum_tunnel` `10.201.0.64/26`, `stratum_outbound` `10.201.0.128/26`, `stratum_database_internal` `10.201.0.192/28`, `stratum_npm_admin_local` `10.201.0.208/28`) paired with `/etc/docker/daemon.json` (`default-address-pools`: `10.200.0.0/16`, `size: 28`, `live-restore: true`).
- **Three Explicit Workload Modes (`delegated`, `isolated`, `test`):** Replaced legacy 5-scenario profiles with three clean modes across Tier 3 workloads (plus `*-worker` and web-only `docker-compose.outbound.yml`), while enforcing strictly `isolated` and `test` for `stratum-nextcloud` (`v3.1.0`) and `stratum-overleaf` (`v3.2.0`).
- **Valkey 8.1 Multi-User ACL Hardening & Suite Validators:** Upgraded Valkey ACLs to `user default off`, `user healthcheck on ><pw> -@all +ping` (strict left-to-right rule order), and per-service prefix ACLs (`~<org>_<svc>:* &<org>_<svc>:*`); added L4 `deny ${NPM_DMZ_IP};` in `database/nginx/nginx.conf.template`, 1:1 `.env.example` <-> Compose parity enforcement in `stratum-core/tests/validate_specs.py`, and pre-install host route checks + bay reconciliation in `stratum-cli v3.1.0`.

### Changed
- **Audit Report Governance & Pointer Rules:** Gitignored `AUDITORIA*.md` / `AUDIT*.md` suite-wide (consolidating `stratum-overleaf`'s controls into `CHANGELOG.md`/`SECURITY.md`), adopted full `CLAUDE.md` + short pointer `.cursorrules`, aligned hub badges/tables/diagrams/guides (`README.md`, `ARCHITECTURE.md`, `COMPATIBILITY_MATRIX.md`, `GETTING_STARTED.md`, `SECURITY.md`, `THIRD-PARTY-NOTICES.md`) with verified `v3.1.0` suite contracts (`stratum-overleaf` `v3.2.0`), and clarified Linux host kernel verification scope per `ADR-0008`.

## [3.0.0] - 2026-11-22

### Added
- **Five-Scenario Explicit Compose Profile Architecture (`ADR-0006`):**
  - `multi-org`: Multi-organization sovereign hosting with dedicated per-tenant `stratum_<org>_ingress` tunnels directly to `nginx-org-boundary` (removing shared NPM from multi-org), Valkey 8.1 cache per tenant, and central L4-proxied persistence (`<org>_<service>` dedicated DB roles).
  - `multi-org-dedicated`: Same perimeter with private `<app>_internal` (`internal: true`) networks isolating dedicated persistence and Valkey engines per critical workload.
  - `unique-org`: Single-organization profile inside `stratum-core/gateway` (`cloudflared` + `NPM` + `stratum-apps-gatekeeper` with `allow ${STRATUM_DMZ_SUBNET}; deny all;` and strict `^app-[a-z0-9-]+$` whitelist routing to `stratum_applications`).
  - `unique-org-dedicated`: Single-organization gatekeeper paired with private per-app `<app>_internal` (`internal: true`) database/Valkey confinement.
  - `standalone`: Isolated local development mode (`standalone_local` `enable_icc=false` bridge + `app_internal` `internal: true`), allowing optional `127.0.0.1` binding strictly in dev.
  - Optional `docker-compose.outbound.yml` overlay (`stratum_outbound`, `enable_icc=false`) disabled by default for justified web egress.
- **Linux Kernel `DOCKER-USER` Firewall Automation:** Added `scripts/stratum-firewall.sh` (IPv4/IPv6 chains + systemd unit), `scripts/init-core-networks.sh`, and `scripts/verify-isolation.sh` in `stratum-core`.
- **Control Plane `stratum-cli` v3.0.0:** Added `stratum org create`, `stratum org delete`, `stratum db drop`, `stratum db rotate-password`, `stratum route add --push-target`, `stratum route unique-org`, per-service `<org>_<service>` PostgreSQL/MongoDB roles, `REVOKE ALL ON DATABASE ... FROM PUBLIC`, `scram-sha-256` verification, stdin SQL/JS delivery, and comprehensive 10-point PASS/FAIL `stratum doctor`.
- **Governance & Supply Chain Documentation:** Added [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), `ADR-0005`, `ADR-0006`, `ADR-0007`, Shared Responsibility model, scenario-nuanced compliance mapping, and hub CI verification (`.github/workflows/ci.yml`).

### Changed
- **Valkey Migration (`ADR-0005`):** Replaced Redis with `valkey/valkey:8.1-alpine` (BSD-3-Clause), UID `999:1000`, `read_only: true`, and `--aclfile` disabling `CONFIG`, `MODULE`, `DEBUG`, and `SHUTDOWN` (with queue-drain operational notice before migration and strictly nominative RESP references).
- **Zero Public Ports (`ADR-0007`):** Replaced the ambiguous "Zero Host Ports" phrasing with **Zero Public Ports (`0.0.0.0` prohibited)** and documented audited exceptions (`NPM_ADMIN_BIND` in loopback/Tailscale `100.64.0.0/10` or Cloudflare Access tunnel override, and `standalone` `127.0.0.1`).
- **Matrix & Terminology Synchronization:** Updated repository count explicitly to the **10 Stratum repositories**, synchronized container UIDs/base images (`serversideup/php:8.4`, `nextcloud:31-apache`, `sharelatex/sharelatex:5.5.0`, `postgres:16-alpine`, `mongo:8.0`, `nginx:1.28-alpine`), removed inaccurate `entropy.py` thermal claims, and clarified isolation as Linux kernel network namespaces and `DOCKER-USER` firewalling.

---

## [2.0.0] - 2026-10-28

### Added
- **Central Repository `stratum-hub`:** Master integration catalog, technical reference specifications, and ADR directory for the ecosystem.
- **Four-Tier Topology & Control Plane `stratum-cli` v2.0.0.**
- **Standardized Container Hardening Baseline.**
