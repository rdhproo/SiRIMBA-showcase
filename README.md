<div align="center">

# SiRIMBA — Sistem Registrasi Informasi Manajemen Berkas Administrasi

**Sistem Registrasi Informasi Manajemen Berkas Administrasi**  
Faculty of Forestry, Universitas Tanjungpura (FAHUTAN UNTAN)

[![Status](https://img.shields.io/badge/Status-Live%20in%20Production-10b981?style=for-the-badge)](https://sirimba.untan.ac.id)
[![Python](https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.2-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-Channels%20%26%20Cache-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![HTMX](https://img.shields.io/badge/HTMX-v4-3D72D7?style=for-the-badge)](https://htmx.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

[Live Portal](https://sirimba.untan.ac.id) • [Architecture](#high-level-architecture) • [Key Features](#key-features) • [UI Showcase](#ui-showcase)

</div>

---

> **Repository Notice:**  
> The source code for **SiRIMBA** is maintained in a **private repository** as an institutional production system for the Faculty of Forestry, Universitas Tanjungpura. This repository serves as a public **case study, feature summary, and high-level architecture showcase**.

---

## Overview

**SiRIMBA** digitizes the end-to-end administrative letter and document workflow for students, lecturers, and administrative staff at the Faculty of Forestry, Universitas Tanjungpura.

Prior to SiRIMBA, correspondence requests relied on manual paper submissions, fragmented spreadsheets, and physical follow-ups across four separate administrative divisions. SiRIMBA consolidates **28 standardized administrative services** into a single, real-time, mobile-first web platform—covering dynamic submission, multi-stage verification, official A4 document generation, digital signature capture, real-time status tracking, and cloud-backed archival.

---

## Key Features

### 1. Multi-Division Service Catalog & Dynamic Wizard
- **28 Standardized Services** across **4 Administrative Divisions**: Academic Affairs (11), Student Affairs & Alumni (6), General Affairs / Administration (7), and Human Resources (4).
- **Schema-Driven Dynamic Forms**: Each service dynamically adapts its input fields, team/delegation repeaters, and required PDF attachments without hardcoding per-letter views.
- **Public Ticket Tracking**: Applicants can track submission progress and verify letter statuses through a clean, zero-clutter interface.

### 2. Real-Time Multi-Role Workdesk
- **Role-Based Access Control (RBAC)** with strict active-role session isolation across 9 distinct roles (applicants, department reviewers, division operators, and faculty administrators).
- **Live Queue & Notifications**: Powered by **Django Channels (ASGI)** and **Redis** for instant WebSocket queue updates, live sidebar counters, and role-scoped in-app notifications.
- **Two-Stage Official Review Flow**: Supports department-level review, document revision requests, rejection with remarks, official numbering with database uniqueness constraints, and post-issuance corrections.

### 3. Official Document Engine & Dual-Storage Cloud Archival
- **In-Browser A4 Print & Official Draft Engine**: Precision-formatted official correspondence templates supporting responsive mobile auto-fit preview and 100% accurate A4 print output.
- **Live Digital Signature Capture**: Integrated canvas signature pad and managed official signatory profiles.
- **Tiered Cloud Archival & Self-Healing**: Non-blocking asynchronous mirroring to **Google Drive API v3** combined with transparent on-demand local recovery (*self-healing*) and automated cloud-verified local cache pruning for lean disk footprint.
- **Official Excel Reporting**: On-demand in-memory `.xlsx` administrative reports with official headers and formula-injection protection.

### 4. Institutional Ecosystem Integration & Resilience
- **Campus SSO (OpenID Connect / OAuth 2.0)** with RS256 JWKS caching, RP-Initiated Logout, Backchannel Logout, and an automatic **Circuit Breaker** failover to local backup credentials if upstream SSO experiences downtime.
- **University Directory API Integration**: Multi-layer resilience (persistent database snapshots, Redis caching, and circuit breaker) for real-time student/faculty lookup and autocomplete.
- **Transactional Email Gateway**: Asynchronous notifications via **Gmail API (OAuth 2.0)** for critical ticket lifecycle events and account recovery.

### 5. Security, Performance & Quality Engineering
- **Defense-in-Depth Security**: OWASP-aligned controls including private media serving via Nginx `X-Accel-Redirect`, strict Content Security Policy (CSP), CSRF & brute-force rate limiting, anti-enumeration Stealth 404 responses, BFCache & HTMX cache-poisoning prevention, and ISO 27001-aligned audit logging.
- **60fps Mobile-First UX**: Built with **HTMX v4**, **Tailwind CSS v4**, **DaisyUI v5**, and Vanilla JS (zero jQuery) with Pure-GPU mobile bottom sheets, zero-flicker Light/Dark theme transitions, Clean URLs, and **WCAG 2.2 AA** accessibility.
- **Automated Verification**: Backed by **848+ automated Django unit & integration tests** covering workflows, RBAC/IDOR isolation, concurrency, WebSockets, and cloud integrations.

---

## High-Level Architecture

```mermaid
flowchart TB
    Client["Web & Mobile Browsers (HTMX v4 + WebSocket + Tailwind v4)"]
    Edge["Nginx Reverse Proxy (HTTPS / HTTP2 / HTTP3, Rate Limiting, X-Accel-Redirect)"]
    App["Django 5.2 ASGI Application (Gunicorn + Uvicorn Workers, Django Channels)"]
    DB[("PostgreSQL (Primary Data & Audit Trail)")]
    Cache[("Redis (Sessions, Cache, Rate Limits, Channels Pub/Sub)")]
    Storage[("Local Private Storage (Hot Cache & Signatures)")]
    Campus["University Ecosystem (Campus SSO OIDC & Academic Directory APIs)"]
    Cloud["Google Workspace APIs (Drive API v3 Archival & Gmail API OAuth2)"]

    Client --> Edge
    Edge --> App
    App --> DB
    App --> Cache
    App --> Storage
    Edge -.->|"Authorized Internal Media"| Storage
    App --> Campus
    App --> Cloud
```

---

## UI Showcase

> *Screenshots below use public landing views and anonymized/dummy data.*

| Desktop — Light Mode | Desktop — Dark Mode |
| :---: | :---: |
| ![Landing Page Light](screenshots/landing-light.png) | ![Landing Page Dark](screenshots/landing-dark.png) |

| Service Catalog & Tracking | Mobile-First Responsive View |
| :---: | :---: |
| ![Service Catalog](screenshots/katalog-layanan.png) | ![Mobile View](screenshots/mobile-view.png) |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.14, Django 5.2, PostgreSQL 15+, OpenPyXL, `uv` |
| **Real-Time & Caching** | Django Channels 4, Redis, Gunicorn + Uvicorn ASGI Workers |
| **Frontend** | HTMX v4, Tailwind CSS v4, DaisyUI v5, Vite 8, Vanilla JS, SweetAlert2, Chart.js |
| **Integrations** | OIDC / OAuth 2.0 Campus SSO, University REST APIs, Google Drive API v3, Gmail API v1 |
| **Infrastructure & Ops** | Ubuntu 24.04 LTS, Nginx Mainline, Systemd Services & Timers, Automated Off-Site DB Backups |

---

## Author

**Ridho Prabowo, S.Kom.** — Software Engineer (UPA. TIK Universitas Tanjungpura)  
[![GitHub](https://img.shields.io/badge/GitHub-rdhproo-181717?style=flat-square&logo=github)](https://github.com/rdhproo)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-rdhpro-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/rdhpro)
