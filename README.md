<div align="center">

<img src="assets/logo.svg" alt="MatchLens Logo" width="88" height="88" />

# MatchLens (مچ‌لنز)

**Next-Generation Football Analytics, Statistical Modeling & Real-Time Post-Match Verification Platform**

[![Live Web App](https://img.shields.io/badge/Live%20Web%20%26%20PWA-matchlens.sajjadmosaheb.ir-10B981?style=for-the-badge&logo=googlechrome&logoColor=white)](https://matchlens.sajjadmosaheb.ir)
[![Download Android APK](https://img.shields.io/badge/Download%20Android%20APK-v2.4.0-3DDC84?style=for-the-badge&logo=android&logoColor=black)](https://github.com/sajjadmosaheb/matchlens-app/releases/latest)
[![Engine](https://img.shields.io/badge/Engine-v3.0--dc--nb--ctx-8B5CF6?style=for-the-badge)](#1-context-aware-statistical-modeling-engine-v30)
[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20PWA%20%7C%20Android%208%2B-38BDF8?style=for-the-badge)](#download--install)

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

Rather than relying on black-box guesses, MatchLens models every upcoming fixture using **context-aware xG-blended Dixon-Coles goal distributions (`v3.0-dc-nb-ctx`)**, **bivariate Negative Binomial / Poisson count models across 70+ full-match and half-by-half indicators** (adjusting for **lineups, key injuries/suspensions, and Empirical Bayes referee strictness**), **Redis-locked automated pre-match analysis & confirmed-lineup refresh jobs**, **dual-source cross-checking (`FotMob × SofaScore / ESPN Opta`)**, and **automated post-match verification** with Brier Score, Signed Bias, and MAE tracking.

> **Note:** This public repository serves as the official **MatchLens showcase, documentation hub, issue tracker, and signed Android APK distribution portal**. The core backend & modeling engine is maintained in a private repository.

<p align="center">
  <img src="assets/screenshots/01-landing-desktop.png" alt="MatchLens Desktop Landing Page" width="100%" />
</p>
<p align="center"><sub><b>Full-Viewport Desktop Experience:</b> Custom illustrated stadium backdrop, interactive Three.js 3D football, instant Persian/English search across 375 verified clubs & national teams, and live Jalali/Tehran clock.</sub></p>

---

## Key Capabilities

### 1. Context-Aware Statistical Modeling Engine (`v3.0-dc-nb-ctx`)
- **xG-Blended Dixon-Coles Model (`ρ = -0.10`):** Corrects low-score correlation (`0-0`, `1-0`, `0-1`, `1-1`) while blending **60% Expected Goals (`xG`) + 40% Actual Goals** with **exponential time-decay** (90-day half-life) and **League Strength Normalization** to handle cross-division matchups accurately.
- **Lineups, Key Absences & Referee Strictness Context Engine:** Zero-extra-request extraction of starting/expected lineups, injured/suspended/doubtful players (weighted `0.4×` for doubtful, safely capped at `±18%` on xG & shots), weather context, and **Empirical Bayes shrinkage** for referee strictness on yellow cards and fouls — displayed transparently in the **Match Context Card**.
- **70+ Full-Match, 1st-Half & 2nd-Half Indicators:** Powered by **bivariate Negative Binomial / Poisson discrete count models** and **Q1–Q3 interquartile ranges** across Goals, Shots, Shots on Target, Corners, Throw-Ins, Fouls, Offsides, and Yellow/Red Cards — plus **20 new head-to-head Stat Winner & unified whole/half Handicap markets with full `Push` handling** and an automatic **Prediction Coherence Engine**.
- **5-Bucket Multi-Context Aggregation:** Combines Home-at-Home & Away-at-Away (`55%`), cross-venue form (`25%`), and up to 10 recent Head-to-Head (`H2H`) meetings within the last 2 years (`20%`, with a `1.5×` same-venue boost).
- **Dynamic Reliability Gate & Tier-1 Filtering:** Automatically classifies competitions into Tiers 1–3 and downgrades markets that fall below hit-rate thresholds after sufficient verified samples to **watch-only** status.

### 2. Automated Jobs, Statistical Accuracy & Dual-Source Verification
- **Redis-Locked Pre-Match Auto-Analyzer & Confirmed-Lineup Refresh:** Automatically analyzes upcoming fixtures (across followed leagues and favorites) **1 hour before kickoff**, then runs a **lightweight 1-request in-place refresh** when official confirmed lineups drop — displaying the exact before/after diff and locking permanently at kickoff.
- **Automated Post-Match Verification & Calibration Dashboard:** Background verifier reconciles scores and all 70+ indicators after full-time, tracking **Brier Score**, **Signed Bias**, **MAE**, and accuracy by `model_version` (`v3.0-dc-nb-ctx` vs. earlier releases).
- **Interactive What-If Accuracy Analytics:** Dedicated **Statistical Accuracy** tab with persistent filters and live league/metric exclusion (`exclude_metrics`) that recalculates per-match accuracy dynamically without mutating raw database history.
- **Cross-Provider Verification (`FotMob × SofaScore / ESPN Opta`) & Global Caching:** Cross-checks telemetry across independent providers with Single-Flight request coalescing and persistent PostgreSQL shared caches so every match is fetched **once globally**.

### 3. FotMob-Style World Leagues Catalog, Search & Smart Guards
- **Explore 445 Leagues & 375 Bilingual Teams (`<5ms`):** Redesigned around **Matches / History / Leagues / Favorites** tabs with Today/Tomorrow/Future filters, collapsible world-leagues accordion, instant Persian & English club/national team search, and **Batch Analysis with live skeleton progress**.
- **Full-Page Analysis Replay & Interactive Statistical Guides (`ⓘ`):** Every saved prediction opens as a dedicated full-page report with Match Context diffs, Push-aware diff tables, 5 raw stat tables (`Full / 1H / 2H`), and clickable `ⓘ` tooltips.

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
| **Backend & Modeling** | Python 3.12, FastAPI (Async), SQLAlchemy 2, Alembic, Pydantic v2, `v3.0-dc-nb-ctx` (Dixon-Coles, Bivariate NB/Poisson, Empirical Bayes Referee Shrinkage, Lineup/Absence Context), Gunicorn + Uvicorn |
| **Background Jobs & Caching** | Redis-Locked Pre-Match Auto-Analyzer, 1-Request Confirmed-Lineup Refresh, Automated Post-Match Verifier, PostgreSQL Global Shared Caches, Single-Flight Coalescing |
| **Security & Auth** | Argon2id Password Hashing, HS256 JWT + Rotating `HttpOnly` Refresh Tokens, Granular RBAC Permissions, Server-Side Feature Isolation |
| **Frontend & 3D** | React 18, TypeScript 5 (Strict), Vite 6, Tailwind CSS, Three.js (3D Football Hero), Recharts, Framer Motion, Full RTL Persian UX |
| **Android Mobile** | Native Kotlin (`minSdk 26`, `targetSdk 35`), Vector Splash Screen, Persistent Cookie Store, `WorkManager` End-of-Match Notifications, Permanent Release Keystore (In-Place Updates) |
| **DevOps & Quality** | Multi-Stage Docker Compose (Resource-Capped & Network-Isolated), Automated GitHub Actions CI/CD, 57 Automated Backend Unit & Integration Tests |

---

## Download & Install

### Option 1: Native Android App (Recommended for Android)
1. Go to [**Releases → Latest**](https://github.com/sajjadmosaheb/matchlens-app/releases/latest) and download **`MatchLens-v2.4.0.apk`**.
2. Open the APK on your Android device (Android 8.0 / API 26 or newer) and allow installation from your browser/file manager if prompted.
3. Optional: verify file integrity against the accompanying `.sha256` checksum file.
4. Future releases support **seamless In-Place Updates** (your login session and settings remain intact).

### Option 2: Web & Progressive Web App (Desktop, iOS & Android)
- Visit **[https://matchlens.sajjadmosaheb.ir](https://matchlens.sajjadmosaheb.ir)** in Chrome, Edge, or Safari.
- On mobile, tap **Add to Home Screen** (نصب روی صفحه اصلی) for a full-screen standalone app experience.

---

## Access Tiers

| Feature | Standard (`user`) | Advanced Analyst (`analyst`) |
| :--- | :---: | :---: |
| Bilingual 375-Team Search & Live Tehran Countdowns | ✅ | ✅ |
| `v3.0` Context-Aware Dixon-Coles + xG & 70+ Indicators (incl. Handicaps / Push / Stat Winners) | ✅ | ✅ |
| Match Context Card (Lineups, Injuries/Suspensions, Referee Strictness) | ✅ | ✅ |
| 445-League Catalog, Favorites & Automatic Post-Match Verification | ✅ | ✅ |
| Statistical Accuracy Tab, What-If Exclusions & Extended Quotas | — | ✅ |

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
