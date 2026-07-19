# Data Analytics & Business Intelligence — Task 3

**Advanced SQL Analysis, KPI Modeling & Variance Dashboard**
Internship Task-3 · Maincrafts Technology

## 📌 Objective

Task-3 steps up from Task-2 into **performance analysis and decision-support analytics**:
- Perform advanced SQL queries (CASE, Subqueries, HAVING)
- Conduct trend and variance analysis
- Create calculated KPIs
- Compare current vs previous performance
- Build an executive-level dashboard

## 📂 Repository Structure

```
data-analytics-task-3/
│
├── Task3_BI_Analysis.ipynb   # Main notebook — full advanced SQL + KPI + dashboard analysis
├── task3_queries.sql         # All SQL queries used (CASE, subqueries, HAVING)
├── task3_analysis.xlsx       # Raw data + variance/performance analysis
└── README.md                 # This file
```

## 🛠️ What's Inside the Notebook

**Part A — Advanced SQL Analysis**
- Monthly performance query (Year, Month, Sales, Profit)
- Growth rate calculation using a self-join subquery (chronological, works across year boundaries)
- `CASE` statement to classify orders as High/Medium/Low Value
- `HAVING` clause to identify underperforming regions (profit below threshold)

**Part B — Excel-Style Performance Analysis**
- Variance columns: Current vs Previous Month Sales, Sales Variance, Growth %
- IF / SUMIFS / INDEX+MATCH-style logic in pandas
- Comparison tables: Region vs Profit Margin, Category vs Growth %, Segment vs Revenue Contribution

**Part C — Executive Dashboard**
- KPI cards: Total Sales, Total Profit, Profit Margin, Growth %, Total Customers
- Visuals: Line (Monthly Trend), Column (Region vs Sales), Bar (Category Profit), Table (Top Customers), Donut (Segment Contribution)
- Filter function for Year / Month / Region / Category

**Part D — Business Analysis Report**
Answers all 6 required questions:
1. Is the company growing month-over-month?
2. Which region is underperforming?
3. Which category has highest growth?
4. Are discounts reducing profit?
5. Which customer segment contributes most revenue?
6. What strategic actions should management take?

## 🚀 How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/data-analytics-task-3.git
   cd data-analytics-task-3
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl
   ```
3. Open and run the notebook:
   ```bash
   jupyter notebook Task3_BI_Analysis.ipynb
   ```
   (or upload it to Google Colab and run all cells)

> Note: No dataset was provided with the task, so the notebook generates a realistic sample Orders + Customers dataset spanning 2023–2024 so month-over-month and year-over-year growth can actually be calculated. Swap in real company data at Step 1 if available — the rest of the notebook works unchanged.

## 📋 Deliverables Checklist

- [x] SQL script file (`.sql`)
- [x] Excel performance analysis file (`.xlsx`)
- [ ] Power BI (`.pbix`) or Tableau dashboard — build separately using `task3_analysis.xlsx` as the data source
- [ ] Dashboard screenshots
- [ ] Business recommendation report (PDF)

## 🎯 Key Learning Outcomes

- Using CASE and subqueries in SQL
- Performing variance and trend analysis
- Creating calculated KPIs
- Building executive dashboards
- Interpreting business performance strategically
- 
