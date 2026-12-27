# Sales Performance and Profitability Analysis

A Power BI business intelligence project analysing sales, profitability, salesperson performance, and target achievement across regions, categories, and sales channels.

## Table of Contents

- [Project Overview](#project-overview)
- [Business Objectives](#business-objectives)
- [Dataset Description](#dataset-description)
- [Tools & Technologies](#tools--technologies)
- [Data Preparation](#data-preparation)
- [Data Modeling](#data-modeling)
- [Dashboard Pages](#dashboard-pages)
- [Key Insights](#key-insights)
- [Business Recommendations](#business-recommendations)
- [Project Files](#project-files)
- [Project Outcome](#project-outcome)

## Project Overview

This project demonstrates an end-to-end Power BI reporting solution, from data preparation and modelling to DAX calculations and interactive dashboards. It translates transaction, cost, and target data into decision-support views for sales leadership. All monetary values are in Saudi Riyal (SAR).

## Business Objectives

The analysis addresses the following questions:

- How do net sales, profit, and profit margin vary by category, region, sales channel, and salesperson?
- How does actual sales performance compare with monthly targets, overall and by region?
- Which categories contribute most to sales and which contribute most to margin?
- Which areas require follow-up action?

## Dataset Description

The dataset is a **synthetic sales dataset** created in Excel for educational and portfolio purposes. It simulates a realistic business environment. It was **not** downloaded from Kaggle and was **not** obtained from an actual company.

The dataset covers January 2025 to October 2026 and contains the following tables:

| Table | Content |
|---|---|
| Sales_Data | 1,500 sales transactions (Order_ID, Product_ID, Category, Region, Sales_Channel, Salesperson, Net_Sales, Total_Cost, Profit) |
| Products | Product_ID, Product_Name, Category, Unit_Cost, Unit_Price |
| Monthly_Targets | Month, Region, Sales_Target |
| Date and month tables | Calendar and month attributes used for time analysis |

## Tools & Technologies

- **Microsoft Power BI**: data modelling, measures, and dashboards
- **Power Query**: data cleaning and transformation
- **DAX**: KPI and ratio calculations
- **Microsoft Excel**: creation of the synthetic dataset

## Data Preparation

- Removed duplicate records based on Order_ID, reducing the dataset to 1,500 unique transactions.
- Validated data types across fields.
- Applied text cleaning and missing-value checks.

## Data Modeling

The model is built around the Sales_Data fact table, connected to Products, Monthly_Targets, and date and region dimension tables. Measures are created in a dedicated DAX layer, which keeps calculations consistent across all dashboard pages.

Core measures:

```
Total Sales             = SUM(Sales_Data[Net_Sales])
Total Cost              = SUM(Sales_Data[Total_Cost])
Total Profit            = SUM(Sales_Data[Profit])
Total Orders            = DISTINCTCOUNT(Sales_Data[Order_ID])
Profit Margin           = DIVIDE([Total Profit], [Total Sales], 0)
Total Target            = SUM(Monthly_Targets[Sales_Target])
Target Achievement %    = DIVIDE([Total Sales], [Total Target], 0)
```

## Dashboard Pages

1. **Sales Overview**: headline KPIs and sales breakdown by category.
2. **Profitability Analysis**: profit and margin by category and sales channel.
3. **Salesperson & Regional Performance**: profit and margin by salesperson, plus sales, profit, and target achievement by region. Filters: Region, Year-Month, Salesperson.
4. **Sales Trends & Targets**: monthly sales against target, profit trend, and regional sales over time. Filters: Region, Year-Month.

## Key Insights

- **Headline results:** Net sales of 3.03M SAR, total profit of 934.14K SAR, total cost of 2.09M SAR, and a profit margin of 30.84%.
- **Target achievement:** 16.17% against a total target of 18.73M SAR. Achievement by region is South 18.53%, North 16.42%, East 16.16%, and West 13.70%.
- **Category concentration:** Electronics accounts for 59.64% of sales, Furniture 33.73%, Accessories 5.09%, and Office Supplies approximately 1.55% (46,876.05 SAR).
- **Margin varies by category:** Office Supplies has the highest margin (approximately 58%), followed by Accessories (about 45%), Furniture (about 36%), and Electronics (about 26%). Volume and profitability do not move together.
- **Channel profit:** Online approximately 0.46M SAR, Retail approximately 0.33M SAR, and Wholesale approximately 0.15M SAR.
- **Regional sales:** South 0.89M SAR, East 0.74M SAR, North 0.70M SAR, and West 0.69M SAR.
- **Salesperson profit:** Ranges from approximately 141K SAR to 169K SAR among named salespeople, with margins between roughly 30% and 32%.
- **Data quality:** An "Unknown" salesperson group records 100.80 SAR in sales and a 64.11% margin. It represents a very small share of sales.

## Business Recommendations

1. **Investigate Office Supplies:** Examine the reasons for its low sales share and explore opportunities to grow it, given its strong margin.
2. **Review target-setting:** Achievement is below 20% in every region, so the target methodology should be reviewed.
3. **Examine the West region:** Understand the gap between West (13.70%) and South (18.53%).
4. **Resolve unassigned records:** Assign or review the "Unknown" salesperson records to complete performance reporting.

## Project Files

- **PBIX file:** The Power BI report containing the data model, DAX measures, and four dashboard pages.
- **Excel dataset:** The synthetic source data used to build the model.
- **PDF report:** A written analysis summarising methodology, dashboards, findings, and recommendations.

## Project Outcome

This project demonstrates skills in data preparation with Power Query, dimensional data modelling, DAX measure development, dashboard design with interactive filters, and translating figures into business recommendations. It also shows the ability to validate calculations and communicate results clearly for a non-technical audience.

---

**Author:** Reema Alharbi | Remahamdan11@gmail.com