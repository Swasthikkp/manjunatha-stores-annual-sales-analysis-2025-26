# Methodology

## Tools used

- **Excel** — data cleaning, PivotTables, PivotCharts, and dashboard assembly
- **Excel dashboard interactivity** — slicers for Channel, Category, Month, and Age Group tied across all PivotCharts

## Process

1. **Data cleaning** — see [`data_cleaning_steps.md`](data_cleaning_steps.md)
2. **Pivot table construction** — 6 pivot tables built off the cleaned dataset:
   - Orders vs Sales (monthly trend)
   - Sales: Men vs Women
   - Order Status (Delivered / Cancelled / Refunded / Returned)
   - Top 3 States by revenue
   - Order: Age Group vs Gender
   - Orders by Channel
3. **Visualization** — each pivot table paired with a matching chart type chosen for the data shape:
   - Combo bar + line chart for monthly Sales vs Order Count (dual scale)
   - Pie charts for categorical splits (Gender, State)
   - Horizontal bar for Order Status funnel
   - Clustered column for Age Group x Gender comparison
   - Line chart for Channel share trend
4. **Dashboard assembly** — all 6 visuals combined into a single interactive sheet with global slicers (Channel, Category, Month, Age Group) so any panel can be filtered without touching formulas.
5. **Insight extraction** — metrics recomputed independently in Python (pandas) against the cleaned CSV to cross-check pivot table totals before writing up business conclusions. See [`insights_and_business_metrics.md`](insights_and_business_metrics.md).

## Files in this repo

| File | Purpose |
|---|---|
| `excel/Manjunatha_Stores_Dashboard.xlsx` | Full workbook — raw data sheet, all pivot tables, and the dashboard |
| `data/cleaned/manjunatha_stores_cleaned.csv` | Cleaned, analysis-ready dataset exported from the workbook |
| `images/dashboard_overview.png` | Static screenshot of the final dashboard |
| `docs/data_cleaning_steps.md` | What was cleaned and how |
| `docs/insights_and_business_metrics.md` | Business insights, metrics, and recommendations |
