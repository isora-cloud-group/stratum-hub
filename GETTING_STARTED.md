# Deployment and Operations Guide: Stratum v3.0.0

> Verified step-by-step runbook for deploying **Stratum Sovereign Architecture** in **Mono-Organization (`unique-org` / `unique-org-dedicated`)** or **Multi-Organization (`multi-org` / `multi-org-dedicated`)** modes on Linux hosts.

```mermaid
flowchart TD
    S0["0. Host Baseline, init-core-networks.sh &amp; DOCKER-USER Firewall"] --> S1["1. stratum-core: dmz/ &amp; database/"]
    S1 --> TRACK{"Select Operational Track"}
    TRACK -->|"Single Organization"| U1["2a. stratum-core/gateway --profile unique-org"]
    U1 --> U1B["3a. stratum-core/applications --profile unique-org"]
    U1B --> U2["4a. Deploy Tier 3 apps (--profile unique-org or unique-org-dedicated)"]
    U2 --> AUDIT["5. Run stratum doctor --live-probes &amp; verify-isolation.sh"]
    TRACK -->|"Hosting Multiple Orgs"| M1["2b. Skip gateway/ &amp; applications/; provision orgs with stratum org create"]
    M1 --> M2["3b. Start stratum-org (--profile multi-org,cache,tunnel) &amp; route"]
    M2 --> M3["4b. Deploy Tier 3 apps (--profile multi-org or multi-org-dedicated)"]
    M3 --> AUDIT
```

---

## 1. Host Server Prerequisites

* **Operating System:** 64-bit Linux (Debian 12+, Ubuntu 22.04/24.04 LTS, Rocky Linux 9+).
* **Container Engine:** Docker Engine 24.0+ and Docker Compose Plugin v2.20+.
* **Host Kernel & Firewall:** Linux cgroups v2, `iptables`/`ip6tables` (`DOCKER-USER`), `net.ipv4.ip_forward=1`.
* **Python Runtime:** Python 3.10+ (for `stratum-cli`, zero pip dependencies).
* **Zero Public Ports Invariant (`ADR-0007`):** Zero ports exposed on `0.0.0.0`.

---

## 2. Phase 1: Core Infrastructure (`stratum-core` + `stratum-cli`)

### 2.1 Clone Core & CLI

```bash
git clone https://github.com/isora-cloud-group/stratum-core.git /opt/stratum-core
git clone https://github.com/isora-cloud-group/stratum-cli.git /opt/stratum-cli
cd /opt/stratum-cli && chmod +x install.sh && sudo ./install.sh
```

### 2.2 Provision Kernel Networks & `DOCKER-USER` Firewall

```bash
cd /opt/stratum-core
cp dmz/.env.example dmz/.env && chmod 600 dmz/.env
./scripts/init-core-networks.sh                 # Creates stratum_egress (enable_icc=false)
sudo ./scripts/stratum-firewall.sh apply         # Restricts egress to Cloudflare 7844; blocks private/host IPs
sudo ./scripts/stratum-firewall.sh install-systemd
```

### 2.3 Deploy Blind DMZ & Persistence Tier

```bash
cd /opt/stratum-core/dmz
docker compose up -d

cd /opt/stratum-core/database
cp .env.example .env && chmod 600 .env
# Generate strong POSTGRES_PASSWORD and MONGO_ROOT_PASSWORD in .env
docker compose up -d
```

Verify internal isolation:
```bash
docker network inspect stratum_dmz stratum_database_internal --format '{{.Name}}: {{.Internal}}'
# Expected: true for both networks
```

---

## 3. Track A: Mono-Organization (`unique-org` / `unique-org-dedicated`)

*(Skip `stratum-org` entirely when operating a single company on one host.)*

### 3.1 Start `gateway/` and `applications/` under `--profile unique-org`

Mandatory startup order: `DMZ` → `gateway` → `applications` → Tier 3 apps.

