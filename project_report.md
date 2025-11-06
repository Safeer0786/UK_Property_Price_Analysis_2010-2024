# UK House Price Trends & Property Type Analysis (2010–2024)

## Summary
This project analyzes the UK House Price Index (HM Land Registry) across regions and property types from 2010 to 2024. The goal is to understand regional differences, property-type dynamics, and year-over-year growth.

## Data
- Source: HM Land Registry — UK HPI.
- Period: 2010 – 2024.
- Metrics: Average price, property-type prices (Detached, Semi-Detached, Terraced, Flat), sales volume where available.

## Methods
1. Data cleaning: standardized columns, converted dates, handled missing values (numeric medians).
2. Transformation: aggregated monthly data to yearly averages; melted property-type columns into long format.
3. Analysis: computed yearly average price by region and year-over-year growth (capped to ±100% to avoid outliers).
4. Visualization: generated Tableau-ready CSV and example PNGs (trend, heatmap, bar charts).
5. Forecast: simple linear trend forecasts (example) for 2025–2027 (optional; for presentation and discussion).

## Key findings
- UK average price (2010 → 2024): increased by ~**65%** (example; verify with your run).
- Property type comparison (2024): Detached houses highest average price; Flats lowest.
- Top growing regions (2010 → 2024): several outside central London show >100% growth (emerging markets).

## Deliverables
- `uk_house_prices_full_tableau_ready.csv` — single tidy dataset for Tableau.
- `top5_regions_per_year.csv` — Top 5 regions by year.
- Visuals: `uk_avg_price_trend.png`, `top10_regions_avg_price.png`, `property_type_avg_2024.png`, `heatmap_top15_growth.png`.
- Python scripts: `UK_Property_Price_Analysis_2010-2024.ipynb`

## How to reproduce
1. Place raw CSV `UK-HPI-full-file-2024-09.csv` in project root.
2. Run `UK_Property_Price_Analysis_2010-2024.ipynb` or run the Jupyter notebook cells sequentially.
3. Open `images` to find CSVs for Tableau and generated images for the report.

## Next steps / extensions
- Add additional features: income, mortgage rates — to analyze affordability.
- Build forecasting using Prophet on monthly series for more robust forecasts.
- Add segmentation analysis for first-time buyer vs investor markets.

## Contact
Safeer Ahmad— Data Analyst  
LinkedIn: linkedin.com/in/safeerzaid
Emial: safeerzaid786@gmail.com