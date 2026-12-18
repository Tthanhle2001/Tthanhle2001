# AI Nhà Nông (ainhanong.vn) - Engineering Case Study & Delivery Statistics

**Lê Công Thành (Thanh Le)** - Full-stack Web Developer\
BSP Software Services (`2023 - Present`, Intern -> Full-time) · Ho Chi Minh City, Vietnam\
[Portfolio](https://tthanhle2001.github.io/) · [GitHub](https://github.com/Tthanhle2001) · [LinkedIn](https://www.linkedin.com/in/tthanhle2001) · thanhle230290@gmail.com

> **NDA & Public Disclosure Notice**\
> This commercial platform was built and operated in a private company repository under a Non-Disclosure Agreement (NDA). No proprietary source code, internal endpoints, credentials, or confidential business data are disclosed here. All statistics are derived directly from verified WBS/RTM tracking (`v2.14`, aligned with ISO/IEC/IEEE 29148:2018, PMI WBS, and ISTQB standards) and publicly observable production pages.

## Project Overview

* **Production URL:** <https://ainhanong.vn>
* **Role & Ownership:** Full-stack Developer (End-to-End Sole Owner across Public Web, Business Portal, and Super Admin)
* **Delivery Window:** Oct 26, 2026 - Dec 16, 2026 (52 calendar days)
* **WBS / RTM Baseline:** `v2.14` (`16/12/2026`)
* **Primary Stack:** Python, Django 5.2.18, MySQL, Redis, Uvicorn (ASGI / WebSockets), Django Unfold 0.81.0, Vanilla JS/CSS (Zero External CDN Dependencies for Core Charts/Tools)
* **Architecture:** 8 modular Django apps (`core`, `posts`, `pages`, `diseases`, `market`, `directory`, `chat`, `packages`) following a layered `views -> services (writes/side effects) -> selectors (read-only) -> models` pattern

## Delivery Statistics (Verified WBS / RTM)

### 1. Executive Delivery KPIs

| Track / Module Scope | Total Items | DONE | In Progress / TODO / Blocked | Completion Rate | QA Passed | Open Bugs / Reopens |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Public Frontend & Business Portal** | 64 | 64 | 0 | 100.0% | 64 / 64 | 0 |
| **Super Admin (Django Unfold Operations)** | 17 | 17 | 0 | 100.0% | 17 / 17 | 0 |
| **Total Project Delivery** | **81** | **81** | **0** | **100.0%** | **81 / 81** | **0** |

### 2. Breakdown by Functional Domain (81 / 81 Tasks)

| Engineering Domain | Total Tasks | Public / Portal | Super Admin | P0 Critical | Key Deliverables |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **B2B Subscription, Billing & Monetization** | 13 | 9 | 4 | 5 | 2-tier Core + Add-on plans, VietQR billing, AES-256-GCM receipts, Dual-Mode VAT (Manual -> API), contextual Pro recommendations, sponsor analytics |
| **Design System, Navigation & Responsive UI/UX** | 13 | 13 | 0 | 0 | Warm olive-green design system, responsive header/footer redesign, 2-level active sub-nav, desktop/mobile breakpoint hardening |
| **Editorial CMS, Admin Operations & Automation** | 12 | 2 | 10 | 1 | Django Unfold admin, TinyMCE CMS, multi-source article extractor, JSON fast-import tools, dynamic Public Menu auto-discovery & Show/Hide |
| **Technical SEO, Agentic SEO & Web Performance** | 11 | 9 | 2 | 4 | JSON-LD schemas, canonical/sitemap/robots, `/llms.txt` & AI catalog endpoints, HTML minification, query optimization, Lighthouse 100/100 tuning |
| **Agricultural B2B Directory & Business Portal** | 10 | 10 | 0 | 4 | Sector/province directory, business profiles, legal license verification workflow, multi-section Portal CRUD, E2E UX polish |
| **AI Disease Diagnosis, Chatbot & Agri Tools** | 9 | 9 | 0 | 3 | Image-based AI disease diagnosis, symptom AJAX lookup, domain AI chatbot with synonym expansion, 3-tab real-time agricultural calculators |
| **Market Price Pipeline, Charts & Weather Alerts** | 6 | 6 | 0 | 0 | Multi-source price aggregation, 7d/30d inline SVG trend charts, inter-provincial comparison, Canvas PNG sharing, 1-tap price poll, weather-aware alerts |
| **Real-Time Messaging (WebSockets & Media)** | 4 | 3 | 1 | 2 | Bidirectional Business-Admin chat via Uvicorn ASGI WebSockets + Redis Pub/Sub, encrypted attachments, real-time delete/read sync |
| **Application Security, Anti-Spam & Reliability** | 3 | 3 | 0 | 2 | Strict CSP & Permissions-Policy, IP rate limiting & bot fast-block middleware, CAPTCHA on auth flows, Maintenance Mode (503) |
| **Total** | **81** | **64** | **17** | **21** | **100.0% delivered and QA-verified in production** |

### 3. Breakdown by Priority, Work Type & Monthly Velocity

| Dimension | Breakdown |
| :--- | :--- |
| **By Priority** | **P0 - Critical:** 21 (25.9%) · **P1 - High:** 43 (53.1%) · **P2 - Medium:** 17 (21.0%) |
| **By Work Type** | **New Features:** 45 (55.6%) · **Enhancements:** 26 (32.1%) · **Change Requests (CR):** 5 (6.2%) · **Security, Performance & Bug Fixes:** 5 (6.2%) |
| **By Monthly Completion** | **Oct 2026:** 16 items · **Nov 2026:** 31 items · **Dec 2026 (through Dec 16):** 34 items |
| **Automated Verification** | **292+ automated Django tests** passing on clean MySQL across core, posts, diseases, market, directory, chat, and packages |

## Problem & Technical Constraints

Vietnamese farmers, agribusinesses, and B2B suppliers needed a unified, mobile-first agricultural platform that combines AI disease diagnostics, real-time market price intelligence, and a monetized B2B directory. Engineering constraints included:

* **Strict Data Protection:** Business contact details (tax codes, phone numbers, emails), legal verification documents, payment proofs, and VAT PDFs required encryption at rest while remaining searchable and strictly isolated against IDOR attacks.
* **High-Performance Mobile Delivery:** Rural agricultural users rely on mobile networks, requiring minimal payload sizes, zero heavy third-party chart/script bloat, strict CSP compliance (zero inline scripts/handlers), and fast MySQL query execution.
* **Operational Simplicity & Zero-Downtime Monetization:** Subscription downgrades had to preserve public SEO URLs without 404 errors, while billing expiration, renewal reminders, and VAT invoicing needed safe manual-to-API operational controls without brittle external webhook dependencies.

## Engineering Contributions & System Highlights

### 1. B2B Subscription Engine, VietQR Billing & Dual-Mode VAT Invoicing

* Designed a **2-tier Core + Add-on** subscription architecture (`Free` permanent default, `Pro Monthly`, `Pro Yearly`, and `AI & Disease Sponsor Add-on`) acting as a Single Source of Truth for quotas across 7 Business Portal modules.
* Engineered concurrency-safe order approval (`select_for_update()`), chained renewal stacking (extending `ends_at` from the latest active subscription), environment-isolated VietQR payment generation, 24-hour unpaid order auto-expiration, and real-time Redis entitlement cache invalidation on `transaction.on_commit`.
* Built **AES-256-GCM encrypted private storage** for transfer receipts (auto-normalized to `.webp`) and VAT PDFs, plus a **Dual-Mode VAT Invoice architecture** that operates manually by default and automatically locks manual PDF uploads once valid e-invoice API credentials are enabled.
* Implemented SEO-safe downgrade handling (blocking only new creations over quota without deleting or 404-ing existing public pages), IP-deduplicated impression/click analytics, B2B quote requests (RFQ) with masked PII for Free plans, and contextual Pro business recommendations on news articles using a 100-point scoring selector.

### 2. AI Disease Diagnosis, Agricultural Chatbot & Interactive Calculators

* Built image-based crop and aquaculture disease diagnosis workflows paired with AJAX tag/symptom filtering and a domain-specific AI chatbot backed by Vietnamese synonym groups, fuzzy scoring, and miss-type logging (`ChatLog`) for continuous accuracy tuning.
* Delivered an interactive **3-tab Agricultural Calculator Suite (`/cong-cu/`)** with real-time URL-hash state (`#pha-thuoc`, `#phan-bon-npk`, `#tinh-lai`) covering pesticide dilution, NPK single-fertilizer blending (auto-deducting 18% N from DAP 18-46-0), and break-even profit modeling linked directly to live market prices.

### 3. Market Price Aggregation, Inline SVG Charts & Weather-Aware Alerts

* Built a multi-source scraping and normalization pipeline aggregating agricultural and seafood prices with official source citations.
* Engineered **7-day / 30-day trend charts** using pure inline SVG + interactive tooltips (zero external charting CDN), inter-provincial price spread comparisons, client-side **Canvas 2D PNG card export** with Web Share API support, and an atomic 1-tap weekly market sentiment poll (`F() + 1` with 24-hour IP deduplication).
* Implemented regional weather snapshots coupled with a rule-based seasonal pest/disease alert engine (`SeasonRule`) filtered by month, region, and live weather conditions.

### 4. Real-Time Business-Admin Chat & B2B Directory Portal

* Shipped bidirectional real-time messaging between verified businesses and Super Admins over **Uvicorn ASGI WebSockets** with Redis Pub/Sub fan-out, real-time read receipts, synchronized message deletion, media gallery filtering, and WebP/document malware-signature validation.
* Built the full B2B Directory and self-service Business Portal with encrypted PII fields + SHA-256 `blind_index` lookups, legal business-license verification gating, multi-branch quota policies, and business-submitted disease article moderation.

### 5. Security Hardening, Technical/Agentic SEO & Performance Engineering

* Hardened the application layer with custom middlewares enforcing strict `Content-Security-Policy`, `Permissions-Policy`, upload memory/field caps, CSRF enforcement on rich-text uploads, IP rate limiting (`429 Too Many Requests` with `Retry-After`), fast `403` scanner/bot blocking, CAPTCHA on sensitive account flows, and `503` Maintenance Mode with staff bypass.
* Optimized database and frontend performance: replaced `LEFT OUTER JOIN + DISTINCT` directory searches with `Exists(OuterRef('pk'))` and 300s count caching (cutting query count from 14 to 7 and response time by \~90% on filtered searches), enforced explicit image `width`/`height` attributes to eliminate CLS, added HTML minification, and tuned pages to achieve **100/100 Lighthouse scores** locally.
* Built full Technical & Agentic SEO infrastructure: dynamic canonical sitemaps, structured JSON-LD (`Organization`, `WebSite`, `NewsArticle`, `BreadcrumbList`, `WebApplication`, `FAQPage`), `/llms.txt`, `/.well-known/ai-catalog.json`, `/.well-known/agent-card.json`, Markdown twin endpoints (`index.md`), and dynamic Admin-managed Public Menu auto-discovery (`PublicMenuItem`) with strict route-leak prevention.

## Verified Production Outcome

* **100% Scope Completion:** Delivered all **81 / 81 tracked WBS/RTM items** (64 Public/Portal, 17 Super Admin) with **100% QA pass rate** and **0 reopened defects** in 52 days.
* **Operational Autonomy:** Equipped content editors and admins with JSON fast-import tools for news and diseases, 1-click order approval and revenue charts (with formula-injection-safe CSV export), manual subscription sync/renewal reminders, and zero-code public header menu Show/Hide controls.

## How Reviewers Can Verify This Work

1. **Live Production Platform:** Explore <https://ainhanong.vn>, including live market price charts (`/gia-nong-san/`), AI disease diagnosis (`/tra-cuu-benh/chan-doan-hinh-anh/`), interactive calculators (`/cong-cu/`), B2B directory & pricing (`/danh-ba/`, `/danh-ba/bang-gia/`), and Agentic SEO endpoints (`/llms.txt`, `/sitemap.xml`, `/robots.txt`).
2. **Portfolio & Profile:** [tthanhle2001.github.io](https://tthanhle2001.github.io/) · [github.com/Tthanhle2001](https://github.com/Tthanhle2001).
3. **Technical Deep-Dive:** Available during interviews to walk through the layered Django architecture, AES-256-GCM + blind-index encryption design, WebSocket/Redis pub-sub flow, concurrency-safe subscription renewals, and query/SEO optimization tradeoffs.