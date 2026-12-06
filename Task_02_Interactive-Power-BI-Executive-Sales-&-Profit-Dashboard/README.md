# Interactive Power BI Executive Sales & Profit Dashboard

**Author:** Naba Kumar Sarkar  
**Project Type:** Business Intelligence | Data Visualization  
**Tools:** Power BI Desktop, DAX, Power Query, Data Modeling

## Project Overview

This project focuses on developing an interactive Executive Sales and Profit Dashboard using Microsoft Power BI.

The dashboard is designed to help business users monitor sales performance, profitability, product performance, and regional trends through interactive visualizations and dynamic filters.

The project uses a structured data model to organize sales, customer, product, and date information for reporting and analysis.

## Project Objectives

- Monitor overall sales and profit performance.
- Analyze sales trends over time.
- Identify high-performing and low-performing products.
- Compare sales and profitability across regions.
- Evaluate category and sub-category performance.
- Provide interactive filtering for business analysis.
- Present key performance indicators in an executive-friendly dashboard.

## Tools and Technologies

- Power BI Desktop
- DAX – analytical calculations and measures
- Power Query – data cleaning and transformation
- Data Modeling – relationship management and star schema

## Data Model

The planned data model follows a Star Schema approach:

- **Fact Orders:** Sales transactions and numerical business metrics.
- **Dim Customer:** Customer-related information.
- **Dim Product:** Product and category information.
- **Dim Date:** Calendar and time-related information.

## Key DAX Measures

The dashboard includes measures such as:

```DAX
Total Sales =
SUM(Orders[Sales])

Total Profit =
SUM(Orders[Profit])

Total Orders =
DISTINCTCOUNT(Orders[Order ID])

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)

YoY Sales Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales],
    0
)
```

Adjust table and column names to match the actual Power BI data model.

## Dashboard Features

### 1. Executive Overview
- Total Sales KPI.
- Total Profit KPI.
- Total Orders KPI.
- Profit Margin KPI.
- Monthly sales performance.

### 2. Sales Analysis
- Sales by product category.
- Sales by sub-category.
- Regional sales comparison.
- Monthly and yearly sales trends.

### 3. Profitability Analysis
- Profit by category and sub-category.
- Regional profit comparison.
- Profit margin analysis.
- Identification of high- and low-performing areas.

### 4. Interactive Filters
- Date filters.
- Region filters.
- Category filters.
- Product-related filters.

## Project Files

```text
PowerBI_Sales_Profit_Dashboard/
├── README.md
├── Superstore_Sales_Profit_Dashboard.pbix
├── Screenshots/
└── Reports/
```

## How to View the Project

1. Download the `.pbix` file from this repository.
2. Open it using Microsoft Power BI Desktop.
3. Interact with the report pages, filters, and visualizations.

## Expected Business Value

- Faster monitoring of sales and profit KPIs.
- Better understanding of product and regional performance.
- Improved visibility into business trends.
- Data-driven support for sales and profitability decisions.

## Conclusion

This project demonstrates the use of Power BI, DAX, Power Query, and data modeling to transform sales data into an interactive business intelligence dashboard for executive-level reporting.

## Author

**Naba Kumar Sarkar**  
Aspiring Data Analyst

GitHub: https://github.com/nksarkar1402
