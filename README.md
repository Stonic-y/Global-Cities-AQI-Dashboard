# Global Cities AQI & Climate Dashboard (2022–2026)

Interactive two-page Power BI Desktop dashboard analyzing air quality indices, pollutant levels, and climate indicators across **31 global cities** in **8 regions** from **August 1, 2022 to November 25, 2026**.

## Data Source
- Kaggle dataset: `khairan7/global-cities-aqi-climate-2026`
- Coverage shown in report: `8/1/2022` – `11/25/2026` (31 cities across East Asia, Europe, Middle East & Africa, North America, Oceania, South America, South Asia, and Southeast Asia)

## Dashboard Pages

### Page 1 — Global Air Quality Overview
- **KPI Summary Cards:** Avg US AQI (`90.57`), Peak US AQI (`1K`), Unhealthy+ Days % (`29.03%`), and City Count (`31`).
- **Interactive Slicers:** `date`, `region`, `country`, and `aqi_category`.
- **Geographic Bubble Map:** `Avg US AQI`, `First city`, `First country`, `First region`, and `Avg PM2.5` by `latitude` and `longitude`.
- **Top 10 Cities Bar Chart:** `Avg US AQI by city` (Riyadh, Delhi, Beijing, Jakarta, Dhaka, Dubai, Mumbai, Shanghai, KualaLumpur, and Surabaya).
- **Regional Category Distribution:** 100% stacked bar chart showing `Count of date by region and aqi_category` (`Good`, `Moderate`, `Unhealthy for Sensitive Groups`, `Unhealthy`, `Very Unhealthy`, and `Hazardous`).
- **Multi-Year Trend:** Line chart comparing `Avg US AQI` and `Avg EU AQI` by year (2022–2026).

### Page 2 — Climate, Seasonal & Pollutant Analysis
- **Temperature vs. Air Quality Bubble Plot:** `Avg Temp (°C)`, `Avg US AQI`, and `Avg PM2.5` by city and region.
- **Monthly Rainfall & PM2.5 Combo Chart:** `Total Rainfall` (columns) and `Avg PM2.5` (line) by month (`1`–`12`).
- **Day-of-Week Breakdown:** `Avg US AQI by day_of_week` (Saturday through Monday).
- **Regional Pollutant Matrix:** Average concentrations for `PM2.5`, `PM10`, `NO₂`, `O₃`, `SO₂`, and `CO` across all 8 regions plus overall totals.

## Key Metrics & Aggregations
- **US & EU Air Quality:** `Avg US AQI`, `Avg EU AQI`, `Peak US AQI`, and `Unhealthy+ Days %`.
- **Pollutants & Climate:** `Avg PM2.5`, `PM10`, `NO₂`, `O₃`, `SO₂`, `CO`, `Avg Temp (°C)`, and `Total Rainfall`.
- **Counts:** `City Count` and `Count of date`.

## Files Included
- `project 1 assignment.pbix` — Power BI Desktop source file
- `project 1 assignment.pdf` — Two-page PDF export preview of the dashboard
- `global_cities_aqi_climate_2022_2026.csv` — Dataset file from Kaggle

## How to Run Locally
1. Download or clone this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If prompted for the data source path, point Power Query to the local CSV file and click **Refresh**.