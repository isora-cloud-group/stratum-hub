# Stratum Sovereign Architecture Specification

> **Official Technical Specification and Architectural Reference**  
> *Version 3.0.0 — Isora Cloud Group (ICG)*  
> *Architect & Copyright Holder: Sandra Gabriela Puerto Torres (SGPT) ([GitHub: @sandra-puerto](https://github.com/sandra-puerto) · [LinkedIn](https://www.linkedin.com/in/sandra-puerto/)) — Unpublished Scientific and Technical Work registered under Law 23 of 1982 and Andean Decision 351 (DNDA Colombia)*

---

## 1. Network Topologies and Kernel Isolation Boundaries

All network isolation in Stratum is enforced at the Linux kernel level using **Docker network namespaces (`internal: true`, `enable_icc: "false"`)** and **netfilter `DOCKER-USER` firewall chains** (`scripts/stratum-firewall.sh`). Stratum never describes this separation as physical hardware isolation.

Every internal bridge network declares `internal: true` **strictly in the Compose project that creates it**. Consuming application descriptors declare only `external: true` and `name:` (combining `external: true` and `internal: true` is prohibited across all repositories).

### 1.1 Mono-Organization Topology (`unique-org` and `unique-org-dedicated`)

```mermaid
flowchart TD
    CF_EDGE["Cloudflare Edge<br/>(7844 TCP/UDP)"]
    ADMIN["Operator<br/>(127.0.0.1 / Tailscale 100.64.0.0/10 / WARP)"]
    EGRESS["stratum_egress (NAT, enable_icc=false, 172.30.10.0/24)<br/>Cardinality: 1 cloudflared container"]
    CF["stratum-gateway-cloudflared (UID 65532, read_only)"]
    GW_NET["stratum_gateway_internal (internal: true)<br/>Cardinality: 2 (cloudflared + NPM)"]
    NPM["stratum-gateway-npm<br/>(http_top.conf strips external routing headers)"]
    DMZ_NET["stratum_dmz (internal: true, 172.16.0.0/24)<br/>Anchor (UID 65534) + NPM + Gatekeeper + L4 Proxy"]
    GK["stratum-apps-gatekeeper (UID 101, read_only)<br/>:8080 allow DMZ + whitelist ^app-[a-z0-9-]+$<br/>:5432,:27017 static L4 -> stratum-database-core"]
    APPS_NET["stratum_applications (internal: true, 172.30.12.0/24)"]
    APP_STD["App Web (unique-org)<br/>alias: app-&lt;project&gt;"]
    APP_DED["App Web (unique-org-dedicated)<br/>alias: app-&lt;project&gt;"]
    APP_PRIV["&lt;app&gt;_internal (internal: true)<br/>Private Postgres / Mongo / Valkey 8.1 ACL"]
    DB_NGINX["stratum-database-nginx<br/>(DMZ alias: stratum-database-core)"]
    BLIND["stratum_database_internal (internal: true)<br/>Postgres 16 (scram-sha-256) + Mongo 8.0 (rs0)"]
    OUT["stratum_outbound (Optional, off by default)<br/>enable_icc=false, DOCKER-USER 80/443 only"]

    CF_EDGE <--> EGRESS <--> CF --> GW_NET --> NPM --> DMZ_NET --> GK --> APPS_NET
    ADMIN -.-> NPM
    APPS_NET --> APP_STD
    APPS_NET --> APP_DED --> APP_PRIV
    APP_STD -->|":5432 / :27017"| GK --> DMZ_NET --> DB_NGINX --> BLIND
    APP_STD -.->|"Only if --outbound"| OUT
```

### 1.2 Multi-Organization Topology (`multi-org` and `multi-org-dedicated`)

```mermaid
flowchart TD
    CF_EDGE["Cloudflare Edge (Independent Tenant Accounts)"]
    EGRESS["stratum_egress (NAT, enable_icc=false)<br/>Isolated cloudflared containers per organization"]

    subgraph TenantOrg ["stratum-org Island (--profile multi-org,cache,tunnel)"]
        CF_ORG["stratum-tunnel-&lt;org&gt; (UID 65532)"]
        ING_ORG["stratum_&lt;org&gt;_ingress (internal: true)<br/>Exact 2 members: cloudflared + nginx-org-boundary"]
        RTR["stratum-org-&lt;org&gt;-nginx<br/>(HTTP allow TENANT_INGRESS_SUBNET; L4 stream egress)"]
        INT_ORG["stratum_&lt;org&gt;_internal (internal: true)"]
        VK_ORG["stratum-org-&lt;org&gt;-valkey<br/>(Valkey 8.1 ACL, UID 999, read_only)"]
        W_STD["Tier 3 App (multi-org)"]
        W_DED["Tier 3 Web (multi-org-dedicated)"]
        APP_PRIV["&lt;app&gt;_internal (internal: true)<br/>Dedicated DB + Valkey 8.1"]

        CF_ORG --> ING_ORG --> RTR --> INT_ORG
        INT_ORG --> VK_ORG
        INT_ORG --> W_STD
        INT_ORG --> W_DED --> APP_PRIV
    end

    DMZ["stratum_dmz (internal: true)"]
    DB_NGINX["stratum-database-nginx (alias: stratum-database-core)"]
    BLIND["stratum_database_internal (internal: true)<br/>Postgres 16 + Mongo 8.0"]

    CF_EDGE <--> EGRESS <--> CF_ORG
    RTR -.->|"Split-Horizon L4 :5432 / :27017"| DMZ --> DB_NGINX --> BLIND
```

### 1.3 Persistence Packet Sequence (`unique-org` Gatekeeper Chaining)

```mermaid
sequenceDiagram
    participant W as Tier 3 App (stratum_applications)
    participant DNS as Docker DNS (127.0.0.11)
    participant GK as stratum-apps-gatekeeper (Dual-Homed L4)
    participant DMZ as stratum_dmz (internal: true)
    participant CORE as stratum-database-nginx (stratum-database-core)
    participant DB as PostgreSQL 16 / MongoDB 8.0 (blind)

    W->>DNS: Resolve 'stratum-database-nginx'
    DNS-->>W: Return IP of stratum-apps-gatekeeper on stratum_applications
    W->>GK: TCP SYN :5432 (or :27017)
    GK->>DMZ: Forward raw TCP stream to stratum-database-core:5432
    DMZ->>CORE: Deliver stream to stratum-database-nginx
    CORE->>DB: Final TCP connection over stratum_database_internal
    DB-->>CORE: Wire response
    CORE-->>GK: Wire response
    GK-->>W: Established session (dedicated <org>_<service> role)
```

---

## 2. Formal Subnet, Firewall, and Ownership Specification

| Network Name | Owner (Declares Driver) | `internal` | `enable_icc` | IPAM Subnet | Permitted Members |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **`stratum_egress`** | `stratum-core/scripts/init-core-networks.sh` | `false` | `"false"` | `172.30.10.0/24` | `cloudflared` containers only (exact cardinality `1` in `unique-org`). `DOCKER-USER` allows only `7844/udp,tcp` to Cloudflare + authorized DNS; drops private/CGNAT/metadata/host-local traffic. |
| **`stratum_gateway_internal`** | `stratum-core/gateway` (`unique-org`) | **`true`** | `"true"` | Dynamic | Strictly 2 members in `unique-org`: `stratum-gateway-cloudflared` and `stratum-gateway-npm`. |
| **`stratum_dmz`** | `stratum-core/dmz` | **`true`** | `"true"` | `172.16.0.0/24` | `dmz-anchor`, `npm`, `stratum-apps-gatekeeper`, `nginx-database`, `nginx-org-boundary`. Zero workloads, zero `cloudflared`. |
| **`stratum_database_internal`** | `stratum-core/database` | **`true`** | `"true"` | Dynamic | `postgres`, `mongodb`, init containers, `nginx-database`. Zero external egress. |
| **`stratum_applications`** | `stratum-core/applications` (`unique-org`) | **`true`** | `"true"` | `172.30.12.0/24` | `stratum-apps-gatekeeper` and web services of `unique-org*` apps (`app-<project>` alias). Zero DB/Valkey engines, zero `cloudflared`. |
| **`stratum_<org>_ingress`** | `stratum-org` (`multi-org`) | **`true`** | `"true"` | `${TENANT_INGRESS_SUBNET}` | Exact 2 members per org: `cloudflared` and `nginx-org-boundary`. |
| **`stratum_<org>_internal`** | `stratum-org` (`multi-org`) | **`true`** | `"true"` | Dynamic | `nginx-org-boundary`, org `valkey`, and org workloads. |
| **`<app>_internal`** | Tier 3 Workload (`*-dedicated`, `standalone`) | **`true`** | `"true"` | Dynamic | App web/workers/cron/push and dedicated `postgres` / `mongo` / `valkey` engines. |
| **`stratum_outbound`** | `stratum-core/scripts/init-core-networks.sh --with-outbound` | `false` | `"false"` | `172.30.20.0/24` | Disabled by default. Explicitly approved web services only. Never engines, never `cloudflared`. `DOCKER-USER`: `80/443` TCP (+ `587/465` only if enabled). |
| **`stratum_<app>_standalone_local`** | Tier 3 Workload (`standalone` only) | `false` | `"false"` | Dynamic | Standalone web container only, so Docker Engine 29.x publishes `127.0.0.1:<port>` locally while engines stay confined in `<app>_internal`. |

---

## 3. Core Engineering Mechanisms

### 3.1 Automated MongoDB Replica Set Reconfiguration
When MongoDB 8.0 operates inside `internal: true` persistence or private workload subnets, `mongodb-init-replicaset` (running under `read_only: true` with `HOME=/tmp`) initializes `rs0`:
- **Central (`stratum-core/database`):** announces `host: "stratum-database-nginx:27017"`. In `unique-org`, `stratum-apps-gatekeeper` advertises the `stratum-database-nginx` alias inside `stratum_applications` so drivers transparently chain L4 connections without exposing MongoDB directly.
- **Dedicated / Standalone (`*-dedicated`, `standalone`):** announces `host: "mongo:27017"` inside `<app>_internal` (`internal: true`) using keyfile auth and least-privilege `readWrite` app credentials delivered via `stdin`.

### 3.2 Entropy Harvester & Secret Generation (`entropy.py`)
`stratum-cli` generates database passwords and Valkey secrets using `hmac.new(..., digestmod=hashlib.sha512)` mixing four **implemented** software/OS entropy inputs:
1. OS kernel CSPRNG (`os.urandom(64)`).
2. High-resolution CPU clock delta micro-jitter (`1,000` samples via `time.perf_counter_ns()`).
3. Runtime ASLR heap/process metadata (`id(object())`, `os.getpid()`, `time.time_ns()`, hostname).
4. Optional `--online` HTTPS atmospheric seed mixing via Open-Meteo (*offline-by-default* to eliminate external OpSec leakage in air-gapped hosts), encoded through unbiased rejection sampling.

### 3.3 Valkey 8.1 Hardening (`ADR-0005`)
Every cache/queue container executes `valkey/valkey:8.1-alpine` under `user: "999:1000"` (`valkey`), `read_only: true`, `--maxmemory-policy allkeys-lru`, `--save "" --appendonly no`, and `--aclfile /tmp/users.acl` (`umask 077`, `chmod 600`) revoking `-acl -config -module -debug -shutdown -save -bgsave -bgrewriteaof -replicaof -slaveof` from `default`. Healthchecks execute `REDISCLI_AUTH` with `valkey-cli ping`.

### 3.4 Dynamic Gatekeeper & Org Boundary Routing
* **Unique-Org Gatekeeper (`stratum-apps-gatekeeper`):** Evaluates `geo $remote_addr $stratum_from_dmz` pre-rewrite (`403 Forbidden` to callers outside `stratum_dmz`), requires `X-Stratum-Upstream` matching `^app-([a-z0-9][a-z0-9-]{0,48})$`, restricts `X-Stratum-Port` to `{80, 3000, 7867, 8000, 8080}`, and resolves upstream IPs via `127.0.0.11 valid=10s`. NPM's `http_top.conf` strips client-sent routing headers before Proxy Host injection.
* **Multi-Org Boundary (`stratum-org`):** `nginx-org-boundary` restricts HTTP ingress strictly to `allow ${TENANT_INGRESS_SUBNET}; deny all;`, serves modular `conf.d/*.conf` managed atomically (`nginx -t` + rollback + `nginx -s reload`) by `stratum route add` (including `--push-target` for Nextcloud), and resolves container aliases via `127.0.0.11`.

### 3.5 Platform Security Diagnostics (`stratum doctor`)
`stratum doctor` implements deterministic `[PASS]` / `[FAIL]` / `[INFO]` checks across 10 domains (exiting non-zero on any `[FAIL]`):
1. Docker daemon availability and Stratum Core directory/config discovery.
2. `Internal: true` enforcement across DMZ, database blind net, `gateway_internal`, `stratum_applications`, org ingress/internal nets, and `<app>_internal`.
3. `stratum_egress` (`enable_icc=false`, `cloudflared`-only, exact cardinality `1` in `unique-org`), `gateway_internal` (max/exact 2 members), and `stratum_outbound` (`enable_icc=false`, 0 engines, 0 `cloudflared`).
4. Persistence engine confinement (zero `postgres`, `mongodb`, `valkey`, or legacy `redis` containers attached to `stratum_dmz` or `stratum_applications`).
5. Zero Public Ports audit via `ipaddress` (`0.0.0.0` and `::` rejected; `NPM_ADMIN_BIND` restricted to loopback `127.0.0.0/8`, `::1`, or Tailscale `100.64.0.0/10`; app host bindings valid only on `127.0.0.1` in `standalone`).
6. Incompatible Compose profile detection (`all`, `multi-org` + `unique-org`, `standalone` + production, or mixed `standard` + `dedicated` within the same Compose project).
7. Kernel `DOCKER-USER` firewall verification via `scripts/stratum-firewall.sh verify` (Linux root hosts; `[INFO]` on non-Linux/unprivileged contexts).
8. Linux kernel `vm.overcommit_memory` telemetry.
9. Secret `.env` file permissions (`chmod 600` / `0400` on POSIX hosts).
10. Backup directory writability plus optional `--live-probes` (in-container `cloudflared` DNS non-resolution and gatekeeper `403`/`400` enforcement).
