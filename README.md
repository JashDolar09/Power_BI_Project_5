# 🎨 Power BI Project 5 – Asian Paints Enterprise Analytics Dashboard

### Star-Schema Data Modeling, Multi-Table Power Query, DAX Measures & 5-Page Enterprise Intelligence Report

> An end-to-end Microsoft Power BI enterprise analytics solution built on an 11-table Star Schema to evaluate revenue and profit performance against targets, analyze regional and product-level profitability, monitor dealer sales and field visits, and track multi-year growth and YTD trends across India.

---

## 👨‍💻 Author

**Jash Dolar**  
GitHub: [@JashDolar09](https://github.com/JashDolar09)

---

## 🎥 Project Explanation Video

A walkthrough video covering the 11-table Star Schema data model, Power Query transformations, DAX calculations, interactive slicers, and 5-page report navigation will be added below.

- **Video Walkthrough:** *https://drive.google.com/file/d/1CeRJ-bBF16mnOqKWq63IhVXTexqlOgFL/view?usp=sharing*

---

## 📌 Project Overview

This project demonstrates enterprise-grade **Business Intelligence & Commercial Data Analytics** using **Microsoft Power BI Desktop**. Working with **638,611 total records** across **11 relational CSV tables**, the report tracks revenue, profitability, target achievement, inventory stock, dealer sales and visits, and marketing campaigns across **5,000 dealers**, **500 products**, **7 product categories**, and **5 regions** over a 4-year calendar span (`2022–2025`).

### Core Power BI Capabilities Implemented

- **🌟 Star-Schema Data Modeling:** Designed a multi-fact relational model (`1-to-many` and `1-to-1` relationships) connecting 5 dimension tables and `ProductCostMaster` with 4 fact tables and `MarketingCampaigns`.
- **🔄 Power Query (M Language) Engineering:** Standardized column headers, enforced numeric and date data types, engineered Indian Financial Year (`FY`) periods in `DimDate`, and prepared clean relational keys (`DateKey`, `ProductID`, `RegionID`, `DealerID`, `CustomerID`).
- **🧮 Commercial & Enterprise DAX Measures:** Built custom DAX calculations for Revenue, Profit, Profit Margin %, Orders, Revenue/Profit Targets, Target Achievement %, YoY Growth %, YTD metrics, Dealer productivity, and Inventory Turnover.
- **📑 Multi-Page Executive Navigation:** Structured a cohesive 5-page report with a dark navy navigation sidebar (`#071D49`), royal blue active state (`#1D4ED8`), emerald green profit accents (`#16A34A`), and synchronized slicers.
- **🗺️ Geospatial & Multi-Dimensional Drill-Downs:** Enabled India map visuals, Top-N rankings, category treemaps, scatter plots, and executive scorecard matrices.

---

## 📋 Project Information

| Attribute | Details |
| :--- | :--- |
| **Project Name** | Power BI Project 5 – Asian Paints Enterprise Analytics Dashboard |
| **BI Tool** | Microsoft Power BI Desktop |
| **Report File** | `Asian_Paints_Dashboard.pbix` |
| **Data Model Architecture** | Multi-Fact Star Schema (11 Tables) |
| **Total Records Processed** | 638,611 rows across 11 CSV datasets |
| **Data Preparation** | Power Query Editor (M Language) |
| **Calculations** | DAX (Data Analysis Expressions) |
| **Domain** | Coatings, Manufacturing & Distribution Analytics |
| **Repository** | `JashDolar09/Power_BI_Project_5` |

---

## 🗂️ Data Model & Dataset Architecture (11 Tables)

### Dimension & Cost Master Tables (6)

| Table Name | Records | Key Columns | Description |
| :--- | :---: | :--- | :--- |
| **`DimDate`** | 1,461 | `DateKey`, `Date`, `Year`, `Quarter`, `Month`, `MonthName`, `Financial Year` | Calendar master (`2022–2025`) enriched with Indian Financial Year (`Apr–Mar`) |
| **`DimProduct`** | 500 | `ProductID`, `ProductName`, `Category`, `SubCategory` | Paint & coating product master across 7 categories (`Interior Emulsion`, `Exterior Emulsion`, `Wood Finish`, `Waterproofing`, `Primer`, `Putty`, `Industrial Coating`) |
| **`DimRegion`** | 150 | `RegionID`, `Region`, `Zone`, `State`, `City` | Geographic hierarchy across `West`, `North`, `South`, `East`, and `Central` regions |
| **`DimDealer`** | 5,000 | `DealerID`, `DealerName`, `DealerType`, `City`, `State` | Dealer master across `Premium`, `Gold`, `Silver`, `Retail`, and `Distributor` tiers |
| **`DimCustomer`** | 100,000 | `CustomerID`, `CustomerName`, `CustomerType` | Customer master across `Individual` and `Corporate` segments |
| **`ProductCostMaster`** | 500 | `ProductID`, `ManufacturingCost`, `PackagingCost`, `TransportationCost` | Product-level unit cost components mapped `1:1` with `DimProduct` |

### Fact & Marketing Tables (5)

| Table Name | Records | Key Columns | Description |
| :--- | :---: | :--- | :--- |
| **`FactSales`** | 300,000 | `InvoiceID`, `DateKey`, `ProductID`, `DealerID`, `CustomerID`, `RegionID`, `Quantity`, `SalesAmount`, `DiscountAmount`, `NetSales`, `CostAmount`, `ProfitAmount` | Transactional sales invoices, quantities, net revenue, costs, and profit |
| **`FactTargets`** | 30,000 | `DateKey`, `RegionID`, `ProductID`, `RevenueTarget`, `ProfitTarget` | Revenue and profit targets across dates, regions, and products |
| **`FactInventory`** | 100,000 | `InventoryID`, `DateKey`, `ProductID`, `RegionID`, `OpeningStock`, `ClosingStock` | Opening and closing stock levels across products and regions |
| **`FactDealerVisits`** | 100,000 | `VisitID`, `DateKey`, `DealerID`, `SalesRepID`, `VisitType`, `RevenueGenerated` | Sales representative dealer visits (`Training`, `Sales Visit`, `Demo`, `Collection`) and generated revenue |
| **`MarketingCampaigns`** | 1,000 | `CampaignID`, `CampaignName`, `Budget`, `Spend` | Campaign budget and actual marketing spend records |

---

## 🔄 Power Query – Data Preparation & Transformation

Before loading into the Power BI data model, the following transformations were performed in **Power Query Editor**:

1. **Multi-File Import & Schema Audit:** Imported all 11 CSV datasets (`638,611` total rows) and verified column structures and data completeness.

2. **Data Type Enforcement:** Set `DateKey` columns to `Whole Number`, `DimDate[Date]` to `Date`, stock/quantity fields to `Whole Number`, and monetary/target/cost fields to numeric types.

3. **Engineered `Financial Year` in `DimDate`:** Created an Indian Financial Year (`Apr–Mar`) custom column for multi-year and fiscal slicing:

   ```powerquery
   if [Month] >= 4 then "FY " & Text.From([Year]) & "-" & Text.End(Text.From([Year] + 1), 2) else "FY " & Text.From([Year] - 1) & "-" & Text.End(Text.From([Year]), 2)
   ```

4. **Month Sorting & Star Schema Linking:** Configured `DimDate[MonthName]` to sort chronologically by `DimDate[Month]` and linked dimension keys (`DateKey`, `ProductID`, `RegionID`, `DealerID`, `CustomerID`) to fact tables in **Model View**.

---

## 🧮 DAX Measures Created

### Core Revenue, Profit & Target Measures

```dax
Total Revenue = SUM('FactSales'[NetSales])

Total Profit = SUM('FactSales'[ProfitAmount])

Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)

Total Orders = DISTINCTCOUNT('FactSales'[InvoiceID])

Revenue Target = SUM('FactTargets'[RevenueTarget])

Profit Target = SUM('FactTargets'[ProfitTarget])

Target Achievement % = DIVIDE([Total Revenue], [Revenue Target], 0)

Profit Achievement % = DIVIDE([Total Profit], [Profit Target], 0)
```

### Growth, YTD, Product & Dealer Measures

```dax
YoY Revenue Growth % =
VAR PrevYearRev = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('DimDate'[Date]))
RETURN DIVIDE([Total Revenue] - PrevYearRev, PrevYearRev, 0)

YoY Profit Growth % =
VAR PrevYearProfit = CALCULATE([Total Profit], SAMEPERIODLASTYEAR('DimDate'[Date]))
RETURN DIVIDE([Total Profit] - PrevYearProfit, PrevYearProfit, 0)

YTD Revenue = TOTALYTD([Total Revenue], 'DimDate'[Date])

YTD Profit = TOTALYTD([Total Profit], 'DimDate'[Date])

Total Products = DISTINCTCOUNT('DimProduct'[ProductID])

Avg Inventory Turnover = DIVIDE(SUM('FactSales'[Quantity]), AVERAGE('FactInventory'[ClosingStock]), 0)

Total Dealers = DISTINCTCOUNT('DimDealer'[DealerID])

Avg Revenue per Dealer = DIVIDE([Total Revenue], [Total Dealers], 0)

Total Dealer Visits = COUNTROWS('FactDealerVisits')

Dealer Visit Revenue = SUM('FactDealerVisits'[RevenueGenerated])
```

---

## 📚 Report Pages & Visual Breakdown

### 📊 Page 1: Overview (Executive Overview)

Provides a high-level snapshot of revenue, profit, margins, orders, and target achievement across categories and regions.

- **Slicers:** `Date`, `Region`, `Category`, `DealerType`, `State`, `Zone`
- **KPI Cards:** `Total Revenue` (`₹7.02 Bn`), `Total Profit` (`₹2.28 Bn`), `Profit Margin %` (`32.50%`), `Total Orders` (`300K`), `Target Achievement %` (`9.29%`)
- **Visuals:**
  - Revenue Trend (Monthly Line Chart)
  - Revenue vs Target & Target Achievement % (Line and Clustered Column Chart)
  - Revenue by Category (Treemap)
  - Revenue by State / Region (India Map)
  - Executive Scorecard (Matrix across `Category` with `Target Achievement %`, `Profit Achievement %`, `YoY Revenue Growth %`, and `Profit Margin %`)

### 🗺️ Page 2: Regional Performance

Evaluates geographic revenue, state rankings, target attainment, and profit margins across regions and states.

- **Slicers:** `Date`, `Region`, `State`, `DealerType`, `Zone`
- **KPI Cards:** `Total Revenue` (`₹7.02 Bn`), `Total Profit` (`₹2.28 Bn`), `Profit Margin %` (`32.50%`), `Total Orders` (`300K`), `Target Achievement %` (`9.29%`)
- **Visuals:**
  - Revenue by State / Region (India Map)
  - Revenue by Region (Bar Chart)
  - Revenue by State (Top 10 Bar Chart)
  - Revenue vs Target & Target Achievement % by Region (Line and Clustered Column Chart)
  - Profit Margin % by State and Region (Matrix)

### 📦 Page 3: Product Analytics

Analyzes product-level revenue and profit leaders, category share, inventory turnover, and revenue-versus-profit trade-offs.

- **Slicers:** `Date`, `Category`, `SubCategory`, `ProductName`, `Zone`
- **KPI Cards:** `Total Revenue` (`₹7.02 Bn`), `Total Profit` (`₹2.28 Bn`), `Profit Margin %` (`32.50%`), `Total Products` (`500`), `Avg Inventory Turnover` (`3.72K`)
- **Visuals:**
  - Top Products by Revenue (Horizontal Bar Chart)
  - Top Products by Profit (Horizontal Bar Chart)
  - Inventory Turnover by Category (Column Chart)
  - Revenue vs Profit Scatter Analysis by Product & Category (Scatter Chart)
  - Revenue Share by Category (Donut Chart)
  - Product Performance Matrix (`ProductName`, `Total Revenue`, `Profit Margin %`)

### 🤝 Page 4: Dealer Performance

Tracks dealer revenue concentration, dealer tier contribution, monthly dealer visits, and city-level dealer footprint.

- **Slicers:** `Date`, `Region`, `DealerType`, `State`, `Zone`
- **KPI Cards:** `Total Revenue` (`₹7.02 Bn`), `Total Profit` (`₹2.28 Bn`), `Total Orders` (`300K`), `Total Dealers` (`5K`), `Avg Revenue per Dealer` (`1.40M`)
- **Visuals:**
  - Revenue by Dealer Type (Column Chart & Donut Chart)
  - Dealer Visits & Visit Revenue Trend (Combo / Line Chart by Month)
  - Dealer Revenue by City (India Map & Top Cities Bar Chart)
  - Top Dealers by Revenue (Horizontal Bar Chart)

### 📈 Page 5: Trends & Executive Summary

Highlights multi-period revenue and profit trajectories, cumulative YTD performance, YoY growth rates, and category scorecards.

- **Slicers:** `Date`, `Year`, `Region`, `State`, `DealerType`, `Zone`
- **KPI Cards:** `YTD Profit` (`572.28M`), `YTD Revenue` (`1.76 Bn`), `Total Orders` (`300K`), `Profit Margin %` (`32.50%`), `YoY Profit Growth %` (`33.51%`), `YoY Revenue Growth %` (`33.53%`)
- **Visuals:**
  - Revenue Trend & Profit Trend (Monthly Line Charts)
  - YTD Revenue Trend (Cumulative Line Chart)
  - YoY Profit Growth % Trend (Line Chart)
  - Executive Scorecard (Table comparing `Total Revenue`, `Target Achievement %`, `Revenue Target`, and `Profit Margin %` by `Category`)

---

## 🎨 Dashboard Design & Brand Theme

| Element | Colour Name | Hex Code | Usage |
| :--- | :--- | :--- | :--- |
| **Primary Sidebar** | Deep Navy Blue | `#071D49` | Left navigation panel and structural framing |
| **Active Accent** | Royal Blue | `#1D4ED8` | Active navigation button highlight and primary chart bars |
| **Positive / Profit Accent** | Emerald Green | `#16A34A` | Growth and profitability indicators |
| **Canvas Background** | Soft Light Grey | `#F4F6F9` | Dashboard canvas background for visual separation |
| **Card Surface** | Pure White | `#FFFFFF` | KPI cards, slicers, and chart containers |

---

## 📁 Repository Structure

```text
Power_BI_Project_5/
│
├── Dataset/
│   ├── DimCustomer.csv
│   ├── DimDate.csv
│   ├── DimDealer.csv
│   ├── DimProduct.csv
│   ├── DimRegion.csv
│   ├── FactDealerVisits.csv
│   ├── FactInventory.csv
│   ├── FactSales.csv
│   ├── FactTargets.csv
│   ├── MarketingCampaigns.csv
│   └── ProductCostMaster.csv
│
├── Sample Dashboard Images/
│   ├── Page 1.jpg
│   ├── Page 2.jpg
│   ├── Page 3.jpg
│   ├── Page 4_2.jpg
│   └── Page 5_2.jpg
│
├── Assets/                       # Logos, icons, or report screenshots
├── Asian_Paints_Dashboard.pbix   # Main 5-page Power BI Desktop report file
└── README.md                     # Project documentation
```

---

## 🎯 Key Learning Outcomes

- Architected an **11-table Star Schema** handling **638,611 rows** across sales, targets, inventory, dealer visits, product costs, and marketing campaigns.
- Engineered Indian Financial Year (`FY`) periods in **Power Query** and built dynamic **DAX measures** using `CALCULATE`, `DIVIDE`, `DISTINCTCOUNT`, `SAMEPERIODLASTYEAR`, and `TOTALYTD`.
- Delivered a **5-page executive Power BI report** covering overview KPIs, regional performance, product profitability and inventory turnover, dealer performance, and growth trends.

---

## 🚀 GitHub Version History

1. **Initial Commit** – Added `Asian_Paints_Dashboard.pbix`, 11 source CSV datasets, and reference dashboard images.
2. **Documentation & Final Polish Commit** – Added final report visuals and structured `README.md` documentation.