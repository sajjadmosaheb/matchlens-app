<div align="center">

<img src="assets/logo.svg" alt="MatchLens Logo" width="88" height="88" />

# MatchLens (مچ‌لنز)

**Next-Generation Football Analytics, Statistical Modeling & Real-Time Post-Match Verification Platform**

[![Live Web App](https://img.shields.io/badge/Live%20Web%20%26%20PWA-matchlens.sajjadmosaheb.ir-10B981?style=for-the-badge&logo=googlechrome&logoColor=white)](https://matchlens.sajjadmosaheb.ir)
[![Download Android APK](https://img.shields.io/badge/Download%20Android%20APK-v2.3.0-3DDC84?style=for-the-badge&logo=android&logoColor=black)](https://github.com/sajjadmosaheb/matchlens-app/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20PWA%20%7C%20Android%208%2B-38BDF8?style=for-the-badge)](#download--install)
[![Version](https://img.shields.io/badge/Release-v2.3.0-FBBF24?style=for-the-badge)](./CHANGELOG.md)

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#key-capabilities">Capabilities</a> •
  <a href="#visual-tour">Screenshots</a> •
  <a href="#system-architecture">Architecture</a> •
  <a href="#download--install">Download APK</a> •
  <a href="#access-tiers">Plans</a> •
  <a href="./CHANGELOG.md">Changelog</a>
</p>

</div>

---

## Overview

**MatchLens (مچ‌لنز)** is a production-grade football analytics and statistical forecasting platform built to turn raw match telemetry into transparent, verifiable insights.

Rather than relying on black-box guesses, MatchLens models every upcoming fixture using **xG-blended Dixon-Coles goal distributions**, **Negative Binomial count models across 53 full-match and half-by-half indicators**, **dual-source data cross-checking (`FotMob × SofaScore / ESPN Opta`)**, and **automated real-time post-match verification** that scores every single prediction against official full-time statistics.

> **Note:** This public repository serves as the official **MatchLens showcase, documentation hub, issue tracker, and signed Android APK distribution portal**. The core backend & modeling engine is maintained in a private repository.

<p align="center">
  <img src="assets/screenshots/01-landing-desktop.png" alt="MatchLens Desktop Landing Page" width="100%" />
</p>
<p align="center"><sub><b>Full-Viewport Desktop Experience:</b> Custom illustrated stadium backdrop, interactive Three.js 3D football, instant Persian/English search across 375 verified clubs & national teams, and live Jalali/Tehran clock.</sub></p>

---

## Key Capabilities

### 1. Advanced Statistical Modeling Engine
- **xG-Blended Dixon-Coles Model (`ρ = -0.10`):** Corrects low-score correlation (`0-0`, `1-0`, `0-1`, `1-1`) while blending **60% Expected Goals (`xG`) + 40% Actual Goals** with **exponential time-decay** (90-day half-life) and **League Strength Normalization** to handle cross-division matchups accurately.
- **5-Bucket Multi-Context Aggregation:** Combines Home-at-Home & Away-at-Away (`55%`), cross-venue form (`25%`), and up to 10 recent Head-to-Head (`H2H`) meetings within the last 2 years (`20%`, with a `1.5×` same-venue boost).
- **53 Full-Match, 1st-Half & 2nd-Half Indicators:** Powered by **Negative Binomial / Poisson discrete count distributions** and **Q1–Q3 interquartile ranges**, covering Goals, Shots, Shots on Target, Corners, Throw-Ins, Fouls, Offsides, and Yellow/Red Cards — both combined and team-specific per half.
- **Automatic League Tier-1 Filtering & High-Safety Margin:** Automatically classifies competitions into Tiers 1–3, filters noisy metrics on lower-tier leagues, and badges high-margin statistical edges (`حاشیه امن بالا`).
- **5 Separate Raw Statistical Tables:** Complete match-by-match raw data inspection with `Full Match | 1st Half | 2nd Half` period filtering.

### 2. Dual-Source Data Verification & Real-Time Post-Match Reconciliation
- **Cross-Provider Verification (`FotMob × SofaScore / ESPN Opta`):** Cross-checks recent match telemetry across independent data providers and surfaces clear discrepancy warnings on borderline metrics.
- **Instant Full-Time Verification:** Reads directly from live match pages (bypassing slow team-page CDN caches) so official scores and all 53 indicators verify within minutes of the final whistle — with exact numerical deltas (`Diff`) and overall accuracy percentage (`accuracy_pct`).
- **Global DB Caching & Cross-User Propagation:** Engineered with Single-Flight request coalescing and persistent PostgreSQL shared caches (`shared_predictions`, `match_results`, `shared_league_fixtures`) so every match is scraped **once globally**; verifying a finished match instantly updates accuracy scores across all users who analyzed it.

### 3. Explore World Leagues, Favorites & Smart Guards
- **Explore 13 Curated Leagues:** Browse upcoming fixtures sorted soonest-first across Top 5 European Leagues, UEFA Champions/Europa/Conference Leagues, Persian Gulf Pro League, AFC Champions League Elite, Saudi Pro League, Eredivisie, and Liga Portugal — with collapsible league cards, multi-select checkboxes, and **Batch Analysis with live skeleton progress**.
- **375-Team Bilingual Catalog (`<5ms`):** Instant Persian & English autocomplete with strict Club vs. National team separation.
- **Intervening-Match & Duplicate Locks:** Prevents stale predictions when a team has an earlier upcoming match, auto-syncs analyzed matches into the **Watchlist** (auto-expiring at kickoff), and includes a **Finished-Match Stats Inspector** for recent results.
- **Full-Page Analysis Replay & Interactive Statistical Guides (`ⓘ`):** Every saved prediction opens as a dedicated full-page report with clickable `ⓘ` tooltips explaining every statistical metric, formula, and interpretation.

### 4. Mobile-First Web, PWA & Native Android App
- **Native Android App (Kotlin, API 26–35):** Crisp **vector Splash Screen** with gradient `MATCHLENS` branding, hardware-accelerated WebGL (Three.js 3D), persistent encrypted cookies, pull-to-refresh, offline fallback, and **Firebase-free native end-of-match push notifications** (`WorkManager` every 30 minutes).
- **Mobile-First Web & PWA:** Floating Bottom Glass Dock, live Jalali/Tehran (`UTC+3:30`) header clock & match countdown badges, logout confirmation dialog, and branded custom error pages (`401 / 403 / 404 / 500 / 502`).

---

## Visual Tour

<table>
  <tr>
    <td width="68%" valign="top">
      <img src="assets/screenshots/02-analyzer-workspace.png" alt="MatchLens Analyzer Workspace" width="100%" />
      <p align="center"><sub><b>Analyzer Workspace:</b> Sticky left history panel with live kickoff countdowns, 3D match analyzer, and automated Favorite Teams fixtures feed.</sub></p>
    </td>
    <td width="32%" valign="top">
      <img src="assets/screenshots/06-mobile-analyzer.png" alt="MatchLens Mobile UI" width="100%" />
      <p align="center"><sub><b>Mobile-First UI (390px):</b> Clean compact header, live Jalali clock bar, 3D football hero, and Floating Bottom Glass Dock.</sub></p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/screenshots/04-prediction-detail-modal.png" alt="Full Match Analysis & Post-Match Verification" width="100%" />
</p>
<p align="center"><sub><b>Full Match Analysis & Verification Report:</b> Tehran kickoff countdown, Dixon-Coles 1X2 probabilities, xG/BTTS/Confidence KPIs, 53 statistical items with Q1–Q3 ranges, and complete post-match accuracy diff table.</sub></p>

<p align="center">
  <img src="assets/screenshots/03-history-and-countdown.png" alt="History, Accuracy & Calibration Dashboard" width="100%" />
</p>
<p align="center"><sub><b>History, Accuracy & Calibration Dashboard:</b> Multi-criteria sorting (kickoff time, accuracy %, confidence %), per-user filtering, batch verification, and statistical calibration charts.</sub></p>

<p align="center">
  <img src="assets/screenshots/05-admin-panel.png" alt="Admin RBAC & Platform Governance Panel" width="100%" />
</p>
<p align="center"><sub><b>RBAC & Platform Governance:</b> Granular role & permission management (<code>user</code>, <code>analyst</code>, <code>admin</code>), session audit telemetry (<code>last_login_at</code>), dynamic runtime tuning, and cache controls.</sub></p>

---

## System Architecture

```mermaid
flowchart LR
    Client["Web / PWA / Native Android App<br/>React 18 + TS + Three.js + Kotlin"] -->|HTTPS / TLS 1.3| Edge["Host Nginx Reverse Proxy<br/>Let's Encrypt SSL + Branded 50x"]
    Edge -->|127.0.0.1:8081| Gateway["Docker Nginx Gateway<br/>Static SPA + JSON Error Fallback"]
    Gateway -->|/api/*| API["FastAPI Async API<br/>Gunicorn + Uvicorn Workers<br/>Single-Flight Coordinator"]
    API -->|Async ORM + Alembic| PG[("PostgreSQL 16<br/>Users, RBAC, History,<br/>Shared Predictions & Results Cache")]
    API -->|Fast TTL + Locks| Redis[("Redis 7<br/>Distributed Pending Locks<br/>& Hot Cache")]
    API -->|Live Telemetry| Providers["Primary & Cross-Check Feeds<br/>FotMob • SofaScore • ESPN (Opta)"]
```

### Engineering Stack Highlights

| Layer | Technologies & Practices |
| :--- | :--- |
| **Backend & Modeling** | Python 3.12, FastAPI (Async), SQLAlchemy 2, Alembic, Pydantic v2, Dixon-Coles & Negative Binomial Statistical Engine, Gunicorn + Uvicorn |
| **Caching & Resilience** | PostgreSQL Global Shared Caches (`shared_predictions`, `match_results`, `shared_league_fixtures`), Redis 7 Distributed Single-Flight Coalescing, Rate-Limited Polite Fetching |
| **Security & Auth** | Argon2id Password Hashing, HS256 JWT + Rotating `HttpOnly` Refresh Tokens, Granular RBAC Permissions, Server-Side Feature Isolation |
| **Frontend & 3D** | React 18, TypeScript 5 (Strict), Vite 6, Tailwind CSS, Three.js (3D Football Hero), Recharts, Framer Motion, Full RTL Persian UX |
| **Android Mobile** | Native Kotlin (`minSdk 26`, `targetSdk 35`), Vector Splash Screen, Persistent Cookie Store, `WorkManager` End-of-Match Notifications, Permanent Release Keystore (In-Place Updates) |
| **DevOps & Quality** | Multi-Stage Docker Compose (Resource-Capped & Network-Isolated), Automated GitHub Actions CI/CD, 39+ Automated Unit & Integration Tests |

---

## Download & Install

### Option 1: Native Android App (Recommended for Android)
1. Go to [**Releases → Latest**](https://github.com/sajjadmosaheb/matchlens-app/releases/latest) and download **`MatchLens-v2.3.0.apk`**.
2. Open the APK on your Android device (Android 8.0 / API 26 or newer) and allow installation from your browser/file manager if prompted.
3. Optional: verify file integrity against the accompanying `.sha256` checksum file.
4. Future releases support **seamless In-Place Updates** (your login session and settings remain intact).

### Option 2: Web & Progressive Web App (Desktop, iOS & Android)
- Visit **[https://matchlens.sajjadmosaheb.ir](https://matchlens.sajjadmosaheb.ir)** in Chrome, Edge, or Safari.
- On mobile, tap **Add to Home Screen** (نصب روی صفحه اصلی) for a full-screen standalone app experience.

---

## Access Tiers

| Feature | Standard (`user`) | Pro / Analyst (`analyst`) |
| :--- | :---: | :---: |
| Bilingual 375-Team Search & Live Tehran Countdowns | ✅ | ✅ |
| Dixon-Coles + xG Match Modeling & 53 Statistical Items (Full / 1H / 2H) | ✅ | ✅ |
| 5 Raw Statistical Tables & Dual-Source Cross-Check | ✅ | ✅ |
| Explore 13 Leagues, Favorites & Automatic Watchlist | ✅ | ✅ |
| Personal History & Real-Time Post-Match Accuracy Verification | ✅ | ✅ |
| Dedicated Odds Value Engine (`+EV%`, Fair Odd, `¼ Kelly`) + Personal API Quota | — | ✅ |

---

## Privacy, Feedback & Contact

- **Privacy Policy & Terms:** [matchlens.sajjadmosaheb.ir/privacy](https://matchlens.sajjadmosaheb.ir/privacy)
- **Bug Reports & Feature Requests:** [Open an Issue](https://github.com/sajjadmosaheb/matchlens-app/issues)
- **Security Disclosures:** See [SECURITY.md](./SECURITY.md)
- **Creator & Maintainer:** [Sajjad Mosaheb](https://sajjadmosaheb.ir)

---

<p align="center">
  <sub>© 2026 Sajjad Mosaheb — MatchLens (مچ‌لنز). All rights reserved.</sub>
</p>
