# QuickBite | Food Delivery Business Case Study

**Beginner-friendly data analysis · Python · pandas · Matplotlib · Jupyter Notebook**

A portfolio case study exploring order conversion, delivery performance, customer satisfaction and order economics for a fictional food delivery platform. The goal is to turn data into measurable business recommendations, not just charts.

> **Data disclaimer:** QuickBite uses a synthetic classroom dataset, not real Zomato/Eternal transactions. Public Eternal reports provide separate industry context. This project consolidates learning from lectures 1.1–1.7; it is not a submitted or graded Lecture 1.8 assignment. No data license was supplied; confirm permission before public redistribution.

## Executive summary

| KPI | Sample result | Proposed target / interpretation |
|---|---:|---|
| Sessions | 200 | Sample base |
| Completed orders | 48 | Sample orders |
| Conversion | 24.00% | 30% target |
| Gross order value | ₹26,200 | Before discounts |
| Discounts | ₹1,540 | 5.88% of gross |
| Net order value | ₹24,660 | After discount, before costs |
| Gross AOV | ₹545.83 | Preserve baseline |
| Average delivery | 33.15 min | ≤35 min overall |
| Average rating | 4.06/5 | ≥4.2 target |

**Priority decision:** investigate conversion losses and dinner-hour delivery delays. Overall delivery meets the illustrative target, but the 20:00 and 21:00 groups do not. Actual profitability cannot be calculated from the supplied fields.

## Business problem and scope

How can QuickBite improve conversion and customer experience while preserving order value and managing discounts? The case also explores weekday/weekend order economics without assuming that weekends are unprofitable.

- **Objective:** proposed three-month pilot to reach 30% conversion, average delivery ≤35 minutes and rating ≥4.2, without reducing baseline gross AOV.
- **Stakeholders:** operations, product/marketing, finance, customer support and leadership.
- **Grain:** one row per session; 200 rows, 13 original fields, eight cities, 48 completed orders and 35 observed customer IDs.
- **Date range:** recorded completed-order dates 2 Sep–25 Nov 2024; incomplete sessions have no date.
- **Out of scope:** actual profit, market-wide conclusions, causal claims and real company customer records.

## Findings and decisions

### 1. Conversion funnel — only 24% of sessions become orders

![Conversion funnel](charts/07_conversion_funnel.png)

200 sessions → 120 carts → 80 checkouts → 48 orders. Checkout completion is 60%; 32 checkout sessions are lost. The largest absolute stage loss is the 80 sessions that never reach cart. Instrument funnel events and test discovery and checkout improvements. Payment failures and hidden fees are hypotheses, not observed causes.

### 2. Delivery — dinner hours exceed the 35-minute target

![Hourly delivery](charts/05_hourly_delivery.png)

At 20:00, mean delivery is 43.92 minutes (10 orders); at 21:00, 39.45 minutes (4 orders). At 02:00 the target is also exceeded, but the hourly average is based on only one order. Review dinner-hour dispatch and restaurant prep data before adjusting staffing. Many other hours have only one or two orders.

### 3. Customer satisfaction — investigate low-rating cities

![City ratings](charts/06_city_ratings.png)

Kolkata has the lowest observed mean (3.67 from 3 orders). Bengaluru and Mumbai have 13 orders each, both averaging 3.85. Review feedback and service quality in these cities, but avoid strong rankings from small samples. Delivery and rating have weak linear association (Pearson r ≈ +0.10), not evidence of causation.

### 4. Order economics and retention

![Monthly sales](charts/02_monthly_sales.png)

October has the highest sampled gross value (₹10,790; 19 orders), 38.9% above September. This is a sample comparison, not actual business growth. Weekends have lower AOV (₹494.67 versus ₹569.09 on weekdays), yet better average ratings (4.20 versus 4.00); profit remains unknown.

![Customer segments](charts/03_customer_segments.png)

23 of 35 observed customers placed exactly one order. Consider a repeat-purchase pilot while monitoring discount rate and AOV. Observed frequency is not lifetime loyalty.

## Data preparation and reproducibility

