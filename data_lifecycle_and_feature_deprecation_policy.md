# 6.3 Data Lifecycle and Feature Deprecation Policy — PropertyAZ.ai

**Effective Date:** December 2026  
**Owner:** PropertyAZ.ai Engineering & Data Science Team  

---

## 1. Data Lifecycle Management

This policy establishes rules for data ingestion, retention, archiving, and disposal to maintain database performance and ensure compliance with data privacy standards.

| Data Category | Source | Active Retention (Hot Storage) | Archiving & Compression (Cold Storage) | Final Disposal / Anonymization |
| :--- | :--- | :--- | :--- | :--- |
| **Active Listings (`listings`)** | Scraping / CSV Ingestion | While active + **30 days** post-delisting | Transitioned to `archived` status in primary DB | Obsolete duplicates purged after **12 months** |
| **Price History (`price_history`)** | Price-change triggers | **36 months** in PostgreSQL (for charts & ML) | Exported to compressed `.parquet` files after 3 years | Retained indefinitely in anonymized aggregate form |
| **App Reviews (`google_play_reviews`)** | `google_play_reviews_realestate2_clean.csv` | **24 months** | Aggregated sentiment metrics archived | Raw review text and user IDs purged after **24 months** |
| **ML Predictions (`ml_predictions`)** | Forecasting Module | **12 months** (for model drift monitoring) | Accuracy metrics ($R^2$, MAE) archived | Detailed inference logs purged after **12 months** |
| **System Logs (`logs/app.log`)** | FastAPI / `monitoring.py` | **30 days** | Rotated and `.gz` compressed up to **90 days** | Automatically deleted after **90 days** |
| **Database Backups (`backups/*.sql`)** | `scripts/db_maintenance.py` | **14 days** locally | Monthly snapshot in secure storage (**6 months**) | Intermediate dumps purged after **90 days** |

### Privacy & Security Controls
* Personally identifiable information (reviewer usernames, seller phone numbers) is stripped during the ETL cleaning stage and is **never** stored in analytical marts or exposed to the frontend.
* All database credentials and API secrets are stored exclusively in `.env` and excluded from version control via `.gitignore`.

---

## 2. Feature & Model Deprecation Policy

To guarantee platform stability and predictable upgrades for users, **PropertyAZ.ai** follows a three-stage deprecation lifecycle for outdated features and ML model versions:

1. **Stage 1 — Deprecation Announcement:**
   * At least **14 days** (one sprint) prior to retiring an API endpoint, UI filter, or ML model version, a deprecation notice is published in `CHANGELOG.md` and added via the `Deprecation: true` HTTP response header alongside the target sunset date.
2. **Stage 2 — Transition & Dual Support:**
   * A new ML model version (e.g., `v2.0`) runs in shadow/parallel mode alongside the existing version (`v1.x`). Production traffic is cut over only after verifying that validation $\text{MAE}$ improves upon or matches the baseline model.
3. **Stage 3 — Retirement & Removal:**
   * Once the transition window closes, deprecated code paths, unused SQL views, and legacy model artifacts are removed from the `main` branch under a tagged release (`git tag`).