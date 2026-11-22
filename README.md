<div align="center">

# Stratum
## Sovereign Infrastructure Architecture
### Master component directory · Five-scenario container suite with isolation by design

[![Distributor](https://img.shields.io/badge/Distributor-Isora%20Cloud%20Group-0ea5e9?style=for-the-badge)](https://isora.com.co)
[![Architect & copyright holder](https://img.shields.io/badge/Architect%20%26%20copyright%20holder-Sandra%20Gabriela%20Puerto%20Torres-f59e0b?style=for-the-badge)](https://www.linkedin.com/in/sandra-puerto/)
[![GitHub](https://img.shields.io/badge/GitHub-@sandra--puerto-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sandra-puerto)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sandra%20Gabriela%20Puerto%20Torres-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sandra-puerto/)
[![Implementation](https://img.shields.io/badge/Implementation-Google%20Antigravity%20AI-6366f1?style=for-the-badge)](#9-authorship-governance-and-license)
[![v1 Synthesis](https://img.shields.io/badge/v1%20Synthesis-DeepSeek-0ea5e9?style=for-the-badge)](#9-authorship-governance-and-license)
[![Version](https://img.shields.io/badge/Architecture-Stratum%20v3.0.0-4f46e5?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/isora-cloud-group/stratum-core)
[![Security](https://img.shields.io/badge/Security-Zero%20Public%20Ports%20%7C%20DOCKER--USER-10b981?style=for-the-badge)](SECURITY.md)
[![Compliance](https://img.shields.io/badge/Alignment-ISO%2027001%20%7C%20SOC%202%20%7C%20GDPR%20(Non--Certified)-64748b?style=for-the-badge)](#6-threat-model-shared-responsibility-and-compliance)
[![Registration](https://img.shields.io/badge/DNDA%20Colombia-Law%2023%20of%201982-1e293b?style=for-the-badge)](https://stratum.isora.com.co)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=for-the-badge)](LICENSE)

### *Isolation by design, not by discipline*

---

[**1. Executive summary**](#1-executive-summary) ·
[**2. Five deployment scenarios**](#2-five-deployment-scenarios) ·
[**3. Topology**](#3-topological-architecture) ·
[**4. Repositories**](#4-repository-directory-10-official-repositories) ·
[**5. ADR**](#5-architectural-decisions-adr) ·
[**6. Shared responsibility & compliance**](#6-threat-model-shared-responsibility-and-compliance) ·
[**7. Quick navigation**](#7-module-hierarchy-and-guides) ·
[**8. Adoption**](#8-enterprise-adoption-and-support) ·
[**9. Governance**](#9-authorship-governance-and-license)

---
</div>

## 1. Executive summary

**Stratum** is a sovereign reference architecture and a 10-repository container engineering suite for operating either **multiple independent client organizations** or **multiple isolated workloads of a single organization** on Linux hosts. It combines **Linux kernel network namespaces**, **netfilter `DOCKER-USER` kernel firewall confinement**, **blind persistence mediation**, **Valkey 8.1 sovereign caching**, and an **autonomous control plane** (`stratum-cli`).

> **Scope clarification (Kernel Isolation & Non-Certification):** Network segmentation in Stratum is enforced via **Linux kernel network namespaces (`internal: true`, `enable_icc: "false"`) and `DOCKER-USER` netfilter chains**, not physical hardware isolation. References to security standards represent architectural alignment only and do not constitute formal certification or legal advice.

### Core guarantees and principles

1. **Zero Public Ports (`0.0.0.0` strictly prohibited — `ADR-0007`):** No container binds `0.0.0.0`, `::`, or public host NICs. Inbound edge traffic enters through authenticated outbound Cloudflare Zero Trust tunnels (`cloudflared` on `stratum_egress`). Only two controlled, audited exceptions exist:
   - **NPM Admin Panel (`unique-org` only):** Configured via `NPM_ADMIN_BIND` restricted by `stratum doctor` exclusively to loopback (`127.0.0.0/8`, `::1`) or Tailscale CGNAT (`100.64.0.0/10`), or omitted completely using `gateway/docker-compose.tunnel-admin.yml` over Cloudflare Access/WARP. Note: inside `unique-org`, `NPM :81` is reachable from `stratum_dmz` containers and NPM compromise exposes both `gateway_internal` and `stratum_dmz`; protect it with strong credentials and MFA.
   - **Local Development (`standalone` only):** Optional loopback `127.0.0.1` binding strictly for offline local staging.
2. **Explicit Compose Profiles (`ADR-0006`):** Compose profiles are additive and unprofiled services always start; therefore every scenario-specific service across core proxies, organization routers, and Tier 3 workloads declares an explicit `profiles:` list. Legacy `all` profiles are removed.
3. **Sovereign Valkey (`ADR-0005`):** Cache, locks, and queues run on `valkey/valkey:8.1-alpine` (BSD-3-Clause), non-root UID `999:1000`, `read_only: true`, `--maxmemory-policy allkeys-lru`, and `--aclfile` disabling `CONFIG`, `MODULE`, `DEBUG`, and `SHUTDOWN`. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for upstream container licenses (including flagged SSPL v1 and AGPL-3.0 commercial review items).
4. **Least-Privilege Shared Persistence (`ADR-0002`):** PostgreSQL 16 (`scram-sha-256`) and MongoDB 8.0 (`rs0`) reside in `stratum_database_internal` (`internal: true`), reached only via L4 TCP stream proxies, with per-service `<org>_<service>` roles and `REVOKE ALL ON DATABASE ... FROM PUBLIC`.

> **Intellectual property.** Pursuant to **Law 23 of 1982** and **Andean Decision 351 of 1993**, Stratum is registered as an **unpublished scientific and technical work** with the **National Directorate of Copyright (DNDA)** of Colombia. It was conceived and designed by **Sandra Gabriela Puerto Torres (SGPT)**, is distributed under the commercial brand **Isora Cloud Group (ICG)**, and was implemented through agentic engineering with **Google Antigravity AI** and **DeepSeek**.

---

## 2. Five deployment scenarios

| # | Profile Flag | Target Use Case | Ingress & Proxy Path | Persistence & Cache Placement |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `--profile multi-org` | Hosting provider / agency running multiple client organizations | `cloudflared` (org) → `stratum_<org>_ingress` → `nginx-org-boundary` → `stratum_<org>_internal` (no shared NPM) | Central L4-proxied Postgres/Mongo (`<org>_<service>`) + dedicated org Valkey 8.1 |
| **2** | `--profile multi-org-dedicated` | Multi-tenant hosting with isolated engines for high-risk or sensitive apps | Same org tunnel/router; only web container is dual-homed across `stratum_<org>_internal` + `<app>_internal` | Private Postgres/Mongo + Valkey 8.1 confined strictly inside `<app>_internal` (`internal: true`) |
| **3** | `--profile unique-org` | Single company running multiple apps on one host without `stratum-org` | `cloudflared` (`unique-org`) → `gateway_internal` → `NPM` → `stratum_dmz` → `stratum-apps-gatekeeper` → `stratum_applications` (`app-<project>`) | Central L4-proxied Postgres/Mongo via gatekeeper + shared-network boundary (app DB roles isolate data) |
| **4** | `--profile unique-org-dedicated` | Single company isolating critical apps with dedicated databases/Valkey | Same `unique-org` gatekeeper; only web container connects dual-homed to `stratum_applications` + `<app>_internal` | Private Postgres/Mongo + Valkey 8.1 confined strictly inside `<app>_internal` (`internal: true`) |
| **5** | `--profile standalone` | Local developer testing without `stratum-core` or `stratum-org` | Optional loopback `127.0.0.1` via `standalone_local` (`enable_icc=false`) | Private engines strictly inside `<app>_internal` (`internal: true`) |

* **Zero outbound internet by default:** All internal networks (`stratum_dmz`, `stratum_database_internal`, `stratum_gateway_internal`, `stratum_applications`, `stratum_<org>_ingress`, `stratum_<org>_internal`, `<app>_internal`) set `internal: true`. Optional web egress requires explicit opt-in via `stratum_outbound` (`enable_icc=false`, `DOCKER-USER` restricted to `80/443`, plus `587/465` only if enabled) via `docker-compose.outbound.yml` attached solely to justified web containers.

---

## 3. Topological architecture

### 3.1 Multi-Organization Flow (`multi-org` and `multi-org-dedicated`)

```mermaid
flowchart TD
    CF_EDGE["Cloudflare Edge (Per-Org Accounts)"]
    EGRESS["stratum_egress (NAT, enable_icc=false)<br/>DOCKER-USER: 7844 TCP/UDP only<br/>Cloudflared containers mutually isolated"]

    subgraph OrgA ["stratum-org A (--profile multi-org,cache,tunnel)"]
        CF_A["stratum-tunnel-orgA"]
        ING_A["stratum_orgA_ingress<br/>(internal: true, 2 members only)"]
        RTR_A["stratum-org-orgA-nginx<br/>(HTTP allow TENANT_INGRESS_SUBNET)"]
        NET_A["stratum_orgA_internal (internal: true)"]
        VK_A["Valkey 8.1 (UID 999, ACL)"]
        APP_A1["Workload 1 (multi-org)"]
        APP_A2["Workload 2 web (multi-org-dedicated)"]
        PRIV_A2["&lt;app2&gt;_internal (internal: true)<br/>Dedicated Postgres/Mongo + Valkey"]

        CF_A --> ING_A --> RTR_A --> NET_A
        NET_A --> VK_A
        NET_A --> APP_A1
        NET_A --> APP_A2 --> PRIV_A2
    end

    subgraph CoreData ["stratum-core (dmz/ + database/)"]
        DMZ["stratum_dmz (internal: true)"]
        L4["stratum-database-nginx<br/>(DMZ alias: stratum-database-core)"]
        BLIND["stratum_database_internal (internal: true)"]
        PG["PostgreSQL 16 (scram-sha-256)"]
        MG["MongoDB 8.0 (rs0)"]

        DMZ --> L4 --> BLIND
        BLIND --> PG
        BLIND --> MG
    end

    CF_EDGE <-->|"Outbound 7844"| EGRESS <--> CF_A
    RTR_A -.->|"L4 TCP :5432 / :27017"| DMZ
```

### 3.2 Mono-Organization Flow (`unique-org` and `unique-org-dedicated`)

```mermaid
flowchart TD
    CF_EDGE["Cloudflare Edge (Single Company)"]
    ADM["Operator (127.0.0.1 / Tailscale 100.64.0.0/10 / WARP)"]
    EGRESS["stratum_egress (NAT, enable_icc=false)<br/>Cardinality: 1 cloudflared container"]
    CF_U["stratum-gateway-cloudflared (UID 65532)"]
    GW["stratum_gateway_internal (internal: true, 2 members)"]
    NPM["stratum-gateway-npm (Admin :81 controlled bind)"]
    DMZ["stratum_dmz (internal: true)"]
    GK["stratum-apps-gatekeeper (UID 101, read_only)<br/>:8080 allow DMZ | whitelist ^app-[a-z0-9-]+$"]
    APPS["stratum_applications (internal: true)"]
    W_STD["App Web (unique-org)<br/>alias: app-&lt;project&gt;"]
    W_DED["App Web (unique-org-dedicated)<br/>alias: app-&lt;project&gt;"]
    APP_PRIV["&lt;app&gt;_internal (internal: true)<br/>Private Postgres/Mongo + Valkey 8.1"]
    L4["stratum-database-core (:5432 / :27017)"]
    BLIND["stratum_database_internal (internal: true)<br/>PostgreSQL 16 + MongoDB 8.0"]

    CF_EDGE <-->|"7844 TCP/UDP"| EGRESS <--> CF_U --> GW --> NPM --> DMZ --> GK --> APPS
    ADM -.-> NPM
    APPS --> W_STD
    APPS --> W_DED --> APP_PRIV
    W_STD -->|":5432 / :27017"| GK --> DMZ --> L4 --> BLIND
```

---

## 4. Repository directory (10 official repositories)

The official **Stratum** suite consists of **10 coordinated repositories** under [**Isora Cloud Group**](https://github.com/isora-cloud-group). *(Note: the local Windows endpoint repository `Sentinel-IT` is an independent project outside the 10-repository Stratum container suite catalog.)*

| Repository | Layer | Supported Profiles | Description | Version |
| :--- | :--- | :--- | :--- | :---: |
| [`stratum-hub`](https://github.com/isora-cloud-group/stratum-hub) | Central directory | N/A (Docs) | Master architectural catalog, topology diagrams, matrix, and operational runbooks. | v3.0.0 |
| [`stratum-core`](https://github.com/isora-cloud-group/stratum-core) | Tier 1 · Core | `dmz`, `database`, `gateway --profile unique-org`, `applications --profile unique-org` | Network bootstrap (`stratum_egress`, `DOCKER-USER`), internal DMZ, L4 DB proxy (`PG 16`/`Mongo 8`), separated `unique-org` edge & `applications` gatekeeper, and ADRs. | v3.0.0 |
| [`stratum-cli`](https://github.com/isora-cloud-group/stratum-cli) | Control plane | Multi-Org & Unique-Org | Zero-dependency Python 3.10+ CLI (`org create/delete`, `db create/drop/rotate-password`, `route add/unique-org`, `doctor --live-probes`). | v3.0.0 |
| [`stratum-org`](https://github.com/isora-cloud-group/stratum-org) | Tier 2 · Tenant island | `multi-org`, `cache`, `tunnel`, `relational`, `document`, `dedicated-db` | Per-organization `stratum_<org>_ingress` boundary, L7 router, and sovereign **Valkey 8.1** (`--aclfile`). | v3.0.0 |
| [`stratum-laravel`](https://github.com/isora-cloud-group/stratum-laravel) | Tier 3 · Workload | All 5 profiles + `*-worker` + `outbound` | PHP 8.4 / Laravel (`serversideup/php:8.4-fpm-nginx-alpine`), `read_only: true`, pre-rendered Nginx/PHP hardening, `cap_drop: [ALL]`. | v3.0.0 |
| [`stratum-python`](https://github.com/isora-cloud-group/stratum-python) | Tier 3 · Workload | All 5 profiles + `worker` + `outbound` | Python 3.12 (`python:3.12-slim`) for FastAPI / Django / Celery with `read_only: true` and unprivileged `appuser` (UID `1000`). | v3.0.0 |
| [`stratum-node`](https://github.com/isora-cloud-group/stratum-node) | Tier 3 · Workload | All 5 profiles + `outbound` | Node.js 22 LTS (`node:22-alpine`) under `tini` and unprivileged `node` (UID `1000`), `read_only: true`, zero-dep health endpoint. | v3.0.0 |
| [`stratum-spring`](https://github.com/isora-cloud-group/stratum-spring) | Tier 3 · Workload | All 5 profiles + `outbound` | Java 21 LTS / Spring Boot (`eclipse-temurin:21-jre-alpine`), `MaxRAMPercentage`, `read_only: true`, UID `1000`. | v3.0.0 |
| [`stratum-nextcloud`](https://github.com/isora-cloud-group/stratum-nextcloud) | Tier 3 · Workload | `multi-org`, `multi-org-dedicated`, `unique-org-dedicated`, `standalone` + `outbound` | Nextcloud 31 (`nextcloud:31-apache`) with build-time packaged `notify_push`/`previewgenerator`, internal `/push` proxy, zero runtime downloads. | v3.0.0 |
| [`overleaf-stratum`](https://github.com/isora-cloud-group/overleaf-stratum) | Tier 3 · Workload | `multi-org`, `multi-org-dedicated`, `unique-org-dedicated`, `standalone` + `outbound` | Overleaf CE (`sharelatex/sharelatex:5.5.0`) + TeX Live `scheme-full`, `ENABLE_SHELL_ESCAPE=false` by default, private Mongo `rs0` + Valkey 8.1 in `dedicated`. | v3.2.0 |

---

## 5. Architectural decisions (ADR)

All canonical Architecture Decision Records are maintained in [`stratum-core/docs/adr/`](https://github.com/isora-cloud-group/stratum-core/tree/main/docs/adr):

- **[ADR-0001 · Topological island isolation](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0001-topological-island-isolation.md):** Tenant separation via private internal Docker bridges and dual-homed boundary proxies.
- **[ADR-0002 · Layer 4 TCP stream proxy](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0002-layer4-tcp-stream-proxy.md):** Blind TCP forwarding between boundary tiers and `stratum_database_internal`.
- **[ADR-0003 · Sovereign in-memory cache per tenant](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0003-sovereign-local-redis-bus.md)** *(Updated by ADR-0005)*: Dedicated per-tenant memory caps, `allkeys-lru`, read-only rootfs, and disabled admin commands.
- **[ADR-0004 · Authenticated edge tunnels](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0004-authenticated-tunnel-ingress.md)** *(Amended by ADR-0006/0007)*: Outbound Cloudflare Zero Trust tunnel ingress eliminating public host listening ports.
- **[ADR-0005 · Migration to Valkey with ACL hardening](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0005-valkey-in-memory-cache-acl.md):** Replaces Redis with `valkey/valkey:8.1-alpine` (BSD-3-Clause), UID `999:1000`, and `--aclfile` restrictions.
- **[ADR-0006 · Five explicit scenarios & `unique-org` gatekeeper](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0006-five-scenarios-and-unique-org-gatekeeper.md):** Formalizes the 5 explicit Compose profiles, `stratum-apps-gatekeeper` whitelist (`^app-[a-z0-9-]+$`), per-org `stratum_<org>_ingress`, and `DOCKER-USER` kernel firewall rules.
- **[ADR-0007 · Zero Public Ports policy](https://github.com/isora-cloud-group/stratum-core/blob/main/docs/adr/0007-zero-public-ports-and-admin-bind-exceptions.md):** Prohibits `0.0.0.0` host bindings globally while permitting audited loopback/Tailscale/tunnel exceptions for NPM admin (`unique-org`) and loopback `standalone` testing.

---

## 6. Threat model, shared responsibility, and compliance

### Shared Responsibility Model

* **Stratum Infrastructure Controls:** Enforces cross-organization network namespace isolation, `DOCKER-USER` firewall egress rules on `stratum_egress` / `stratum_outbound`, gatekeeper HTTP upstream whitelisting and source-IP guards (`allow DMZ`), dedicated `<org>_<service>` database roles (`REVOKE ALL FROM PUBLIC`, `scram-sha-256`), Valkey ACL command restriction, and container baseline hardening (`cap_drop: ALL`, `no-new-privileges: true`, `read_only: true` where supported).
* **Operator / Organization Responsibility:** When multiple peer applications coexist inside the same organization network (`stratum_<org>_internal` in `multi-org`) or single-company application network (`stratum_applications` in `unique-org`), those apps share a common internal bridge segment to avoid brittle static IPAM allocation. The deploying organization/operator assumes residual risk for application-level security, custom third-party code, and peer-to-peer reachability inside that shared segment, and must deploy sensitive or untrusted workloads (e.g., Overleaf, Nextcloud) under **`*-dedicated`** profiles (`<app>_internal` `internal: true`).

### STRIDE mitigation summary

| Category | Conventional vector | Mitigation in Stratum |
| :--- | :--- | :--- |
| **Spoofing** | Neighboring tenant IP spoofing or header injection | Separate org namespaces + `enable_icc=false` on `stratum_egress` + NPM header stripping (`http_top.conf`) + `^app-[a-z0-9-]+$` whitelist. |
| **Tampering** | Cross-application SQL/Mongo access on shared DBs | Deterministic `<org>_<service>` roles with `REVOKE ALL ON DATABASE ... FROM PUBLIC`, `scram-sha-256`, and dedicated DBs in `*-dedicated`. |
| **Repudiation** | Unaudited proxy routing or destructive CLI runs | JSON access logs, atomic Nginx rollback (`nginx -t`), explicit confirmation + `--dry-run` on `org delete` and `db drop`. |
| **Information Disclosure** | Shared cache leaks, outbound C2/SSRF, host port scans | Dedicated Valkey 8.1 (`--aclfile`), `internal: true` bridges, `DOCKER-USER` metadata (`169.254.0.0/16`) drop, Zero Public Ports (`0.0.0.0` banned). |
| **Denial of Service** | Memory/PID exhaustion or noisy-neighbor cache eviction | Per-tenant/per-app Valkey `--maxmemory` + `allkeys-lru` and Docker cgroups v2 (`mem_limit`, `cpus`, `pids_limit`). |
| **Elevation of Privilege** | Container runtime privilege escalation | `cap_drop: [ALL]`, `no-new-privileges: true`, `read_only: true` + `tmpfs` (`nosuid,nodev,noexec`), non-root UIDs. |

### Regulatory alignment (Scenario-Nuanced — Non-Certified)

> **Non-Certification Notice:** This table summarizes technical alignment only and does **not** constitute ISO/IEC 27001, SOC 2, or GDPR compliance certification or legal advice. Review commercial third-party licensing (`mongo:8.0` SSPL v1, Nextcloud/Overleaf AGPL-3.0) in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) with legal counsel.

| Standard | Control | Multi-Org Applicability (`multi-org*`) | Mono-Org Applicability (`unique-org*`) |
| :--- | :--- | :--- | :--- |
| **ISO/IEC 27001:2022** | A.8.12 · Data leakage prevention | Enforced across tenant org namespaces, blind internal DB/cache networks, and `DOCKER-USER` metadata blocks. | Enforced against external egress and host/LAN access; internal peer separation relies on DB roles and `unique-org-dedicated`. |
| **ISO/IEC 27001:2022** | A.8.20 · Network security | Kernel network namespaces (`stratum_<org>_ingress` + `_internal`), `DOCKER-USER` chains, zero `0.0.0.0` ports. *(Internal Docker hops remain unencrypted unless app TLS/mTLS is enabled.)* | Same kernel boundary controls plus unidirectional gatekeeper (`allow DMZ`) and NPM loopback/Tailscale/tunnel restrictions. |
| **ISO/IEC 27001:2022** | A.8.24 · Cryptography | Edge TLS 1.3 via Cloudflare Tunnel; offline-by-default CSPRNG + HMAC-SHA512 secret generation (`entropy.py`) and PostgreSQL `scram-sha-256`. | Identical edge TLS 1.3, CSPRNG secret generation, and PostgreSQL `scram-sha-256`. |
| **SOC 2 Type II** | CC6.1 · Logical access & segregation | Cross-organization network separation + per-org Valkey + dedicated `<org>_<service>` DB credentials. | Cross-company separation is N/A (single tenant); intra-company isolation uses DB roles or `unique-org-dedicated`. |
| **GDPR** | Article 17 · Right to erasure | Atomic deprovisioning of org stacks, routes, and databases via `stratum org delete` and `stratum db drop` (`--dry-run` + confirmation). | Supported at workload/service DB granularity via `stratum db drop`. |

---

## 7. Module hierarchy and guides

* **[Architecture Specification (`ARCHITECTURE.md`)](ARCHITECTURE.md):** Detailed packet flows, network tables, `DOCKER-USER` design, `entropy.py` internals, and `stratum doctor` verification controls.
* **[Getting Started (`GETTING_STARTED.md`)](GETTING_STARTED.md):** Tested step-by-step deployment guides for both **Mono-Org (`unique-org`)** and **Multi-Org (`multi-org`)** topologies.
* **[Compatibility Matrix (`COMPATIBILITY_MATRIX.md`)](COMPATIBILITY_MATRIX.md):** Verified base image pins, Valkey 8.1 runtime parameters, container UIDs, hardening status, and scenario support per workload.
* **[Third-Party Notices (`THIRD-PARTY-NOTICES.md`)](THIRD-PARTY-NOTICES.md):** Complete upstream container license inventory and commercial review flags.

---

## 8. Enterprise adoption and support

To deploy Stratum on private infrastructure, migrate workloads, or contract managed operations, Isora Cloud Group provides sovereign bare-metal / private-cloud engineering, Linux kernel hardening, `DOCKER-USER` perimeter deployment, and multi-tenant isolation audits.

### Contact

| Channel | Link |
| :--- | :--- |
| Official portal | [stratum.isora.com.co](https://stratum.isora.com.co) |
| General inquiries and alliances | [contact@isora.com.co](mailto:contact@isora.com.co) |
| Security operations | [security@isora.com.co](mailto:security@isora.com.co) |
| Commercial distributor | [Isora Cloud Group](https://isora.com.co) |

---

## 9. Authorship, governance, and license

Stratum combines exclusive ownership of intellectual property with corporate commercial distribution and agentic engineering.

| Role | Entity | Scope | Profiles |
| :--- | :--- | :--- | :--- |
| **Authorship and architecture** | **Sandra Gabriela Puerto Torres (SGPT)** | Sole and exclusive owner of moral and economic rights. Architecture conception, control design, and technical direction. | [GitHub](https://github.com/sandra-puerto) · [LinkedIn](https://www.linkedin.com/in/sandra-puerto/) · [sandrapuerto.com](https://sandrapuerto.com) |
| **Brand and distribution** | **Isora Cloud Group (ICG)** | Commercial brand, suite governance, managed deployment, and enterprise support. | [isora.com.co](https://isora.com.co) · [stratum.isora.com.co](https://stratum.isora.com.co) |
| **Lead agentic engineering** | **Google Antigravity AI Engine** | Source code implementation, agentic isolation architecture, automated testing, and security *hardening*. | [Google DeepMind](https://deepmind.google) |
| **Foundational synthesis (v1)** | **DeepSeek** | Initial prototyping and architectural synthesis of the first conceptual version. | [DeepSeek AI](https://deepseek.com) |

### Legal registration and license

**Intellectual property.** Unpublished scientific and technical work, pursuant to Law 23 of 1982 and Andean Decision 351 of 1993, with the National Directorate of Copyright (DNDA) of the Republic of Colombia. Sole and exclusive ownership of moral and economic rights is reserved to Sandra Gabriela Puerto Torres (SGPT).

**License.** Open source under the terms of the [Apache License, Version 2.0](LICENSE).

**Third-party trademarks.** Docker®, Cloudflare®, Nginx®, PostgreSQL®, MongoDB®, Valkey™, Redis® *(strictly nominative RESP wire-protocol compatibility)*, Overleaf®, Nextcloud®, Tailscale®, Python®, and Linux® are mentioned solely for technical identification purposes under nominative fair use.
