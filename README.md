# 📊 Analyzing and Visualizing Regional Sales Performance

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Pivot Tables](https://img.shields.io/badge/Feature-Pivot%20Tables%20%7C%20Dashboard-1F6B3A?style=for-the-badge)
![Regression](https://img.shields.io/badge/Analysis-Regression%20%7C%20EDA-FF6B35?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Retail%20Electronics-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![GUVI x HCL](https://img.shields.io/badge/Certification-GUVI%20x%20HCL-blue?style=for-the-badge)

---

## 📌 Project Overview

This project analyzes regional sales performance data for **ABC Electronics** — a retail electronics business — using **Microsoft Excel** as the primary tool. The analysis covers 4,000+ transactions across multiple regions, product categories, and time periods.

The project follows a complete **ELT (Extract → Load → Transform)** workflow, progressing from raw data cleaning through advanced visualization, regression analysis, and an interactive Excel dashboard — all built entirely within Excel.

**Live Excel File:** [View on OneDrive](https://1drv.ms/x/c/960762393EC990F2/IQCnQIbvyPTPTZn5gqD5RB7mAf377V6l80FMQODHJow2APw?e=bfOOQd)

---

## ❗ Business Problem

The retail electronics industry generates massive volumes of transactional sales data across regions and product categories. Without structured analysis, this data remains unused — leading to:

- 📉 Inability to identify which regions and categories drive the most revenue and profit
- 💸 Poorly calibrated discount strategies that erode profit margins
- 🔍 No visibility into performance trends for managerial decision-making
- 📊 Lack of interactive tools for real-time performance tracking

This project solves these challenges by converting raw, messy data into a clean, interactive dashboard with actionable business insights.

---

## 🎯 Project Objectives

1. Clean and standardize a 4,000+ row sales dataset with inconsistencies in region names and data types
2. Perform exploratory data analysis (EDA) to identify revenue and profit patterns
3. Calculate key performance metrics using Excel formulas (average sales, total profit, discount impact)
4. Build pivot tables to summarize performance by region and product category
5. Conduct regression analysis to quantify the relationship between discounts and sales
6. Develop an interactive Excel dashboard with KPI cards and dynamic slicers

---

## 📂 Dataset

| Attribute | Details |
|---|---|
| Company | ABC Electronics (Retail) |
| Domain | Retail Electronics |
| Total Records | ~4,000 transactions |
| Time Period | 2023–2024 |
| Regions | North, South, East, West, Central |
| Product Categories | Clothing, Groceries, Furniture, Sports, Electronics |
| Key Fields | Order ID, Order Date, Region, Product Category, Sales Amount, Quantity Sold, Discount (%), Profit |

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| Microsoft Excel | Full analysis — cleaning, formulas, pivot tables, charts, regression, dashboard |
| Excel Pivot Tables | Regional & category-level aggregation |
| Excel Charts | Bar charts, pie charts, stacked bar charts |
| Excel Regression (Data Analysis ToolPak) | Discount vs. Sales impact analysis |
| Conditional Formatting | Visual highlighting of high-profit orders |
| Slicers | Dynamic dashboard filtering |

---

## 🔄 Project Workflow — 10 Tasks

```
Raw Data → Region Filter → Data Cleaning → Merging & Avg Sales →
Formulas & KPIs → Pivot Tables → Charts → Regression →
Stacked Bar Chart → Interactive Dashboard → Conditional Formatting
```

### Task 1 — Region Filter
- Filtered raw dataset by region
- Standardized inconsistent region names (e.g., `norTh` → `North`, `eAsT` → `East`, `Mes$t` → `Central`)
- Retained all 4,000+ records for complete analysis

### Task 2 — Data Cleaning
- Removed duplicates and formatting inconsistencies
- Standardized Product Category labels (e.g., `groceries` → `Groceries`)
- Fixed mixed data types in Order ID column
- Added Profit Margin (%) as a calculated column

### Task 3 — Merging & Average Sales by Region
- Computed Average Sales by Region using AVERAGEIF formulas
- Merged regional averages back into the main dataset for comparison

| Region | Avg Sales (₹) |
|---|---|
| North | ₹2,573.12 |
| West | ₹2,571.87 |
| Central | ₹2,533.94 |
| South | ₹2,511.48 |
| East | ₹2,509.72 |

### Task 4 — Formula-Based Analysis
- Computed Total Sales, Average Discount %, and Average Profit per category
- Key discount averages: Groceries 24.34% | Clothing 24.89% | Furniture 25.23% | Sports 25.67%

### Task 5 — Pivot Tables
- Built pivot tables summarizing Sales and Profit by Region × Product Category
- Clothing category highlights:

| Region | Clothing Sales (₹) | Clothing Profit (₹) |
|---|---|---|
| East | ₹8,09,438.75 | ₹3,28,052.98 |
| North | ₹5,75,975.88 | ₹2,07,145.82 |
| South | ₹5,06,619.22 | ₹2,13,715.90 |
| West | ₹1,77,486.48 | ₹76,124.51 |
| Central | ₹63,321.57 | ₹20,224.42 |
| **Grand Total** | **₹21,56,007.58** | **₹8,56,347.49** |

### Task 6 — Charts
- Bar charts: Total Sales by Region and by Product Category
- Pie chart: Revenue share distribution across regions

### Task 7 — Regression Analysis
- Used Excel Data Analysis ToolPak to run regression: Discount (%) → Sales Amount
- Quantified impact: higher discounts show non-linear effects on sales volume

### Task 8 — Stacked Bar Chart
- Built stacked bar charts to visualize category-wise sales contribution within each region
- Reveals which categories dominate each region's revenue mix

### Task 9 — Interactive Dashboard
- KPI tiles: Total Sales, Total Profit, Top Category
- Region and Category slicers for dynamic filtering
- Charts embedded for managerial quick-view insights

### Task 10 — Conditional Formatting
- Highlighted orders with Sales Amount > ₹4,000 (green)
- Flagged high-profit transactions for instant visibility
- Applied color scales to profit margin column

---

## 💡 Key Insights

- **East region leads in Clothing sales** — ₹8.09L in sales, ₹3.28L in profit (highest single region-category combination)
- **North and West have the highest average sales** — ₹2,573 and ₹2,572 respectively; strong markets for premium product focus
- **Central region is underperforming** — ₹63K in Clothing sales vs East's ₹8.09L — significant growth opportunity
- **Discount rates are uniformly high** (24–26% across categories) — regression shows this may be suppressing profit margins
- **Electronics and Furniture are major revenue contributors** alongside Clothing

---

## ✅ Business Recommendations

| Priority | Recommendation |
|---|---|
| 🔴 High | Focus inventory investment and promotions on East and North regions — highest sales and profit concentration |
| 🔴 High | Review and optimize discount strategy — current 24–26% average discounts are eroding margins |
| 🟡 Medium | Develop targeted marketing for Central region — currently the lowest-performing market |
| 🟡 Medium | Prioritize top-selling categories (Clothing, Electronics) in high-performing regions |
| 🟢 Ongoing | Use the interactive dashboard for weekly/monthly performance reviews |

---

## 🗂️ Folder Structure

```
Project-6-Regional-Sales-Performance/
│
├── README.md                                                    # Project documentation
│
├── Data/
│   └── Regional_Sales_Performance_Excel_Analysis.xlsx          # Full Excel workbook (all 10 tasks + dashboard)
│
└── Presentation/
    └── Sales_Analysis_Presentation_Jatin.pptx                  # Stakeholder presentation
```

---

## ▶️ How to Run / Explore

1. **Excel File (Primary):** Download and open `Regional_Sales_Performance_Excel_Analysis.xlsx` in Microsoft Excel (2016 or later recommended)
2. **Navigate Sheets:** Use the sheet tabs at the bottom — each tab corresponds to one project task (Raw_Data → Dashboard)
3. **Interactive Dashboard:** Go to `Dashboard(task9)` sheet — use the slicers to filter by Region or Category dynamically
4. **Regression Results:** Go to `Regression(task7)` sheet to view the statistical output of discount impact on sales
5. **OneDrive Link:** [View directly online](https://1drv.ms/x/c/960762393EC990F2/IQCnQIbvyPTPTZn5gqD5RB7mAf377V6l80FMQODHJow2APw?e=bfOOQd)

> **Note:** Enable macros and the Data Analysis ToolPak in Excel settings for full functionality.

---

## 📋 Evaluation Criteria

| Criterion | Details |
|---|---|
| Data Cleaning | Standardized 4,000+ rows — region names, category labels, data types corrected |
| Formula Accuracy | Correct use of AVERAGEIF, SUMIF, and custom profit margin formulas |
| Pivot Table Quality | Multi-dimensional summarization by Region × Category |
| Visualization | Bar, pie, stacked charts — each serving a distinct analytical purpose |
| Regression Analysis | Proper use of Data Analysis ToolPak for discount-sales relationship |
| Dashboard Design | KPI cards, dynamic slicers, embedded charts for managerial use |
| Recommendations | Strategic, prioritized, data-backed business decisions |

---

## 🏅 Certification

This project was completed as part of the **GUVI x HCL Business Analytics & Digital Marketing (BADM) Certification Program**.

> *Analyst: Jatin Sharma | Batch: BADM(BMAI-C-WD-E-B28) | Tool: Microsoft Excel | Domain: Retail Electronics*
