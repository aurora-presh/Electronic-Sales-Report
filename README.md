# Electronic-Sales-Report
Interactive Excel dashboard analyzing 2023-2024 electronics sales across Nigeria—tracking revenue, customer demographics, state order distribution, shipping preferences, and product performance.


## Table of Content
- [Data Summary](#data-summary)
- [Data Source](#data-source)
- [Tools](#tools)
- [Objective](#objective)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Data Limitation](#data-limitation)
- [Approach](#approach)


## Data Summary
The `dirty` sheet has **12,149 rows** and **17 columns** (`A–Q`) of electronics sales data across Nigeria. Issues found in the raw data include:
* Duplicate rows (such as `ORD111` repeated across rows `8–14`)
* Mixed text casing in `Product_Type` (`laptop`, `smartphone`, `SMARTPHONE`, `Smartwatch`)
* Misspelled status `Kancel` in `Order_Status`
* Combined generation and gender strings in `Gender` (such as `Millennial_Male`, `Gen-X_Male`)
* Mixed cell alignment across columns (`Rating`, `Order_Status`, `Payment_Method`, and columns `I–Q`)

## Data Source
MICROTECH

## Tools
 

https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white

## Objective
Clean raw electronics sales data and build an interactive Excel report tracking revenue, orders, customer segments, state volume, and product performance.

## Key Findings
* **Revenue & Volume:** `25,635,941.15` total revenue, `49,777` units sold, `12,156` customers, and a `62.57%` cancellation rate.
* **Loyalty:** `77.82%` non-loyalty members vs. `22.18%` loyalty members.
* **Geography:** Taraba State leads order volume across Nigeria.
* **Demographics:** Baby Boomers (`30.22%`), Millennials (`25.48%`), Gen X (`25.40%`), and Gen Z (`18.89%`), with a nearly equal male/female split.
* **Shipping:** Standard Shipping (`20,324,432.04` across `1,774` orders) beats Express Shipping (`5,311,509.11` across `1,244` orders).
* **Products:** Headphones generated the lowest revenue.

## Recommendations
* Run targeted discounts in lower-volume states outside Taraba State.
* Focus inventory and promotions on top-performing products; review pricing/bundling for Headphones.
* Keep Standard Shipping competitive since affordability drives demand.

## Data Limitation
* Raw data contained duplicates, inconsistent casing, typos (`Kancel`), and combined demographic fields prior to cleaning.
* A `62.57%` cancellation rate affects realized sales and warrants further review.

## Approach
1. **Clean (`dirty` → `clean`):** Remove duplicates, standardize casing, fix `Kancel`, and split combined age/gender values.
2. **Analyze (`analysis2`):** Build Pivot Tables and summary metrics.
3. **Report (`report`):** Create the interactive dashboard with a `2023`/`2024` slicer, state map, KPI cards, and charts.
