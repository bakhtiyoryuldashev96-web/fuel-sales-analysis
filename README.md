# Gasoline & Fuel Analytics Dashboard (Power BI)

An interactive 2-page Power BI report analyzing fuel sales, regional performance, and staffing efficiency across **150 gas stations** in **6 regions of Uzbekistan** (`19 Oct 2025 – 17 Apr 2026`).

## Dashboard Preview

### 1. Overview
<img src="images/Overview.png" alt="Overview" width="100%">

### 2. Efficiency & Staff
<img src="images/Second%20page.png" alt="Efficiency and Staff" width="100%">

---

## Business Questions Answered
- Which regions and fuel types generate the highest revenue and sales volume?
- How does monthly revenue change over time (accounting for partial months)?
- How do revenue per station, revenue per worker, and customer rating vary across team sizes (5–8 workers) and regions?

## Key Metrics & DAX Measures
- **Total Revenue:** `SUM(benzin_cleaned[Revenue])` — **3.96B so'm**
- **Total Fuel Sold:** `SUM(benzin_cleaned[Fuel_Sold_Liters])` — **433K L**
- **Avg Revenue per Full Month:** Average monthly revenue across complete months (Nov 2025 – Mar 2026) — **607M so'm**
- **Worker Efficiency:**
  ```dax
  Worker Efficiency = DIVIDE([Total Revenue], SUM(benzin_cleaned[Worker_Count]), 0)
  ```
- **Avg Revenue per Station:**
  ```dax
  Avg Revenue = AVERAGE(benzin_cleaned[Revenue])
  ```

## Key Insights
- **Regional Leaders:** **Namangan** leads in total revenue (**876M so'm**), while **Samarqand** leads in revenue per worker (**4.49M so'm**).
- **Fuel Mix:** **Diesel** (25.9%) and **AI-80** (25.2%) account for over half of total fuel volume sold.
- **Team Size Patterns:** Stations with **5 workers** show the highest revenue per worker (**5.0M so'm**), while **6-worker** stations record the highest average station revenue (**29.1M so'm**). Largest teams (**8 workers**) show the lowest revenue per worker (**2.9M so'm**).
- **Underperforming Segment:** **Buxoro** shows the lowest revenue per worker (**2.83M so'm**) and lowest average rating (**4.24**), highlighting a target area for operational review.

## Data Notes & Limitations
- **Partial Months:** October 2025 (starts Oct 19) and April 2026 (ends Apr 17) are incomplete months and are explicitly flagged in the report.
- **Sample Size:** Some region/team-size combinations contain only 1–3 stations, so differences are indicative rather than conclusive.
- **Dataset:** Synthetic/educational dataset (`benzin_cleaned.csv`, 150 rows).

## Tools & Data Cleaning
- **Python (Pandas) — `notebooks/data_cleaning.ipynb`:** Cleaned the raw dataset (`data/benzin_dirty.csv`) by stripping text suffixes (`UZS`, `L`, `so‘m`), converting numeric and datetime types, imputing missing values in `Rating` and `Worker_Count`, and extracting `Year`, `Month`, and `Day` features into `data/benzin_cleaned.csv`.
- **Power BI Desktop:** Data modeling, DAX measures, interactive slicers, and conditional formatting.
