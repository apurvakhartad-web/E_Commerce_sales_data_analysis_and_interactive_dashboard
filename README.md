# E-commerce Sales Data Analysis & Interactive Dashboard

## 1. Project Overview

This project focuses on cleaning and analysing e-commerce sales data to identify business trends, understand customer purchasing behaviour, evaluate product category performance, and generate actionable business insights.

The analysis is presented through a dashboard that provides an overview of key performance indicators, monthly profit trends, and category-level performance.

## 2. Project Objectives

- Perform data cleaning to improve data quality.
- Conduct exploratory data analysis (EDA) to identify sales and profitability trends.
- Analyse customer purchasing behaviour across customer segments.
- Evaluate product category performance.
- Develop visualisations and a dashboard to communicate business insights.
- Provide data-driven recommendations to support customer retention and revenue growth.

## 3. Dataset Overview

The dataset initially contains **10,000 records and 17 columns**, covering e-commerce transactions.

Key fields include:

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Customer_ID | Customer identifier |
| Product_Name | Product purchased |
| Category | Product category |
| Quantity | Units purchased |
| Unit_Price | Price per unit |
| Total_Revenue | Total transaction revenue |
| Discount | Discount applied |
| Net_Revenue | Revenue after discount |
| Cost_of_Goods_Sold | Cost of goods sold |
| Profit | Transaction profit |
| Order_Date | Transaction date |
| Payment_Mode | Payment method |
| Delivery_Status | Order delivery status |
| City | Customer city |
| Region | Geographical region |
| Customer_Segment | Customer classification |

## 4. Data Cleaning and Preprocessing

Data quality checks were performed before proceeding with the analysis.

**Missing Value Treatment**
- Missing payment methods (0.6%) were replaced with the mode, UPI.
- Missing city values (0.8%) were retained because corresponding region information was available.
- Missing customer segments (0.41%) were replaced with the mode, Regular.

**Duplicate Analysis**
- Identified and removed 50 fully duplicated records.
- Verified that no records shared an Order_ID.
- Checked for valid repeated transactions.

**Data Validation**
- Standardised category names by removing whitespace, correcting case, and addressing spelling inconsistencies.
- Converted date values into Pandas datetime format.
- Checked date consistency and malformed values.

After removing duplicate records, the dataset contained **9,975 records**.

## 5. Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Revenue | 291,099,727 |
| Total Orders | 9,975 |
| Average Order Value | 29,183 |
| Total Units Sold | 44,865 |
| Top-Selling Category | Electronics |
| Top Revenue-Generating Product | Smartwatch |

## 6. Exploratory Data Analysis and Key Insights

### A. Sales and Profitability Trends

- Monthly profit analysis revealed a sharp decline of approximately **21% in June 2025**.
- Category-level analysis indicated that Beauty, Electronics, Books, and Fashion contributed to this decline.
- These categories collectively account for approximately 70% of the customer base.

**Business Recommendation:**
- Review product pricing periodically against competitor offerings.
- Introduce loyalty incentives to improve customer retention.

The competitor-pricing explanation is a potential hypothesis and would require competitor pricing data for validation.

### B. Customer Insights

- The Regular customer segment records the highest order frequency.
- Electronics is the preferred category across all three customer segments based on order frequency.
- Repeat customers contribute approximately **91.3% of total revenue**.

**Business Recommendations:**
- Introduce loyalty programmes and personalised product recommendations to retain Regular customers.
- Explore cross-selling opportunities within the Electronics category.
- Use customer segmentation and clustering techniques to improve product recommendations.
- Prioritise customer retention campaigns given the substantial revenue contribution from repeat customers.

## 7. Dashboard and Visualisation

The project includes visual analysis of:

- Monthly profit trends.
- Category-level monthly profit trends.
- Customer segment contribution.
- Category-level revenue and profitability.
- Monthly revenue and profit performance.

An interactive dashboard enables analysis across customer segments.
!(E_Commerce_sales_data_analysis_and_interactive_dashboard/blob/main/outputs/dashboards/dashboard.png)

## 8. Tools and Technologies

- **Python** – Data analysis and processing.
- **Pandas** – Data manipulation and cleaning.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualisation.
- **Seaborn** – Statistical visualisation.
- **Jupyter Notebook** – Development and analysis environment.
- **ipywidgets** – Interactive dashboard controls.

## 9. Repository Structure

```text
E-commerce sales data analysis/
  data/
    raw/
    cleaned/
  notebooks/
    notebook.ipynb
  outputs/
    charts/
    dashboards/
  reports/
    report.ipynb
  README.md  
```

## 10. Conclusion

This project demonstrates the application of Python for data cleaning, exploratory data analysis, visualisation, and business insight generation.

The analysis highlights the importance of customer retention, category-level profitability monitoring, and pricing strategy in supporting sustainable e-commerce revenue growth.
