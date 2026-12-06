# Customer Cohort & Churn Analytics

**Author:** Naba Kumar Sarkar  
**Project Type:** Customer Analytics | Churn Analysis | Cohort Analysis  
**Tools:** Power BI, Python, Pandas, Plotly, Excel

## Project Overview

This project focuses on analyzing customer churn and retention patterns using the IBM Telco Customer Churn dataset.

The objective is to understand customer behavior, identify customer groups with higher churn rates, evaluate subscription-related churn patterns, and develop data-driven recommendations to improve customer retention.

The project combines customer segmentation, cohort analysis, and interactive visualizations to explore factors associated with customer churn.

## Project Objectives

- Calculate the overall customer churn rate.
- Analyze customer retention across tenure groups.
- Compare churn across contract types.
- Understand the relationship between payment methods and churn.
- Explore the impact of monthly charges on churn.
- Identify customer segments with higher churn rates.
- Develop recommendations to improve customer retention.

## Tools and Technologies

- Power BI Desktop – interactive dashboard development.
- Python – data analysis.
- Pandas – data cleaning and manipulation.
- Plotly – interactive visualization.
- Excel – data inspection and supporting analysis.

## Dataset

**Dataset:** IBM Telco Customer Churn

The dataset contains customer information, including subscription details, tenure, contract type, payment method, monthly charges, services, and churn status.

## Key Analysis Areas

### 1. Customer Churn Analysis

Calculate the overall churn rate:

```DAX
Churn Rate % =
DIVIDE(
    [Churned Customers],
    [Total Customers],
    0
)
```

### 2. Customer Cohort Analysis

Group customers based on subscription tenure, such as:

- 0–12 months.
- 13–24 months.
- 25–48 months.
- 49+ months.

Analyze customer retention patterns across these tenure groups.

### 3. Contract Analysis

Compare churn patterns across:

- Month-to-Month contracts.
- One-Year contracts.
- Two-Year contracts.

### 4. Payment Method Analysis

Explore churn patterns across different payment methods to identify customer groups that may require additional retention attention.

### 5. Monthly Charges Analysis

Analyze how monthly charges relate to customer churn and compare customer groups based on their subscription costs.

### 6. Churn Driver Analysis

Explore customer characteristics and service combinations associated with higher churn rates.

For example, investigate whether Fiber Optic customers without technical support show different churn behavior.

## Dashboard Features

The planned dashboard includes:

- Overall customer count.
- Churned customer count.
- Churn rate percentage.
- Tenure-based cohort analysis.
- Contract-type comparison.
- Payment-method analysis.
- Monthly-charge analysis.
- Churn heatmap or service-tier comparison.
- Customer retention insights.

## Project Files

```text
Customer_Churn_Analytics/
├── README.md
├── Customer_Churn_Analysis.pbix
├── customer_churn_analysis.ipynb
├── Data/
└── Reports/
```

## How to View the Project

**Power BI:**
1. Download the `.pbix` file.
2. Open it using Microsoft Power BI Desktop.
3. Explore the report pages and interactive filters.

**Python:**
1. Install the required libraries:

```bash
pip install pandas plotly jupyter
```

2. Open the notebook in Jupyter.
3. Run the analysis cells sequentially.

## Expected Business Value

- Better understanding of customer churn behavior.
- Identification of customer groups requiring retention attention.
- Improved visibility into tenure and contract-related churn patterns.
- Data-driven customer retention recommendations.

## Conclusion

This project demonstrates how customer cohort analysis, churn metrics, and interactive dashboards can be used to understand customer retention behavior and support data-driven business decisions.

## Author

**Naba Kumar Sarkar**  
Aspiring Data Analyst

GitHub: https://github.com/nksarkar1402
