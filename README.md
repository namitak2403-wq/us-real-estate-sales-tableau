<div align="center">

# 🏠 US Real Estate Sales Analytics (2011–2022) — Tableau

**Interactive Geospatial, Property-Type & Town-Level Real Estate Market Analysis Across 526,276 Transactions (~$234.63 Billion)**

[![Tableau](https://img.shields.io/badge/Tableau-2%20Dashboards%20%7C%207%20Sheets-E97627?style=flat-square&logo=tableau&logoColor=white)](workbook/Real_Estate_Sales_Analysis.twb)
[![Dataset](https://img.shields.io/badge/Records-526%2C276%20Sales-blue?style=flat-square)](data/Real_Estate_Sales_2011-2022_GL_1.xlsx)
[![Portfolio](https://img.shields.io/badge/Back%20to%20Profile-namitak2403--wq-181717?style=flat-square&logo=github)](https://github.com/namitak2403-wq)

</div>

---

## 📌 Project Overview

A large-scale **Tableau** business intelligence workbook analyzing **526,276 property sale records** (`List Year` 2011–2021, `Date Recorded` through 2022) totaling **`$234,625,769,816.34` (`~$234.63 Billion`)** across **50 US states** and **11 property categories**. Features dynamic metric switching (`Sale Amount` vs. `Assessed Value` parameter), sale-price tiering, geospatial distribution maps, and town-level sales ratio benchmarking.

---

## ⚙️ Workbook Architecture & Calculated Fields

| Component | Details |
| :--- | :--- |
| **Dashboards (2)** | `Real Estate Insights Dashboard` · `Storytelling & Publishing` |
| **Worksheets (7)** | `Geographical Map (Sales Distribution)` · `Total Sale Amount by Town` · `Distribution of Property Types` · `Volume of Sales by Residential Type` · `Town-wise Performance & Sales Ratio` · `Average Sales Ratio by Town andResidential Type` · `Year-over-Year or Month-on-Month Sales` |
| **Dynamic Parameter** | **`Select Metric`** (`"Sale Amount"` / `"Assessed Value"`) powering **`Dynamic Metric`** across sheets |
| **Calculated Fields** | **`Sale Year`** (`YEAR([Date Recorded])`) · **`Sale Category`** (`Low < $175K`, `Medium $175K–$320K`, `High > $320K`) |
| **Dataset Scope** | `526,276` rows × `14` attributes (`Serial Number`, `List Year`, `Date Recorded`, `Town`, `Address`, `Assessed Value`, `Sale Amount`, `Sales Ratio`, `Property Type`, `Residential Type`, `Non Use Code`, `Assessor Remarks`, `OPM remarks`, `State`) |

---

## 📈 Dashboard & Worksheet Previews

<p align="center">
  <img src="assets/real_estate_insights_dashboard.png" alt="Real Estate Insights Dashboard Preview" width="46%" />
  <img src="assets/storytelling_publishing.png" alt="Storytelling & Publishing Dashboard Preview" width="46%" />
</p>
<p align="center">
  <img src="assets/geographical_map_sales_distribution.png" alt="Geographical Map Sales Distribution" width="30%" />
  <img src="assets/total_sale_amount_by_town.png" alt="Total Sale Amount by Town" width="30%" />
  <img src="assets/distribution_of_property_types.png" alt="Distribution of Property Types" width="30%" />
</p>
<p align="center">
  <img src="assets/town_wise_performance_sales_ratio.png" alt="Town-wise Performance and Sales Ratio" width="30%" />
  <img src="assets/volume_of_sales_by_residential_type.png" alt="Volume of Sales by Residential Type" width="30%" />
  <img src="assets/year_over_year_or_month_on_month_sales.png" alt="Year-over-Year / Month-on-Month Sales Trend" width="30%" />
</p>

---

## 🗂️ Repository Structure

```text
us-real-estate-sales-tableau/
├── assets/                                     # Extracted Tableau view & dashboard previews
├── data/
│   └── Real_Estate_Sales_2011-2022_GL_1.xlsx   # 526,276 real estate transaction records
├── workbook/
│   └── Real_Estate_Sales_Analysis.twb          # Tableau workbook (2 dashboards, 7 worksheets)
└── README.md
```

---

## 🚀 How to Open

1. Download the repository locally and open [`workbook/Real_Estate_Sales_Analysis.twb`](workbook/Real_Estate_Sales_Analysis.twb) in **Tableau Desktop** or **Tableau Public**.
2. If prompted to locate the Excel data source, point the connection to `data/Real_Estate_Sales_2011-2022_GL_1.xlsx`.
3. Use the **`Select Metric`** parameter control on the dashboard to toggle interactively between **`Sale Amount`** and **`Assessed Value`**.

---

<div align="center">
  <b>Author:</b> <a href="https://github.com/namitak2403-wq">Namita Kumari</a> · Data Analyst (Fresher) | SQL · Python · Excel · Power BI · Tableau · Gen AI for BI
</div>
