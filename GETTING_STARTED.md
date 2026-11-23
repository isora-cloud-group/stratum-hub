# Deployment and Operations Guide: Stratum `v3.1.0`

> Step-by-step Linux host runbook for deploying **Stratum Sovereign Architecture** (universal **1-org or N-org** topology via `stratum-org` + `tunnel/`, Central NPM bays, and Tier 3 `delegated` / `isolated` / `test` workloads).

```mermaid
flowchart TD
    PRE["0. Pre-Flight Route Check + /etc/docker/daemon.json (/28 pool)"] --> NET["1. init-core-networks.sh &amp; stratum-firewall.sh apply"]
    NET --> CORE["2. stratum-core: dmz/ -&gt; database/ -&gt; gateway/ (COMPOSE_FILE bays)"]
    CORE --> ORG["3. Per Org: stratum org create &lt;org&gt; -&gt; tunnel/ -&gt; stratum-org/"]
    ORG --> DB["4. stratum db create &lt;org&gt; &lt;svc&gt; -e [postgres|mongo|valkey] &amp; stratum route add"]
    DB --> APP["5. Deploy Tier 3 Workload (--profile delegated | isolated)"]
    APP --> VER["6. Linux Host Check: verify-isolation.sh &amp; stratum doctor --live-probes"]
```

---

## 1. Host Prerequisites & Pre-Install Network Checks

* **Operating System:** 64-bit Linux (Debian 12+, Ubuntu 22.04/24.04 LTS, Rocky Linux 9+) with netfilter `DOCKER-USER` (`iptables`/`ip6tables`).
* **Docker Engine & Compose:** Docker 24.0+ and Compose Plugin v2.20+.
* **Python Runtime:** Python 3.10+ (for `stratum-cli`, zero pip dependencies).
* **Zero Public Ports (`ADR-0007`):** Never expose services on `0.0.0.0` or `::`.

### 1.1 Pre-Flight Route Collision Check & `/etc/docker/daemon.json`

Before creating networks, verify that `10.200.0.0/16` and `10.201.0.0/16` do **not** overlap existing host, LAN, VPN, or VPC routes (override `.env` CIDRs if they do):
```bash
ip route show
docker network ls
```

Configure Docker's `/28` tenant address pool in `/etc/docker/daemon.json` on the Linux host:
```json
{
  "default-address-pools": [
    { "base": "10.200.0.0/16", "size": 28 }
  ],
  "live-restore": true
}
```
Reload Docker after updating `daemon.json`:
```bash
sudo systemctl restart docker
```

---

## 2. Phase 1: Core Infrastructure (`stratum-core` + `stratum-cli`)

Mandatory startup order: **`scripts/` → `dmz/` → `database/` → `gateway/` → `stratum-org/tunnel/` → `stratum-org/` → workloads**.

```bash
# 2.1 Clone repositories and install stratum-cli
git clone https://github.com/isora-cloud-group/stratum-core.git /opt/stratum-core
git clone https://github.com/isora-cloud-group/stratum-cli.git /opt/stratum-cli
cd /opt/stratum-cli && chmod +x install.sh && sudo ./install.sh

# 2.2 Bootstrap NAT isolated bridges & DOCKER-USER firewall
cd /opt/stratum-core
cp dmz/.env.example dmz/.env && chmod 600 dmz/.env
./scripts/init-core-networks.sh                 # Add --with-outbound if needed later
sudo ./scripts/stratum-firewall.sh apply
sudo ./scripts/stratum-firewall.sh install-systemd

# 2.3 Deploy blind DMZ (10.201.0.0/26, ip_range: 10.201.0.32/27)
(cd dmz && docker compose up -d)

# 2.4 Deploy central persistence & L4 proxy (denies NPM_DMZ_IP)
(cd database && cp .env.example .env && chmod 600 .env)
# Set strong POSTGRES_PASSWORD & MONGO_ROOT_PASSWORD in database/.env (`stratum secret -l 32`)
(cd database && docker compose up -d)

# 2.5 Deploy Central NPM gateway (loads COMPOSE_FILE=docker-compose.yml:docker-compose.bays.yml)
(cd gateway && cp .env.example .env && chmod 600 .env)
# Keep NPM_ADMIN_BIND=127.0.0.1 (SSH forward) or your Tailscale 100.64.x.y IP — NEVER 0.0.0.0!
(cd gateway && docker compose up -d)
```

Verify internal isolation:
```bash
docker network inspect stratum_dmz stratum_database_internal --format '{{.Name}}: {{.Internal}}'
# Expected: true for both networks
```

