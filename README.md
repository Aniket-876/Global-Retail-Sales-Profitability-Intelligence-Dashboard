# 🌍 Global Retail Sales & Profitability Intelligence Dashboard

An interactive Power BI solution for exploring global retail sales, profitability, regional performance, product performance, discount patterns, returns, and shipping operations.

> **Built with:** Power BI Desktop · Power Query · DAX · Data Modeling · Data Visualization

## 📊 Dashboard Preview

The repository includes five screenshots captured from the Power BI report. Select any image to view it at full size.

### 1. Executive Overview
![Executive Overview](screenshots/01-executive-overview.png)

### 2. Regional Performance
![Regional Performance](screenshots/02-regional-performance.png)

### 3. Discount & Profitability
![Discount & Profitability](screenshots/03-discount-profitability.png)

### 4. Product & Category Intelligence
![Product & Category Intelligence](screenshots/04-product-category-intelligence.png)

### 5. Returns & Operations
![Returns & Operations](screenshots/05-returns-operations.png)

## 🎯 Business Objective

Turn retail transaction data into an interactive reporting experience that helps stakeholders monitor business performance and investigate:

- Sales, orders, profit, and profit margin.
- Regional and market-level performance.
- Discount patterns and their relationship with profitability.
- Product, category, sub-category, and customer-segment performance.
- Returns, return rates, shipping costs, and shipping modes.

## 📌 KPIs Shown in the Dashboard

The screenshots show the following report-level KPI values for the displayed filter state:

| KPI | Displayed value |
|---|---:|
| Total Sales | 12.64M |
| Total Orders | 25K |
| Total Profit | 1.47M |
| Return Rate | 4.7% |
| Profit Margin | 11.6% |
| Average Shipping Cost | 26.38 |
| Total Quantity | 178K |
| Total Returns | 1K |
| Sum of Discount | 7.33K |

*Values are copied from the supplied dashboard screenshots. They may change when report filters or slicers are applied.*

## 🧭 Report Pages

1. **Executive Overview** — high-level business KPIs, regional profitability, top products, segment mix, and category comparison.
2. **Regional Performance** — country sales distribution, market comparisons, regional sales and profit, and sales-versus-profit analysis.
3. **Discount & Profitability** — discount and profit comparison by category, sub-category profit, and category-level discount and sales/profit detail.
4. **Product & Category Intelligence** — top products, category/sub-category breakdown, segment profit contribution, and product profitability.
5. **Returns & Operations** — shipping cost by ship mode, return-rate trend, return rate by region and category, and sales-versus-target view.

## 🛠️ Tools & Techniques

- **Power BI Desktop:** report authoring and interactive visualizations.
- **Power Query:** data import, cleaning, and transformation.
- **DAX:** measures and KPI calculations.
- **Data Modeling:** relationships between analytical tables.
- **Interactive Reporting:** slicers, cross-filtering, and report-page navigation.

## 📂 Repository Structure

```text
global-retail-sales-profitability-dashboard/
├── README.md
├── screenshots/
│   ├── 01-executive-overview.png
│   ├── 02-regional-performance.png
│   ├── 03-discount-profitability.png
│   ├── 04-product-category-intelligence.png
│   └── 05-returns-operations.png
├── dashboard/
│   └── (add your .pbix file here)
├── data/
│   └── README.md
└── documentation/
    ├── business-problem.md
    ├── data-model.md
    ├── dax-measures.md
    └── insights-and-recommendations.md
```

## 🚀 How to Explore

1. Open the screenshots above to review the report pages.
2. Download the `.pbix` file from the `dashboard/` folder (once added).
3. Open it using Microsoft Power BI Desktop.
4. Use the slicers and report navigation to explore the analysis.

## 📁 Data & Reproducibility

The raw dataset is not included in this screenshot package. Add the dataset source, licensing details, and refresh instructions in `data/README.md` before publishing. Do not upload restricted or personally identifiable data.

## 👨‍💻 Author

**Aniket Chaudhari**  
B.Tech Computer Science · Data Analytics

**Core skills:** Power BI · DAX · Power Query · SQL · Python · Excel · Data Visualization

---

If you find this project useful, consider giving the repository a ⭐.
