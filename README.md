# Online Retail Return Risk & Profitability Analysis

An end-to-end retail analytics project using **Excel, SQL, and Power BI** to analyse product returns, measure revenue loss, and identify high-return products, customers, and countries.

## Project Summary

Product returns can reduce realised revenue and create additional operational costs for online retailers.

This project analyses **541,909 transaction records** to:

- Measure overall sales, returns, and net revenue
- Identify products generating the highest return losses
- Analyse customer return behaviour
- Compare return losses across countries
- Build interactive dashboards for monitoring return risk

> **Note:** The project measures profitability impact through return loss and net revenue. Accounting profit is not calculated because product cost and operating expense data are not included in the dataset.

## KPI Snapshot

| KPI | Result |
|---|---:|
| Total Transactions | 541,909 |
| Total Sales | 8.81M |
| Return Loss | 597K |
| Net Revenue | 8.21M |
| Return Rate | 6.78% |

## Business Problem

Online retail businesses need to understand where return losses are concentrated and which products, customers, and regions require closer attention.

Without structured return analysis, businesses may struggle to:

- Identify products responsible for high revenue loss
- Detect customers with frequent return activity
- Compare return performance across countries
- Measure the effect of returns on net revenue
- Monitor return risk consistently

The objective of this project was to convert raw transaction data into clear KPIs, dashboards, business insights, and practical recommendations.

## Tools Used

| Tool | Purpose |
|---|---|
| **Excel** | Data cleaning and initial preparation |
| **SQL** | Data analysis and KPI calculation |
| **Power BI** | Data modelling, dashboard development, and visualisation |

## Dataset

The dataset contains **541,909 online retail transaction records** with the following fields:

- Invoice Number
- Product Code
- Product Description
- Quantity
- Unit Price
- Customer ID
- Country
- Invoice Date

These fields were used to analyse transaction activity, product returns, customer behaviour, country-level return losses, and net revenue.

## Data Cleaning and Preparation

The dataset was cleaned and prepared before analysis by:

- Identifying cancelled and returned transactions
- Handling missing Customer IDs
- Converting invoice dates into the correct date format
- Calculating transaction sales values
- Calculating return amounts
- Creating return indicators for returned transactions
- Validating the cleaned data before analysis

## Analysis Workflow

1. Cleaned and prepared the transaction data in Excel
2. Used SQL to calculate KPIs and analyse return patterns
3. Examined return losses by product, customer, and country
4. Created measures and visualisations in Power BI
5. Built two interactive dashboard pages
6. Interpreted the results and developed business recommendations

## Power BI Dashboards

### 1. Retail Overview Dashboard

The Retail Overview dashboard provides a high-level view of:

- Total Sales
- Return Loss
- Net Revenue
- Return Rate
- Transaction trends
- Country-level performance

![Retail Overview Dashboard](dashboard/retail_overview_dashboard.png)

### 2. Retail Risk Drivers Dashboard

The Retail Risk Drivers dashboard focuses on where return losses are concentrated, including:

- High-return products
- High-return customers
- Country-level return losses
- Product-level risk patterns
- Major contributors to overall return loss

![Retail Risk Drivers Dashboard](dashboard/retail_risk_drivers_dashboard.png)

### Power BI File

The complete interactive Power BI report is available here:

[Download the Power BI Dashboard](reports/Online_Retail_Return_Risk_Profitability_Analysis.pbix)

## Key Business Insights

- The dataset generated **8.81M in total sales**.
- Product returns caused approximately **597K in return loss**.
- After accounting for returns, net revenue was approximately **8.21M**.
- The overall return rate was **6.78%**, showing that returns had a measurable effect on realised revenue.
- The **United Kingdom recorded the highest return loss at approximately 528K**.
- **Paper Craft products generated the highest product-level return loss at approximately 168K**.
- Return activity was concentrated among a relatively small group of customers, making frequent-return customers an important monitoring segment.

## Business Recommendations

### Investigate high-loss products

Review products with the highest return losses, particularly Paper Craft items. Further investigation should examine product descriptions, packaging, quality, fulfilment accuracy, and customer expectations.

### Monitor frequent-return customers

Create a customer return-risk view to identify accounts with unusually frequent or high-value returns. Any action should follow a fair and clearly defined return policy.

### Prioritise the United Kingdom

Because the United Kingdom contributes the highest return loss, perform a deeper regional analysis of products, customers, delivery processes, and transaction patterns.

### Improve product information

Review product descriptions, images, specifications, and sizing information for high-return products to reduce purchases caused by unclear or incomplete information.

### Track return KPIs regularly

Use the Power BI dashboards to monitor return rate, return loss, net revenue, and high-risk segments over time.

## Project Structure

```text
Online-Retail-Return-Risk-Profitability-Analysis/
│
├── dashboard/       # Power BI dashboard screenshots
├── data/            # Retail transaction dataset
├── presentation/    # Project presentation
├── reports/         # Power BI report file and analysis outputs
├── sql/             # SQL queries used for analysis
└── README.md        # Project documentation
```

## Skills Demonstrated

- Returns Management and Revenue-Loss Analysis
- KPI Reporting and MIS Dashboards (Power BI: 2 report pages)
- SQL (Querying, Aggregation, KPI Calculation)
- Data Cleaning and Validation (Excel)
- Root-Cause Review of High-Loss Products, Customers and Countries
- Business Recommendations for Fulfilment and Product Information

## Project Outcome

This project turns transaction data into a returns-monitoring report for retail operations teams. It shows where return losses are concentrated by product, customer and country, and supports actions on product information, packaging and fulfilment accuracy.
