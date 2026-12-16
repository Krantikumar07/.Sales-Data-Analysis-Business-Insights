 

# 📊 Sales Data Analysis & Business Insights (Microsoft Excel)

> **Transforming raw transactional sales spreadsheets into interactive executive KPIs, regional performance breakdowns, and actionable business insights.**

---

## 📌 Project Overview & Objective
- **Problem Statement:** Raw multi-region sales records contained duplicate entries, inconsistent category labels, and scattered monthly logs without clear visibility into regional profitability or discount impact.
- **Objective:** Clean and structure the raw sales dataset in Microsoft Excel, build dynamic Pivot Tables and formula-driven KPIs, and design an interactive dashboard to track revenue, profit margins, and regional growth.

---

## 🛠️ Tools & Excel Features Used
- **Tool:** Microsoft Excel
- **Data Cleaning:** `TRIM`, `PROPER`, Remove Duplicates, Data Validation, Conditional Formatting
- **Formulas & Functions:** `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `XLOOKUP` / `INDEX-MATCH`, `IFERROR`
- **Analysis & Visuals:** Pivot Tables, Pivot Charts, Slicers (Region, Category, Quarter), Combo Line & Bar Charts, Data Bars

---

## 🔄 Workflow & Methodology
1. **Data Cleaning (`Raw_Data`):**
   - Removed duplicate order records and standardized text casing across region, category, and customer columns.
   - Validated date formats, unit prices, and cost fields to eliminate calculation errors.
2. **Pivot & Formula Modeling (`Pivot_Tables`):**
   - Built structured Pivot Tables summarizing monthly revenue trends, regional sales share, and product category margins.
   - Created dynamic KPI formulas (`SUMIFS`, `AVERAGEIFS`) linked to interactive dashboard filters.
3. **Dashboard Storytelling (`Dashboard`):**
   - Designed KPI summary cards for **Total Revenue**, **Net Profit**, **Total Orders**, and **Average Order Value (AOV)**.
   - Added regional comparison bar charts, monthly revenue vs. target trend lines, and a top customer breakdown.

---

## 💡 Key Business Insights
- **Regional Revenue Leader:** The **North** region generated the highest revenue share, outperforming the East territory by a significant margin.
- **Seasonal Demand Peak:** Monthly revenue peaked in **November**, driven by festive and year-end promotional demand.
- **Category Margin Mix:** **Electronics** led overall revenue volume, while **Home Appliances** and **Apparel** delivered strong gross margin percentages.
- **Discount Optimization:** Orders with excessive discounting showed margin compression without proportional repeat order growth.

---

## 📁 Repository Structure
```text
.Sales-Data-Analysis-Business-Insights/
├── Sales_Data_Analysis_Business_Insights.xlsx   # Main Excel workbook (Raw_Data, Pivot_Tables, Dashboard)
└── README.md                                    # Project documentation & insights
