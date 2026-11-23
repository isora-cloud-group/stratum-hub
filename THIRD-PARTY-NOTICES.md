# Third-Party Notices & Upstream Container Licenses — Stratum Suite

> **Informational Notice — Not Legal Advice:**  
> Stratum itself (the architecture documentation, CLI orchestrator, Docker Compose descriptors, and automation tooling conceived by Sandra Gabriela Puerto Torres / Isora Cloud Group) is distributed under the **Apache License, Version 2.0 (Apache-2.0)**. Deploying Stratum pulls and executes upstream container images published by independent third-party maintainers under their own licenses.  
>  
> This document inventories declared upstream licenses without offering legal opinions or formal compliance determinations. Any organization planning commercial hosted or managed services should have flagged entries (`[LEGAL-REVIEW-REQUIRED]`) reviewed by qualified intellectual property counsel.

---

## 1. Core Infrastructure, Edge & Persistence Images

| Upstream Image / Project | Role in Stratum | Declared Upstream License | Commercial Managed Hosting Note |
| :--- | :--- | :--- | :--- |
| **`valkey/valkey:8.1-alpine`** | Sovereign in-memory cache, locking & broker | **BSD-3-Clause** (Linux Foundation) | Permissive OSI license. Replaces source-available Redis >= 7.4 (RSALv2/SSPLv1/AGPLv3). |
| **`postgres:16-alpine`** | Relational persistence engine | **PostgreSQL License** (Permissive) | Permissive. Preserve upstream notices. |
| **`mongo:8.0`** | Document store (`rs0`) | **SSPL v1** | **[LEGAL-REVIEW-REQUIRED — HIGH]:** SSPL v1 Section 13 attaches strong copyleft/source-disclosure conditions when providing database functionality as a third-party hosted or managed service. |
| **`nginx:1.28-alpine`** | L4 stream proxy & per-org L7 boundary router | **BSD-2-Clause** | Permissive. |
| **`jc21/nginx-proxy-manager:2.12.3`** | Central L7 multiplexer & admin UI (`stratum-core/gateway`) | **MIT** *(bundles OpenResty / Certbot / Node components)* | Review bundled OS/Certbot package notices if redistributing derived images. |
| **`cloudflare/cloudflared:2026.2.0`** | Outbound Zero Trust Tunnel client (`stratum-org/tunnel`) | **Apache-2.0** | Permissive code license; subject to Cloudflare service terms. |
| **`alpine:3.21`** | Minimal utility/init container base | **MIT** *(system userland includes BusyBox GPLv2 and musl MIT)* | Standard Alpine distribution obligations if redistributing binary rootfs images. |

---

## 2. Tier 3 Workload Base Images & Applications

| Upstream Image / Project | Stratum Repository | Declared Upstream License | Commercial Managed Hosting Note |
| :--- | :--- | :--- | :--- |
| **`serversideup/php:8.4-fpm-nginx-alpine`** | `stratum-laravel` | **GPL-3.0** *(image definitions; PHP 3.01 / Alpine / Nginx)* | Review if redistributing prebuilt derived images externally rather than building on target hosts. |
| **`composer:2.8`** | `stratum-laravel` (build stage) | **MIT** | Build-stage only. |
| **`node:22-alpine`** | `stratum-node`, `stratum-laravel` (build) | **MIT** | Permissive runtime/build base. |
| **`python:3.12-slim`** | `stratum-python` | **PSF-2.0** *(Debian Bookworm Slim userland)* | Permissive language license; underlying Debian packages carry mixed GPL/MIT/BSD terms. |
| **`eclipse-temurin:21-jre-alpine`** | `stratum-spring` | **GPLv2 + Classpath Exception** | Classpath Exception isolates proprietary/Apache-2.0 JVM application code from GPL copyleft. |
| **`maven:3.9-eclipse-temurin-21-alpine`** | `stratum-spring` (build stage) | **Apache-2.0** + Temurin | Build-stage only. |
| **`nextcloud:31-apache`** | `stratum-nextcloud` | **AGPL-3.0** *(plus `notify_push` / `previewgenerator` AGPL-3.0)* | **[LEGAL-REVIEW-REQUIRED — MEDIUM/HIGH]:** Network users of modified AGPL-3.0 software gain corresponding source rights; commercial use of "Nextcloud" marks is governed by the Nextcloud Trademark Policy. |
| **`sharelatex/sharelatex:5.5.0`** | `stratum-overleaf` (`overleaf-stratum`) | **AGPL-3.0** *(plus TeX Live LPPL/GPL/public domain)* | **[LEGAL-REVIEW-REQUIRED — MEDIUM/HIGH]:** Modified SaaS/managed offerings trigger AGPL-3.0 source availability obligations; "Overleaf" marks remain governed by Overleaf Trademark Policy. |

---

## 3. Nominative Trademark Fair Use Notice

References to **Redis®** appear solely in a **nominative, descriptive context** when noting historical ADRs (`ADR-0003`) or client driver wire-protocol compatibility (`phpredis`, `redis-py`, `spring-boot-starter-data-redis`, `OVERLEAF_REDIS_*`, `REDIS_HOST_USER`) against **Valkey™** (`RESP2`/`RESP3`). All third-party trademarks belong exclusively to their respective owners.
