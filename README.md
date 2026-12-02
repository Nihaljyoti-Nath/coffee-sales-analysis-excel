
# ☕ Coffee Sales Analysis Dashboard

An interactive **Excel dashboard** that analyses four years of coffee sales (2019–2022) across three countries. It combines raw order, customer and product data into a single model and surfaces sales trends, geographic performance and top customers through PivotTables, charts, slicers and a timeline filter.

[![Excel](https://img.shields.io/badge/Built%20with-Microsoft%20Excel-217346?logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel) [![Status](https://img.shields.io/badge/Status-Complete-brightgreen)](#) [![Domain](https://img.shields.io/badge/Domain-Sales%20Analytics-blue)](#)

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Business Problem](#-business-problem)
- [Business Questions](#-business-questions)
- [Key Insights](#-key-insights)
- [Dataset](#-dataset)
- [Dashboard Features](#-dashboard-features)
- [Excel Techniques Used](#-excel-techniques-used)
- [Dashboard Screenshots](#-dashboard-screenshots)
- [Repository Structure](#-repository-structure)
- [How to Use](#-how-to-use)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🔍 Overview

A coffee retailer sells four coffee types (Arabica, Excelsa, Liberica, Robusta) in multiple roast levels and package sizes to customers in the United States, Ireland and the United Kingdom. This project cleans and links the raw data, then builds an interactive dashboard so stakeholders can explore performance without touching formulas.

**Goal:** turn 1,000 raw order lines into clear, filterable answers about *what sells, where, and to whom*.

## 🎯 Business Problem

The coffee retailer has sales data spread across separate orders, customers and products tables, making it difficult to get a clear picture of overall business performance.

Without a centralized and interactive reporting system, stakeholders may struggle to identify sales trends, compare country-level performance, understand customer purchasing behaviour and evaluate the impact of product preferences and loyalty-card membership.

This project addresses the problem by cleaning and connecting the raw datasets and building an interactive Excel dashboard that turns the data into actionable business insights.

## ❓ Business Questions

1. How have total sales trended over time, and do coffee types behave differently?
2. Which countries generate the most revenue?
3. Who are the top customers?
4. Do roast type, bag size or loyalty-card membership influence sales?

## 📊 Key Insights

| Metric | Value |
|---|---|
| Total sales | **≈ $45,134** |
| Orders / order lines | 957 / 1,000 |
| Unique customers | 913 |
| Period covered | 2 Jan 2019 – 19 Aug 2022 |

- 🌍 **The US dominates revenue**: ≈ $35.6K (~79%), versus ≈ $6.7K for Ireland and ≈ $2.8K for the UK.
- ☕ **Excelsa, Liberica and Arabica are close** (≈ $12.3K, $12.1K, $11.8K); **Robusta lags** at ≈ $9.0K.
- 📈 **Sales were steady 2019–2021** (≈ $12.2K → $12.1K → $13.8K). 2022 is a partial year (data ends in August).
- 💳 **Non-loyalty customers account for more revenue** (≈ $24.2K) than loyalty-card holders (≈ $20.9K).
- 🏆 **Top-customer spend is spread thin**: the top five each spent roughly $280–$320, so there is no single dominant account.

> Figures are based on the source data. Dashboard values will change as you apply slicers. Verify these figures against your final workbook before publishing.

## 🗂 Dataset

The workbook is built on three linked tables:

| Table | Rows | Description |
|---|---:|---|
| `orders` | 1,000 | Order ID, order date, customer ID, product ID, quantity |
| `customers` | 1,000 | Customer details and loyalty card information |
| `products` | 48 | Coffee type, roast type, size (kg), unit price, price per 100g, profit |

**Derived columns in `orders`:** customer information, product information, coffee type, roast type, size, unit price, **sales** (unit price × quantity), full coffee/roast names and loyalty card status.

**Privacy note:** Public project files should not contain real customer email addresses, phone numbers or street addresses.

## 🖥 Dashboard Features

- **Total Sales Over Time**: line chart of monthly sales by coffee type, 2019–2022
- **Sales by Country**: bar chart comparing the US, Ireland and the UK
- **Top 5 Customers**: bar chart of highest-spending customers
- **Interactive filters**: slicers for *Size*, *Roast Type* and *Loyalty Card*, plus an *Order Date* timeline, all controlling every chart at once

## 🛠 Excel Techniques Used

- **XLOOKUP**: pulling customer attributes into orders
- **INDEX / MATCH**: pulling product attributes by Product ID
- **Nested IF**: expanding codes (e.g. `Ara` → Arabica, `D` → Dark)
- **Calculated columns**: sales = unit price × quantity
- **PivotTables & PivotCharts**: aggregation and visualisation
- **Slicers & Timeline**: interactive dashboard filtering
- **Data cleaning**: handling blank emails, consistent formats, structured tables

## 🖼 Dashboard Screenshots

### Dashboard Overview
![Dashboard Overview](screenshots/01-dashboard-overview.png)

### Sales Trend
![Sales Trend](screenshots/02-sales-trend.png)

### Sales by Country
![Country Sales](screenshots/03-country-sales.png)

### Top 5 Customers
![Top 5 Customers](screenshots/04-top-5-customers.png)

### Interactive Dashboard
![Interactive Dashboard](screenshots/05-interactive-dashboard.png)

## 📁 Repository Structure

```text
coffee-sales-analysis-excel/
│
├── data/
│   └── coffeeOrdersData.xlsx
│
├── screenshots/
│   ├── 01-dashboard-overview.png
│   ├── 02-sales-trend.png
│   ├── 03-country-sales.png
│   ├── 04-top-5-customers.png
│   └── 05-interactive-dashboard.png
│
├── Coffee_Sales_Analysis_Dashboard.xlsx
├── README.md
└── .gitignore
```

**Sheets in the dashboard workbook:** `Dashboard` · `TotalSales` · `CountryBarChart` · `Top5Customers` · `orders` · `customers` · `products`

## 🚀 How to Use

1. Clone or download this repository:

   ```bash
   git clone https://github.com/Nihaljyoti-Nath/coffee-sales-analysis-excel.git
   ```

2. Open `Coffee_Sales_Analysis_Dashboard.xlsx` in **Microsoft Excel 2021 or Microsoft 365** (required for `XLOOKUP`, slicers and timelines).
3. Go to the **Dashboard** sheet and use the slicers and timeline to explore the data.
4. To refresh after editing data: **Data → Refresh All**.

> ⚠️ Google Sheets and older Excel versions may not support `XLOOKUP`, slicers or the timeline.

## 🔮 Future Improvements

- Add KPI cards (total sales, total profit, average order value)
- Include profit analysis using the `Profit` column
- Add a product-level view (roast type × size performance)
- Rebuild in Power BI or Tableau for web sharing

## 👤 Author

**Nihaljyoti Nath**

BCA Graduate

[LinkedIn](https://www.linkedin.com/in/nihaljyoti-nath-0688a6289) · [GitHub](https://github.com/Nihaljyoti-Nath) · nihaljyotin@gmail.com

---