---

## 3. Phase 2: Provision Universal Organization (`stratum-org` + `tunnel/`)

*(Use this exact flow for both single-organization and multi-organization hosts.)*

```bash
# 3.1 Scaffold organization `.env`, `./tunnel/.env`, and connect bay in Central NPM + gateway/docker-compose.bays.yml
stratum org create acme --org-dir /opt/orgs/acme/stratum-org

# 3.2 Add Cloudflare Tunnel token in /opt/orgs/acme/stratum-org/tunnel/.env (`chmod 600`)
# Generate Valkey healthcheck secret in /opt/orgs/acme/stratum-org/.env (`chmod 600`)

# 3.3 Start tunnel FIRST (creates bay stratum_acme_ingress), then start org island
cd /opt/orgs/acme/stratum-org/tunnel && docker compose up -d
cd /opt/orgs/acme/stratum-org && docker compose up -d

# Ensure Central NPM bay attachment persists (if gateway was started earlier):
stratum doctor --reconcile
```

Access NPM admin (`http://127.0.0.1:81` via SSH port-forward or `http://<tailscale-ip>:81`) and create Proxy Hosts pointing domains to `http://<ROUTER_DMZ_IP>:80` (enable WebSockets where needed).

---

## 4. Phase 3: Provision Persistence, Valkey ACLs & Deploy Workload

### Option A: `delegated` Mode (`laravel`, `python`, `node`, `spring`)
```bash
# 4.1 Provision scoped PostgreSQL/Mongo role + Valkey prefix ACL user (`acme_api` -> `~acme_api:*`)
stratum db create acme api -e postgres
stratum db create acme api -e valkey --org-dir /opt/orgs/acme/stratum-org

# 4.2 Register L7 vhost inside org router
stratum route add acme api \
  -d api.acme.example \
  -t api:8000 \
  --org-dir /opt/orgs/acme/stratum-org

# 4.3 Deploy workload in delegated mode
git clone https://github.com/isora-cloud-group/stratum-python.git /opt/orgs/acme/api
cd /opt/orgs/acme/api && cp .env.example .env && chmod 600 .env
# Populate TENANT_ORG=acme, DB_HOST=nginx-org-boundary (or org router IP), CACHE_USER/PASSWORD/PREFIX
docker compose --profile delegated up -d --build
```

### Option B: `isolated` Mode (`nextcloud`, `overleaf`, or High-Isolation Workloads)
```bash
# Engines (postgres/mongo, valkey) run privately inside <app>_internal (`internal: true`)
git clone https://github.com/isora-cloud-group/stratum-nextcloud.git /opt/orgs/acme/nextcloud
cd /opt/orgs/acme/nextcloud && cp .env.example .env && chmod 600 .env
# Populate TENANT_ORG=acme, DB_PASSWORD, CACHE_PASSWORD, VALKEY_HEALTHCHECK_PASSWORD, NC_ADMIN_PASSWORD
docker compose --profile isolated up -d --build

stratum route add acme nextcloud \
  -d cloud.acme.example \
  -t nextcloud:80 \
  --max-body 0 \
  --org-dir /opt/orgs/acme/stratum-org
```
*(Optional web-only egress: add `-f docker-compose.yml -f docker-compose.outbound.yml`; never attach `test` mode or persistence engines to `stratum_outbound`.)*

### Option C: Local Development / CI (`--profile test`, Loopback `127.0.0.1` Only)
```bash
docker compose --profile test up -d --build
```

---

## 5. Phase 4: Linux Host Verification, Secret Rotation & Erasure

> **Linux Host Verification Required (`ADR-0008`):** Kernel controls (`DOCKER-USER`, `enable_icc=false`, `enable_ip_masquerade=false`, `:81` publish behavior alongside internal bridges, and `/28` `daemon.json` allocation) must be verified on the target Linux host engine (not solely on Docker Desktop).

```bash
# 1. Host firewall, network isolation & live DNS/HTTP probes
sudo /opt/stratum-core/scripts/stratum-firewall.sh verify
/opt/stratum-core/scripts/verify-isolation.sh --org acme
stratum status
stratum doctor --live-probes

# 2. Confirm zero wildcard host listeners (0.0.0.0 or ::)
ss -tulpn | grep -E '0\.0\.0\.0|:::'

# 3. Secret rotation & atomic deprovisioning (dry-run before execution)
stratum db rotate-password acme api -e postgres --dry-run
stratum db drop acme api -e postgres --dry-run
stratum org delete acme --org-dir /opt/orgs/acme/stratum-org --dry-run
```