```bash
cd /opt/stratum-core/gateway
cp .env.example .env && chmod 600 .env
# Populate CF_TUNNEL_TOKEN and choose NPM_ADMIN_BIND:
#   - 127.0.0.1 (SSH port-forward), or Tailscale CGNAT (100.64.x.y)
docker compose --profile unique-org up -d

# Recommended alternative for zero host port bindings (Cloudflare Access/WARP admin access):
# docker compose -f docker-compose.yml -f docker-compose.tunnel-admin.yml --profile unique-org up -d

cd /opt/stratum-core/applications
cp .env.example .env && chmod 600 .env
docker compose --profile unique-org up -d
```

### 3.2 Provision Scoped Database Credentials & Deploy App

```bash
# Creates isolated database `corp_api` and least-privilege role `corp_api` (scram-sha-256)
stratum db create corp api -e postgres

git clone https://github.com/isora-cloud-group/stratum-python.git /opt/workloads/corp-api
cd /opt/workloads/corp-api
cp .env.example .env && chmod 600 .env
# Set APP_PROJECT=api, DB_HOST=stratum-database-nginx, DB_NAME=corp_api, DB_USER=corp_api, DB_PASSWORD=<generated>
docker compose --profile unique-org up -d --build
```

For high-risk or cache-dependent apps (`stratum-nextcloud`, `overleaf-stratum`, or isolated databases/Valkey):
```bash
docker compose --profile unique-org-dedicated up -d --build
```

### 3.3 Configure NPM Proxy Host (`unique-org`)

Generate the exact headers required by `stratum-apps-gatekeeper`:
```bash
stratum route unique-org api --port 8000 --domain api.corp.example --check
```
In NPM (`http://127.0.0.1:81` via SSH/Tailscale or WARP), point `api.corp.example` to `http://stratum-apps-gatekeeper:8080` and add under **Advanced**:
```nginx
proxy_set_header X-Stratum-Upstream "app-api";
proxy_set_header X-Stratum-Port "8000";
```

---

## 4. Track B: Multi-Organization (`multi-org` / `multi-org-dedicated`)

*(Multi-Org hosting skips `stratum-core/gateway` shared NPM; each organization operates its own sovereign `cloudflared` tunnel directly inside `stratum_<org>_ingress`.)*

### 4.1 Provision Tenant Organization & Island

```bash
stratum org create enterprise-alpha --org-dir /opt/orgs/enterprise-alpha/stratum-org
# Configure CF_TUNNEL_TOKEN and unique TENANT_INGRESS_SUBNET in .env (chmod 600)
cd /opt/orgs/enterprise-alpha/stratum-org
docker compose --profile multi-org --profile cache --profile tunnel up -d
```

### 4.2 Provision Scoped Database & Route

```bash
stratum db create enterprise-alpha api -e postgres
stratum route add enterprise-alpha api \
  -d api.alpha.example \
  -t app-multi-org:8000 \
  --org-dir /opt/orgs/enterprise-alpha/stratum-org
```
*(For Nextcloud `notify_push`, add `--push-target push:7867`.)*

### 4.3 Deploy Tier 3 Workload

```bash
git clone https://github.com/isora-cloud-group/stratum-python.git /opt/orgs/enterprise-alpha/api
cd /opt/orgs/enterprise-alpha/api
cp .env.example .env && chmod 600 .env
# Set TENANT_ORG=enterprise-alpha, TENANT_NETWORK=stratum_enterprise-alpha_internal, CACHE_HOST=valkey
docker compose --profile multi-org up -d --build
```
*(Or use `--profile multi-org-dedicated` to isolate dedicated PostgreSQL/MongoDB and Valkey 8.1 inside `<app>_internal`.)*

---

## 5. Isolation Verification, Rotation, and Erasure

```bash
# 1. Full platform diagnostic & live DNS/gatekeeper probe
stratum doctor --live-probes
/opt/stratum-core/scripts/verify-isolation.sh --mode unique-org --app-container <app-container>

# 2. Verify zero public ports on 0.0.0.0
ss -tulpn | grep -E '0\.0\.0\.0|:::'

# 3. Password rotation & GDPR Art. 17 dry-run / erasure
stratum db rotate-password enterprise-alpha api -e postgres --dry-run
stratum db drop enterprise-alpha api -e postgres --dry-run
stratum org delete enterprise-alpha --org-dir /opt/orgs/enterprise-alpha/stratum-org --dry-run
```
