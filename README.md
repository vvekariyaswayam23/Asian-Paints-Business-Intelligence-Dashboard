# 🎨 Asian Paints | Business Intelligence Dashboard

An interactive, three-page Power BI report designed to explore sales performance, product profitability, regional inventory, dealer activity, customer segments and marketing expenditure.

The project brings together 11 CSV tables into a connected analytical model, with reusable DAX measures and a consistent purple-and-pink visual theme inspired by Asian Paints.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-Analytics-54278F?style=flat-square) ![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-8246AF?style=flat-square) ![CSV](https://img.shields.io/badge/Data-CSV-EF548B?style=flat-square)

---

## 📌 Project Overview

The objective of this project is to transform multi-table business data into an easy-to-navigate report that supports sales monitoring, regional analysis and operational decision-making.

| Project Metric | Details |
| :--- | :--- |
| Source tables | 11 |
| Source records | 638,611 |
| Report pages | 3 |
| DAX measures | 21 |
| KPI cards | 15 |
| Analytical visuals | 12 |
| Data model | Star-schema-style model with shared dimensions |

---

## 📊 Dashboard Pages

### 01 — Executive Sales Overview

A high-level view of financial performance and reported sales targets.

**Key Performance Indicators**

- Total Revenue
- Total Profit
- Profit Margin
- Total Quantity
- Revenue vs Target %

**Visual Analysis**

- Area chart — Monthly Revenue Trend
- Donut chart — Revenue by Category
- Clustered column chart — Revenue vs Target
- Waterfall chart — Quarterly Profit Contribution

**Interactive Filters:** Year, Quarter and Region.

<img width="866" height="488" alt="Page 1" src="https://github.com/user-attachments/assets/7bbc6b81-b92a-441b-b0f8-2ee02597ca46" />


---

### 02 — Product & Regional Performance

An analytical view of product performance, geographical revenue distribution and inventory levels.

**Key Performance Indicators**

- Total Quantity
- Total Cost
- Average Closing Stock
- Average Product Master Cost
- Profit Margin

**Visual Analysis**

- Clustered bar chart — Top 10 Products by Revenue
- Map — State-wise Revenue Distribution
- Scatter chart — Revenue vs Profit by SubCategory
- Matrix heatmap — Regional Inventory Analysis

**Interactive Filters:** Year, Category and State.

<img width="869" height="484" alt="Page 2" src="https://github.com/user-attachments/assets/5b05966f-3748-4f3a-ad21-e43f76962923" />


---

### 03 — Dealer & Customer Intelligence

A focused view of dealer engagement, customer composition and marketing budget utilization.

**Key Performance Indicators**

- Active Customers
- Active Dealers
- Total Dealer Visits
- Visit Revenue
- Average Order Value

**Visual Analysis**

- Stacked bar chart — Revenue by Dealer & Customer Type
- Pie chart — Customer Mix by Type
- Line chart — Monthly Dealer Visits
- Gauge chart — Marketing Budget vs Spend

**Interactive Filters:** Year and Dealer Type.

<img width="872" height="488" alt="Page 3" src="https://github.com/user-attachments/assets/0e3b51d1-d716-4f23-8212-dd95f336d46b" />


---

## 🎬 Project Walkthrough

Explore the report pages, interactive slicers, KPI cards and custom page navigation in the dashboard walkthrough.

https://1drv.ms/v/c/add06c1d01a88aae/IQAXPZqVi6jFQ4c-1kx-K5XFAYUtHBNXMANnm6K1ORDWDHg?e=TF7zcT

---

## 🗂️ Dataset Overview

The report uses 11 CSV datasets covering customer, dealer, product, regional, financial and operational information.

| Table | Records | Purpose |
| :--- | ---: | :--- |
| DimCustomer | 100,000 | Customer information and segmentation |
| DimDate | 1,461 | Calendar and time-based analysis |
| DimDealer | 5,000 | Dealer information and classification |
| DimProduct | 500 | Product categories and subcategories |
| DimRegion | 150 | Regional and state-level analysis |
| FactSales | 300,000 | Revenue, profit, cost and sales quantities |
| FactDealerVisits | 100,000 | Dealer visits and generated revenue |
| FactInventory | 100,000 | Opening and closing stock records |
| FactTargets | 30,000 | Reported revenue and profit targets |
| MarketingCampaigns | 1,000 | Campaign budgets and expenditure |
| ProductCostMaster | 500 | Manufacturing, packaging and transport costs |
| **Total** | **638,611** | |

---

## ⚙️ Data Preparation & Modelling

The project workflow covers the following stages:

**1. Data Preparation**

- Imported CSV datasets through Power Query.
- Standardized data types and table names.
- Reviewed missing values, duplicate records and relationship keys.
- Applied text trimming where required.
- Preserved source records where business rules could not be independently confirmed.

**2. Data Modelling**

- Connected sales, inventory, targets and dealer visits through shared dimension tables.
- Used one-to-many relationships and single-direction filtering for the main fact tables.
- Connected the product cost master using ProductID.
- Maintained a separate marketing campaign table for independent budget analysis.
- Configured chronological month sorting for time-based visuals.

**3. DAX & Reporting**

- Organized reusable measures in a dedicated `All Measures` table.
- Created financial, customer, inventory, dealer and marketing KPIs.
- Applied consistent currency, percentage and numeric formatting.
- Designed interactive report pages with manual navigation and transparent KPI icons.

---

## 🧮 Selected DAX Measures

**Total Revenue**

```dax
Total Revenue = SUM(FactSales[NetSales])
```

**Profit Margin %**

```dax
Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)
```

**Revenue vs Target %**

```dax
Revenue vs Target % =
DIVIDE([Total Revenue], [Total Revenue Target])
```

**Average Closing Stock**

```dax
Average Closing Stock = AVERAGE(FactInventory[ClosingStock])
```

**Active Customers**

```dax
Active Customers = DISTINCTCOUNT(FactSales[CustomerID])
```

---

## 💡 Key Observations

Based on the unfiltered report and rounded displayed values:

- Net revenue is approximately **₹7.02 billion**, with a profit of **₹2.28 billion** and a profit margin of **32.50%**.
- The reported revenue-to-target ratio is **9.29%**, highlighting the need to review target assumptions and alignment.
- The report covers approximately **95K active customers**, **5K active dealers** and **100K dealer visits**.
- Marketing spend is approximately **₹2.04 billion** against a budget of **₹2.53 billion**, representing about **80.6%** utilization.

### Data & Interpretation Notes

- Revenue and target comparisons reflect the supplied source data; differences in target coverage and granularity should be considered before interpreting achievement as actual business performance.
- Average closing stock represents an average of recorded stock observations, not a current inventory snapshot.
- Product master cost is independent of date and region filters.
- Marketing campaign figures are independent of the Year and Dealer Type slicers.
- This is a portfolio analytics project using the supplied datasets, not an official Asian Paints financial report or an independently verified statement of company performance. INR is the report's chosen display currency.

---

## 🎨 Report Design

The report follows an **Asian Paints Minimal** theme, with consistent typography, rounded KPI cards, transparent icons and a custom top navigation bar.

| Design Element | Color |
| :--- | :--- |
| Header | `#54278F` |
| Primary Visuals | `#8246AF` |
| Accent | `#EF548B` |
| Canvas | `#F8F5FC` |
| Cards | `#FFFFFF` |

---

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- Data Modelling & Relationships
- CSV Datasets
- GitHub

---

## 🚀 How to Explore the Report

1. Download or clone this repository.
2. Open `Asian_Paints_Business_Intelligence.pbix` in Power BI Desktop.
3. If refreshing the data, update the CSV source paths in Power Query to match your local dataset files.
4. Use the navigation buttons to explore all three pages. In Power BI Desktop edit mode, use **Ctrl + Click** on navigation buttons.
5. Explore the slicers, chart interactions and tooltips for additional detail.

The map visual may require internet access and enabled map settings in Power BI Desktop.

---

## 👨‍💻 Author

**Swayam Vekariya**

Data Analytics | Business Intelligence | Power BI

---

If you found this project useful, consider giving the repository a ⭐.
