# Superstore Sales Performance Dashboard

## Project Overview

This project was developed as Task 3 of my Data Analytics Internship at EliteTech Intern.

The objective is to develop an interactive Tableau dashboard that analyzes retail sales, profitability, product categories, and regional performance to support data-driven business decisions.

## Tools and Technologies

- Tableau Public
- Microsoft Excel
- Data Visualization
- Business Intelligence
- Exploratory Data Analysis

## Dataset

The Sample Superstore dataset contains retail transaction information, including order dates, customer details, product categories, sales, profit, quantity, discounts, and regions.

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Sales | $2,326,534 |
| Total Profit | $292,297 |
| Total Orders | 5,111 |
| Profit Margin | 12.56% |

## Dashboard Features

- Total Sales KPI
- Total Profit KPI
- Total Orders KPI
- Profit Margin KPI
- Monthly Sales Trend
- Category-wise Sales Analysis
- Region-wise Sales Analysis
- Interactive Cross-Filters
- Dynamic KPI Updates

## Calculated Fields

### Profit Margin

`SUM([Profit]) / SUM([Sales])`

### Total Orders

`COUNTD([Order ID])`

### Total Customers

`COUNTD([Customer ID])`

## Key Business Insights

- Technology generates the highest sales among product categories.
- The West region leads in overall sales.
- The South region generates the lowest sales and may benefit from targeted sales strategies.
- Sales fluctuate over time, highlighting the importance of monitoring sales trends.
- The business achieves an overall profit margin of 12.56%.

## Live Interactive Dashboard

[View Tableau Public Dashboard]([YOUR_TABLEAU_PUBLIC_LINK](https://public.tableau.com/app/profile/shruti.vishwakarma8316/viz/SuperstoreSalesPerformanceDashboard_17980498644560/SuperstoreSalesDashboard?publish=yes))

## Conclusion

The interactive dashboard transforms retail transaction data into meaningful business insights, helping users monitor performance, identify sales opportunities, and make informed decisions.

## Author

**Shruti**

Data Analytics Intern | EliteTech Intern
