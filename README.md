# Maven Toys — End-to-End Power BI Sales & Inventory Analytics

> **An end-to-end Business Intelligence solution built with Power BI Project (PBIP), TMDL semantic modeling, Power Query M ETL, DAX Time Intelligence, and a 4-page executive dashboard analyzing Maven Toys retail operations across Mexico.**

---

## Table of Contents
1. [Executive Summary & Business Context](#1-executive-summary--business-context)
2. [Key Business Insights & Headline KPIs](#2-key-business-insights--headline-kpis)
3. [Project Architecture (PBIP + TMDL)](#3-project-architecture-pbip--tmdl)
4. [Data Sources & Schema](#4-data-sources--schema)
5. [Data Cleaning & Power Query M Pipeline](#5-data-cleaning--power-query-m-pipeline)
6. [Star Schema Data Model](#6-star-schema-data-model)
7. [Complete DAX Measure Catalog](#7-complete-dax-measure-catalog)
8. [Dashboard Walkthrough (4 Pages)](#8-dashboard-walkthrough-4-pages)
9. [Theme & UI/UX Design System](#9-theme--uiux-design-system)
10. [How to Open, Refresh & Export `.pbix`](#10-how-to-open-refresh--export-pbix)

---

## 1. Executive Summary & Business Context

**Maven Toys** is a multi-location toy retailer operating **50 stores across 29 cities in Mexico** (spanning Downtown, Commercial, Residential, and Airport locations). Management needed a unified analytics platform to answer four core operational questions:

1. **Executive Performance:** How are revenue, gross profit, and unit volume trending over time?
2. **Product & Pricing Strategy:** Which product categories and price tiers drive top-line revenue versus bottom-line profit margin?
3. **Store & Geographic Footprint:** How do store location types (Downtown vs. Commercial vs. Residential vs. Airport) and cities compare in revenue efficiency?
4. **Inventory & Stockout Risk:** Where is capital tied up in stock on hand, and which store-product combinations are currently out of stock?

This project delivers a production-structured **Power BI Project (`.pbip`)** ready to refresh against the raw CSVs and export as a self-contained **`.pbix`** file.

---

## 2. Key Business Insights & Headline KPIs

Based on **829,262 sales transactions** from **January 1, 2022 to September 30, 2023** and current store-level inventory snapshots:

| Metric | Value |
| :--- | :--- |
| **Total Revenue** | **$14,444,572.35** |
| **Total Cost** | **$10,430,543.35** |
| **Total Gross Profit** | **$4,014,029.00** |
| **Overall Profit Margin** | **27.79%** |
| **Total Units Sold** | **1,090,565** |
| **Total Transactions** | **829,262** |
| **Average Order Value (AOV)** | **$17.42** |
| **Current Stock On Hand** | **29,742 units** |
| **Inventory Value (Cost)** | **$300,209.58** ($410,240.58 retail value) |
| **Out-of-Stock Store-SKU Pairs** | **77** (out of 1,593 inventory records = **4.8%**) |

### Analytical Takeaways
- **Toys leads revenue, Electronics leads margin efficiency:** `Toys` generates **$5,093,241.00 (35.3%)** of total revenue and **$1,079,527.00** in profit. However, `Electronics` achieves **$1,001,437.00** in profit on only **$2,246,771.25 (15.6%)** of revenue—making it the highest-margin category by far (~44.6% margin).
- **Category Revenue Breakdown:**
  - `Toys`: **$5,093,241.00** (35.3% share | $1,079,527.00 profit)
  - `Art & Crafts`: **$2,705,364.26** (18.7% share | $753,354.00 profit)
  - `Electronics`: **$2,246,771.25** (15.6% share | $1,001,437.00 profit)
  - `Games`: **$2,226,836.27** (15.4% share | $673,993.00 profit)
  - `Sports & Outdoors`: **$2,172,359.57** (15.0% share | $505,718.00 profit)
- **Downtown locations dominate volume:** `Downtown` stores (29 of 50 stores) drive **$8,219,596.27 (56.9%)** of revenue, followed by `Commercial` (**$3,279,139.52 / 22.7%**), `Residential` (**$1,656,113.98 / 11.5%**), and `Airport` (**$1,289,722.58 / 8.9%**).

---

## 3. Project Architecture (PBIP + TMDL)

Instead of an opaque binary-only setup, this project uses Microsoft's modern **Power BI Project (PBIP)** format with **TMDL (Tabular Model Definition Language)** so every table, M query, relationship, and DAX measure is transparent and version-controllable:

```text
Maven_Toys_Project/
├── Maven_Toys_Dashboard.pbip                    # Power BI Desktop project entry point
├── README.md                                    # Full technical & business documentation
├── Maven_Toys_Dashboard.SemanticModel/
│   ├── definition.pbism                         # Semantic model metadata (v4.0)
│   └── definition/
│       ├── database.tmdl                        # Compatibility level 1567
│       ├── model.tmdl                           # Model culture (en-US), table refs
│       ├── expressions.tmdl                     # Parameterized DataFolderPath
│       ├── relationships.tmdl                   # Star schema relationships
│       └── tables/
│           ├── Dim_Calendar.tmdl                # Date dimension (marked DataCategory: Time)
│           ├── Dim_Products.tmdl                # Product dimension + Margin & Price Tier
│           ├── Dim_Stores.tmdl                  # Store dimension (city typo cleansed)
│           ├── Fact_Sales.tmdl                  # 829,262 transaction rows
│           ├── Fact_Inventory.tmdl              # 1,593 store-SKU stock snapshots
│           └── _Measures.tmdl                   # Dedicated measure table (17 measures)
└── Maven_Toys_Dashboard.Report/
    ├── definition.pbir                          # Report-to-SemanticModel binding
    ├── report.json                              # 4-page dashboard layout & visual specs
    └── StaticResources/
        └── RegisteredResources/
            └── MavenToysTheme.json              # Custom corporate color & card theme
```

---

## 4. Data Sources & Schema

All raw CSV files reside in `../Maven Toys Data/`:

| Source File | Rows | Role | Key Columns |
| :--- | :---: | :--- | :--- |
| `sales.csv` | 829,262 | Fact | `Sale_ID`, `Date`, `Store_ID`, `Product_ID`, `Units` |
| `inventory.csv` | 1,593 | Fact | `Store_ID`, `Product_ID`, `Stock_On_Hand` |
| `products.csv` | 35 | Dimension | `Product_ID`, `Product_Name`, `Product_Category`, `Product_Cost`, `Product_Price` |
| `stores.csv` | 50 | Dimension | `Store_ID`, `Store_Name`, `Store_City`, `Store_Location`, `Store_Open_Date` |
| `calendar.csv` | 638 | Dimension | `Date` (`1/1/2022` – `9/30/2023`) |

---

## 5. Data Cleaning & Power Query M Pipeline

All transformations are performed non-destructively inside Power Query M (`expressions.tmdl` + table partitions), with a parameterized `DataFolderPath` for easy portability:

1. **Culture-Safe Date Parsing (`Dim_Calendar`):**
   - `calendar.csv` stores dates in `M/d/yyyy` format with a UTF-8 BOM.
   - Parsed using `Table.TransformColumnTypes(..., {{"Date", type date}}, "en-US")` so dates like `1/13/2022` never fail on non-US Windows locales.
   - Enriched with `Year`, `Quarter` (`Q1`–`Q4`), `Month_Num`, `Month_Name`, `Month_Short`, `Year_Month` (`Jan 2022`), `Year_Month_Sort` (`202201` integer for chronological sorting), `Day_Name`, and `Is_Weekend` (`Weekday` / `Weekend`).
2. **Currency Cleaning & Feature Engineering (`Dim_Products`):**
   - Raw `Product_Cost` and `Product_Price` contain `$` symbols and trailing spaces (e.g., `"$9.99 "`).
   - Cleaned via `Number.From(Text.Replace(Text.Trim(_), "$", ""), "en-US")`.
   - Engineered `Unit_Margin` (`Product_Price - Product_Cost`) and `Price_Tier` (`Budget (<$10)`, `Mid-Range ($10-$20)`, `Premium (>$20)`).
3. **Data Quality Typo Fix (`Dim_Stores`):**
   - Corrected the source spelling error `"Cuidad de Mexico"` → `"Ciudad de Mexico"` via `Table.ReplaceValue` so city-level aggregations and geographic visuals group Mexico City stores accurately.
4. **Auto Date/Time Disabled (`model.tmdl`):**
   - Set `__PBI_TimeIntelligenceEnabled = 0` to prevent Power BI from generating hidden per-column date tables, keeping the VertiPaq model lean and fast.

---

## 6. Star Schema Data Model

The semantic model follows strict **Kimball Star Schema** best practices: two fact tables (`Fact_Sales` and `Fact_Inventory`) surrounded by three conformed dimensions (`Dim_Calendar`, `Dim_Products`, `Dim_Stores`), with **single-direction, many-to-one (`* : 1`)** relationships to prevent ambiguous filter paths.

```mermaid
erDiagram
    Dim_Calendar ||--o{ Fact_Sales : "Date (1:*)"
    Dim_Stores ||--o{ Fact_Sales : "Store_ID (1:*)"
    Dim_Products ||--o{ Fact_Sales : "Product_ID (1:*)"
    Dim_Stores ||--o{ Fact_Inventory : "Store_ID (1:*)"
    Dim_Products ||--o{ Fact_Inventory : "Product_ID (1:*)"

    Dim_Calendar {
        date Date PK
        int Year
        string Quarter
        int Month_Num
        string Month_Name
        string Year_Month
        int Year_Month_Sort
        string Is_Weekend
    }

    Dim_Products {
        int Product_ID PK
        string Product_Name
        string Product_Category
        double Product_Cost
        double Product_Price
        double Unit_Margin
        string Price_Tier
    }

    Dim_Stores {
        int Store_ID PK
        string Store_Name
        string Store_City
        string Store_Location
        date Store_Open_Date
    }

    Fact_Sales {
        int Sale_ID
        date Date FK
        int Store_ID FK
        int Product_ID FK
        int Units
    }

    Fact_Inventory {
        int Store_ID FK
        int Product_ID FK
        int Stock_On_Hand
    }
```

> **Why no direct relationship between `Fact_Sales` and `Fact_Inventory`?**
> Both fact tables sit at different grains (daily transactions vs. current store-SKU stock snapshot). Connecting them through conformed dimensions (`Dim_Stores` and `Dim_Products`) allows side-by-side analysis of sales velocity and stock on hand without many-to-many ambiguity.

---

## 7. Complete DAX Measure Catalog

All **17 measures** live in the dedicated `_Measures` table and are organized into 4 display folders. Measures use `DIVIDE()` for zero-safe division and `SUMX(..., RELATED(...))` to avoid storing redundant calculated revenue/cost columns on the 829K-row fact table.

### `01. Core KPIs`
| Measure | DAX Expression | Purpose |
| :--- | :--- | :--- |
| **Total Revenue** | `SUMX(Fact_Sales, Fact_Sales[Units] * RELATED(Dim_Products[Product_Price]))` | Gross sales revenue at retail price |
| **Total Cost** | `SUMX(Fact_Sales, Fact_Sales[Units] * RELATED(Dim_Products[Product_Cost]))` | Total COGS across units sold |
| **Total Profit** | `[Total Revenue] - [Total Cost]` | Gross profit (`$`) |
| **Profit Margin %** | `DIVIDE([Total Profit], [Total Revenue], 0)` | Gross profit as a % of revenue |
| **Total Units Sold** | `SUM(Fact_Sales[Units])` | Total physical units sold |
| **Total Transactions** | `COUNTROWS(Fact_Sales)` | Count of sales line items |
| **Avg Order Value** | `DIVIDE([Total Revenue], [Total Transactions], 0)` | Average revenue per transaction |

### `02. Time Intelligence`
| Measure | DAX Expression | Purpose |
| :--- | :--- | :--- |
| **Revenue PY** | `CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Dim_Calendar[Date]))` | Prior-year revenue for the selected period |
| **Revenue YoY %** | `DIVIDE([Total Revenue] - [Revenue PY], [Revenue PY], BLANK())` | Year-over-year revenue growth rate |
| **Revenue YTD** | `TOTALYTD([Total Revenue], Dim_Calendar[Date])` | Cumulative year-to-date revenue |

### `03. Store & Product`
| Measure | DAX Expression | Purpose |
| :--- | :--- | :--- |
| **Active Stores** | `DISTINCTCOUNT(Fact_Sales[Store_ID])` | Count of stores with sales in context |
| **Active Products** | `DISTINCTCOUNT(Fact_Sales[Product_ID])` | Count of SKUs sold in context |
| **Revenue per Store** | `DIVIDE([Total Revenue], [Active Stores], 0)` | Average revenue generated per active store |

### `04. Inventory & Supply`
| Measure | DAX Expression | Purpose |
| :--- | :--- | :--- |
| **Total Stock On Hand** | `SUM(Fact_Inventory[Stock_On_Hand])` | Total units currently in store inventory |
| **Inventory Value (Cost)** | `SUMX(Fact_Inventory, Fact_Inventory[Stock_On_Hand] * RELATED(Dim_Products[Product_Cost]))` | Capital tied up in inventory at cost |
| **Out of Stock SKUs** | `CALCULATE(COUNTROWS(Fact_Inventory), Fact_Inventory[Stock_On_Hand] = 0)` | Count of store-product pairs with `0` stock |
| **Out of Stock %** | `DIVIDE([Out of Stock SKUs], COUNTROWS(Fact_Inventory), 0)` | Share of store-SKU combinations out of stock |

---

## 8. Dashboard Walkthrough (4 Pages)

Designed on a **1280 × 720 (16:9)** canvas with consistent top header banners and dropdown slicers:

1. **Executive Overview**
   - **Slicers:** `Year`, `Store_Location`, `Product_Category`
   - **KPI Cards:** `Total Revenue`, `Total Profit`, `Profit Margin %`, `Total Units Sold`, `Total Transactions`
   - **Visuals:** Monthly Revenue & Profit Trend (Line & Clustered Column), Revenue Share by Store Location (Donut), Revenue & Profit by Product Category (Clustered Bar), Store Performance Summary (Table)
2. **Product Analytics**
   - **Slicers:** `Year`, `Product_Category`, `Price_Tier`
   - **KPI Cards:** `Active Products`, `Avg Order Value`, `Total Units Sold`, `Profit Margin %`
   - **Visuals:** Profit by Product (Clustered Bar), Units Sold by Price Tier (Clustered Column), Product Catalog Performance (Table)
3. **Store Performance**
   - **Slicers:** `Year`, `Store_Location`, `Store_City`
   - **KPI Cards:** `Active Stores`, `Revenue per Store`, `Total Revenue`, `Total Profit`
   - **Visuals:** Revenue & Profit by Store Location (Clustered Column), Revenue by City (Clustered Bar), Store-Level Leaderboard (Table)
4. **Inventory Health**
   - **Slicers:** `Store_Location`, `Product_Category`, `Store_City`
   - **KPI Cards:** `Total Stock On Hand`, `Inventory Value (Cost)`, `Out of Stock SKUs`, `Out of Stock %`
   - **Visuals:** Stock On Hand by Product Category (Clustered Bar), Out of Stock SKUs by Store Location (Clustered Column), Store & Product Inventory Risk (Table)

---

## 9. Theme & UI/UX Design System

Defined in `MavenToysTheme.json`:
- **Canvas Background:** `#F4F6F9` (soft neutral slate for high visual contrast)
- **Card & Visual Containers:** `#FFFFFF` with `#E2E8F0` subtle 1px border and `8px` rounded corners
- **Primary Brand Navy:** `#1B2A4A` (header banner & primary series)
- **Accent Teal:** `#0D9488` (secondary series & table accent)
- **Supporting Palette:** `#F59E0B` (Amber), `#3B82F6` (Blue), `#EC4899` (Pink), `#8B5CF6` (Violet), `#10B981` (Emerald), `#EF4444` (Alert Red)
- **Typography:** `Segoe UI Semibold` (`12pt`) for visual titles, `#1E293B` dark slate foreground

---

## 10. How to Open, Refresh & Export `.pbix`

1. Double-click **`Maven_Toys_Dashboard.pbip`** to open the project in **Power BI Desktop**.
2. Click **Apply changes** on the top notification bar (or **Home → Refresh**) to load all 829,262 sales rows and dimension tables into the VertiPaq engine.
3. Click **File → Save As** and save as **`Maven_Toys_Dashboard.pbix`** for sharing or publishing to the Power BI Service.
