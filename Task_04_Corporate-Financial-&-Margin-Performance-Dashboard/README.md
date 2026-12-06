# Corporate Financial & Margin Performance Dashboard

**Author:** Naba Kumar Sarkar  
**Project Type:** Financial Analytics | Business Intelligence | Financial Performance Monitoring  
**Tools:** Power BI Desktop, DAX, Power Query, Excel, Financial Modeling

## Project Overview

This project focuses on building a Corporate Financial and Margin Performance Dashboard using Microsoft Power BI and the Microsoft Financial Sample dataset.

The dashboard is designed to monitor financial performance across business segments, products, and countries.

It analyzes gross sales, discounts, net sales, cost of goods sold (COGS), profit, and profit margins. It also includes variance analysis and scenario-based sensitivity modeling to help understand potential changes in financial performance.

## Project Objectives

- Monitor gross sales, discounts, net sales, COGS, and profit.
- Analyze financial performance across business segments.
- Compare profitability across products and countries.
- Evaluate discount rates and their relationship with profitability.
- Analyze monthly and quarterly financial trends.
- Create financial KPI measures using DAX.
- Develop scenario-based sales and profit analysis.
- Present financial performance through an interactive dashboard.

## Tools and Technologies

- Power BI Desktop – dashboard development.
- DAX – financial KPI calculations.
- Power Query – data cleaning and transformation.
- Microsoft Excel – source dataset.
- Financial Modeling – scenario and sensitivity analysis.

## Dataset

**Dataset:** Microsoft Financial Sample

The dataset includes fields such as:

- Segment
- Country
- Product
- Discount Band
- Units Sold
- Manufacturing Price
- Sale Price
- Gross Sales
- Discounts
- Sales
- COGS
- Profit
- Date
- Month
- Year

## Financial KPI Measures

### 1. Total Gross Sales

```DAX
Total Gross Sales =
SUM(FactFinancials[Gross Sales])
```

### 2. Total Discounts

```DAX
Total Discounts =
SUM(FactFinancials[Discounts])
```

### 3. Total Net Sales

```DAX
Total Net Sales =
SUM(FactFinancials[Net Sales])
```

### 4. Total COGS

```DAX
Total COGS =
SUM(FactFinancials[COGS])
```

### 5. Total Profit

```DAX
Total Profit =
SUM(FactFinancials[Profit])
```

### 6. Gross Profit Percentage

```DAX
Gross Profit % =
DIVIDE(
    [Total Profit],
    [Total Net Sales],
    0
)
```

### 7. COGS Ratio

```DAX
COGS Ratio =
DIVIDE(
    [Total COGS],
    [Total Net Sales],
    0
)
```

### 8. Discount Rate

```DAX
Discount Rate =
DIVIDE(
    [Total Discounts],
    [Total Gross Sales],
    0
)
```

## Dashboard Pages

### Page 1: Executive Overview

- Gross Sales KPI.
- Discounts KPI.
- Net Sales KPI.
- Total COGS KPI.
- Total Profit KPI.
- Gross Profit Margin KPI.
- Monthly financial performance trends.
- Segment and product performance.

### Page 2: Financial Analysis

- Sales and profit by business segment.
- Country-wise financial performance.
- Product-wise profitability.
- Discount band analysis.
- COGS and profit comparison.
- Financial performance waterfall chart.

### Page 3: Scenario and Variance Analysis

- Actual sales versus scenario sales.
- Actual profit versus scenario profit.
- Sales growth assumption parameter.
- Scenario-based profit calculations.
- Segment and country-level comparisons.

## Financial Modeling Assumptions

The Microsoft Financial Sample dataset does not contain an independent budget target or operating expenses field.

Therefore:

- Budget comparisons based on a percentage uplift are illustrative assumptions, not actual company budgets.
- Scenario modeling is a sensitivity analysis based on selected growth assumptions.
- Profit margin is calculated using profit divided by net sales.
- Operating margin cannot be calculated directly without operating expense data.

These assumptions should be considered when interpreting dashboard results.

## Project Files

```text
Financial_KPI_Dashboard/
├── README.md
├── Financial_Performance_Dashboard.pbix
├── Data/
└── Reports/
```

## How to View the Project

1. Download the Power BI `.pbix` file.
2. Open it using Microsoft Power BI Desktop.
3. Explore the dashboard pages.
4. Use the available slicers and scenario parameters to analyze financial performance.

## Expected Business Value

- Improved visibility into revenue and profitability.
- Better understanding of segment and product performance.
- Identification of discount-related margin patterns.
- Financial KPI monitoring.
- Scenario-based analysis to support business planning.

## Conclusion

This project demonstrates the application of Power BI, DAX, Power Query, and financial modeling concepts to develop an interactive financial performance dashboard.

It highlights how financial data can be transformed into meaningful KPIs, profitability analysis, and scenario-based insights for business decision-making.

## Author

**Naba Kumar Sarkar**  
Aspiring Data Analyst

GitHub: https://github.com/nksarkar1402
