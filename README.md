# Manjunatha Stores — Annual Sales Analysis (2025-26)

End-to-end Excel data analysis project: raw order data → cleaning → PivotTables → interactive dashboard → business insights, for an Indian apparel retailer selling across Amazon, Myntra, Flipkart, Ajio, Meesho, Nalli, and other channels.

Project objective and the original business questions this analysis was scoped against: [`docs/project_brief.md`](docs/project_brief.md)

![Manjunatha Stores Dashboard](images/dashboard_overview.png)

## What this project covers

- **Data cleaning** — deduplication, type fixes, blank handling, standardized city/state text (see [`docs/data_cleaning_steps.md`](docs/data_cleaning_steps.md))
- **Data processing** — derived fields (Age Group, Month), 31,047 line items across 28,471 orders, zero nulls/duplicates in the final dataset
- **Analysis** — 6 PivotTables covering sales trend, gender split, order status, top states, age x gender, and channel mix
- **Visualization** — a single interactive Excel dashboard with cross-filtering slicers (Channel, Category, Month, Age Group)
- **Business insights & recommendations** — translated every chart into a plain-language takeaway for the store owner (see [`docs/insights_and_business_metrics.md`](docs/insights_and_business_metrics.md))

## Tools

Excel — PivotTables, PivotCharts, Slicers, dashboard design

## Key numbers

| Metric | Value |
|---|---|
| Total revenue | ₹2,11,76,377 |
| Unique orders | 28,471 |
| Delivery success rate | 92.4% |
| Top revenue segment | Women, Teenager age group (32.9% of orders) |
| Top channel | Amazon (35.5% of orders, ₹75.2L revenue) |
| Top state | Maharashtra (₹29.9L) |

## Key insights

1. **Women drive 64% of revenue** despite being ~69% of order volume — teenager and adult women are the two largest customer segments by a wide margin.
2. **Amazon, Myntra, and Flipkart drive ~80% of revenue** — Meesho and Nalli underperform and need a listing/pricing audit rather than continued flat spend.
3. **Maharashtra, Karnataka, and Uttar Pradesh** are the top 3 states; Bengaluru, Hyderabad, and New Delhi are the top 3 cities.
4. **Revenue declined ~16% from March peak to year-end (Nov/Dec)**, driven by falling order volume — not price changes — flagging Q4 as a seasonal weak spot to address with targeted promotions.
5. **7.6% of orders are lost to returns, cancellations, and refunds**, with returns (1,045) as the largest single bucket — worth investigating for size/fit issues, especially in the dominant Set and Kurta categories.

Full write-up with all supporting numbers: [`docs/insights_and_business_metrics.md`](docs/insights_and_business_metrics.md)

## Repo structure

```
manjunatha-stores-analysis/
├── README.md
├── data/
│   ├── raw/
│   │   └── manjunatha_stores_raw.csv
│   └── cleaned/
│       └── manjunatha_stores_cleaned.csv
├── excel/
│   └── Manjunatha_Stores_Dashboard.xlsx
├── images/
│   └── dashboard_overview.png
└── docs/
    ├── project_brief.md
    ├── data_cleaning_steps.md
    ├── insights_and_business_metrics.md
    └── methodology.md
```

## How to use

1. Open `excel/Manjunatha_Stores_Dashboard.xlsx` in Excel to explore the full workbook — raw data, pivot tables, and the interactive dashboard with slicers.
2. Compare `data/raw/manjunatha_stores_raw.csv` (untouched export) against `data/cleaned/manjunatha_stores_cleaned.csv` to see exactly what the cleaning step changed — see `docs/data_cleaning_steps.md` for the full list of issues fixed.
3. Use the cleaned CSV if you want to re-analyze the dataset in another tool (Python, Power BI, Tableau, etc).
4. Read `docs/insights_and_business_metrics.md` for the business-facing summary and recommendations.
