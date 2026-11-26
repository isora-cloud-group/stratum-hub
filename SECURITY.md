# Security Policy

**Repository:** `stratum-hub` (Stratum Sovereign Multi-Tenant Architecture Hub)  
**Security Operations:** security@isora.com.co  
**General Inquiries:** contact@isora.com.co  
**Revision:** v3.1.0  
**Status:** Production  

---

## 1. Supported Revisions

Security updates are provided for the following active revisions across the suite (10 repositories):

| Component | Supported Revision | Status |
| :--- | :---: | :--- |
| `stratum-hub` | v3.1.x | Active / Supported |
| `stratum-core` | v3.1.x | Active / Supported |
| `stratum-cli` | v3.1.x | Active / Supported |
| `stratum-org` | v3.1.x | Active / Supported |
| Tier 3 Workloads (`stratum-laravel`, `stratum-python`, `stratum-node`, `stratum-spring`, `stratum-nextcloud`) | v3.1.x | Active / Supported |
| `stratum-overleaf` (`overleaf-stratum`) | v3.2.x | Active / Supported |
| Legacy Platform Baseline (`v1.x` - `v3.0.x` / Redis) | < v3.1 | Migrating / Deprecated |

---

## 2. Vulnerability Reporting

Do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.

Send encrypted or private disclosures to **security@isora.com.co** including:
1. **Vulnerability Classification** (privilege escalation, lateral movement, L4 bypass, port exposure, credential leak, configuration regression).
2. **Affected Component & Repository** (`stratum-hub`, `stratum-core`, `stratum-cli`, `stratum-org`, or specific Tier 3 workload).
3. **Revision / Commit Hash** and minimal deterministic reproduction steps.
4. **Impact Assessment** and suggested remediation (optional).

---

## 3. Response Timelines & Disclosure Protocol

> **Community Best-Effort Notice (No SLA):** Stratum is released freely to the community without commercial support or binding SLAs. The windows below are voluntary, non-binding targets only.

| Stage | Target Window |
| :--- | :--- |
| Initial Acknowledgment | Within 48 hours |
| Severity Assessment & Triage (CVSS v3.1) | Within 7 days |
| Critical Severity Remediation | Immediate priority |
| High Severity Remediation | Within 30 days |
| Medium Severity Remediation | Within 90 days |
| Public Disclosure | Coordinated post-release |

---

## 4. Security Scope

### 4.1 In-Scope Targets
* Compose descriptor errors across all repositories (missing explicit `profiles:`, retired profile leaks, invalid `external: true` + `internal: true` combinations, or missing 1:1 `.env.example` parity).
* Tenant isolation failures, `DOCKER-USER` firewall bypasses, or missing `deny ${NPM_DMZ_IP};` inside `database/nginx/nginx.conf.template` `stream {}`.
* Org router boundary bypasses (`allow ${NPM_DMZ_IP}; deny all;`) or compromised per-org bay attachment (`stratum_<org>_ingress`).
* Zero Public Ports (`0.0.0.0` / `::`) violations or `NPM_ADMIN_BIND` exposure outside loopback / Tailscale `100.64.0.0/10`.
* Valkey 8.1 `--aclfile` weaknesses (including incorrect left-to-right rule order in `healthcheck` `-@all +ping` or cross-prefix key leaks), PostgreSQL/MongoDB role leakage, or container privilege escalation (`cap_drop`, `no-new-privileges`, `read_only`).
* Secrets or `AUDIT*.md` / `AUDITORIA*.md` artifacts tracked in version control.

### 4.2 Out-of-Scope Targets & Explicitly Documented Residual Risks
* Upstream vulnerabilities in third-party images (`postgres`, `mongo`, `valkey`, `nginx`, `alpine`, `cloudflared`, `jc21/nginx-proxy-manager`, `nextcloud`, `sharelatex/sharelatex`; Redis® references are nominative only). See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
* **Central NPM L7 Blast Radius (ADR-0006):** Compromising `stratum-gateway-npm` or its `:81` admin UI exposes L7 HTTP paths across connected org bays (while L4 DB ports remain blocked by `deny ${NPM_DMZ_IP};` and routers drop direct DB access). Mitigate via SSH/Tailscale `:81`, strong credentials, MFA, and network monitoring.
* **Intra-Org Shared Bridge (`--profile delegated`):** Workloads sharing `stratum_<org>_internal` assume operator-managed risk for intra-organization peer traffic; deploy high-risk/untrusted apps in `--profile isolated`.
* Host OS / Docker Engine vulnerabilities or cloud/Cloudflare upstream outages.

---

## 5. Safe Harbor & Operator Baseline
Good-faith security research against your own authorized Stratum deployments (without data destruction, privacy violations, or service degradation) is protected under Safe Harbor.

Operators must maintain: `chmod 600 .env`, `/etc/docker/daemon.json` (`10.200.0.0/16` `/28` + `live-restore: true`), target Linux host `DOCKER-USER` verification (`stratum-firewall.sh` + `verify-isolation.sh`), pre-install host route checks (`ip route`, `stratum doctor`), and encrypted volume backups.

---

## 6. Document Control

| Field | Value |
| :--- | :--- |
| **Repository** | `stratum-hub` |
| **Security Contact** | security@isora.com.co |
| **General Contact** | contact@isora.com.co |
| **Revision** | v3.1.0 |
| **Status** | Production |
| **Classification** | Public Security Policy |
