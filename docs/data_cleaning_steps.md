# Data Cleaning & Preparation

Raw dataset: [`data/raw/manjunatha_stores_raw.csv`](../data/raw/manjunatha_stores_raw.csv) (31,047 rows, 19 columns)
Cleaned dataset: [`data/cleaned/manjunatha_stores_cleaned.csv`](../data/cleaned/manjunatha_stores_cleaned.csv) (31,047 rows, 20 columns)

## Issues found in the raw data and how each was fixed

1. **Inconsistent `Qty` values** — mixed numeric (1, 2, 3, 4, 5) and text (`'One'`, `'Two'`) entries in the same column. Standardized all values to numeric (`One` → 1, `Two` → 2).

2. **Inconsistent `Gender` values** — mixed abbreviations (`'W'`, `'M'`) with full labels (`'Women'`, `'Men'`) for the same category. Standardized to `Women` / `Men` throughout.

3. **Messy `ship-city` text** — the same city appeared under many different spellings and formats, e.g. for Bengaluru alone: `BENGALURU`, `Bangalore`, `bangalore`, `Bengaluru`, `BAngalore`, `Banglore` (typo), `Bangalore-560 086` (postal code embedded in the name), `BENGALURU 560016`, `Mahadevapura, Bangalore` (locality embedded). Standardized casing, stripped embedded postal codes/localities, and corrected typos so each city maps to one consistent label.

4. **Inconsistent `ship-state` casing/whitespace** — e.g. `ARUNACHAL PRADESH` / `Arunachal Pradesh` / `Arunachal pradesh` all present as distinct values, plus a trailing space on `ANDAMAN & NICOBAR `, and `New Delhi` used alongside `DELHI` for the same state. Standardized to a single consistent casing per state and trimmed whitespace.

5. **Column name whitespace** — `Channel ` (trailing space) renamed to `Channel`.

6. **Derived columns added** (not present in raw data):
   - `Age Group` — bucketed from `Age` into Adult / Teenager / Senior for demographic analysis
   - `Month` — extracted from `Date` for time-series/monthly trend analysis

7. **Dropped the `index` column** — a leftover row-number artifact from the raw export, not needed once the data has a proper `Order ID`.

8. **Duplicate check** — confirmed 0 full-row duplicates in both raw and cleaned versions (repeated `Order ID`s are expected and valid — a single order can contain multiple line items/SKUs).

9. **Type fixes** — `Date` parsed to a proper date type, `Amount`/`Qty`/`Age` cast to numeric, `B2B` cast to boolean.

## Final cleaned dataset

- **31,047 line items** across **28,471 unique orders**
- **20 columns**, zero missing values, zero duplicate rows, consistent text formatting throughout
- Date range: January 2025 – December 2025
