# 📊 Excel Sales Data Analysis & Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/Project-Data%20Analytics-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-orange?style=for-the-badge" />
</p>

<p align="center">
  <b>Turning Raw Sales Data into Meaningful Business Insights</b>
</p>

---

## 📌 Project Overview

This project focuses on analyzing retail sales data using **Microsoft Excel**. It demonstrates practical data analysis techniques, including customer analysis, sales performance evaluation, What-If Analysis, descriptive statistics, linear regression, monthly growth analysis, and dashboard creation.

The objective is to transform raw sales data into meaningful business insights that can support data-driven decision-making.

## 🎯 Project Objectives

- Analyze overall sales and profit performance.
- Identify high-value customers based on total purchases.
- Evaluate the impact of discounts on total profit.
- Analyze the relationship between sales and profit.
- Calculate monthly sales growth.
- Compare sales performance across regions and product categories.
- Create visualizations to communicate key business insights.

## 📁 Dataset Overview

The dataset contains **200 sales transactions** with the following columns:

| Column | Description |
|:---|:---|
| `Customer_ID` | Unique customer identifier |
| `Customer_Name` | Customer name |
| `Region` | Sales region |
| `Product_Category` | Product category |
| `Sales` | Total sales amount |
| `Quantity` | Number of units purchased |
| `Discount` | Discount percentage |
| `Order_Date` | Date of transaction |
| `Profit` | Profit earned |
| `Year_Month` | Year and month extracted from order date |
| `Timestamp` | Timestamp generated using Excel |

**Dataset Period:** April 2024 – April 2025

**Regions:** Central, East, North, South, West

**Product Categories:** Books, Clothing, Electronics, Furniture, Office Supplies

## 📂 Workbook Structure

The Excel workbook contains the following worksheets:

| Sheet Name | Description |
|:---|:---|
| `Instructions` | Project requirements and tasks |
| `Data` | Raw sales transaction data |
| `Top_Customers` | Customer-wise sales, profit, ranking, and high-value customer analysis |
| `What_If` | Discount impact analysis on total profit |
| `Stats_Regression` | Descriptive statistics and linear regression results |
| `Monthly_Growth` | Monthly sales and percentage growth analysis |
| `Pivot_Summary` | Sales summary by region and product category |
| `Dashboard` | Key performance indicators, charts, and business insights |

---

## 🔍 Analysis Performed

### 1️⃣ Customer Analysis

- Aggregated sales and profit by Customer ID.
- Ranked customers based on total sales.
- Identified high-value customers.
- Used INDEX and MATCH to retrieve top customer information.
- Applied conditional formatting to highlight top-performing customers.

**🏆 Top Customer by Sales**

| Metric | Result |
|:---|---:|
| Customer ID | `CUST015` |
| Total Sales | **$11,611.06** |
| Total Profit | **$4,201.59** |

### 2️⃣ What-If Analysis

Evaluated how changing discount percentages can affect total profit.

| Discount | Estimated Total Profit |
|:---:|---:|
| 0% | $75,643.32 |
| 5% | $71,861.16 |
| 10% | $68,078.99 |
| 15% | $64,296.82 |
| 20% | $60,514.66 |
| 25% | $56,732.49 |

**💡 Business Insight:** The scenario analysis shows that increasing the discount percentage reduces the estimated total profit.

### 3️⃣ Descriptive Statistics

Calculated important statistical measures for Sales, Quantity, Discount, and Profit.

**Statistical Measures:**

- Mean
- Median
- Mode
- Standard Deviation
- Minimum
- Maximum
- Sum
- Count

### 4️⃣ Linear Regression Analysis

Analyzed the relationship between Sales and Profit.

| Metric | Value |
|:---|---:|
| Slope | 0.3509 |
| Intercept | -1.03 |
| R-Squared | 0.5982 |
| Correlation | 0.7734 |

**💡 Business Insight:** Sales and Profit show a positive relationship in the dataset.

### 5️⃣ Monthly Sales Growth

- Calculated total sales for each month.
- Compared monthly sales with the previous month.
- Calculated percentage growth.
- Used up and down arrows to represent monthly performance changes.

### 6️⃣ Regional & Product Category Analysis

Analyzed total sales across different regions and product categories.

This analysis helps compare regional performance and understand how different product categories contribute to overall sales.

### 7️⃣ Dashboard & Data Visualization

Created a sales dashboard containing key performance indicators and charts.

**📊 Key Performance Indicators (KPIs)**

| KPI | Value |
|:---|---:|
| Total Sales | **$195,217.76** |
| Total Profit | **$68,287.01** |
| Total Transactions | **200** |
| Average Order Value | **$976.09** |

**📈 Visualizations**

- Sales by Product Category
- Sales by Region
- Monthly Sales Trend

---

## 💡 Key Business Insights

1. **Top Customer:** CUST015 is the highest-performing customer based on total sales.
2. **Discount Impact:** Increasing discount percentages reduces estimated total profit in the What-If scenario.
3. **Sales & Profit Relationship:** Sales and Profit have a positive correlation.
4. **Monthly Performance:** Monthly sales performance varies throughout the analyzed period.
5. **Regional Performance:** Regional and product category summaries help identify differences in sales contribution.

---

## 🛠️ Excel Skills & Functions Used

| Category | Skills & Functions |
|:---|:---|
| Data Handling | Filters, Sorting |
| Excel Formulas | SUM, SUMIF, AVERAGE, COUNT |
| Statistical Functions | MIN, MAX, STDEV |
| Lookup Functions | INDEX, MATCH |
| Data Analysis | Linear Regression, What-If Analysis |
| Formatting | Conditional Formatting, Custom Number Formatting |
| Date Analysis | Date and Time Functions |
| Visualization | Charts, Dashboard Creation |
| Business Analysis | Monthly Growth, Customer Analysis |

## 💻 Tools Used

<p>
  <img src="https://img.shields.io/badge/Microsoft%20Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/Data%20Analysis-0078D4?style=flat-square" />
  <img src="https://img.shields.io/badge/Data%20Visualization-FF9800?style=flat-square" />
</p>

- Microsoft Excel
- Excel Formulas and Functions
- Data Analysis Techniques
- Charts and Visualizations

## 🚀 How to Use

1. Download or clone this repository.
2. Open `PR_2_Analyzer.xlsx` in Microsoft Excel.
3. Explore the `Data` sheet to understand the raw dataset.
4. Review the analysis in the individual worksheets.
5. Open the `Dashboard` sheet to explore the key metrics and visualizations.

## 🎓 Project Purpose

This project was created as part of my practical learning journey in **Data Analytics**. It demonstrates how Microsoft Excel can be used to organize, analyze, visualize, and interpret business data.

Through this project, I practiced Excel-based data analysis and developed a better understanding of how business data can be converted into actionable insights.

---

## 👨‍💻 Author

**Nitin Ingale**

**Project:** Excel Sales Data Analysis & Dashboard

**Focus Area:** Data Analytics | Microsoft Excel | Business Insights

---

<p align="center">
  <b>⭐ If you find this project useful, feel free to explore it!</b>
</p>
