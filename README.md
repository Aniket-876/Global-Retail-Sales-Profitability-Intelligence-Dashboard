# 🌍 Global Retail Sales & Profitability Intelligence Dashboard

<p align="center">
  <strong>An Interactive Business Intelligence Solution Built with Microsoft Power BI</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Power_Query-Data_Transformation-217346?style=for-the-badge" alt="Power Query">
  <img src="https://img.shields.io/badge/DAX-KPI_Development-4479A1?style=for-the-badge" alt="DAX">
  <img src="https://img.shields.io/badge/Project-Business_Intelligence-6C5CE7?style=for-the-badge" alt="Business Intelligence">
</p>

An interactive Power BI reporting solution designed to help business stakeholders understand global retail performance across sales, profitability, regions, products, discounts, customer segments, returns, and shipping operations.

The report brings business performance indicators and detailed analytical views together in one place. Users can move from a high-level executive overview to focused analysis of regional results, product performance, discount patterns, and operational metrics.

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Project Objectives](#-project-objectives)
4. [Dataset Overview](#-dataset-overview)
5. [Technology Stack](#-technology-stack)
6. [End-to-End Project Workflow](#-end-to-end-project-workflow)
7. [Dashboard Structure](#-dashboard-structure)
8. [Key Performance Indicators](#-key-performance-indicators-kpis)
9. [Business Questions Answered](#-business-questions-answered)
10. [Analytical Approach](#-analytical-approach)
11. [Interactivity and User Experience](#-interactivity-and-user-experience)
12. [How to Open the Project](#-how-to-open-the-project)
13. [Repository Structure](#-repository-structure)
14. [Key Takeaways](#-key-takeaways)
15. [Limitations and Future Enhancements](#-limitations-and-future-enhancements)
16. [Skills Demonstrated](#-skills-demonstrated)
17. [Author](#-author)

---

## 🎯 Project Overview

| Project Detail | Description |
|---|---|
| Project Name | Global Retail Sales & Profitability Intelligence Dashboard |
| Project Type | Business Intelligence / Data Analytics |
| Main Tool | Microsoft Power BI Desktop |
| Data Preparation | Power Query |
| Calculations | DAX measures and KPI calculations |
| Data Source | Global Superstore workbook included in the repository |
| Dashboard Pages | 5 analytical report pages |
| Primary Audience | Business managers, sales teams, operations teams, and decision-makers |

### What this dashboard helps users investigate

- How much revenue and profit the business generates.
- Which regions and markets contribute to sales and profitability.
- Which products, categories, and sub-categories perform well or poorly.
- How discounting relates to sales and profit outcomes.
- How returns vary across products, categories, and regions.
- How shipping modes and shipping costs relate to business operations.

The dashboard is designed to support exploration and reporting. It helps users identify patterns and areas that may require further investigation; it does not, by itself, establish the causes of business performance changes.

---

## 🧩 Business Problem

Retail businesses generate large volumes of transaction data across customers, products, regions, orders, discounts, returns, and shipping activities. When these details are stored in spreadsheets or reviewed through separate reports, it can be difficult for decision-makers to obtain a consistent view of overall performance.

Common questions include:

- Are sales increasing while profit is also improving?
- Which regions contribute the most revenue and profit?
- Are high-discount transactions delivering healthy profitability?
- Which products and categories are responsible for strong or weak performance?
- Are product returns concentrated in particular regions or categories?
- Which shipping modes are associated with higher shipping costs?

### Proposed Solution

This project uses Power BI to bring key business metrics and supporting analysis into a multi-page interactive dashboard. Power Query supports data preparation, the data model organizes the reporting data, and DAX supports KPI calculations and analytical measures.

The report gives users a consistent starting point for monitoring performance and investigating business questions through filters, comparisons, and visual analysis.

---

## 🎯 Project Objectives

1. Create an executive-level view of global retail performance.
2. Monitor important sales, order, profit, and operational KPIs.
3. Compare sales and profitability across regions and markets.
4. Analyze product, category, sub-category, and customer-segment performance.
5. Examine discount patterns alongside sales and profit.
6. Understand return-rate patterns across available business dimensions.
7. Review shipping costs and shipping-mode performance.
8. Provide an interactive report that supports filtering and exploration.
9. Present analytical findings in a clear format that business users can understand.

---

## 📁 Dataset Overview

The repository contains a Global Superstore Excel workbook used as the dashboard's data source.

**Workbook:** `GlobalSuperstore Data.xlsx`

The dashboard analyzes retail transaction information across business dimensions such as:

| Data Area | Analytical Use |
|---|---|
| Orders and sales | Track revenue, order volume, and sales patterns |
| Profit | Compare financial performance across markets and products |
| Products and categories | Identify product and category contribution |
| Geography | Compare regional and country-level performance |
| Customer segments | Explore differences in segment contribution |
| Discounts | Examine discount distribution and its relationship with profitability |
| Returns | Review return counts and return-rate patterns |
| Shipping | Compare shipping costs and shipping modes |
| Dates | Analyze trends over time and compare reporting periods |

> **Data dictionary note:** The table above describes the business areas represented in the report. Exact source column names, data types, and relationships should be documented from the workbook and Power BI model rather than assumed from these business labels.

### Data preparation considerations

The Power Query stage is intended to make the source data suitable for reporting. Typical checks for this type of dataset include:

- Confirming column names and data types.
- Checking date fields and date granularity.
- Reviewing missing or blank values.
- Checking duplicate records at the appropriate transaction grain.
- Validating numeric fields used in sales, profit, quantity, discounts, and shipping calculations.
- Checking relationships between order, product, customer, geography, and return information.

Only describe a cleaning operation as completed when it is present in the actual Power Query steps or can be verified in the PBIX file.

---

## 🛠️ Technology Stack

| Tool / Technology | Role in the Project |
|---|---|
| **Power BI Desktop** | Dashboard development, report layout, visuals, and interactive analysis |
| **Power Query** | Data import, transformation, and preparation |
| **DAX** | Measures, KPI calculations, and analytical expressions |
| **Data Modeling** | Organizing tables and relationships for consistent reporting |
| **Microsoft Excel** | Source workbook and data inspection |
| **GitHub** | Project version control and documentation |

---

## 🔄 End-to-End Project Workflow

```mermaid
flowchart TD
    A[Global Superstore Excel Workbook] --> B[Import Data into Power BI]
    B --> C[Inspect Tables, Columns and Data Types]
    C --> D[Prepare and Transform Data in Power Query]
    D --> E[Set Up Data Model and Relationships]
    E --> F[Create DAX Measures and KPIs]
    F --> G[Build Report Visuals and Slicers]
    G --> H[Validate Totals, Filters and Visual Interactions]
    H --> I[Publish Project Files and Documentation]
```

### Workflow explanation

**1. Data import**  
Load the Global Superstore workbook into Power BI and inspect the available tables and fields.

**2. Data inspection and preparation**  
Review data types, missing values, duplicates, date fields, and the consistency of fields used in the report. Apply the required transformations in Power Query.

**3. Data modeling**  
Organize the reporting tables and establish the relationships required by the visuals and measures. Validate relationship cardinality and filter direction against the actual model.

**4. KPI and measure development**  
Create measures for the business indicators used in the report, including sales, profit, profit margin, order count, quantity, discounts, returns, and shipping cost.

**5. Dashboard development**  
Build the five report pages with KPI cards, charts, comparison visuals, tables, and slicers.

**6. Validation**  
Check totals against the source, test slicers and cross-filtering, review chart labels, and confirm that the same KPI behaves consistently across report pages.

**7. Documentation**  
Add report screenshots, explain the purpose of each page, document metric definitions, and provide instructions for opening the PBIX file.

---

## 📊 Dashboard Structure

The report is organized into five pages, each designed for a different analytical purpose.

### 1. Executive Overview

**Purpose:** Provide a high-level summary of retail business performance.

The page brings together key business indicators and visual comparisons to help users quickly understand overall performance.

**Areas covered:**
- Total sales, orders, and profit.
- Profit margin and return rate.
- Regional and market-level performance.
- Product and category contribution.
- Customer-segment performance.
- High-level comparisons and performance trends.

![Executive Overview](screenshots/01-executive-overview.png)

### 2. Regional Performance

**Purpose:** Compare business performance across geographic markets.

**Areas covered:**
- Country-level sales distribution.
- Sales and profit comparison across regions.
- Market-level performance differences.
- Regional contribution to overall business results.
- Sales-versus-profit analysis.

**Business use:** Helps stakeholders identify high-contribution markets and geographic areas that may need further investigation.

![Regional Performance](screenshots/02-regional-performance.png)

### 3. Discount & Profitability

**Purpose:** Examine discount patterns alongside sales and profit outcomes.

**Areas covered:**
- Discount comparison by category and sub-category.
- Profitability across product groups.
- Category-level sales and profit detail.
- Comparison of discount levels and profit performance.

**Business use:** Helps users investigate whether discount-heavy product groups also show weaker or stronger profitability. A visual association should not be interpreted as proof that discounts caused a profit change.

![Discount & Profitability](screenshots/03-discount-profitability.png)

### 4. Product & Category Intelligence

**Purpose:** Understand how products and product groups contribute to retail performance.

**Areas covered:**
- Top-performing products.
- Category and sub-category comparisons.
- Product profitability.
- Customer-segment contribution by product group.
- Sales and profit distribution across the product portfolio.

**Business use:** Helps users identify products and categories that contribute strongly to business results and those that may require closer review.

![Product & Category Intelligence](screenshots/04-product-category-intelligence.png)

### 5. Returns & Operations

**Purpose:** Review return patterns and operational performance.

**Areas covered:**
- Shipping cost by shipping mode.
- Return-rate trends.
- Return rates across regions and categories.
- Sales-versus-target view, where configured in the report.
- Operational comparisons across the available dimensions.

**Business use:** Helps teams investigate where returns or shipping costs are concentrated and where operational analysis may be needed.

![Returns & Operations](screenshots/05-returns-operations.png)

---

## 📌 Key Performance Indicators (KPIs)

The values below are the displayed report-level values recorded in the supplied project documentation. They represent the dashboard's displayed filter state and can change when report filters are applied.

| KPI | Displayed Value | Business Meaning |
|---|---:|---|
| Total Sales | **12.64M** | Overall sales value represented in the report |
| Total Orders | **25K** | Number of orders represented by the order-count KPI |
| Total Profit | **1.47M** | Overall profit represented in the report |
| Return Rate | **4.7%** | Return-rate KPI shown in the dashboard |
| Profit Margin | **11.6%** | Profitability relative to sales, as defined by the report measure |
| Average Shipping Cost | **26.38** | Average shipping-cost KPI shown in the report |
| Total Quantity | **178K** | Total quantity represented in the report |
| Total Returns | **1K** | Return count represented in the report |
| Sum of Discount | **7.33K** | Aggregated discount value represented in the report |

> **Important:** These are screenshot/documentation values, not guaranteed live values. They may change with slicer selections, data refreshes, or model updates. The currency/unit for monetary fields should be confirmed from the source dataset and report formatting before publication.

### KPI definitions to document alongside the actual DAX

The following are common business definitions. Use the exact measure logic from the PBIX model when documenting the final implementation.

| KPI | Common business definition | Validation point |
|---|---|---|
| Total Sales | Sum of sales amount | Confirm whether cancelled or returned orders are included |
| Total Profit | Sum of profit amount | Confirm source profit definition and sign convention |
| Profit Margin | Total Profit divided by Total Sales | Prefer a ratio of totals rather than an average of row-level margins |
| Total Orders | Distinct count of order identifiers | Confirm the order key and whether order lines are deduplicated |
| Total Quantity | Sum of quantity | Confirm units and treatment of returns |
| Return Rate | Returned orders divided by eligible orders, or the report's defined return-rate logic | Document numerator and denominator explicitly |
| Average Shipping Cost | Average of shipping cost at the intended grain | Confirm whether averaging is by order, line, or shipment |
| Total Returns | Count of return records or returned orders | Confirm the counting grain |
| Sum of Discount | Sum of the discount field or discount amount | Confirm whether the source stores a rate or monetary amount |

---

## 🔎 Business Questions Answered

The dashboard is designed to support questions such as:

### Sales and overall performance
- What is the total sales value and how does it change over time?
- How many orders and units are represented in the selected period?
- How does profit compare with sales performance?
- What does the profit-margin KPI indicate for the selected filters?

### Regional performance
- Which regions and countries contribute the most sales?
- Do high-sales markets also show high profit?
- Where are sales and profit patterns different?

### Product and category performance
- Which products contribute the most revenue?
- Which categories and sub-categories contribute most to profit?
- How does product performance differ across customer segments?

### Discount and profitability
- Which categories or sub-categories have higher discount levels?
- How do profit values vary across discount patterns?
- Which product groups should be reviewed for discount effectiveness?

### Returns and operations
- Which regions or categories show higher return rates?
- How do shipping costs compare across shipping modes?
- Are return patterns changing over time?
- Which operational areas should be investigated further?

---

## 🧠 Analytical Approach

The dashboard uses complementary visual types to support comparison and exploration.

| Visual Type | Analytical Purpose |
|---|---|
| KPI cards | Display headline business metrics |
| Bar and column charts | Compare sales, profit, discounts, and returns across categories or regions |
| Line charts | Examine trends over time |
| Maps | Explore geographic distribution, where included in the report |
| Tables and matrices | Review detailed product, category, or regional values |
| Slicers | Filter report results by relevant business dimensions |
| Cross-filtering | Explore how selections in one visual affect other visuals |

### Interpretation principles

- Compare both sales and profit; high revenue does not automatically mean high profitability.
- Review discount and profit together, while avoiding causal conclusions from descriptive charts alone.
- Interpret return rates using their numerator, denominator, and reporting grain.
- Apply the same filters when comparing regions, products, or periods.
- Confirm that totals reconcile to the source data before sharing results as business facts.

---

## 🎛️ Interactivity and User Experience

The report is designed around interactive analysis. Depending on the selected page and visual, users can:

- Filter report data using slicers.
- Compare metrics across regions, countries, categories, sub-categories, and products.
- Select a chart category to cross-filter related visuals.
- Review detailed values in tables and matrices.
- Navigate between the five report pages to move from overview to deeper analysis.

The exact slicer fields and interaction behaviour should be checked in Power BI Desktop after opening the PBIX file.

---

## 🚀 How to Open the Project

### Prerequisites

- Windows or another supported environment with Microsoft Power BI Desktop available.
- The project `.pbix` file.
- The source Excel workbook if you need to refresh or modify the data model.

### Steps

1. Open the repository on GitHub and download or clone the project files.
2. Locate the Power BI `.pbix` file in the repository.
3. Open the file using Microsoft Power BI Desktop.
4. If Power BI requests a data-source path, point it to the included `GlobalSuperstore Data.xlsx` workbook or the correct local source location.
5. Review the report pages and use the slicers to explore the data.
6. To inspect the implementation, open **Transform data** to review Power Query steps and open **Model view** and **Data view** to inspect the model.
7. Review the measures in the Fields/Data pane to confirm KPI definitions.

> If the workbook path changes after downloading the repository, update the data source path in Power BI before refreshing the report.

---

## 📂 Repository Structure

The key project assets are organized as follows. File names may be adjusted to match the latest repository contents.

```text
Global-Retail-Sales-Profitability-Intelligence-Dashboard/
│
├── Global Retail Sales  transparent BG final p.pbix
├── GlobalSuperstore Data.xlsx
├── README.md
│
└── screenshots/
    ├── 01-executive-overview.png
    ├── 02-regional-performance.png
    ├── 03-discount-profitability.png
    ├── 04-product-category-intelligence.png
    └── 05-returns-operations.png
```

---

## 💡 Key Takeaways

The report consolidates several views of retail performance in a single interactive Power BI experience:

- Executive KPIs provide a quick view of sales, orders, profit, and operating indicators.
- Regional analysis supports comparisons between geographic markets.
- Product and category analysis helps identify differences in portfolio contribution.
- Discount analysis places promotional activity alongside profitability measures.
- Returns and shipping analysis adds an operational perspective to financial reporting.

The dashboard is most useful when its KPI definitions, source data, filters, and data model are understood together.

---

## ⚠️ Limitations and Future Enhancements

### Documentation and validation items

- Add a data dictionary with exact source column names and data types.
- Document the data model, table relationships, and relationship cardinalities.
- Add the exact DAX definitions for each displayed KPI.
- Record the currency and units used by the source data.
- Include a refresh and reconciliation checklist.
- Validate all KPI totals against the source workbook and document the validation date.

### Potential future enhancements

1. Add month-over-month, quarter-over-quarter, and year-over-year comparisons.
2. Add sales and profit targets with variance indicators.
3. Add customer-level analysis such as repeat purchasing and customer lifetime value, if the data supports it.
4. Add a product profitability matrix to distinguish high-sales/high-margin and low-sales/low-margin products.
5. Add a discount-band analysis to examine profitability across discount ranges.
6. Add return-reason analysis if return-reason data is available.
7. Add drill-through pages for product, customer, and regional details.
8. Add a documented refresh process and data-quality checks.
9. Improve accessibility with descriptive titles, alt text, consistent number formatting, and colour-independent cues.

These are proposed improvements, not claims that the features are already implemented.

---

## 🧑‍💻 Skills Demonstrated

- Business Intelligence and dashboard development.
- Data preparation and transformation with Power Query.
- KPI design and DAX measure development.
- Data modeling and relationship management.
- Sales, profitability, discount, returns, and shipping analysis.
- Interactive data visualization and business communication.
- Translating business questions into analytical report pages.

---

## 👨‍💻 Author

**Aniket Chaudhari**  
B.Tech Computer Science | Data Analytics

**Core Skills:** Power BI · DAX · Power Query · Data Modeling · SQL · Python · Excel · Data Visualization

**GitHub:** [Aniket-876](https://github.com/Aniket-876)

---

If you find this project useful, consider giving the repository a ⭐.
