# Stratum Sovereign Architecture Specification (`v3.1.0`)

> **Official Technical Specification and Architectural Reference**  
> *Version 3.1.0 — Isora Cloud Group (ICG)*  
> *Architect & Copyright Holder: Sandra Gabriela Puerto Torres (SGPT) ([GitHub: @sandra-puerto](https://github.com/sandra-puerto) · [LinkedIn](https://www.linkedin.com/in/sandra-puerto/)) — Unpublished Scientific and Technical Work registered under Law 23 of 1982 and Andean Decision 351 (DNDA Colombia)*

---

## 1. Network Topologies and Kernel Isolation Boundaries

All network isolation in Stratum is enforced using **Docker Linux kernel network namespaces (`internal: true`, `enable_icc: "false"`)** and **netfilter `DOCKER-USER` firewall chains** (`stratum-core/scripts/stratum-firewall.sh`). Stratum never characterizes container networking as hardware or physical isolation.

Every internal bridge declares `internal: true` **strictly in the Compose project that creates it**. Consumer descriptors declare only `external: true` and `name:` (combining `external: true` and `internal: true` in one network block is forbidden).

### 1.1 Universal Topology (1 or N Organizations — Per-Org Bays + Central NPM)

Single-organization and multi-organization deployments follow the identical architecture (`ADR-0006`): each organization operates a decoupled `stratum-org/tunnel/` project and a `stratum-org` router/cache island connected to Central NPM via a dedicated `/28` bay (`stratum_<org>_ingress`, `stratum.role=bay`).

```mermaid
flowchart TD
    CF_EDGE["Cloudflare Edge (7844 TCP/UDP Outbound Only)"]
    ADMIN["Operator (127.0.0.1 / Tailscale 100.64.0.0/10)"]
    TUN["stratum_tunnel (10.201.0.64/26, enable_icc=false)<br/>DOCKER-USER: 7844 TCP/UDP + DNS only"]
    CF_ORG["stratum-org/tunnel/: cloudflared (UID 65532, read_only)"]
    BAY["stratum_&lt;org&gt;_ingress (/28 10.200.0.0/16 pool, internal:true)<br/>2 members only: cloudflared + Central NPM"]
    NPM["Central NPM: stratum-gateway-npm (NPM_DMZ_IP=10.201.0.10)<br/>gateway/ COMPOSE_FILE=docker-compose.yml:docker-compose.bays.yml"]
    ADM_NET["stratum_npm_admin_local (10.201.0.208/28)<br/>enable_icc=false | enable_ip_masquerade=false (:81)"]
    DMZ["stratum_dmz (10.201.0.0/26, internal:true, ip_range: 10.201.0.32/27)"]
    RTR["nginx-org-boundary (allow 10.201.0.10; deny all on :80)<br/>L4 stream forwarder on ROUTER_ORG_IP (:5432 / :27017)"]
    ORG_INT["stratum_&lt;org&gt;_internal (/28 10.200.0.0/16 pool, internal:true)"]
    VK_ORG["stratum-org-&lt;org&gt;-valkey (Valkey 8.1 ACL, 999:1000, read_only)"]
    APP_DEL["delegated App (shared org DB/Valkey prefix)"]
    APP_ISO["isolated Web Only (dual-homed org + app_internal)"]
    APP_PRIV["&lt;app&gt;_internal (/28 internal:true)<br/>Private Postgres / Mongo / Valkey 8.1"]
    DB_L4["stratum-database-nginx (DMZ alias: stratum-database-core)<br/>L4 stream{} enforces deny 10.201.0.10"]
    DB_BLIND["stratum_database_internal (10.201.0.192/28, internal:true)<br/>Postgres 16 (scram-sha-256) + MongoDB 8.0 (rs0)"]
    OUT["stratum_outbound (10.201.0.128/26, enable_icc=false)<br/>Optional Web-Only Egress (--with-outbound)"]

    CF_EDGE <--> TUN <--> CF_ORG --> BAY --> NPM
    ADMIN -.-> ADM_NET --- NPM
    NPM -->|"L7 HTTP/WS"| DMZ --> RTR --> ORG_INT
    ORG_INT --> VK_ORG
    ORG_INT --> APP_DEL
    ORG_INT --> APP_ISO --> APP_PRIV
    RTR -.->|"L4 :5432/:27017"| DMZ --> DB_L4 --> DB_BLIND
    APP_DEL -.-> OUT
    APP_ISO -.-> OUT
```

### 1.2 Ingress & Persistence Packet Sequence (`delegated` Mode)

```mermaid
sequenceDiagram
    autonumber
    participant CF as cloudflared (stratum-org/tunnel)
    participant Bay as stratum_<org>_ingress (/28 bay)
    participant NPM as stratum-gateway-npm (10.201.0.10)
    participant OrgR as nginx-org-boundary (ROUTER_DMZ_IP:80)
    participant App as App Workload (delegated)
    participant CoreL4 as stratum-database-nginx (stratum-database-core)
    participant DB as PostgreSQL 16 / MongoDB 8.0

    CF->>Bay: Tunnel HTTP frame to Central NPM bay interface
    Bay->>NPM: Multiplex host & TLS termination headers
    NPM->>OrgR: Proxy over stratum_dmz (:80 allows NPM_DMZ_IP only)
    OrgR->>App: Proxy HTTP/WS over stratum_<org>_internal (/28 internal:true)
    opt Persistence Query (delegated)
        App->>OrgR: Connect to ROUTER_ORG_IP:5432 or :27017
        OrgR->>CoreL4: Forward raw TCP stream over stratum_dmz
        Note over CoreL4: stream{} executes deny 10.201.0.10 (blocks NPM)
        CoreL4->>DB: Forward over stratum_database_internal
        DB-->>CoreL4: Response (<org>_<service> role)
        CoreL4-->>OrgR: Stream response
        OrgR-->>App: Stream response
    end
```

---

## 2. Deterministic Fixed Plane (`10.201.0.0/16`) & `/28` Daemon Pool (`10.200.0.0/16`, `ADR-0008`)

Every fixed address range is configurable via `.env`. Before deploying on Linux hosts, verify with `ip route show` and `stratum doctor` that host VPC/LAN routes do not collide with `10.200.0.0/16` or `10.201.0.0/16`. Configure `/etc/docker/daemon.json` with `default-address-pools` (`base: "10.200.0.0/16"`, `size: 28`, `live-restore: true`).

| Network Name | Creator / Owner | `internal` | `enable_icc` | IPv4 Allocation | Permitted Members & Rules |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **`stratum_dmz`** | `stratum-core/dmz` | **`true`** | `"true"` | `10.201.0.0/26` (`ip_range: 10.201.0.32/27`) | `stratum-dmz-anchor`, `stratum-gateway-npm` (`10.201.0.10`), `nginx-database`, `nginx-org-boundary`. Static IPs `< .32`; zero workloads or tunnels. |
| **`stratum_tunnel`** | `stratum-core/scripts/init-core-networks.sh` | `false` | `"false"` | `10.201.0.64/26` | `stratum-org/tunnel/` `cloudflared` containers only. `DOCKER-USER` chain `STRATUM-TUNNEL`: Cloudflare `7844/udp,tcp` + DNS only. |
| **`stratum_outbound`** | `stratum-core/scripts/init-core-networks.sh --with-outbound` | `false` | `"false"` | `10.201.0.128/26` | Disabled by default. Web workloads opted into `docker-compose.outbound.yml` only (`DOCKER-USER`: `80/443`, optional SMTP). Never engines or tunnels. |
| **`stratum_database_internal`** | `stratum-core/database` | **`true`** | `"true"` | `10.201.0.192/28` | `postgres`, `mongodb`, `mongodb-init-replicaset`, `nginx-database`. L4 `stream {}` denies `${NPM_DMZ_IP}`. |
| **`stratum_npm_admin_local`** | `stratum-core/gateway` | `false` | `"false"` | `10.201.0.208/28` | `stratum-gateway-npm` only (`enable_ip_masquerade: "false"`, `STRATUM-NPM-ADMIN` `DROP` outbound) for loopback / Tailscale `:81` binding alongside `internal: true` bridges. |
| **`stratum_<org>_ingress`** | `stratum-org/tunnel` (`stratum.role=bay`) | **`true`** | `"true"` | Dynamic `/28` (`10.200.0.0/16`) | Exact 2 members per org: org `cloudflared` and `stratum-gateway-npm` (persisted in `gateway/docker-compose.bays.yml`). |
| **`stratum_<org>_internal`** | `stratum-org` | **`true`** | `"true"` | Dynamic `/28` (`10.200.0.0/16`) | `nginx-org-boundary`, org `valkey`, and `delegated`/`isolated` app web interfaces. |
| **`<app>_internal`** | Tier 3 Workload (`isolated` / `test`) | **`true`** | `"true"` | Dynamic `/28` (`10.200.0.0/16`) | Web, workers/cron/push, and dedicated `postgres` / `mongo` / `valkey` engines. |
| **`stratum_<app>_test_local`** | Tier 3 Workload (`test` only) | `false` | `"false"` | Dynamic `/28` (`10.200.0.0/16`) | `*-test` web service only for loopback `127.0.0.1:<port>` exposure. |

---

## 3. Core Engineering & Verification Mechanisms

### 3.1 Central NPM Bay Reconciliation (`COMPOSE_FILE` Override)
Docker Compose `include:` directives cannot attach new networks to a service defined in another file. Therefore `stratum-core/gateway/.env` sets `COMPOSE_FILE=docker-compose.yml:docker-compose.bays.yml`. Whenever `stratum org create` or `stratum org delete` runs, `stratum-cli` updates `gateway/docker-compose.bays.yml` and runs live `docker network connect`/`disconnect` on `stratum-gateway-npm` so bay attachments survive both recreation and runtime changes (`stratum doctor --reconcile` verifies 2-member bay parity).

### 3.2 Valkey 8.1 Multi-User Prefix ACLs (`ADR-0005`)
Cache containers run `valkey/valkey:8.1-alpine` (BSD-3-Clause) under `user: "999:1000"`, `read_only: true`, `--maxmemory-policy allkeys-lru`, `--save "" --appendonly no`, and `--aclfile`:
- `user default off` (anonymous/default access disabled on shared and prefix-capable stacks; Overleaf `5.5.0` retains password-authenticated `default` without admin commands due to upstream `OVERLEAF_REDIS_PASS` behavior inside private `app_internal`).
- `user healthcheck on >$VALKEY_HEALTHCHECK_PASSWORD -@all +ping` (**exact left-to-right rule order mandatory**: putting `+ping -@all` revokes all commands!).
- Per-service app user (`<org>_<service>`): `-@dangerous -acl -config -module -debug -shutdown -save -bgsave -bgrewriteaof -replicaof -slaveof -keys` plus key-prefix scoping `~<org>_<svc>:* &<org>_<svc>:*` across shared/org buses and prefix-aware workloads (`laravel`, `python`, `node`, `spring`), reloaded live without restarts via `ACL LOAD` / `stratum_acl`.

### 3.3 L4 Persistence Mediation (`deny ${NPM_DMZ_IP}`) & MongoDB `rs0`
- `database/nginx/nginx.conf.template` injects `deny ${NPM_DMZ_IP};` inside `stream {}`, preventing a compromised L7 NPM container from opening raw TCP sessions to `:5432` or `:27017`.
- `mongodb-init-replicaset` (`read_only: true`, `HOME=/tmp`) initializes `rs0` announcing `stratum-database-nginx:27017` centrally or `mongo:27017` inside `<app>_internal`, provisioning `<org>_<service>` credentials via `stdin`.
- PostgreSQL 16 (`scram-sha-256`) revokes `CREATE` on `public` and `ALL ON DATABASE ... FROM PUBLIC`.

### 3.4 Entropy Harvester (`entropy.py`) & `stratum doctor` Diagnostics
- `stratum secret` hashes OS CSPRNG (`os.urandom(64)`), 1,000 `time.perf_counter_ns()` jitter samples, runtime ASLR process state, and optional `--online` atmospheric mixing via HMAC-SHA512 (*offline-by-default*).
- `stratum doctor` audits daemon readiness, pre-flight host route conflicts (`10.200.0.0/16`, `10.201.0.0/16`), `/etc/docker/daemon.json` `/28` + `live-restore`, `/28` >80% IP exhaustion, 2-member bay integrity (`--reconcile`), `internal: true` + `enable_icc=false`, `NPM_ADMIN_BIND` & `test` `127.0.0.1` ports, profile mutual exclusion (rejecting mixed `delegated`/`isolated`/`test`, `*-worker` conflicts, or legacy names), `stratum-firewall.sh verify`, `chmod 600 .env`, and `--live-probes`.
- **Target Linux Host Note:** `DOCKER-USER`, `enable_icc`, `enable_ip_masquerade`, NPM `:81` alongside internal networks, and `daemon.json` `/28` pools are kernel-dependent and must be verified on the production Linux host engine (`verify-isolation.sh` / `stratum doctor --live-probes`).