The original 200-row input is preserved. To demonstrate data quality methods, the included separate 205-row controlled messy copy is used with five duplicates, three city spelling variants, currency-formatted values and one deliberately negative delivery duration. It removes duplicates, standardizes labels, converts types, and restores the injected duration from the original trusted copy. It validates all restored records and preserves non-order nulls. These are **injected practice errors**, not defects discovered in the original dataset. The earlier separate 30-row classroom cleaning exercise is not used as business input.

- [Data dictionary](data/data_dictionary.csv)
- [Cleaning log](reports/cleaning_log.csv)
- [Source log](data/source_log.csv)
- [KPI table](reports/kpis.csv)
- [Target comparison](reports/targets.csv)
- [Monthly metrics](reports/monthly_metrics.csv) · [City metrics](reports/city_metrics.csv) · [Funnel](reports/funnel.csv)

## Recommendations and expected impact

| Action | Success measure |
|---|---|
| Instrument checkout and run a controlled UX pilot | Conversion ≥30%, monitor AOV and payment errors |
| Review dinner-hour dispatch and restaurant delays | Delivery ≤35 min and rating ≥4.2 |
| Test repeat-purchase messaging | Repeat order rate; monitor discounts |
| Collect costs and payment failure events | Measure actual margin and validate root causes |

**Illustrative scenario:** with 200 sessions, 30% conversion implies 60 orders (+12). Holding gross AOV constant yields ₹6,550 additional gross order value. This is neither a forecast nor realized profit; costs, discount and order mix may change.

## Source and ethics notes

Historical primary reports listed for industry context (not a dataset merge; verify before quoting): [Eternal Q1 FY26, 21 July 2025](https://www.eternal.com/blog/q1fy26/), [Q2 FY26, 16 October 2025](https://www.eternal.com/blog/q2fy26-dbaadd03/), [Q3 FY26, 21 January 2026](https://www.eternal.com/blog/q3fy26/). Food delivery adjusted EBITDA margin was reported as 5.0%, 5.3%, and 5.4% respectively. Those figures do not measure QuickBite profitability. No real customer names, addresses or contact details are included. The classroom CSV is synthetic; its redistribution terms have not been independently established.

## Limitations

Small simulated sample; partial recorded dates; sparse city/hour groups; no date for non-orders (so weekday/weekend conversion is unavailable); no rider, restaurant, payment-error, cost or detailed product information. Findings are descriptive and proposed actions need validation on representative, permissioned data.

## Repository structure

```text
QuickBite-Business-Case-Study/
├── data/
│   ├── quickbite_sessions.csv
│   ├── quickbite_messy_demo.csv
│   ├── quickbite_clean.csv
│   ├── data_dictionary.csv
│   └── source_log.csv
├── charts/                  # 7 exported PNG figures
├── reports/                 # 9 generated CSV metric tables and logs
├── QuickBite_Case_Study.ipynb
└── README.md
```

- **data/**: original, practice cleaning and cleaned datasets, plus the data dictionary and source log.
- **charts/**: all seven visualizations.
- **reports/**: calculated metrics, targets and cleaning log.
- **Notebook and README**: analysis, code, findings and project documentation.

## Run locally

1. Download or clone this repository and open its root folder in a terminal.
2. Install dependencies if needed: `python -m pip install pandas matplotlib notebook ipykernel`.
3. Launch `jupyter notebook` and open [QuickBite_Case_Study.ipynb](QuickBite_Case_Study.ipynb).
4. Run all cells from the repository root. All paths are relative. The notebook rebuilds the cleaned CSV, charts and calculated reports from the included inputs. The prepared source log and data dictionary are reference tables; the original and messy input CSVs remain unchanged.

The notebook uses short, sequential cells and basic Pandas and Matplotlib commands. All 30 Python code cells were checked during preparation and all seven updated charts were generated. The notebook includes saved outputs, a reading guide, simple code explanations and actionable findings for each chart.

## Skills demonstrated

Business problem framing (SMART, stakeholders, KPI targets, CAR), ethical source research, data dictionary, session-grain audit, cleaning, validation, EDA, customer segmentation, sales and discount metrics, correlation, visualization, and business recommendations.

Educational portfolio project — review and understand the notebook before presenting it as your own work. Adapt the author details and ensure public sharing is permitted.
