<div align="center">

# Stratum
## Sovereign Infrastructure Architecture
### Master component directory · Universal organizational islands & 3-mode workload suite (`v3.1.0`)

[![Umbrella Organization](https://img.shields.io/badge/Umbrella%20Org-Isora%20Cloud%20Group-0ea5e9?style=for-the-badge)](https://isora.com.co)
[![Architect & Designer](https://img.shields.io/badge/Architect%20%26%20Designer-Sandra%20Gabriela%20Puerto%20Torres%20(SGPT)-f59e0b?style=for-the-badge&logo=shield&logoColor=white)](https://www.linkedin.com/in/sandra-puerto/)
[![GitHub](https://img.shields.io/badge/GitHub-@sandra--puerto-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sandra-puerto)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sandra%20Gabriela%20Puerto%20Torres-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sandra-puerto/)
[![Implementation](https://img.shields.io/badge/Implementation-Google%20Antigravity%20AI-6366f1?style=for-the-badge)](#9-architecture-governance-and-license)
[![v1 Synthesis](https://img.shields.io/badge/v1%20Synthesis-DeepSeek-0ea5e9?style=for-the-badge)](#9-architecture-governance-and-license)
[![Version](https://img.shields.io/badge/Architecture-Stratum%20v3.1.0-4f46e5?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/isora-cloud-group/stratum-core)
[![Security](https://img.shields.io/badge/Security-Zero%20Public%20Ports%20%7C%20DOCKER--USER-10b981?style=for-the-badge)](SECURITY.md)
[![Compliance](https://img.shields.io/badge/Alignment-ISO%2027001%20%7C%20SOC%202%20%7C%20GDPR%20(Non--Certified)-64748b?style=for-the-badge)](#6-threat-model-shared-responsibility-and-compliance)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=for-the-badge)](LICENSE)

*«Aislamiento por diseño, no por disciplina»*

---

[**1. Executive summary**](#1-executive-summary) ·
[**2. Universal org & 3 workload modes**](#2-universal-org-topology-and-three-workload-modes) ·
[**3. Topology**](#3-topological-architecture) ·
[**4. Repositories**](#4-repository-directory-10-official-repositories) ·
[**5. ADR**](#5-architectural-decisions-adr) ·
[**6. Shared responsibility & compliance**](#6-threat-model-shared-responsibility-and-compliance) ·
[**7. Quick navigation**](#7-module-hierarchy-and-guides) ·
[**8. Community release**](#8-community-release-and-umbrella-organization) ·
[**9. Governance**](#9-architecture-governance-and-license)

---
</div>

## 1. Executive summary

**Stratum (`v3.1.0`)** is a sovereign reference architecture and a 10-repository container engineering suite for operating either **a single organization** or **multiple independent organizations** on Linux Docker hosts using one consistent architectural pattern. It combines **Linux kernel network namespaces**, **netfilter `DOCKER-USER` firewall confinement**, **blind L4 database mediation**, **Valkey 8.1 ACL prefix-scoped caching**, and an **autonomous control plane** (`stratum-cli`).

> **Scope clarification (Reference Architecture & Non-Certification):** Network segmentation in Stratum is enforced via **Linux kernel network namespaces (`internal: true`, `enable_icc: "false"`) and `DOCKER-USER` netfilter chains**, not physical hardware isolation. References to security standards represent architectural alignment only and do not constitute a guarantee of security outcome (*obligación de medio, no de resultado*), formal certification, or legal advice.

### Core architectural principles

1. **Zero Public Ports (`0.0.0.0` and `::` Prohibited — `ADR-0007`):** No container binds `0.0.0.0`, `::`, or public host NICs. Inbound edge traffic enters through authenticated outbound Cloudflare Zero Trust tunnels (`stratum-org/tunnel/` on `stratum_tunnel`). Only two documented, audited exceptions exist:
   - **Central NPM Admin Panel (`:81`):** Configured via `NPM_ADMIN_BIND` restricted by `stratum doctor` exclusively to loopback (`127.0.0.0/8`, `::1`) or Tailscale CGNAT (`100.64.0.0/10`) across dedicated non-masqueraded `stratum_npm_admin_local` (`10.201.0.208/28`). Note that NPM runs cleanly under Linux `enable_ip_masquerade=false` + `internal: true` bridges; verify `:81` connectivity and MFA on the target Linux host.
   - **Local Development / CI (`--profile test`):** Loopback `127.0.0.1:${APP_LOCAL_PORT}` binding over an isolated `*_test_local` bridge (`enable_icc=false`) alongside `<app>_internal` (`internal: true`).
2. **One Universal Topology (`stratum-org` + Per-Org Tunnel Bays — `ADR-0006`):** Single-organization deployments instantiate one `stratum-org` island rather than maintaining a separate core perimeter stack. Each org operates its own decoupled `stratum-org/tunnel/` agent (`cloudflared` on `stratum_tunnel`), a `/28` ingress bay (`stratum_<org>_ingress`), and dual-homed `nginx-org-boundary` connected to Central Nginx Proxy Manager (`NPM_DMZ_IP=10.201.0.10`) over `stratum_dmz`.
3. **Sovereign Valkey 8.1 Multi-User ACLs (`ADR-0005`):** Cache and messaging run on `valkey/valkey:8.1-alpine` (BSD-3-Clause), UID `999:1000`, `read_only: true`, `--maxmemory-policy allkeys-lru`, `user default off`, dedicated `user healthcheck on >... -@all +ping` (strict left-to-right rule order), and per-workload ACL users with prefix isolation (`~<org>_<svc>:* &<org>_<svc>:*`). Queue-drain notices apply before migrating from legacy Redis.
4. **Defense-in-Depth Persistence (`ADR-0002`):** PostgreSQL 16 (`scram-sha-256`) and MongoDB 8.0 (`rs0`) reside in `stratum_database_internal` (`10.201.0.192/28`, `internal: true`), behind `stratum-database-nginx` which enforces `deny ${NPM_DMZ_IP};` inside `stream {}`.

> **Authorship & licensing.** Stratum was architected and designed by **Sandra Gabriela Puerto Torres (SGPT)** (not the code creator), is centralized under the open-source umbrella organization **Isora Cloud Group (ICG)** and released freely to the community, and its source code was generated by **Google Antigravity AI** and **DeepSeek** (initial v1). This work is **not registered and is not intended to be registered with the DNDA** (National Directorate of Copyright of Colombia); it is governed solely by its current open-source license (**Apache-2.0**).

---

## 2. Universal org topology and three workload modes

Every Tier 3 service declares an explicit `profiles:` list (`tests/validate_specs.py` rejects unprofiled services, retired profiles, and 1:1 `.env.example` variable drift). Both single-org and multi-org hosts use `stratum-org` + `stratum-core`, while applications select one of three mutually exclusive workload modes:

| Mode (`--profile`) | Target Use Case | Ingress & Cache / DB Routing | Host Ports | Outbound Egress (`docker-compose.outbound.yml`) |
|---|---|---|---|---|
| **`delegated`** *(optional `delegated-worker`)* | Standard stateless web/API services sharing an org bus (`laravel`, `python`, `node`, `spring`) | `nginx-org-boundary` → `stratum_<org>_internal` → app; DB via org L4 forwarder (`5432`/`27017` → `stratum-database-core`); cache on org Valkey with prefix ACL | None | Opt-in web container only (`stratum_outbound`, `DOCKER-USER` restricted) |
| **`isolated`** *(optional `isolated-worker`)* | Stateful suites or sensitive tenants (`nextcloud`, `overleaf`, or isolated DB/Valkey per app) | Only web container bridges `stratum_<org>_internal` + private `<app>_internal` (`internal: true`); workers, Postgres/Mongo & Valkey live inside `<app>_internal` | None | Opt-in web container only (`stratum_outbound`) |
| **`test`** *(optional `test-worker`)* | Offline local development & CI engine smoke testing without `stratum-core` or `stratum-org` | Web container binds loopback `127.0.0.1` via `*_test_local` (`enable_icc=false`) while dedicated engines run inside `<app>_internal` (`internal: true`) | `127.0.0.1:${APP_LOCAL_PORT}` | Disabled |

> **Workload exception:** `stratum-nextcloud` (`v3.1.0`) and `stratum-overleaf` (`v3.2.0`) omit `delegated` and enforce strictly **`isolated`** and **`test`** modes.

---

## 3. Topological architecture

```mermaid
flowchart TD
    CF_EDGE["Cloudflare Edge<br/>(7844 TCP/UDP Outbound Only)"]
    ADM["Operator<br/>(127.0.0.1 / Tailscale 100.64.0.0/10)"]

    subgraph CoreInfra ["Tier 1: stratum-core (10.201.0.0/16 Plane + DOCKER-USER Kernel Firewall)"]
        TUN_NET["stratum_tunnel (10.201.0.64/26)<br/>enable_icc=false | 7844 + DNS only"]
        DMZ_NET["stratum_dmz (10.201.0.0/26)<br/>internal: true | ip_range: .32/27"]
        NPM["stratum-gateway-npm (NPM_DMZ_IP=10.201.0.10)<br/>COMPOSE_FILE: docker-compose.yml:bays.yml"]
        ADM_NET["stratum_npm_admin_local (10.201.0.208/28)<br/>enable_icc=false | no-masquerade"]
        DB_L4["stratum-database-nginx<br/>L4 stream | deny 10.201.0.10"]
        DB_INT["stratum_database_internal (10.201.0.192/28)<br/>internal: true | PostgreSQL 16 + MongoDB 8.0"]
    end

    subgraph OrgIsland ["Tier 2: stratum-org (1 or N Organizations — /28 Daemon Pool 10.200.0.0/16)"]
        CF_ORG["stratum-org/tunnel/: cloudflared (UID 65532)"]
        BAY_NET["stratum_&lt;org&gt;_ingress (/28 internal: true)<br/>Bay: cloudflared + Central NPM only"]
        RTR["nginx-org-boundary<br/>HTTP allow 10.201.0.10 | L4 :5432/:27017"]
        ORG_NET["stratum_&lt;org&gt;_internal (/28 internal: true)"]
        VK_ORG["Valkey 8.1 (UID 999, ACL prefix ~&lt;org&gt;_&lt;svc&gt;:)"]
    end

    subgraph Tier3 ["Tier 3: Workloads"]
        APP_DEL["delegated App / Worker"]
        APP_ISO["isolated Web Only (Dual-Homed)"]
        PRIV_NET["&lt;app&gt;_internal (/28 internal: true)<br/>Dedicated PG 16 / Mongo 8 + Valkey 8.1"]
        OUT_NET["stratum_outbound (10.201.0.128/26)<br/>Optional Web-Only Egress"]
    end

    CF_EDGE <-->|"7844"| TUN_NET <--> CF_ORG --> BAY_NET --> NPM
    ADM -.->|"SSH / Tailscale :81"| ADM_NET --- NPM
    NPM -->|"L7 HTTP/WS"| DMZ_NET --> RTR --> ORG_NET
    ORG_NET --> VK_ORG
    ORG_NET --> APP_DEL
    ORG_NET --> APP_ISO --> PRIV_NET
    RTR -.->|"L4 :5432/:27017"| DMZ_NET --> DB_L4 --> DB_INT
    APP_DEL -.->|"--with-outbound"| OUT_NET
    APP_ISO -.->|"--with-outbound"| OUT_NET
```

---

## 4. Repository directory (10 official repositories)

| Repository | Layer | Supported Profiles / Components | Description | Version |
| :--- | :--- | :--- | :--- | :---: |
| [`stratum-hub`](https://github.com/isora-cloud-group/stratum-hub) | Central directory | N/A (Docs) | Master architectural catalog, topology diagrams, matrix, and operational runbooks. | v3.1.0 |
| [`stratum-core`](https://github.com/isora-cloud-group/stratum-core) | Tier 1 · Core | `scripts/`, `dmz/`, `database/`, `gateway/` (`docker-compose.bays.yml`) | Kernel `DOCKER-USER` firewall, deterministic `10.201.0.0/16` plane, blind DMZ, L4 DB proxy (`deny NPM_DMZ_IP`), Central NPM, ADRs `0001`–`0008`, and `validate_specs.py`. | v3.1.0 |
| [`stratum-cli`](https://github.com/isora-cloud-group/stratum-cli) | Control plane | Python 3.10+ stdlib CLI | Manages org creation + bay registration (`org create/delete`), DB & Valkey prefix ACL provisioning (`db create/drop/rotate-password`), routes, subnet telemetry (`status`), and host/live checks (`doctor`). | v3.1.0 |
| [`stratum-org`](https://github.com/isora-cloud-group/stratum-org) | Tier 2 · Org island | Core org (`router` + `valkey`) + `./tunnel/` bay agent | Universal single/multi-org boundary unit (`stratum_<org>_ingress` bay + `stratum_<org>_internal` `/28`), dual-homed Nginx router, and Valkey 8.1 multi-user ACLs. | v3.1.0 |
| [`stratum-laravel`](https://github.com/isora-cloud-group/stratum-laravel) | Tier 3 · Workload | `delegated`, `isolated`, `test`, `*-worker`, `outbound` | PHP 8.4 / Laravel (`serversideup/php:8.4-fpm-nginx-alpine`), pre-rendered PHP/Nginx hardening, Redis `OPT_PREFIX` + Valkey ACL user auth, runtime `disable_functions` check. | v3.1.0 |
| [`stratum-python`](https://github.com/isora-cloud-group/stratum-python) | Tier 3 · Workload | `delegated`, `isolated`, `test`, `*-worker`, `outbound` | Python 3.12 (`python:3.12-slim`) FastAPI/Celery with `global_keyprefix` ACLs, disabled remote control/gossip, `read_only: true`, UID `1000`. | v3.1.0 |
| [`stratum-node`](https://github.com/isora-cloud-group/stratum-node) | Tier 3 · Workload | `delegated`, `isolated`, `test`, `outbound` | Node.js 22 LTS (`node:22-alpine`) under `tini`, non-root `node` (`1000`), `read_only: true`, zero-dep RESP2 Valkey ACL probing. | v3.1.0 |
| [`stratum-spring`](https://github.com/isora-cloud-group/stratum-spring) | Tier 3 · Workload | `delegated`, `isolated`, `test`, `outbound` | Java 21 LTS / Spring Boot 3.3 (`eclipse-temurin:21-jre-alpine`), Valkey ACL `username` + key-prefix binding, `read_only: true`, UID `1000`. | v3.1.0 |
| [`stratum-nextcloud`](https://github.com/isora-cloud-group/stratum-nextcloud) | Tier 3 · Workload | **`isolated`**, **`test`**, `outbound` *(no `delegated`)* | Nextcloud 31 (`nextcloud:31-apache`), offline SHA256-verified apps (`previewgenerator`, `notify_push`), internal `/push` proxy, `REDIS_HOST_USER` + `REDIS_URL` Valkey ACL. | v3.1.0 |
| [`stratum-overleaf`](https://github.com/isora-cloud-group/overleaf-stratum) | Tier 3 · Workload | **`isolated`**, **`test`**, `outbound` *(no `delegated`)* | Overleaf CE (`sharelatex/sharelatex:5.5.0`) + TeX Live `scheme-full`, `ENABLE_SHELL_ESCAPE=false`, private Mongo `rs0` (`--keyFile`) + Valkey 8.1 ACL. | v3.2.0 |

---

## 5. Architectural decisions (ADR)

Canonical Architecture Decision Records live in [`stratum-core/docs/adr/`](https://github.com/isora-cloud-group/stratum-core/tree/main/docs/adr):

- **[ADR-0001 · Topological island isolation](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0001-topological-island-isolation.md)**
- **[ADR-0002 · Layer 4 TCP stream proxy](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0002-layer4-tcp-stream-proxy.md)**
- **[ADR-0003 · Sovereign in-memory cache per tenant](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0003-sovereign-local-redis-bus.md)** *(status header updated -> see ADR-0005/0006)*
- **[ADR-0004 · Authenticated edge tunnels](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0004-authenticated-tunnel-ingress.md)** *(status header updated -> see ADR-0006/0007)*
- **[ADR-0005 · Migration to Valkey 8.1 with ACL hardening](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0005-valkey-in-memory-cache-acl.md)**
- **[ADR-0006 · Universal `stratum-org`, per-org tunnel bays & Central NPM](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0006-org-bays-and-central-npm.md)**
- **[ADR-0007 · Zero Public Ports policy (`0.0.0.0` prohibited)](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0007-zero-public-ports-and-admin-bind-exceptions.md)**
- **[ADR-0008 · Deterministic fixed subnets (`10.201.0.0/16`) & `/28` tenant pool (`10.200.0.0/16`)](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0008-deterministic-addressing-and-subnet-pool.md)**

---

## 6. Threat model, shared responsibility, and compliance

### Shared responsibility & explicitly documented residual risks

* **Stratum Infrastructure Controls:** Enforces Linux kernel namespace segmentation (`internal: true`), `DOCKER-USER` egress filtering (`stratum_tunnel` `7844` + DNS; `stratum_outbound` `80/443`), bay separation (`stratum_<org>_ingress`), L4 database `deny ${NPM_DMZ_IP};` inside `database/nginx/nginx.conf.template`, `allow ${NPM_DMZ_IP}; deny all;` on org routers, per-service `<org>_<service>` DB credentials (`scram-sha-256`, `REVOKE CREATE/PUBLIC`), Valkey ACLs (`default off`, `healthcheck -@all +ping`, key prefixes), and baseline container hardening.
* **Explicit Residual Risks & Operator Responsibilities:**
  1. **Central NPM L7 Blast Radius (`ADR-0006`):** Compromising `stratum-gateway-npm` or its `:81` admin UI exposes L7 HTTP traffic across connected org bays (while L4 DB ports remain blocked by `deny ${NPM_DMZ_IP};`). Restrict `:81` via SSH/Tailscale, enforce strong passwords/MFA, and audit access.
  2. **IP-Based Router Trust:** Org routers authenticate NPM at the IP layer (`${NPM_DMZ_IP}`) inside `stratum_dmz`; internal DMZ mTLS is a planned future enhancement.
  3. **Shared Intra-Org Bridge (`--profile delegated`):** Workloads running `delegated` within the *same* org share `stratum_<org>_internal`; isolate higher-risk apps with `--profile isolated`.
  4. **Target Linux Host Kernel Verification:** `DOCKER-USER` netfilter chains, `enable_icc=false`, `enable_ip_masquerade=false`, NPM `:81` alongside internal networks, and `/etc/docker/daemon.json` `/28` pool behavior **must** be verified on the production Linux host before go-live (never solely on Docker Desktop).

### Regulatory alignment (non-certified architectural reference)

> **Non-Certification Notice:** The summary below describes technical control alignment and does **not** certify ISO/IEC 27001, SOC 2, or GDPR compliance. Review upstream licenses (`mongo:8.0` SSPL v1, Nextcloud/Overleaf AGPL-3.0) in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) with legal counsel.

| Standard | Control Domain | Architectural Implementation in Stratum (`v3.1.0`) | Scope Condition |
| :--- | :--- | :--- | :--- |
| **ISO/IEC 27001:2022** | A.8.12 / A.8.20 · Network & Leakage Control | Per-org tunnel/internal `/28` namespaces (`internal: true`), `DOCKER-USER` egress restrictions, L4 `deny ${NPM_DMZ_IP}`, Zero Public Ports. | Depends on target Linux host firewall activation (`stratum-firewall.sh`) and router IP trust assumptions. |
| **ISO/IEC 27001:2022** | A.8.24 · Cryptographic Controls | Edge TLS 1.3 via Cloudflare Tunnel; offline CSPRNG + HMAC-SHA512 secret generation (`entropy.py`), `scram-sha-256`, Mongo `--keyFile`. | Internal DMZ/org hops stay HTTP unless internal mTLS is enabled. |
| **SOC 2 Type II** | CC6.1 / CC6.6 · Logical Segregation | `<org>_<service>` DB credentials, Valkey `default off` + prefix ACLs, and dedicated `<app>_internal` engines under `--profile isolated`. | Multi-tenant separation across client orgs via `stratum-org`; intra-org peer separation uses `isolated`. |
| **GDPR** | Art. 17 / Art. 32 · Erasure & Defense by Design | Atomic deprovisioning (`stratum org delete`, `stratum db drop --dry-run`), `chmod 600 .env`, volatile no-disk Valkey. | Full compliance depends on operator backup retention and access governance. |

---

## 7. Module hierarchy and guides

* **[Architecture Specification (`ARCHITECTURE.md`)](ARCHITECTURE.md):** Detailed packet flows, `10.201.0.0/16` & `10.200.0.0/16` `/28` network specification, Valkey ACL mechanics, `entropy.py`, and `stratum doctor` checks.
* **[Getting Started (`GETTING_STARTED.md`)](GETTING_STARTED.md):** Step-by-step Linux host deployment runbook (daemon `/28` pool, route collision pre-checks, firewall setup, core startup, `stratum org create`, and workload modes).
* **[Compatibility Matrix (`COMPATIBILITY_MATRIX.md`)](COMPATIBILITY_MATRIX.md):** Verified `v3.1.0` / `v3.2.0` versions, base image pins, mode support (`delegated`, `isolated`, `test`), UID/hardening baseline, and network matrix.
* **[Third-Party Notices (`THIRD-PARTY-NOTICES.md`)](THIRD-PARTY-NOTICES.md):** Upstream license inventory and commercial deployment legal-review flags.

---

## 8. Community release and umbrella organization

Stratum is released freely to the open-source community on an **"AS IS"** basis under **Apache-2.0**, with **no commercial consulting, no paid managed services, and no support SLAs**. Operators and developers are free to study, adapt, and deploy it independently at their own discretion and responsibility. **Isora Cloud Group (ICG)** serves strictly as an **umbrella organization** created to centralize and publish these engineering projects and technical references (e.g., on GitHub and LinkedIn), not as a commercial vendor.

| Channel | Link |
| :--- | :--- |
| Project portal | [stratum.isora.com.co](https://stratum.isora.com.co) |
| General contact | [contact@isora.com.co](mailto:contact@isora.com.co) |
| Security reports (voluntary / best-effort) | [security@isora.com.co](mailto:security@isora.com.co) |
| Umbrella organization | [Isora Cloud Group](https://isora.com.co) |

---

## 9. Architecture, governance, and license

| Role | Entity | Scope | Profiles |
| :--- | :--- | :--- | :--- |
| **Architecture and design** | **Sandra Gabriela Puerto Torres (SGPT)** | Architect and designer of the Stratum architecture, control design, and technical direction (not the code creator). | [GitHub](https://github.com/sandra-puerto) · [LinkedIn](https://www.linkedin.com/in/sandra-puerto/) · [sandrapuerto.com](https://sandrapuerto.com) |
| **Umbrella organization** | **Isora Cloud Group (ICG)** | Non-commercial umbrella organization centralizing the project repositories and technical publications (released freely to the community; no consulting or SLAs). | [isora.com.co](https://isora.com.co) · [stratum.isora.com.co](https://stratum.isora.com.co) |
| **Code generation and agentic engineering** | **Google Antigravity AI Engine** | Source code generation, agentic isolation architecture, automated testing, and security hardening. | [Google DeepMind](https://deepmind.google) |
| **Initial code generation (v1)** | **DeepSeek** | Code generation and initial architectural synthesis of the first conceptual version (v1). | [DeepSeek AI](https://deepseek.com) |

### Legal status and license

**Legal status.** This work is **not registered and will not be registered with the DNDA** (National Directorate of Copyright of Colombia); any prior mention of DNDA registration was a drafting error. Everything is limited solely to its current open-source license (**Apache License, Version 2.0**). **Sandra Gabriela Puerto Torres (SGPT)** is the architect and designer of the system (not the creator of the code), while the source code was generated by **Google Antigravity AI** and **DeepSeek** in its first version.

**License.** Open source under the terms of the [Apache License, Version 2.0](LICENSE).

**Third-party trademarks.** Docker®, Cloudflare®, Nginx®, PostgreSQL®, MongoDB®, Valkey™, Redis® *(strictly nominative RESP wire-protocol compatibility)*, Overleaf®, Nextcloud®, Tailscale®, Python®, and Linux® are mentioned solely for technical identification purposes under nominative fair use.
