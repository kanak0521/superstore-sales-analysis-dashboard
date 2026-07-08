# 📊 Superstore Sales Analysis Dashboard

An end-to-end sales & profitability analysis project built on the Sample Superstore dataset — covering data cleaning, Excel dashboarding, and a full Power BI data model with DAX. Built as a data analyst portfolio project.

---

## 📌 Project Overview

Superstore Retail Inc. is a US-based multi-category retailer selling **Furniture, Office Supplies, and Technology** products across four regions to Consumer, Corporate, and Home Office customers. This project consolidates 10,194 order-line records into a single trusted analysis, identifying which regions, categories, and products actually drive **profit** — not just revenue — and quantifies the impact of discounting on margins.

**Dataset at a glance:**
- 10,194 order line items | 5,111 unique orders | 804 unique customers | 1,862 unique products
- Total Sales: **$2,326,534.35** | Total Profit: **$292,296.81** | Overall Profit Margin: **12.6%**
- 3 Categories · 17 Sub-Categories · 4 Regions · 59 States · 4 Ship Modes

---

## 🎯 Business Objectives

1. Consolidate order-level data into one trusted source
2. Identify top and bottom performing categories, regions, and products **by profit**
3. Quantify how discounting affects profitability
4. Build a self-service dashboard filterable by date, region, segment, and category
5. Deliver actionable recommendations to improve overall profit margin

---

## 🗂️ Folder Structure

```
superstore-sales-analysis-dashboard/
├── excel/
│   └── Superstore_Analysis.xlsx        # Cleaned data, pivot-style analysis, dashboard
├── docs/
│   └── PowerBI_PowerQuery_DataModel_DAX_Guide.md   # Power Query, star schema, DAX measures
├── screenshots/
│   └── dashboard_screenshot.png        # Excel dashboard preview
├── data/
│   └── sample_-_superstore.csv         # Raw source data
├── .gitignore
└── README.md
```

---

## 🛠️ Tools & Skills Used

| Tool | Used For |
|---|---|
| **Microsoft Excel** | Data cleaning, SUMIFS/COUNTIFS/AVERAGEIFS analysis, KPI dashboard, charts |
| **Power Query** | Data type correction, deduplication, custom columns |
| **Power BI / DAX** | Star schema data model, time-intelligence measures (YTD, MTD, YoY) |
| **Excel Formulas** | XLOOKUP, INDEX+MATCH, IF/IFS, TEXT, YEAR/MONTH/DAY, LEFT/RIGHT/MID, UNIQUE, FILTER, SORT |

**Skills demonstrated:** data cleaning, business requirement gathering, KPI design, dashboard design, star-schema data modeling, DAX time-intelligence, pivot-table analysis, data storytelling.

---

## 📈 Dashboard Preview

![Superstore Dashboard](screenshots/dashboard_screenshot.png)

*(Add your screenshot to `screenshots/dashboard_screenshot.png` — see the upload guide for how.)*

---

## 💡 Key Business Insights

- **Technology and Office Supplies** are the strongest profit-margin categories; a subset of Furniture sub-categories (e.g. Tables, Bookcases) show thin or negative margins despite solid sales volume.
- A cluster of **loss-making products** — largely high-discount 3D printers, large-format printers, and oversized furniture — actively drag down overall profit.
- **Deep discounting (Discount ≥ 0.3–0.8) correlates strongly with negative profit**, suggesting the discount policy on select sub-categories needs review.
- **California, New York, and Texas** lead in total sales, but leading in sales doesn't always mean leading in profit margin — worth a state-level margin audit.
- The **Consumer segment** drives the largest share of both sales and order count, making it the most important segment to protect and grow.
- **Standard Class** is the dominant ship mode by volume, while faster ship modes carry a smaller share — an opportunity to test upsell potential.

*(Full 30-insight breakdown available in the project documentation.)*

---

## 🚀 Future Improvements

- Build out the full 5-page Power BI dashboard (Executive, Product, Customer, Geographic, Profitability) from the provided DAX/model guide
- Add a returns/cancellations table if made available, to analyze order fulfillment quality
- Layer in cohort-based customer retention analysis
- Automate the Excel-to-Power BI refresh pipeline via Power Query parameters

---

## 👤 Author

**Kanak**
Data Analyst Portfolio Project — built using Excel, Power Query, and Power BI/DAX on the Sample Superstore dataset.
