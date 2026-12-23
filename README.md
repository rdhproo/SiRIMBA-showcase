<div align="center">

# SiRIMBA — Sistem Registrasi Informasi Manajemen Berkas Administrasi

**Sistem Registrasi Informasi Manajemen Berkas Administrasi**  
Faculty of Forestry, Universitas Tanjungpura (FAHUTAN UNTAN)

[![Status](https://img.shields.io/badge/Status-Live%20in%20Production-10b981?style=for-the-badge)](https://sirimba.untan.ac.id)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![HTMX](https://img.shields.io/badge/HTMX-3D72D7?style=for-the-badge)](https://htmx.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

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
- **Live Queue & Notifications**: Powered by **ASGI WebSockets** and **Redis** for instant queue updates, live sidebar counters, and role-scoped in-app notifications.
- **Two-Stage Official Review Flow**: Supports department-level review, document revision requests, rejection with remarks, official numbering with database uniqueness constraints, and post-issuance corrections.

### 3. Official Document Engine & Dual-Storage Cloud Archival
- **In-Browser A4 Print & Official Draft Engine**: Precision-formatted official correspondence templates supporting responsive mobile auto-fit preview and accurate A4 print output.
- **Live Digital Signature Capture**: Integrated canvas signature pad and managed official signatory profiles.
- **Cloud-Backed Document Archival**: Non-blocking asynchronous mirroring to institutional cloud storage for disaster recovery alongside authorized private document delivery.
- **Official Excel Reporting**: On-demand in-memory `.xlsx` administrative reports with official headers and spreadsheet formula-injection protection.

### 4. Institutional Ecosystem Integration & Resilience
- **Campus Single Sign-On (OIDC / OAuth 2.0)**: Centralized institutional authentication with cryptographic token verification, distributed key caching, federated logout, and resilient upstream outage handling.
- **University Directory Integration**: Multi-layer caching and resilience controls for fast student/faculty lookup and autocomplete.
- **Transactional Email Notifications**: Asynchronous notifications via institutional email gateway for critical ticket lifecycle events and account recovery.

### 5. Security, Performance & Quality Engineering
- **Defense-in-Depth Security**: OWASP-aligned security controls including authorized private media access, strict security headers (CSP/HSTS), rate limiting, anti-enumeration responses, BFCache & partial-swap cache protection, and audit logging.
- **60fps Mobile-First UX**: Built with **HTMX**, **Tailwind CSS**, **DaisyUI**, and Vanilla JavaScript (zero jQuery) with GPU-accelerated mobile bottom sheets, smooth Light/Dark theming, Clean URLs, and **WCAG 2.2 AA** accessibility.
- **Automated Verification**: Backed by **848+ automated unit & integration tests** covering workflows, RBAC/IDOR isolation, concurrency, WebSockets, and external integrations.

---

## High-Level Architecture

```mermaid
flowchart TB
    Client["Web & Mobile Browsers (HTMX + WebSocket + Tailwind CSS)"]
    Edge["Reverse Proxy Edge (HTTPS, Rate Limiting, Authorized Media Delivery)"]
    App["Django ASGI Application (Web Workers + Real-Time Channels)"]
    DB[("PostgreSQL (Primary Data & Audit Logs)")]
    Cache[("Redis (Sessions, Caching, Rate Limits, Pub/Sub)")]
    Storage[("Private Document Storage")]
    Campus["University Ecosystem (Campus SSO & Directory APIs)"]
    Cloud["Institutional Cloud Services (Archival Storage & Mail API)"]

    Client --> Edge
    Edge --> App
    App --> DB
    App --> Cache
    App --> Storage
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
| **Backend** | Python, Django, PostgreSQL, OpenPyXL |
| **Real-Time & Caching** | Django Channels (ASGI), Redis, WebSockets |
| **Frontend** | HTMX, Tailwind CSS, DaisyUI, Vite, Vanilla JavaScript, SweetAlert2, Chart.js |
| **Integrations** | OIDC / OAuth 2.0 Campus SSO, University REST APIs, Google Workspace APIs |
| **Infrastructure & Ops** | Linux Server, Nginx Reverse Proxy, Systemd Automation, Automated Off-Site Backups |

---

## Author

**Ridho Prabowo** — Software Engineer (UPA. TIK Universitas Tanjungpura)  
[![GitHub](https://img.shields.io/badge/GitHub-rdhproo-181717?style=flat-square&logo=github)](https://github.com/rdhproo)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-rdhpro-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/rdhpro)
