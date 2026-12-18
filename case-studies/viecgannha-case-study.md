# Engineering Case Study — Việc Gần Nhà (`viecgannha.vn`)

**Lê Công Thành (Thanh Le)** — Core Full-stack Web Developer\
BSP Software Services (`2023 – Present`) · Ho Chi Minh City, Vietnam\
[Portfolio](https://tthanhle2001.github.io/) · [GitHub](https://github.com/Tthanhle2001) · [LinkedIn](https://www.linkedin.com/in/tthanhle2001) · thanhle230290@gmail.com

> **NDA & Public Disclosure Notice**\
> `viecgannha.vn` was developed and operated in a private commercial repository under a Non-Disclosure Agreement (NDA). No proprietary source code, internal admin routes, credentials, or confidential business records are disclosed in this document. All delivery metrics below are verified directly against the project's ISO/IEC/IEEE 29148 & PMI WBS/RTM tracker (`v2.2`, updated `2026-12-18`) and publicly observable production functionality.

---

## Executive Summary

**Việc Gần Nhà** ([viecgannha.vn](https://viecgannha.vn)) is a location-based recruitment marketplace connecting job seekers and employers across Vietnam. As a **Core Full-stack Developer**, I delivered **251 of 391 tracked WBS/RTM items (64.2% of total project scope · 64.4% of completed scope)**—with **249 sole-owned** and **2 co-owned** deliverables, achieving **100% completion (251/251 DONE & QA CLOSED)** across both the public marketplace and internal Super Admin operations.

* **Production URL:** <https://viecgannha.vn>
* **Role:** Core Full-stack Web Developer (Schema Design, Backend Services, Frontend UI/UX, Trust & Safety, Admin Operations)
* **Primary Stack:** Python 3.12, Django 5.2, MySQL 8.0, Redis, Django Channels (ASGI / WebSockets), Django Templates, TinyMCE / CKEditor 5, `django-rosetta` (i18n), Docker Compose
* **Architecture Pattern:** Layered **Service–Selector** architecture (thin views, read-optimized `selectors/`, transactional `services/` wrapped in `transaction.atomic()`) across 16 modular Django apps

---

## Verified Delivery Breakdown (WBS / RTM v2.2)

### 1. Ownership by Module

| Module | Project Total | Project DONE | My Completed Tasks | Share of Total Scope | Ownership Breakdown |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Public** (Candidate & Employer Portals) | 207 | 206 | **119** | **57.5%** | 119 sole-owned |
| **Super Admin** (Operations & Moderation) | 184 | 184 | **132** | **71.7%** | 130 sole-owned · 2 co-owned |
| **Total (`viecgannha.vn`)** | **391** | **390** | **251** | **64.2%** | **249 sole · 2 co-owned (100% DONE)** |

### 2. Breakdown by Work Type & Priority

| Dimension | Category | Public | Super Admin | Total | Share of My Delivery |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Type** | Feature (New Capability) | 46 | 53 | **99** | 39.4% |
|  | Enhancement (Optimization / UX) | 28 | 40 | **68** | 27.1% |
|  | CR (Change Request) | 30 | 37 | **67** | 26.7% |
|  | Bug (Defect Resolution) | 15 | 2 | **17** | 6.8% |
| **Priority** | `P0 - Critical` | 40 | 29 | **69** | 27.5% |
|  | `P1 - High` | 39 | 101 | **140** | 55.8% |
|  | `P2 - Medium` | 40 | 2 | **42** | 16.7% |

> **83.3% (209 / 251)** of my delivered items were **`P0 - Critical`** or **`P1 - High`** core business, billing, security, and operational capabilities.

### 3. Breakdown by Engineering Domain

| Engineering Domain | Public | Super Admin | Total | `P0 - Critical` |
| :--- | :---: | :---: | :---: | :---: |
| Candidate Portal, CV Builder & Job Discovery | 26 | 20 | **46** | 6 |
| Trust, Safety, Fraud Detection & Security | 16 | 23 | **39** | 18 |
| UI/UX Redesign, Responsive, SEO & Performance | 30 | 4 | **34** | 9 |
| Real-time Chat, Notifications & AI Chatbot | 18 | 13 | **31** | 7 |
| Billing, Subscriptions, VietQR & Credits | 10 | 17 | **27** | 22 |
| Database Schema, PII Encryption & Core Data | 5 | 22 | **27** | 5 |
| Employer Portal & Recruitment Workflow | 10 | 13 | **23** | 2 |
| Super Admin Operations & Vietnamese Localization | 0 | 12 | **12** | 0 |
| General Platform Features & Maintenance | 4 | 8 | **12** | 0 |
| **Total** | **119** | **132** | **251** | **69** |

---

## Problem & Technical Constraints

Building a production recruitment marketplace at scale introduced five core engineering constraints:

1. **Strict PII Protection:** Candidate and recruiter contact details (phone numbers, personal names, chat content) required application-level encryption at rest without breaking profile lookups or messaging UX.
2. **Auditable Revenue & Quota Integrity:** Employer job-posting slots, paid contact-unlock credits, and VietQR/subscription orders needed atomic transactions, immutable audit trails, and zero risk of negative balances or double-processing.
3. **Trust & Safety Against Recruitment Spam:** Direct messaging and public job postings needed automated anti-fraud rules, blocked-phone screening, report-based auto-hiding, and company business-license verification.
4. **Multi-Role Authorization:** Distinct permission boundaries across Super Admins, Company Admins, Recruiter Staff (scoped strictly to assigned jobs), and Candidates—enforced at the service layer rather than relying solely on view decorators.
5. **Performance & Multi-Device UX:** High-traffic job discovery, employer dashboards, and authentication screens had to stay lightweight (WebP media compression, HTML minification, responsive desktop/tablet/mobile layouts) and SEO-ready.

---

## Core Engineering Contributions

### 1. Relational Schema Design & Data Integrity (`27 tasks`)

* Co-designed and expanded the relational MySQL 8.0 schema across recruitment, billing, chat, moderation, and recommendation domains.
* Enforced application-layer **PII encryption** (`EncryptedCharField` / `EncryptedTextField`) on sensitive user and chat fields, UUID identifiers for CV documents, composite indexes, and strict transactional boundaries.

### 2. Billing, Subscriptions, VietQR & Contact-Unlock Credits (`27 tasks · 22 P0`)

* Engineered employer subscription plans, order management, **VietQR bank-transfer payment flows** with admin notification on receipt submission, and automated expiration handling.
* Implemented atomic **contact-unlock credit deduction** (`transaction.atomic()`) paired with immutable **Payment Audit Logs** and explicit payment state transitions (`Pending → Processing → Success / Failed / Refunded`).

### 3. Trust, Safety, Fraud Detection & Security Hardening (`39 tasks · 18 P0`)

* Built rule-based anti-spam and anti-scam moderation (`FraudRule`, `FraudAlert`, `BlockedPhone`, `ChatRestriction`) blocking prohibited job edits/publications and suspicious chat activity.
* Implemented company verification workflows (certification upload, auto-approval with manual admin override & rejection notifications), report-threshold auto-hiding, CAPTCHA & brute-force protection (`django-axes`), and HTTPS reverse-proxy CSRF/cookie hardening (`CSRF_TRUSTED_ORIGINS`, `SECURE_PROXY_SSL_HEADER`).

### 4. Real-time Chat, Notifications & AI Assistant (`31 tasks`)

* Built multi-role Candidate–Employer–Admin messaging combining **Django Channels WebSockets (RedisChannelLayer)** with **Redis-versioned HTTP polling** for reliable delivery and unread-count synchronization.
* Added multi-file WebP attachment uploads, message recall synchronization, read/unread notification states, and an integrated header AI chatbot entry point.

### 5. Candidate & Employer End-to-End Workflows (`69 tasks`)

* **Candidate Experience (`46 tasks`):** Built and refined job search/filtering, interactive job detail pages, CV builder with clean PDF export, Google OAuth onboarding with rate-limited activation resend, and personalized job/company recommendations.
* **Employer Portal (`23 tasks`):** Built employer dashboard analytics (views, applications, pipeline status), job posting/drafting with strict salary/skill validation, sequential application & interview state transitions (`ApplicationStatusLog`), and staff-scoped permissions.

### 6. UI/UX Redesign, Responsive Engineering, SEO & Performance (`34 tasks`)

* Redesigned all 4 authentication screens (Candidate & Employer Login/Signup) into balanced 2-column layouts with synchronized CAPTCHA refresh and ecosystem partner banners (scoped CSS, UTM tracking, `rel="noopener noreferrer sponsored"`).
* Optimized media uploads to `.webp` (≤ 100 KB), resolved an HTML minifier inline-tag whitespace bug (`viecgannha/html_minify.py`), configured SEO/bot metadata management in Admin, and tuned responsive layouts across desktop (Mac 13"+), tablet (iPad Mini), and mobile (iPhone SE / 16 Pro Max) using `<picture>` hero assets and `<details>`/`<summary>` footer accordions.

### 7. Super Admin Operations & Localization (`132 Admin tasks total`)

* Delivered **71.7% of the entire Super Admin portal**, covering account/company/candidate/application/payment/chat/SEO management, manual scan triggers for expired jobs & recommendations, and full Vietnamese localization across admin views.

---

## Verified Outcomes & Impact

* **251 / 391 WBS/RTM tasks delivered (64.2% of entire platform)** with **100% completion rate (251/251 DONE & QA CLOSED)**.
* **83.3% P0/P1 concentration** (69 Critical + 140 High), reflecting direct ownership of mission-critical billing, security, anti-fraud, and core marketplace flows.
* **16 modular Django apps** maintained cleanly with `manage.py check` passing (`0 issues`), zero pending internal migrations, and automated unit tests covering critical flows.

---

## How Reviewers Can Verify This Work

1. **Live Production Platform:** [viecgannha.vn](https://viecgannha.vn) (public job search, job detail, authentication flows, blog, and responsive mobile/desktop UI).
2. **Full Cross-Project Portfolio:** [tthanhle2001.github.io](https://tthanhle2001.github.io/) · [GitHub Profile](https://github.com/Tthanhle2001).
3. **Technical Deep-Dive:** Available in interviews to walk through Service–Selector architecture, encrypted PII handling, atomic credit/subscription ledgers, Redis-versioned chat polling, and rule-based fraud detection.