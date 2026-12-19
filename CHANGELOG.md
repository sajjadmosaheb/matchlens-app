# Changelog — MatchLens (مچ‌لنز)

All notable releases of the **MatchLens** platform and Android application are documented in this file.

---

## [v2.3.0] — 2026-12-19

### Android App
- Replaced raster splash icon with razor-sharp **VectorDrawable emblem** and gradient **`MATCHLENS`** wordmark (`Emerald → Sky → Amber`) with smooth fade-out transition.
- Seamless In-Place Update support signed with permanent release keystore (`versionCode 20300`).

### Platform & Analytics Engine
- **Real-Time Post-Match Verification:** Verifies finished matches directly from live match pages within minutes of full-time, bypassing team-page CDN lag.
- **Global Persistent DB Caching & Cross-User Propagation:** Added `shared_predictions`, `match_results`, and `shared_league_fixtures` PostgreSQL caches so each match is analyzed and verified once globally; verifying a match automatically updates accuracy for all users who analyzed it.
- **Dual-Source Cross-Check Resilience:** Added automatic **ESPN (Opta)** secondary cross-check fallback whenever SofaScore blocks datacenter traffic.
- **Explore Batch Analysis UX:** Added live top-of-page skeleton progress cards, completion summary box, and 1-click **«مشاهده در تاریخچه و دقت»** button.
- **Full-Page Saved Analysis View:** Replaced cramped popup modals with dedicated full-page replay reports and a top **«بازگشت / تحلیل بازی جدید»** bar.
- **Interactive Statistical Guides (`ⓘ`):** Portal-rendered explainer popovers with formulas and good/warning thresholds across 1xBet `+EV / ¼ Kelly`, Dixon-Coles/xG, Q1–Q3 safety margins, and accuracy/calibration KPIs.
- **Per-Analyst Odds API Key:** Each `analyst` and `admin` account can configure their own free `the-odds-api.com` key inside Profile Settings (with anti-autofill protection).
- **Auth & Branded Error Pages:** Added logout confirmation modal, password visibility toggles (`👁`), and branded MatchLens error screens (`401`, `403`, `404`, `500`, `502/503`).

---

## [v2.2.0] — 2026-12-16

- **xG-Blended Dixon-Coles (`ρ = -0.10`) + League Strength Normalization + Negative Binomial Model** across **53 Full-Match / 1H / 2H statistical items**.
- **5 Separate Raw Statistical Tables** with `Full Match | 1st Half | 2nd Half` period filter.
- **Explore 13 Curated World & Regional Leagues** with collapsible league cards and multi-select batch analysis.
- **League Tier-1 Auto-Filtering**, **High-Safety Margin** badges, **SofaScore Cross-Check**, and RBAC-gated **`1xBet` `+EV / ¼ Kelly`** analytics panel.
- **Global Single-Flight Request Coalescing** (`PredictionCoordinator`) + Admin **Batch Verify All** + **Statistical Accuracy & Calibration Dashboard**.
- **Intervening-Match Guard**, fully automatic **Watchlist lifecycle**, and **Finished-Match Stats Inspector**.

---

## [v2.1.0] — 2026-12-15

- Initial **Native Android Kotlin APK** release with automated GitHub Releases signing pipeline and **Firebase-free `WorkManager` end-of-match notifications**.
- Added public **Privacy Policy** page (`/privacy`) and **PWA** installability (`manifest.webmanifest` + Service Worker).
- Added live **Jalali/Tehran (`UTC+3:30`) header clock** and real-time match kickoff countdowns across all views.

---

## [v2.0.0] — 2026-12-15

- Complete rebrand and full-stack rebuild as **MatchLens (مچ‌لنز)** on FastAPI + PostgreSQL 16 + Redis 7 + React 18 + Three.js + Docker Compose + GitHub Actions CI/CD.
- Added Argon2id + rotating JWT authentication, granular RBAC (`user`, `analyst`, `admin`), bilingual **375-team local catalog**, post-match verification engine, and mobile-first RTL UI.
