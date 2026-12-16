

 Sales Data Analysis & Business Insights (Microsoft Excel)

> **Transforming raw transactional sales spreadsheets into interactive executive KPIs, regional performance breakdowns, and actionable business insights.**

## 🖼️ Project Preview
![Sales Data Analysis & Business Insights Preview](project-preview.png.jpg)


## 📌 Project Overview & Objective
- **Problem Statement:** Raw multi-region sales records contained duplicate entries, inconsistent category labels, and scattered monthly logs without clear visibility into regional profitability or discount impact.
- **Objective:** Clean and structure the raw sales dataset in Microsoft Excel, build dynamic Pivot Tables and formula-driven KPIs, and design an interactive dashboard to track revenue, profit margins, and regional growth.

## 🛠️ Tools & Excel Features Used
1. **Spreadsheet Engine:** Microsoft Excel
2. **Data Cleaning:** `TRIM`, `PROPER`, Remove Duplicates, Data Validation, Conditional Formatting
3. **Formulas & Functions:** `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `XLOOKUP` / `INDEX-MATCH`, `IFERROR`
4. **Visualization & Controls:** Pivot Tables, Pivot Charts, Slicers (Region, Category, Quarter), Combo Line & Bar Charts, Data Bars

## 🔄 Workflow & Methodology
1. **Data Cleaning (`Raw_Data`):** Removed duplicate order records, standardized text casing across region, category, and customer columns, and validated date formats, unit prices, and cost fields.
2. **Pivot & Formula Modeling (`Pivot_Tables`):** Built Pivot Tables summarizing monthly revenue trends, regional sales share, and product category margins alongside dynamic `SUMIFS` and `AVERAGEIFS` KPI calculations.
3. **Dashboard Storytelling (`Dashboard`):** Created KPI cards for Total Revenue, Net Profit, Total Orders, and Average Order Value (AOV), paired with regional bar charts, monthly revenue vs. target trend lines, and a top customer summary.

## 💡 Key Business Insights
1. **Regional Revenue Leader:** The **North** region generated the highest revenue share, outperforming the East territory by a significant margin.
2. **Seasonal Demand Peak:** Monthly revenue peaked in **November**, driven by festive and year-end promotional demand.
3. **Category Margin Mix:** **Electronics** led overall revenue volume, while **Home Appliances** and **Apparel** delivered strong gross margin percentages.
4. **Discount Optimization:** Orders with excessive discounting showed margin compression without proportional repeat order growth.

## 📁 Repository Structure
```text
.Sales-Data-Analysis-Business-Insights/
├── Sales_Data_Analysis_Business_Insights.xlsx
├── project-preview.png
└── README.md
