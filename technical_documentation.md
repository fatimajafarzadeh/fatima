# 6.1 Technical Documentation — PropertyAZ.ai

**Project:** PropertyAZ.ai — Baku Real Estate & AI Analytics Platform  
**Version:** 1.0.0-rc1  
**Stack:** Python (FastAPI, Pandas, Scikit-Learn), PostgreSQL / SQL, HTML5 / Vanilla JS (Single-Page Multi-Screen UI), Docker & GitHub Actions CI  

---

## 1. System Architecture

The **PropertyAZ.ai** platform is built on a modular four-tier architecture that integrates market data ingestion and cleaning, relational storage with historical tracking, machine learning price forecasting, and an interactive multi-screen web interface:

```text
[Raw Data Sources]
 ├── Real Estate Listings (Baku Districts)
 └── Google Play Reviews (google_play_reviews_realestate2_clean.csv)
          │
          ▼
[1. ETL & Data Quality Layer (Python / Pandas)]
 ├── Deduplication, missing-value imputation, currency normalization (AZN ↔ USD)
 └── Automated validation (monitoring.py)
          │
          ▼
[2. Relational Database Layer (SQL)]
 ├── districts (reference table of Baku districts and baseline coefficients)
 ├── listings (active property cards)
 ├── price_history (12–36 month historical price tracking)
 └── app_reviews_sentiment (aggregated user sentiment metrics)
          │
          ▼
[3. Analytics & ML Forecasting Engine]
 ├── Hedonic Pricing / Gradient Boosting Regressor (fair market value estimation)
 ├── Deal Finder Scoring (detecting undervalued properties ≥ 10% below market)
 └── Time-Series Trend Forecaster (district-level price trajectory prediction)
          │
          ▼
[4. Backend API & Frontend UI (FastAPI + 6-Screen Web App)]
 └── REST JSON Endpoints (/api/listings, /api/analytics, /api/forecast) → HTML/JS UI
```

---

## 2. Database Schema (SQL)

The relational schema is designed to support fast multi-criteria filtering and historical price tracking:

| Table | Primary Key | Foreign Keys | Key Columns & Purpose |
| :--- | :--- | :--- | :--- |
| `districts` | `district_id` | — | `name_en`, `name_az`, `name_ru`, `avg_price_sqm_azn`, `growth_rate_yoy` |
| `listings` | `listing_id` | `district_id` | `title`, `price_azn`, `area_sqm`, `rooms`, `floor`, `total_floors`, `building_type` (new build / secondary), `has_kupcha` (title deed), `status`, `created_at` |
| `price_history` | `history_id` | `listing_id` | `recorded_price_azn`, `recorded_at`, `price_delta_pct` (used for 12-month trend charts) |
| `market_reviews` | `review_id` | — | `content`, `score` (1–5), `sentiment_label` (`positive`, `neutral`, `negative`), `review_date` |
| `ml_predictions` | `prediction_id` | `listing_id` | `predicted_price_azn`, `discount_pct`, `confidence_score`, `model_version`, `generated_at` |

**Performance Indexes:**
* `idx_listings_district_price` on `(district_id, price_azn)` — optimizes queries for the `Apartment Search` screen.
* `idx_price_history_listing_date` on `(listing_id, recorded_at)` — accelerates time-series aggregation for `Market Analytics`.

---

## 3. Machine Learning & Analytical Methodology

1. **Fair Value Estimation:**
   * **Features:** Baku district (`district_id`), total area (`area_sqm`), room count (`rooms`), floor and total building floors (`floor / total_floors`), construction category (`new_build` vs `secondary`), title deed availability (`has_kupcha`), and proximity to metro stations.
   * **Evaluation Metrics:** Coefficient of determination ($R^2$), Mean Absolute Error ($\text{MAE}$ in AZN), and Root Mean Squared Error ($\text{RMSE}$).
2. **Deal Finder Algorithm:**
   * Computes the deal discount index:
     $$\text{Discount (\%)} = \frac{P_{\text{predicted}} - P_{\text{listed}}}{P_{\text{predicted}}} \times 100\%$$
   * Properties with $\text{Discount} \ge 10\%$ are flagged as **Hot Deals**.
3. **Sentiment & UX Market Analytics:**
   * Using the cleaned dataset `google_play_reviews_realestate2_clean.csv`, the platform computes positive/negative sentiment ratios and identifies top user pain points across existing real estate apps.

---

## 4. API Endpoints & Frontend Modules

* `GET /` — serves the main `index.html` web application.
* `GET /api/listings` — returns property listings filtered by district, price, room count, and area.
* `GET /api/analytics` — returns 12-month market trends (`MONTHS_12`) and district-level breakdowns (`DISTRICTS_DATA`).
* `POST /api/forecast` — calculates predicted apartment prices over 3-, 6-, and 12-month horizons.

**Client Interface Modules (6 Screens):**
1. `Dashboard` — Baku macro market KPIs, price index per $1\text{ m}^2$, and currency toggle `AZN / USD` (`AZN_TO_USD`).
2. `Apartment Search` — property catalog with multi-criteria filtering and sorting.
3. `Apartment Details` — detailed property card, price comparison against district averages, and historical price chart.
4. `Market Analytics` — district heatmap, 12-month price dynamics, and user review sentiment analytics.
5. `Deal Finder` — curated showcase of undervalued apartments identified by the ML model.
6. `Forecasting` — interactive property price forecasting calculator.