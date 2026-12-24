# Retail & E-Commerce Sales Analysis (Excel, SQL & Power BI Project)

In this project, I analyzed **over 1 million sales rows (2010–2011)** from an online retail store. I cleaned the messy raw data using **Excel Power Query** and built an **interactive Excel dashboard** to track revenue, orders, top products, and top countries.

I am building this project in three steps:
- [x] **Step 1: Excel & Power Query** — Data cleaning and interactive dashboard *(Completed)*
- [ ] **Step 2: SQL** — Writing SQL queries to check data and find business insights *(Coming Next)*
- [ ] **Step 3: Power BI** — Building a multi-page interactive Power BI report *(Planned)*

---

## Project Goal
The store sells gift items online to customers in over 40 countries. The goal of this project was to:
1. **Clean messy sales data** without losing real sales or counting returned items as positive revenue.
2. **Track main business numbers (KPIs):** Net Revenue, Total Units Sold, and Total Orders.
3. **Find key business trends:** Best-selling months, top products, and top countries.

---

## Data Source & Data Cleaning (Power Query)
- **Dataset:** [Online Retail II Dataset on Kaggle](https://kaggle.com "Online Retail II Dataset on Kaggle")
- **Data Used:** Full **2010 and 2011** sales records (~1.02 million rows and 46,291 unique orders).

### Problems I Found and Fixed in Power Query
Before making charts, I checked every column in Power Query and fixed these issues so the data became **100% valid with 0 errors and 0 empty cells**:

| Column | Problem Found | How I Fixed It |
| :--- | :--- | :--- |
| **`Customer ID`** | **28% of rows were empty** (customers who checked out as guests without an account) | Changed column type to `Text` and replaced empty cells with `"guest"` so I did not lose 28% of the store's sales |
| **`Description`** | **Less than 1% were empty**, and some product names had extra spaces | Used `Trim` to remove extra spaces and replaced empty cells with `"No Description"` |
| **`Invoice`** | Cancelled orders started with the letter **`C`** (example: `C493992`) | Kept `Invoice` as `Text` and created a new **`Transaction_Type`** column (`Sale`, `Return`, `Adjustment / Free`) |
| **`Quantity` & `Price`** | Some quantities were negative (returns), and some prices were `$0` (free/stock checks) | Marked `$0` rows as `Adjustment / Free` and created a **`Total_Sales`** column (`Quantity * Price`) |
| **`StockCode`** | Included test rows (`TEST001`) and shipping/manual fees (`POST`, `DOT`, `M`, `D`) | Filtered out test items and fees from the Top 10 Products table so only real products show |
| **`InvoiceDate`** | Included one month from 2009 (December 2009) | Extracted the **`Year`** and filtered to keep only **2010 and 2011** for a fair full-year comparison |

### Power Query Cleaning Screen
![Power Query Data Cleaning Pipeline](excel/images/power_query_pipeline.png)

---

## Excel Interactive Dashboard
I used **Excel Pivot Tables**, **Data Model (Distinct Count)**, **KPI cards**, **Slicers** (`Country`, `Transaction_Type`, `Year`), and a **Monthly Revenue Chart** so anyone can filter the numbers with one click.

### 1. Full Store View (All Countries, 2010–2011)
![Executive Dashboard Overview](excel/images/Executive_Dashboard_Overview.png)

### 2. Country Filter Example (Switzerland Only)
![Executive Dashboard Switzerland](excel/images/dashboard_switzerland_view.png)

---

## Main Business Findings (2010–2011)
- **Total Store Performance:** The store made **\$18,487,403.46 in Net Revenue**, sold **10,512,355 units**, and completed **46,291 distinct orders** across 2010 and 2011.
- **Holiday Season Peak:** Sales grow every year in **October and November**, reaching **\$1.42M in November 2010** and **\$1.46M in November 2011** before the holidays.
- **Top Countries:** The **United Kingdom** brings in the most revenue at **\$15.65M (about 85% of total sales)**, followed by **EIRE (\$596K)**, **Netherlands (\$533K)**, **Germany (\$408K)**, and **France (\$323K)**.
- **Best-Selling Products:** Top items include *Regency Cakestand 3 Tier* (**\$327.8K**), *White Hanging Heart T-Light Holder* (**\$240.3K**), and *Jumbo Bag Red Retrospot* (**\$148.8K**).

---

## Project Files
```text
online-retail-end-to-end-analytics/
├── README.md
└── excel/
    └── images/
        ├── Executive_Dashboard_Overview.png
        ├── dashboard_switzerland_view.png
        └── power_query_pipeline.png
```

---

## Skills Used
- **Excel & Power Query:** Data cleaning, removing extra spaces, replacing empty values, creating conditional columns, Pivot Tables, PivotCharts, Slicers, and Data Model (`Distinct Count`).
- **Next Steps:** SQL queries and Power BI dashboard.
