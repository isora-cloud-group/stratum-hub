# Compatibility Matrix and Technical Specifications

> Verified version matrix, pinned base container images, scenario support profiles, non-root UIDs, and kernel isolation boundaries for the **Stratum v3.0.0** ecosystem.

---

## 1. Ecosystem Component Matrix (10 Official Repositories)

*(Note: Valkey does not use an "LTS" release model; supported minor releases are pinned explicitly via `.env.example` / `ARG`, and no descriptor uses `:latest`.)*

| Component | Official Repository | Version | Runtime / Language | Pinned Default Base Images | Cache & Persistence |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **`stratum-hub`** | [`stratum-hub`](https://github.com/isora-cloud-group/stratum-hub) | v3.0.0 | Markdown / Mermaid / CI Lint | N/A (Central Specification) | N/A |
| **`stratum-core`** | [`stratum-core`](https://github.com/isora-cloud-group/stratum-core) | v3.0.0 | Docker 24+, Compose v2.20+, Linux netfilter | `alpine:3.21`, `nginx:1.28-alpine`, `cloudflare/cloudflared:2026.2.0`, `jc21/nginx-proxy-manager:2.12.3` | PostgreSQL `16-alpine` (`scram-sha-256`), MongoDB `8.0` (`rs0`) |
| **`stratum-cli`** | [`stratum-cli`](https://github.com/isora-cloud-group/stratum-cli) | v3.0.0 | Python 3.10 – 3.15 stdlib (zero pip deps) | Host Python runtime | Manages PG `16` / Mongo `8.0` roles (`<org>_<service>`), orgs & routes |
| **`stratum-org`** | [`stratum-org`](https://github.com/isora-cloud-group/stratum-org) | v3.0.0 | Nginx 1.28 / Valkey 8.1 | `nginx:1.28-alpine`, `cloudflare/cloudflared:2026.2.0`, `valkey/valkey:8.1-alpine` | Dedicated Valkey 8.1 (`--aclfile`); central or dedicated PG/Mongo |
| **`stratum-laravel`** | [`stratum-laravel`](https://github.com/isora-cloud-group/stratum-laravel) | v3.0.0 | PHP 8.4 / Laravel 11/12+ | `serversideup/php:8.4-fpm-nginx-alpine`, `composer:2.8`, `node:22-alpine` | PostgreSQL `16-alpine`, Valkey `8.1-alpine` (optional DB/file cache in `unique-org`) |
| **`stratum-python`** | [`stratum-python`](https://github.com/isora-cloud-group/stratum-python) | v3.0.0 | Python 3.12+ (FastAPI / Celery) | `python:3.12-slim` | PostgreSQL `16-alpine`, Valkey `8.1-alpine` |
| **`stratum-node`** | [`stratum-node`](https://github.com/isora-cloud-group/stratum-node) | v3.0.0 | Node.js 22 LTS | `node:22-alpine` | PostgreSQL `16-alpine`, Valkey `8.1-alpine` |
| **`stratum-spring`** | [`stratum-spring`](https://github.com/isora-cloud-group/stratum-spring) | v3.0.0 | Java 21 LTS / Spring Boot 3.3+ | `eclipse-temurin:21-jre-alpine`, `maven:3.9-eclipse-temurin-21-alpine` | PostgreSQL `16-alpine`, Valkey `8.1-alpine` |
| **`stratum-nextcloud`** | [`stratum-nextcloud`](https://github.com/isora-cloud-group/stratum-nextcloud) | v3.0.0 | PHP 8.3+ / Nextcloud 31 Apache | `nextcloud:31-apache` | PostgreSQL `16-alpine`, Valkey `8.1-alpine` (locking + `notify_push`) |
| **`overleaf-stratum`** | [`overleaf-stratum`](https://github.com/isora-cloud-group/overleaf-stratum) | v3.2.0 | Node.js / Python 3 / TeX Live `scheme-full` | `sharelatex/sharelatex:5.5.0` | MongoDB `8.0` (`rs0`), Valkey `8.1-alpine` |

---

## 2. Scenario Support Matrix (Tier 3 Workloads)

*(No workload service omits `profiles:`; `docker-compose.outbound.yml` is off by default across all workloads.)*

| Workload Repository | `multi-org` | `multi-org-dedicated` | `unique-org` | `unique-org-dedicated` | `standalone` | Dual-Homed Service in `*-dedicated` | App Alias (`unique-org*`) | Default Outbound Egress |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: |
| **`stratum-laravel`** | Yes | Yes | Yes | Yes | Yes | `app` only (`worker`, PG, Valkey stay in `app_internal`) | `app-${APP_PROJECT:-laravel}:80` | **Blocked** |
| **`stratum-python`** | Yes | Yes | Yes | Yes | Yes | `app` only (`worker`, PG, Valkey stay in `app_internal`) | `app-${APP_PROJECT:-python}:8000` | **Blocked** |
| **`stratum-node`** | Yes | Yes | Yes | Yes | Yes | `app` only (PG, Valkey stay in `app_internal`) | `app-${APP_PROJECT:-node}:3000` | **Blocked** |
| **`stratum-spring`** | Yes | Yes | Yes | Yes | Yes | `app` only (PG, Valkey stay in `app_internal`) | `app-${APP_PROJECT:-spring}:8080` | **Blocked** |
| **`stratum-nextcloud`** | Yes | Yes | No *(requires Valkey)* | Yes | Yes | `app` only (Apache proxies `/push` -> `push:7867`; `cron`, PG, Valkey stay in `app_internal`) | `app-${APP_PROJECT:-nextcloud}:80` | **Blocked** *(apps pre-packaged at build)* |
| **`overleaf-stratum`** | Yes | Yes | No *(requires Mongo `rs0` + Valkey isolation)* | Yes | Yes | `sharelatex` only (Mongo `rs0`, `mongo-init`, Valkey stay in `app_internal`) | `app-${APP_PROJECT:-overleaf}:80` | **Blocked** |

---

## 3. Hardening and Container Runtime Matrix

| Component / Service | `cap_drop: [ALL]` | `no-new-privileges` | `read_only` Root FS | `init: true` / `tini` | Execution User (`UID:GID`) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`stratum-dmz-anchor`** | Required (0 added) | Required | **Enabled** | Native (`init: true`) | `nobody` (`65534:65534`) |
| **`stratum-gateway-cloudflared`** / **`stratum-tunnel-<org>`** | Required (0 added) | Required | **Enabled** | Native / `init: true` | `nonroot` (`65532:65532`) |
| **`stratum-gateway-npm`** | Required (minimal `cap_add` for s6) | Required | Volume + `tmpfs` (s6 runtime writes) | Native (`s6-overlay`) | Managed by `s6-overlay` |
| **`stratum-apps-gatekeeper`** | Required (0 added) | Required | **Enabled** (`/tmp/nginx.conf`) | Native (`init: true`) | `nginx` (`101:101`) |
| **`stratum-database-nginx`** | Required (0 added) | Required | **Enabled** | Native (`init: true`) | `nginx` (`101:101`) |
| **`stratum-org-<org>-nginx`** | Required (minimal `cap_add` for `:80`) | Required | **Enabled** (`/tmp/nginx.conf`) | Native (`init: true`) | `nginx` (`101:101`) |
| **`valkey`** (org / dedicated / standalone) | Required (0 added) | Required | **Enabled** (`/tmp/users.acl`) | Native (`init: true`) | `valkey` (`999:1000`) |
| **`postgres`** / **`mongodb`** | Required (minimal `cap_add` for init drop) | Required | **Enabled** + data volume/`tmpfs` | Native (`init: true`) | `postgres` (`70`) / `mongodb` (`999`) |
| **`stratum-laravel`** (`app` / `worker`) | Required | Required | **Enabled** (`tmpfs` + storage volume) | `s6-overlay` / `init: true` | `www-data` (`82:82`) |
| **`stratum-python`** (`app` / `worker`) | Required (0 added) | Required | **Enabled** + `tmpfs` | `tini` | `appuser` (`1000:1000`) |
| **`stratum-node`** | Required (0 added) | Required | **Enabled** + `tmpfs` | `tini` | `node` (`1000:1000`) |
| **`stratum-spring`** | Required (0 added) | Required | **Enabled** + `tmpfs` | `tini` | `spring` (`1000:1000`) |
| **`stratum-nextcloud`** (`app` / `cron` / `push`) | Required (`0` on `push`) | Required | `tmpfs` + data volume (`push`/`cron`: `read_only`) | `init: true` / `tini` | `www-data` (`33:33`) |
| **`overleaf-stratum`** (`sharelatex`) | Required (minimal `cap_add`) | Required | `tmpfs` `/tmp` + `/var/lib/overleaf` | `my_init` + `init: true` | Internally managed (`www-data` drops) |

---

## 4. Network Connectivity and Firewall Matrix

| Docker Network | Scope & Scenario | `internal` | `enable_icc` | Internet Egress | Host Port Rules ("Zero Public Ports") |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **`stratum_egress`** | Edge tunnel NAT bridge | `false` | `"false"` | `7844/udp,tcp` Cloudflare + DNS only (`DOCKER-USER`) | None |
| **`stratum_gateway_internal`** | `unique-org` tunnel-to-NPM | **`true`** | `"true"` | Blocked | None (NPM `:81` restricted via `NPM_ADMIN_BIND` or tunnel override) |
| **`stratum_dmz`** | Shared boundary DMZ | **`true`** | `"true"` | Blocked | None |
| **`stratum_database_internal`** | Central persistence core | **`true`** | `"true"` | Blocked | None |
| **`stratum_applications`** | `unique-org*` apps | **`true`** | `"true"` | Blocked (opt-in `outbound` only) | None |
| **`stratum_<org>_ingress`** | `multi-org*` tenant tunnel-to-router | **`true`** | `"true"` | Blocked | None |
| **`stratum_<org>_internal`** | `multi-org*` tenant island | **`true`** | `"true"` | Blocked (opt-in `outbound` only) | None |
| **`<app>_internal`** | Dedicated / standalone engines | **`true`** | `"true"` | Blocked | None |
| **`stratum_outbound`** | Optional web HTTP/S egress | `false` | `"false"` | `80/443` (+ SMTP only if enabled; `DOCKER-USER`) | None |
| **`stratum_<app>_standalone_local`** | Dev `standalone` web loopback | `false` | `"false"` | Dev workstation only | Strictly `127.0.0.1:<port>` on `app-standalone` |

---

## 5. Host Server Software Baseline

* **Linux Kernel:** 5.15 LTS or higher with Linux cgroups v2 and netfilter `DOCKER-USER` (`iptables`/`nftables`).
* **Container Engine:** Docker Engine 24.0+ (Docker 29.x validated) and Docker Compose Plugin v2.20+.
* **Python Runtime (Host):** Version 3.10–3.15 (pure stdlib) for `stratum-cli`.
* **Storage Subsystem:** SSD or NVMe storage on ext4/XFS with POSIX permissions (`chmod 600` for `.env`).
