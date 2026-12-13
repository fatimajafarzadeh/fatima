# 6.4 Final Research Report & Presentation Deck — PropertyAZ.ai

## Part 1. Executive Research Report

### 1. Introduction & Problem Statement
The Baku residential real estate market exhibits high price volatility, substantial valuation dispersion across districts, and limited transparency regarding fair market value. Prospective buyers must manually compare fragmented listings without visibility into historical price adjustments, while existing mobile real estate applications—as evidenced by our analysis of `google_play_reviews_realestate2_clean.csv`—frequently suffer from duplicate listings, outdated prices, and a lack of analytical tooling.

**Project Objective:** Design and deliver **PropertyAZ.ai**, an end-to-end real estate analytics platform that combines automated data cleaning, historical SQL price tracking, machine learning valuation and forecasting models, and an interactive six-screen web application.

### 2. Methodology & System Architecture
The project was executed across six structured phases:
1. **Data Ingestion & Cleaning (ETL):** Deduplication of property listings, normalization of floor area and pricing, dual-currency alignment (`AZN` / `USD`), and NLP sentiment analysis of user reviews from real estate mobile applications.
2. **Relational Data Engineering (SQL):** Implementation of a normalized schema (`districts`, `listings`, `price_history`, `market_reviews`, `ml_predictions`) indexed by district and timestamp to support fast filtering and historical tracking.
3. **Machine Learning & Analytics:**
   * **Fair Value Model:** Predicts expected apartment valuation based on Baku district, area ($\text{m}^2$), room count, floor ratio, building category (new build vs. secondary), and title deed (*Kupcha*) status.
   * **Deal Finder:** Flags undervalued listings priced $\ge 10\%$ below their AI-estimated fair market value.
   * **Forecasting Engine:** Projects district- and property-level price trajectories over 3-, 6-, and 12-month horizons.
4. **Web Platform & DevOps:** Built a six-screen user interface (`Dashboard`, `Apartment Search`, `Apartment Details`, `Market Analytics`, `Deal Finder`, `Forecasting`), containerized services with `Docker`, and configured automated validation via `GitHub Actions CI`.

### 3. Key Outcomes
* Established a unified analytical dataset covering major Baku districts with real-time `AZN / USD` currency conversion and trilingual support (`EN`, `AZ`, `RU`).
* Integrated automated data-quality checks (`monitoring.py`) and scheduled SQL backup routines (`db_maintenance.py`) to ensure production reliability.
* Demonstrated the practical utility of the **Deal Finder** workflow in isolating underpriced listings across primary and secondary housing segments.

### 4. Limitations & Future Work
* **Real-Time Data Connectors:** Transition from batch CSV ingestion to scheduled 6-hour live data pipelines.
* **Geospatial Features (GIS):** Incorporate walking-distance metrics to Baku Metro stations, schools, and green spaces into the ML feature set.
* **User Alerts:** Add automated Telegram/Email notifications when new *Hot Deal* properties match saved user filters.

---

## Part 2. Defense Presentation Deck Outline (10 Slides)

| Slide | Title | Key Talking Points & Visuals |
| :--- | :--- | :--- |
| **1** | **PropertyAZ.ai: AI-Powered Baku Real Estate Analytics** | Project title, team, core mission: bringing price transparency and deal discovery to Baku housing. |
| **2** | **Market Problem & Voice of the User** | Price opacity in Baku + insights from `google_play_reviews_realestate2_clean.csv` highlighting user pain points in existing apps. |
| **3** | **End-to-End Solution Architecture** | System diagram: `CSV / ETL` → `PostgreSQL (Historical Tracking)` → `ML Engine` → `FastAPI & 6-Screen Web UI`. |
| **4** | **Data Engineering & SQL Schema** | ER diagram (`listings`, `price_history`, `districts`), anomaly filtering, and automated quality monitoring (`monitoring.py`). |
| **5** | **ML Valuation & Forecasting Methodology** | Key price drivers in Baku (district, $\text{m}^2$, *Kupcha*, building type) and the Deal Finder discount formula. |
| **6** | **UI Demo (Part 1): Dashboard & Market Analytics** | Live demo / screenshots: average price per $\text{m}^2$ across Baku districts, 12-month trends, and `AZN / USD` switcher. |
| **7** | **UI Demo (Part 2): Search & Apartment Details** | Multi-criteria filtering and property detail view showing historical seller price adjustments. |
| **8** | **Core Value: Deal Finder & Forecasting** | Demonstrating undervalued apartment detection ($\ge 10\%$ below market) and 6–12 month price forecasting. |
| **9** | **Reliability, CI/CD & Data Lifecycle** | Docker containerization, green `GitHub Actions CI` workflow run, and data retention policy. |
| **10** | **Conclusions & Future Roadmap** | Summary of achievements, GIS metro-proximity expansion, and Q&A. |