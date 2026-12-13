# 6.2 User and Administrator Guides — PropertyAZ.ai

---

## Part I: User Guide

The **PropertyAZ.ai** platform is designed for homebuyers, real estate investors, and market analysts operating in Baku.

### 1. Global Controls
* **Currency Switcher (`AZN` / `USD`):** Use the toggle in the top navigation bar to switch currencies. All listing prices, median price-per-$\text{m}^2$ metrics, and charts recalculate automatically using the configured exchange rate.
* **Language Selector (`EN` / `AZ` / `RU`):** Instant localization across all six screens without page reloads.

### 2. Navigating the 6 Platform Screens

1. **Dashboard (Market Overview):**
   * Monitor the average price per $1\text{ m}^2$ across Baku, total active listings, and month-over-month price changes.
   * Click on district summary cards (Nasimi, Yasamal, Sabail, Khatai, Narimanov, etc.) to inspect local market statistics.

2. **Apartment Search:**
   * Filter properties by **District**, **Room Count** (1–5+), **Price Range**, **Area ($\text{m}^2$)**, and **Building Type** (New Build / Secondary Market).
   * Click any listing card to open its full analytical breakdown.

3. **Apartment Details:**
   * Inspect property specifications, title deed status (*Kupcha*), and a side-by-side comparison against comparable apartments in the same district.
   * Review the **Price History** chart to see whether the seller has previously adjusted the asking price.

4. **Market Analytics:**
   * Explore 12-month price trends across Baku districts.
   * Examine the **Sentiment & Market Feedback** section, which highlights user pain points and feature demand derived from real estate app reviews.

5. **Deal Finder:**
   * Automatically surfaces properties whose AI-estimated fair market value exceeds the asking price by **10% or more**.
   * Look for the **AI Fair Value** badge and discount percentage indicator next to each listing.

6. **Forecasting:**
   * Enter target property parameters (district, area, rooms, floor, renovation/building type) and select a forecast horizon (**3, 6, or 12 months**).
   * Click **Calculate Forecast** to view the projected valuation and confidence interval.

---

## Part II: Administrator Guide

### 1. Environment Requirements
* **Docker** and **Docker Compose** (recommended deployment method), or **Python 3.11+** with **PostgreSQL 15+**.
* Available ports: `8000` (web UI and FastAPI backend) and `5432` (PostgreSQL database).

### 2. Deployment & Service Management
1. Copy the environment template and configure database credentials:
   ```bash
   cp .env.example .env
   ```
2. Build and start all containers in detached mode:
   ```bash
   docker compose up -d --build
   ```
3. Verify container health:
   ```bash
   docker ps
   ```
   Both services (`realestate_app` and `realestate_db`) should report `Up (healthy)`.
4. Stop the platform:
   ```bash
   docker compose down
   ```

### 3. Routine Maintenance & Diagnostics
* **Database Backup:**
  ```bash
  python scripts/db_maintenance.py
  ```
  Generates a timestamped SQL dump inside the `backups/` directory (`realestate_backup_YYYYMMDD_HHMMSS.sql`).
* **Database Restore:**
  ```bash
  psql -h localhost -U re_admin -d realestate_analytics < backups/realestate_backup_20261213.sql
  ```
* **Log & Data-Quality Monitoring:**
  * Application logs and validation alerts (`monitoring.py`) are written to `logs/app.log`.
  * If a `Data quality alert` entry appears, inspect the source CSV file for missing prices (`null_prices`) or invalid floor areas (`invalid_area`).