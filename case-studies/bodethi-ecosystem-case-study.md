# Engineering Case Study: Bộ Đề Thi & Bộ Đề Thi Các Năm Ecosystem

**Lê Công Thành (Thanh Le)** — Full-stack Web Developer\
BSP Software Services (`2023 – Present`, Intern → Full-time) · Ho Chi Minh City, Vietnam\
[Portfolio](https://tthanhle2001.github.io/) · [GitHub](https://github.com/Tthanhle2001) · [LinkedIn](https://www.linkedin.com/in/tthanhle2001) · thanhle230290@gmail.com

> **NDA & Public Disclosure Notice**\
> All commercial systems below were built and operated in private company repositories under Non-Disclosure Agreements (NDA). No proprietary source code, internal admin paths, credentials, or confidential business data are disclosed here. All figures reflect verified WBS/RTM delivery tracking (`v3.14`, Feb 2026 – Dec 2026) and publicly observable production sites.

## 1. Executive Delivery Summary

Across the 3-site **Bộ Đề Thi** online exam preparation & AI grading ecosystem (`bodethi.vn`, `bodethicacnam.com`, `bodethicacnam.vn`), I served as the **Core Full-stack Developer**, delivering **156 out of 180 tracked WBS/RTM tasks (86.7%)** with a **100% QA pass rate** (`155` solo-owned + `1` co-owned).

| Scope Dimension | My Verified Delivery | Total Ecosystem Scope | Ownership Share | QA Status |
| :--- | :---: | :---: | :---: | :---: |
| **Public (Frontend & User Portal)** | **104** | 117 | **88.9%** | 100% PASSED |
| **Super Admin (Management & Backend)** | **52** | 63 | **82.5%** | 100% PASSED |
| **Total Ecosystem Delivery** | **156** | **180** | **86.7%** | **100% PASSED** |

### Delivery Breakdown by Work Type & Priority

| Dimension | Breakdown across 156 Completed Tasks |
| :--- | :--- |
| **By Type** | **70 Features** (44.9%) · **38 Enhancements** (24.4%) · **35 Change Requests** (22.4%) · **13 Bug Fixes** (8.3%) |
| **By Priority** | **44 P0 – Critical** (28.2%) · **70 P1 – High** (44.9%) · **41 P2 – Medium** (26.3%) · **1 P3 – Low** (0.6%) — **73.1% high/critical impact** |
| **Primary Stack** | Python, Django 5.2 (3-tier `views / selectors / services / models`), Spring Framework (AI Grading API & UI), MySQL, `django-compressor`, Automated Test Suites |

### Delivery Breakdown by Engineering Pillar

| Engineering Pillar | Public Tasks | Admin Tasks | Total Tasks | Share |
| :--- | :---: | :---: | :---: | :---: |
| **1. AI Grading System (Spring API & UI, Quota Ledger)** | 19 | 29 | **48** | 30.8% |
| **2. Multi-Domain SEO, Web Performance & Agentic Browsing** | 27 | 4 | **31** | 19.9% |
| **3. Core Exam Platform, Multi-Repo Sync & Admin Operations** | 24 | 5 | **29** | 18.6% |
| **4. Public Portal UI/UX, Responsive Design & Partner Monetization** | 24 | 4 | **28** | 17.9% |
| **5. Auth, PII Security, Email Verification & Exam Moderation** | 10 | 10 | **20** | 12.8% |
| **Total** | **104** | **52** | **156** | **100.0%** |

## 2. Three-Site Production Architecture

Rather than maintaining three fragmented codebases, the ecosystem is architected around clear domain roles, strict SEO boundaries, and environment-driven multi-host configuration:

| Live Production Site | Architectural Role | SEO & Canonical Policy | Engineering Highlights |
| :--- | :--- | :--- | :--- |
| **[bodethicacnam.com](https://bodethicacnam.com)** | **Primary SEO Domain** (Upstream Core) | Full indexing, self-canonical `.com`, dynamic `/sitemap.xml` (HTTP 200), dedicated SEO category routes | Shared upstream Django 5.2 codebase, host-specific SMTP (`hotro@bodethicacnam.com`), **120+ automated tests** |
| **[bodethicacnam.vn](https://bodethicacnam.vn)** | **Regional Mirror Domain** | Environment-controlled mirror SEO headers (`MIRROR_SEO_HOSTS`), separate production database | Synchronized from `.com` via safe `rsync` pipeline preserving `.env` & media, host-specific SMTP (`hotro@bodethicacnam.vn`), independent partner ad mapping |
| **[bodethi.vn](https://bodethi.vn)** | **Satellite Product & App Showcase** | Strict Satellite SEO: index `/` only (self-canonical), subpages `noindex, follow` without cross-canonical, `/sitemap.xml` HTTP 410 Gone | Standalone Django repo with offline `django-compressor`, unified **White Glass** UI design system, Lark Mail SMTP (`hotro@bodethi.vn`), **34 automated tests** |

## 3. Detailed Engineering Contributions

### 3.1 AI Grading System — Spring Framework API, UI & Immutable Quota Ledger (`48 tasks`)

* **Cross-Framework Architecture:** Built and integrated the **Spring Framework automated AI grading API and user/admin UI** alongside the Django 5.2 exam portals, supporting automated essay/exam grading workflows for students and staff.
* **Quota Pricing & Financial Integrity:** Engineered configurable grading-quota pricing tables, user package purchase flows, and an **immutable quota ledger** tracking top-ups, deductions, and audit history across user and super-admin views.
* **Operational Control:** Delivered super-admin portals for managing exam sets, grading sessions, user quota histories, and role-based access across the grading lifecycle.

### 3.2 Multi-Domain SEO, Web Performance & Agentic Browsing (`31 tasks`)

* **100/100/100/100 PageSpeed Insights (Mobile & Desktop over HTTP/1.1):** Eliminated render-blocking bottlenecks by building critical inline CSS bundles (`home-bundle.min.css`), purging unused stylesheets, converting images to responsive `.webp` variants with `fetchpriority="high"`, and replacing above-the-fold font icons with inline `<svg aria-hidden="true">` while deferring non-critical icon fonts.
* **Multi-Domain SEO Governance:** Implemented clean SEO category URLs (`/de-thi-...`), dynamic sitemaps, `JSON-LD` structured data, and a dedicated `SatelliteSeoMiddleware` on `bodethi.vn` that keeps dynamic `robots`/`canonical` tags safely outside `django-compressor` blocks.
* **Agentic Browsing Readiness (`4/4` checks):** Published machine-readable discovery endpoints (`/.well-known/ard.json`, `Agentmap:` directives in `/robots.txt`) and verified clean crawler accessibility without leaking private or staging routes.

### 3.3 Core Exam Platform, Multi-Repo Sync & Admin Operations (`29 tasks`)

* **Layered Django Architecture:** Standardized code organization into `views/ → services/ → selectors/ → models/`, ensuring business logic stays decoupled from HTTP handlers and queries remain optimized (`select_related`, composite indexes).
* **Multi-Site Codebase Synchronization:** Designed a deterministic synchronization workflow between `bodethicacnam.com` and `bodethicacnam.vn`—including deterministic accent-free SEO slug generation so exam URLs remain 1-to-1 consistent across independent databases.
* **Download & Exam Attempt Flows:** Built exam code issuance/revocation, timed exam attempts, PDF preview containers, keyword filtering (`q`), and automated regression test coverage.

### 3.4 Public Portal UI/UX, Responsive Design & Partner Monetization (`28 tasks`)

* **Unified White Glass Design System (`bodethi.vn`):** Standardized all 6 public subpages (`/exam/`, `/exam/<slug>/`, `/product/`, `/news/`, `/news/<slug>/`, `/privacy-policy/`, `/contact/`) under a shared `.bdt-page-header` White Glass component, full-ratio homepage banners, and high-contrast card layouts.
* **Conversion-Focused Auth Redesign:** Redesigned the `/login/` and `/register/` split-screen pages into a modern 3-tier airy benefits panel—tailored to Forest Green White Glass on `bodethi.vn` and Warm Amber / Deep Navy on `bodethicacnam.com` & `.vn`—with responsive mobile stacking and dynamic host-based support links.
* **App Showcase & Partner Ad System:** Unified `"Xem Demo"` (YouTube) and App Store / Google Play CTAs with pixel-locked inline SVG alignment, and deployed scoped 2-column partner ad partials (`rel="noopener sponsored"`) mapped cleanly per domain without bloating homepage CSS.

### 3.5 Auth, PII Security, Email Verification & Exam Moderation (`20 tasks`)

* **PII Encryption & Access Hardening:** Protected sensitive user attributes (`email`, `phone`) via **Fernet encryption** (`EncryptedEmailField` / `EncryptedPhoneField`), enforced `@staff_member_required` + `@require_POST` + CSRF on state-changing admin routes, and applied `X-Robots-Tag: noindex, nofollow` across all auth, profile, and moderation endpoints.
* **Signed Email Verification & Rate Limiting:** Built CAPTCHA-protected registration, `TimestampSigner` email activation links (`30-minute` TTL), and per-email / per-IP resend cooldowns backed by resilient HTML email delivery (`try/except` isolated from HTTP 500s).
* **User Exam Submission & Private Media Moderation:** Built the end-to-end community exam contribution pipeline (`/profile/submit-exam/`, `/profile/my-exams/`, admin approval queue) with **magic-byte file validation** (`.pdf`/`.doc`/`.docx` ≤ 15 MB), server-side HTML sanitization against Stored XSS, daily pending quotas inside `transaction.atomic()`, and `PrivateExamStorage` serving unapproved files strictly to staff or the submitting owner.

## 4. How Reviewers Can Verify This Work

1. **Live Production Sites:** [bodethi.vn](https://bodethi.vn) · [bodethicacnam.com](https://bodethicacnam.com) · [bodethicacnam.vn](https://bodethicacnam.vn) (including public Google PageSpeed Insights checks on Mobile and Desktop).
2. **GitHub & Portfolio:** [github.com/Tthanhle2001](https://github.com/Tthanhle2001) · [tthanhle2001.github.io](https://tthanhle2001.github.io/).
3. **Technical Walkthroughs:** Available during interviews covering multi-domain SEO governance, Fernet PII encryption, private media moderation, immutable quota ledgers, and HTTP/1.1 performance tuning.