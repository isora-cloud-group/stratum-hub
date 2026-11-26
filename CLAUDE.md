# CLAUDE.md — Architecture Directives and Guidelines for AI Assistants (`stratum-hub`)

> **«Aislamiento por diseño, no por disciplina»** — *(“Isolation by design, not by discipline”)*

## 1. Repository Overview
`stratum-hub` serves as the central directory, compatibility matrix, architecture reference, and deployment runbook for the **Stratum Sovereign Multi-Tenant Architecture (`v3.1.0`)** operated under **Isora Cloud Group (ICG)** across all **10 Stratum repositories**.

All single-organization and multi-organization deployments converge on **one universal organizational unit (`stratum-org`)** with an isolated per-org tunnel agent (`stratum-org/tunnel/`), a `/28` per-org bay (`stratum_<org>_ingress`), and Central Nginx Proxy Manager (`stratum-core/gateway/`). Legacy constructs (`applications/`, `stratum-apps-gatekeeper`, `stratum_applications`, `gateway_internal`, `unique-org*`, `multi-org*`, `standalone`, `X-Stratum-Upstream`) are retired and must never be reintroduced.

---

## 2. Inviolable Architectural Invariants (`v3.1.0`)
Any documentation update or architectural change coordinated from `stratum-hub` must accurately reflect:

1. **Zero Public Ports (`0.0.0.0` / `::` Prohibited — `ADR-0007`):**
   - Never bind `0.0.0.0`, `::`, or public NICs. Only two documented, audited exceptions exist:
     - Central NPM admin panel (`:81`) via `NPM_ADMIN_BIND` restricted by `stratum doctor` exclusively to loopback (`127.0.0.0/8`, `::1`) or Tailscale CGNAT (`100.64.0.0/10`) across dedicated `stratum_npm_admin_local` (`enable_icc=false`, `enable_ip_masquerade=false`).
     - Tier 3 `--profile test` mode binding loopback (`127.0.0.1`) over `*_test_local` (`enable_icc=false`).
   - Always use **"Zero Public Ports"** (never the deprecated host-port blanket phrasing outside historical `CHANGELOG.md` entries).
2. **Deterministic Network Planes & `/28` Daemon Pool (`ADR-0008`):**
   - **Fixed `10.201.0.0/16` Core Subnets (configurable via `.env`):**
     - `stratum_dmz`: `10.201.0.0/26` with `ip_range: 10.201.0.32/27` (`internal: true`, `enable_ipv6: false`), separating static infrastructure IPs (`NPM_DMZ_IP=10.201.0.10`) from dynamic Docker IPAM assignments.
     - `stratum_tunnel`: `10.201.0.64/26` (`enable_icc=false`, `DOCKER-USER` chain `STRATUM-TUNNEL`: Cloudflare `7844` + DNS only).
     - `stratum_outbound`: `10.201.0.128/26` (`enable_icc=false`, `DOCKER-USER` chain `STRATUM-OUTBOUND`: `80`/`443` + optional SMTP only).
     - `stratum_database_internal`: `10.201.0.192/28` (`internal: true`, `enable_ipv6: false`).
     - `stratum_npm_admin_local`: `10.201.0.208/28` (`enable_icc=false`, `enable_ip_masquerade=false`).
   - **Daemon `/28` Pool (`10.200.0.0/16`, `size: 28` in `/etc/docker/daemon.json`):** Allocates org bays (`stratum_<org>_ingress`), org internal buses (`stratum_<org>_internal`), `<app>_internal`, and `*_test_local`.
   - Never combine `external: true` and `internal: true` on the same network declaration.
   - Describe isolation strictly as **Linux kernel network namespaces and netfilter `DOCKER-USER` firewall chains** (never "physical").
3. **Central NPM Multiplexer, Bay Override & L4 Persistence (`ADR-0006` / `ADR-0002`):**
   - Gateway merges per-org bays via `COMPOSE_FILE=docker-compose.yml:docker-compose.bays.yml` (never `include:`, which cannot extend an already-defined service's networks).
   - `database/nginx/nginx.conf.template` enforces `deny ${NPM_DMZ_IP};` inside `stream {}`.
   - Databases grant scoped `<org>_<service>` roles with `REVOKE ALL ON DATABASE ... FROM PUBLIC` (`postgres:16-alpine` `scram-sha-256`, `mongo:8.0` `rs0`).
4. **Three Explicit Workload Modes & Valkey 8.1 Prefix ACLs (`ADR-0005`):**
   - Standard workloads declare `delegated`, `isolated`, and `test` (plus `*-worker` where applicable and `docker-compose.outbound.yml`). **`stratum-nextcloud` (`v3.1.0`) and `stratum-overleaf` (`v3.2.0`) support ONLY `isolated` and `test`.**
   - Cache tier runs `valkey/valkey:8.1-alpine` (BSD-3-Clause), UID `999:1000`, `read_only: true`, `--maxmemory-policy allkeys-lru`, `--aclfile` with `user default off`, `user healthcheck on ><pw> -@all +ping` (strict left-to-right rule order), and prefix-scoped ACLs (`~<org>_<svc>:* &<org>_<svc>:*`) where supported.
5. **Strict Parity, CI Checks & Honest Verification:**
   - `stratum-core/tests/validate_specs.py` enforces 1:1 `.env.example` <-> Compose variable parity across all 10 repositories.
   - `AUDITORIA*.md` and `AUDIT*.md` are gitignored across all repositories (`stratum-hub/.github/workflows/ci.yml` verifies relative Markdown links and rejects legacy host-port phrasing).
   - Linux host checks (`DOCKER-USER`, `enable_icc`, `enable_ip_masquerade`, `:81` binding alongside internal networks, `daemon.json` `/28` pool, and pre-install host route checks) must be validated on the target Linux host.

---

## 3. Canonical Organizational Links
- Central Directory: `https://github.com/isora-cloud-group/stratum-hub`
- Control Plane: `https://github.com/isora-cloud-group/stratum-cli`
- Base Platform: `https://github.com/isora-cloud-group/stratum-core`
- Tenant Island: `https://github.com/isora-cloud-group/stratum-org`
- Python Workload: `https://github.com/isora-cloud-group/stratum-python`
- Node.js Workload: `https://github.com/isora-cloud-group/stratum-node`
- Java/Spring Workload: `https://github.com/isora-cloud-group/stratum-spring`
- PHP/Laravel Workload: `https://github.com/isora-cloud-group/stratum-laravel`
- LaTeX/Overleaf Workload: `https://github.com/isora-cloud-group/overleaf-stratum`
- Cloud/Nextcloud Workload: `https://github.com/isora-cloud-group/stratum-nextcloud`

---

## 4. Attribution & Licensing
- **Architect, Designer & Project Owner:** Sandra Gabriela Puerto Torres (SGPT) *(architect and designer; not the code creator)*
- **Umbrella Organization:** Isora Cloud Group (ICG) *(non-commercial umbrella organization centralizing project repositories)* — `https://isora.com.co` · `https://stratum.isora.com.co`
- **Code Generation & AI Engineering:** Google Antigravity AI · DeepSeek *(initial v1 code generation)*
- **License:** Apache License, Version 2.0 (Apache-2.0) — see `THIRD-PARTY-NOTICES.md` for upstream licenses (`AGPL-3.0`, `SSPL v1`, `BSD-3-Clause`).
