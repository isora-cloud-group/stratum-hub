# CLAUDE.md — Architecture Directives and Guidelines for AI Assistants

> *“Isolation by design, not by discipline”*

## 1. Repository Overview
`stratum-hub` serves as the central directory, navigable catalog, and master architectural reference for the **Stratum Sovereign Multi-Tenant Architecture** suite. It acts as the integration anchor for all satellite repositories and containerized workloads operated under **Isora Cloud Group (ICG)**.

---

## 2. Inviolable Architectural Invariants
Any technical modification or code proposed for the Stratum ecosystem must unconditionally respect:

1. **Zero Public Ports (`0.0.0.0` Prohibited):** No service may bind `0.0.0.0`, `::`, or public NICs. Two explicit, audited exceptions apply under `ADR-0007`: `NPM_ADMIN_BIND` in `--profile unique-org` (loopback `127.0.0.0/8`/`::1`, Tailscale `100.64.0.0/10`, or omitted via tunnel override) and optional `127.0.0.1` binding strictly inside the `standalone` dev profile.
2. **Linux Network Namespaces & `DOCKER-USER` Firewall:**
   - All internal bridges (`stratum_dmz`, `stratum_database_internal`, `stratum_gateway_internal`, `stratum_applications`, `stratum_<org>_ingress`, `stratum_<org>_internal`, `<app>_internal`) enforce `internal: true` solely where created (never combined with `external: true`).
   - Egress (`stratum_egress`, optional `stratum_outbound`) uses `enable_icc: "false"` and idempotent kernel `DOCKER-USER` rules. Describe this strictly as kernel network namespace and firewall isolation (never "physical").
3. **Layer-4 Persistence Mediation & Least Privilege:** Database engines (`postgres:16-alpine` with `scram-sha-256`, `mongo:8.0`) are never attached directly to `stratum_dmz` or `stratum_applications`. Access uses L4 proxy mediation (`stratum-database-nginx` / `stratum-apps-gatekeeper`) and dedicated `<org>_<service>` roles with `REVOKE ALL ON DATABASE ... FROM PUBLIC`.
4. **Explicit Scenario Profiles (`ADR-0006`):** Every scenario-specific service declares explicit `profiles:` (`multi-org`, `multi-org-dedicated`, `unique-org`, `unique-org-dedicated`, `standalone`). No unprofiled workload services; no `all` profile.
5. **Dedicated Sovereign Valkey (`ADR-0005`):** Sovereign caches use `valkey/valkey:8.1-alpine` (BSD-3-Clause), UID `999:1000`, `read_only: true`, `--maxmemory-policy allkeys-lru`, and `--aclfile` disabling `CONFIG`, `MODULE`, `DEBUG`, `SHUTDOWN`. Mention Redis® only nominatively for RESP compatibility.
6. **Zero External Runtime Dependencies in `stratum-cli`:** The administrative CLI executes exclusively using the Python 3.10+ standard library.
7. **Deterministic Slugs:** All organization and project identifiers validate against:
   `^[a-z][a-z0-9-]{0,31}$` (and unique-org aliases match `^app-[a-z0-9][a-z0-9-]{0,48}$`).

---

## 3. Canonical Organizational Links
When referencing Stratum repositories in documentation or automated responses, always use official organizational links:
* Central Directory: `https://github.com/isora-cloud-group/stratum-hub`
* Control Plane: `https://github.com/isora-cloud-group/stratum-cli`
* Base Platform: `https://github.com/isora-cloud-group/stratum-core`
* Tenant Island: `https://github.com/isora-cloud-group/stratum-org`
* Python Workload: `https://github.com/isora-cloud-group/stratum-python`
* Node.js Workload: `https://github.com/isora-cloud-group/stratum-node`
* Java/Spring Workload: `https://github.com/isora-cloud-group/stratum-spring`
* PHP/Laravel Workload: `https://github.com/isora-cloud-group/stratum-laravel`
* LaTeX/Overleaf Workload: `https://github.com/isora-cloud-group/overleaf-stratum`
* Cloud/Nextcloud Workload: `https://github.com/isora-cloud-group/stratum-nextcloud`

---

## 4. Tone and Style Directives
* **Formal Technical Register:** Avoid emojis, informal phrasing, or marketing rhetoric. Maintain a disciplined, professional systems engineering register.
* **Unified Terminology:** Enforce standard technical terms: *isolation by design*, *four-tier zero-trust topology*, *L4 stream proxy*, *kernel hardening*, *unprivileged containers*, *topological island*, *tenant*, *workloads*.
* **Diagram Standards:** Maintain Mermaid diagrams vertically oriented (`flowchart TD`) with concise, clean node labels and no embedded link pollution.

---

## 5. Legal Attribution and Authorship
* **Lead Architect & Copyright Holder:** Sandra Gabriela Puerto Torres (SGPT)
* **Distributor & Brand:** Isora Cloud Group (ICG) — `https://isora.com.co`
* **License:** Apache License, Version 2.0 (Apache-2.0)
