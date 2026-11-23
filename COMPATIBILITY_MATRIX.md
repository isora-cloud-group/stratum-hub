# Compatibility Matrix and Technical Specifications (`v3.1.0`)

> Verified version matrix, pinned base container images, 3-mode workload support, non-root UIDs, and kernel isolation boundaries for the **Stratum v3.1.0** ecosystem.

---

## 1. Ecosystem Component Matrix (10 Official Repositories)

*(All container tags are explicitly pinned via `.env.example` / `ARG`; zero `:latest` references exist. Note: Valkey releases 8.1.x under BSD-3-Clause without an LTS label.)*

| Component | Official Repository | Version | Runtime / Language | Pinned Default Base Images | Cache & Persistence |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **`stratum-hub`** | [`stratum-hub`](https://github.com/isora-cloud-group/stratum-hub) | v3.1.0 | Markdown / Mermaid / CI Lint | N/A (Central Specification) | N/A |
| **`stratum-core`** | [`stratum-core`](https://github.com/isora-cloud-group/stratum-core) | v3.1.0 | Docker 24+, Compose v2.20+, Linux netfilter | `alpine:3.21`, `nginx:1.28-alpine`, `jc21/nginx-proxy-manager:2.12.3` | PostgreSQL `16-alpine` (`scram-sha-256`), MongoDB `8.0` (`rs0`) |
| **`stratum-cli`** | [`stratum-cli`](https://github.com/isora-cloud-group/stratum-cli) | v3.1.0 | Python 3.10 – 3.15 stdlib (zero pip deps) | Host Python runtime | Manages PG `16`, Mongo `8.0`, Valkey `8.1` ACLs, bays & routes |
| **`stratum-org`** | [`stratum-org`](https://github.com/isora-cloud-group/stratum-org) | v3.1.0 | Nginx 1.28 / Cloudflared / Valkey 8.1 | `nginx:1.28-alpine`, `cloudflare/cloudflared:2026.2.0`, `valkey/valkey:8.1-alpine` | Sovereign org Valkey 8.1 ACL (`~<org>_<svc>:*`) |
| **`stratum-laravel`** | [`stratum-laravel`](https://github.com/isora-cloud-group/stratum-laravel) | v3.1.0 | PHP 8.4 / Laravel | `serversideup/php:8.4-fpm-nginx-alpine`, `composer:2.8`, `node:22-alpine` | PostgreSQL `16-alpine`, Valkey `8.1-alpine` (prefix ACL + `OPT_PREFIX`) |
| **`stratum-python`** | [`stratum-python`](https://github.com/isora-cloud-group/stratum-python) | v3.1.0 | Python 3.12 (FastAPI / Celery) | `python:3.12-slim` | PostgreSQL `16-alpine`, Valkey `8.1-alpine` (`global_keyprefix` ACL) |
| **`stratum-node`** | [`stratum-node`](https://github.com/isora-cloud-group/stratum-node) | v3.1.0 | Node.js 22 LTS | `node:22-alpine` | PostgreSQL `16-alpine`, Valkey `8.1-alpine` (RESP2 ACL probe) |
| **`stratum-spring`** | [`stratum-spring`](https://github.com/isora-cloud-group/stratum-spring) | v3.1.0 | Java 21 LTS / Spring Boot 3.3.5 | `eclipse-temurin:21-jre-alpine`, `maven:3.9-eclipse-temurin-21-alpine` | PostgreSQL `16-alpine`, Valkey `8.1-alpine` (ACL user + key-prefix) |
| **`stratum-nextcloud`** | [`stratum-nextcloud`](https://github.com/isora-cloud-group/stratum-nextcloud) | v3.1.0 | PHP 8.3+ / Nextcloud 31 Apache | `nextcloud:31-apache` | Dedicated PG `16-alpine` + Valkey `8.1-alpine` (`REDIS_HOST_USER` + `REDIS_URL`) |
| **`stratum-overleaf`** | [`overleaf-stratum`](https://github.com/isora-cloud-group/overleaf-stratum) | v3.2.0 | Node.js / Python 3 / TeX Live `scheme-full` | `sharelatex/sharelatex:5.5.0` | Dedicated MongoDB `8.0` (`rs0`) + Valkey `8.1-alpine` ACL |

---

## 2. Workload Mode Support Matrix (`delegated` / `isolated` / `test`)

*(Every service across all `docker-compose*.yml` files declares an explicit `profiles:` list validated by `stratum-core/tests/validate_specs.py`.)*

| Workload Repository | `delegated` | `isolated` | `test` *(127.0.0.1)* | Worker Profiles | Dual-Homed Service in `isolated` | Default Outbound (`docker-compose.outbound.yml`) |
| :--- | :---: | :---: | :---: | :--- | :--- | :---: |
| **`stratum-laravel`** | Yes | Yes | Yes | `delegated-worker`, `isolated-worker`, `test-worker` | `app-isolated` only (`worker`, PG, Valkey stay in `app_internal`) | **Blocked** *(opt-in web only)* |
| **`stratum-python`** | Yes | Yes | Yes | `delegated-worker`, `isolated-worker`, `test-worker` | `app-isolated` only (`worker`, PG, Valkey stay in `app_internal`) | **Blocked** *(opt-in web only)* |
| **`stratum-node`** | Yes | Yes | Yes | — | `app-isolated` only (PG, Valkey stay in `app_internal`) | **Blocked** *(opt-in web only)* |
| **`stratum-spring`** | Yes | Yes | Yes | — | `app-isolated` only (PG, Valkey stay in `app_internal`) | **Blocked** *(opt-in web only)* |
| **`stratum-nextcloud`** | **No** *(omitted by policy)* | Yes | Yes | `cron-isolated`/`push-isolated`, `cron-test`/`push-test` | `app-isolated` only (Apache `/push` proxy; `cron`, `push`, PG, Valkey stay in `app_internal`) | **Blocked** *(opt-in `app-isolated` only)* |
| **`stratum-overleaf`** | **No** *(omitted by policy)* | Yes | Yes | — (`mongo-init` bootstrap) | `sharelatex-isolated` only (Mongo `rs0`, `mongo-init`, Valkey stay in `app_internal`) | **Blocked** *(opt-in `sharelatex-isolated` only)* |

---

## 3. Hardening and Container Runtime Matrix

| Component / Service | `cap_drop: [ALL]` | `no-new-privileges` | `read_only` Root FS | `init: true` / Supervisor | Execution User (`UID:GID`) |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **`stratum-dmz-anchor`** | Required (0 added) | Required | **Enabled** | Native (`init: true`) | `nobody` (`65534:65534`) |
| **`stratum-tunnel-<org>`** (`cloudflared`) | Required (0 added) | Required | **Enabled** (`tmpfs /tmp`) | Native (`init: true`) | `nonroot` (`65532:65532`) |
| **`stratum-gateway-npm`** | Required (minimal `cap_add` for s6) | Required | Volumes + `tmpfs` (s6 runtime writes) | Native (`s6-overlay`) | Managed by `s6-overlay` |
| **`stratum-database-nginx`** | Required (0 added) | Required | **Enabled** | Native (`init: true`) | `nginx` (`101:101`) |
| **`stratum-org-<org>-nginx`** | Required (minimal `cap_add` for `:80`) | Required | **Enabled** (`/tmp`) | Native (`init: true`) | `nginx` (`101:101`) |
| **`valkey`** (org / `app_internal`) | Required (0 added) | Required | **Enabled** (`/tmp/users.acl`) | Native (`init: true`) | `valkey` (`999:1000`) |
| **`postgres`** / **`mongodb`** | Required (minimal `cap_add` for init drop) | Required | **Enabled** + data volume/`tmpfs` | Native (`init: true`) | `postgres` (`70`) / `mongodb` (`999`) |
| **`stratum-laravel`** (`app` / `worker`) | Required | Required | **Enabled** (`tmpfs` + storage volume) | `s6-overlay` (rootless `82:82`) | `www-data` (`82:82`) |
| **`stratum-python`** (`app` / `worker`) | Required (0 added) | Required | **Enabled** + `tmpfs` | `tini` | `appuser` (`1000:1000`) |
| **`stratum-node`** | Required (0 added) | Required | **Enabled** + `tmpfs` | `tini` | `node` (`1000:1000`) |
| **`stratum-spring`** | Required (0 added) | Required | **Enabled** + `tmpfs` | `tini` | `spring` (`1000:1000`) |
| **`stratum-nextcloud`** (`app` / `cron` / `push`) | Required (`0` on `push`) | Required | `tmpfs` + volume (`cron`/`push`: `read_only`) | `init: true` | `www-data` (`33:33`) |
| **`stratum-overleaf`** (`sharelatex-*`) | Required (minimal `cap_add`) | Required | `tmpfs /tmp` + `/var/lib/overleaf` | `my_init` + `init: true` | Internally managed (`www-data` drops) |

---

## 4. Network Connectivity Matrix

| Docker Network | Owner | `internal` | `enable_icc` | Default IPv4 Plan | Host Port Rules ("Zero Public Ports") |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **`stratum_tunnel`** | `stratum-core/scripts/init-core-networks.sh` | `false` | `"false"` | `10.201.0.64/26` | None (`DOCKER-USER`: Cloudflare `7844` + DNS only) |
| **`stratum_dmz`** | `stratum-core/dmz` | **`true`** | `"true"` | `10.201.0.0/26` (`ip_range: .32/27`) | None |
| **`stratum_database_internal`** | `stratum-core/database` | **`true`** | `"true"` | `10.201.0.192/28` | None |
| **`stratum_npm_admin_local`** | `stratum-core/gateway` | `false` | `"false"` | `10.201.0.208/28` (`no-masq`) | NPM `:81` bound strictly via `NPM_ADMIN_BIND` (`127.0.0.1`, `::1`, Tailscale) |
| **`stratum_outbound`** | `stratum-core/scripts/init-core-networks.sh --with-outbound` | `false` | `"false"` | `10.201.0.128/26` | None (`DOCKER-USER`: `80/443`, optional SMTP) |
| **`stratum_<org>_ingress`** | `stratum-org/tunnel` | **`true`** | `"true"` | Dynamic `/28` (`10.200.0.0/16`) | None (`cloudflared` + Central NPM only) |
| **`stratum_<org>_internal`** | `stratum-org` | **`true`** | `"true"` | Dynamic `/28` (`10.200.0.0/16`) | None |
| **`<app>_internal`** | Tier 3 Workload (`isolated` / `test`) | **`true`** | `"true"` | Dynamic `/28` (`10.200.0.0/16`) | None |
| **`stratum_<app>_test_local`** | Tier 3 Workload (`test` only) | `false` | `"false"` | Dynamic `/28` (`10.200.0.0/16`) | Strictly `127.0.0.1:<port>` on `*-test` |

---

## 5. Host Server Baseline

* **Linux Kernel:** 5.15 LTS or higher with cgroups v2, netfilter `DOCKER-USER` (`iptables`/`ip6tables`), and `net.ipv4.ip_forward=1`.
* **Container Engine:** Docker Engine 24.0+ with Compose Plugin v2.20+ and `/etc/docker/daemon.json` configured for `default-address-pools` (`10.200.0.0/16`, `size: 28`, `live-restore: true`).
* **Python Runtime (Host):** Version 3.10–3.15 (pure stdlib) for `stratum-cli`.
