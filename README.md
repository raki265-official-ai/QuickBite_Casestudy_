<div align="center">

# 🍔 QuickBite | Food Delivery Business Case Study

**End-to-End Data Analysis • Business Insights • Data Storytelling**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

[📓 View Notebook](QuickBite_Case_Study.ipynb) · [📂 Dataset](data/) · [📊 Visualizations](charts/) · [📋 Reports](reports/)

</div>

---

## 📌 Project Overview

QuickBite is a fictional food delivery platform. This case study analyzes customer behavior, order conversion, delivery performance and customer satisfaction to identify actionable business opportunities.

The project combines business understanding, data cleaning, exploratory data analysis, KPI analysis and visual storytelling.

> **Dataset Note:** This project uses synthetic classroom data, not real company transactions. Findings are illustrative. Confirm redistribution permission before publishing the dataset publicly.

## 🎯 Business Objectives

- Identify customer drop-offs in the order conversion funnel.
- Evaluate delivery performance against a 35-minute target.
- Compare customer ratings across cities.
- Analyze monthly sales and customer segments.
- Provide actionable business recommendations.

## 📈 Key Performance Indicators

| Metric | Result |
|:---|---:|
| Total Sessions | 200 |
| Completed Orders | 48 |
| Conversion Rate | 24.00% |
| Gross Order Value | ₹26,200 |
| Total Discounts | ₹1,540 |
| Net Order Value | ₹24,660 |
| Average Order Value (AOV) | ₹545.83 |
| Average Delivery Time | 33.15 min |
| Average Customer Rating | 4.06 / 5 |

## 🛠️ Project Workflow

1. Business Problem Understanding
2. Data Understanding and Source Research
3. Data Cleaning and Preparation
4. Exploratory Data Analysis (EDA)
5. Business Metrics and KPI Analysis
6. Data Visualization and Storytelling
7. Business Recommendations

## 📊 Key Visualizations & Insights

### 1. Conversion Funnel

![Conversion Funnel](charts/07_conversion_funnel.png)

**Finding:** Only 24% of sessions convert into completed orders. The largest absolute drop-off occurs before customers reach the cart.

**Recommendation:** Investigate product discovery and checkout friction to improve conversion.

### 2. Hourly Delivery Performance

![Hourly Delivery](charts/05_hourly_delivery.png)

**Finding:** Average delivery time reaches 43.92 minutes at 8 PM, exceeding the proposed 35-minute target.

**Recommendation:** Review rider availability, dispatch and restaurant preparation during dinner hours.

### 3. City-wise Customer Ratings

![City Ratings](charts/06_city_ratings.png)

**Finding:** Kolkata has the lowest observed average rating of 3.67/5, based on three completed orders.

**Recommendation:** Investigate customer feedback and service quality while accounting for the small sample size.

### 4. Additional Exploratory Analysis

| Monthly Gross Sales | Customer Segments |
|:---:|:---:|
| ![Monthly Sales](charts/02_monthly_sales.png) | ![Customer Segments](charts/03_customer_segments.png) |

| Order Value Distribution | Delivery Time vs Rating |
|:---:|:---:|
| ![Order Distribution](charts/01_order_distribution.png) | ![Delivery Rating](charts/04_delivery_rating.png) |

- October recorded the highest sampled gross sales of ₹10,790.
- 23 of 35 observed customers placed only one order.
- Delivery time and rating show a weak linear correlation.

## 💡 Business Recommendations

| Opportunity | Recommended Action | Success Metric |
|:---|:---|:---|
| Low Conversion | Test checkout improvements | Conversion ≥ 30% |
| Delivery Delays | Review peak-hour operations | Delivery ≤ 35 min |
| Customer Satisfaction | Analyze customer feedback | Rating ≥ 4.2/5 |
| Customer Retention | Test repeat-order campaigns | Repeat Order Rate |

## 📂 Repository Structure

```text
QuickBite-Business-Case-Study/
│
├── data/
│   ├── quickbite_sessions.csv
│   ├── quickbite_messy_demo.csv
│   ├── quickbite_clean.csv
│   ├── data_dictionary.csv
│   └── source_log.csv
│
├── charts/
├── reports/
│
├── QuickBite_Case_Study.ipynb
└── README.md
```

## 🚀 How to Run the Project

1. Download or clone the repository.
2. Open the project folder in Jupyter Notebook.
3. Install the required libraries if needed:

```bash
pip install pandas matplotlib notebook ipykernel
```

4. Open `QuickBite_Case_Study.ipynb`.
5. Select **Kernel → Restart & Run All**.

All file paths are relative. Keep the notebook alongside the data, charts and reports folders.

## 📚 Data & Reports

- [Original Dataset](data/quickbite_sessions.csv)
- [Cleaned Dataset](data/quickbite_clean.csv)
- [Data Dictionary](data/data_dictionary.csv)
- [Source Log](data/source_log.csv)
- [Cleaning Log](reports/cleaning_log.csv)
- [KPI Report](reports/kpis.csv)
- [Target Comparison](reports/targets.csv)

## ⚠️ Limitations

- Small synthetic sample of 200 sessions.
- Some city and hourly averages are based on few orders.
- Actual profitability cannot be calculated without operating costs.
- Findings describe the sample, not a real food delivery company.

## 🧠 Skills Demonstrated

- Python
- Pandas
- Matplotlib
- Data Cleaning
- Exploratory Data Analysis
- KPI Analysis
- Business Case Study
- Data Visualization
- Business Storytelling

---

## AUTHOR❇️❇️

## PEDDURI RAKESH

<div align="center">

**Turning Data into Business Decisions**

Educational Data Analytics Portfolio Project

</div>

