# Banking Finance Dashboard - Power BI

## Overview

This Power BI project presents an annual banking performance analysis for 2025, structured by quarters.

The report analyzes how the bank performed financially through customer deposits, transaction activity, loan distribution, loan approvals, and estimated interest revenue. The dashboard helps compare what the bank attracted through deposits and transactions with what it distributed through loans, while also estimating revenue generated from interest.

## Business Context

The purpose of this dashboard is to provide a clear view of the bank's yearly activity across branches, customers, products, and loan segments.

The analysis focuses on:

- deposits collected by the bank;
- transaction volume and transaction value;
- loans granted to customers;
- loan approval and rejection status;
- average loan amount;
- average interest rate;
- estimated interest revenue;
- quarterly financial performance.

## Data Model

The report uses a structured star schema data model with fact and dimension tables.

- **Fact Tables:**
  - `FactTransactionsTable`
  - `FactLoansTable`

- **Dimension Tables:**
  - `DimProductTable`
  - `DimDateTable`
  - `DimBranchTable`
  - `DimCustomerTable`

The data model connects banking transactions and loan activity with branches, customers, products, and time periods.

![Star Schema Data Model](screenshots/star-schema.png)

## Dashboard Pages

### Bank Performance Overview

This page provides a general overview of the bank's yearly performance.

It includes:

- active customers;
- total deposits;
- number of transactions;
- total transaction value;
- monthly transaction value trend;
- transaction value by branch;
- quarter slicers for filtering the analysis.

![Bank Performance Overview](screenshots/bank-performance-overview.png)

### Loan Performance Analysis

This page focuses on loan activity and loan distribution.

It includes:

- total loans;
- average loan amount;
- loan approval rate;
- average interest rate;
- loan count by status;
- loan volume by city;
- filters for loan status and quarter.

![Loan Performance Analysis](screenshots/loan-performance-analysis.png)

### Financial Comparison

This page compares the bank's main financial indicators across branches and quarters.

It includes:

- total deposits;
- total transaction value;
- total loans;
- average loan amount;
- average interest rate;
- loan count;
- deposits vs loans by quarter;
- loans distribution by customer segment;
- deposits distribution by customer segment.

![Financial Comparison](screenshots/financial-comparison.png)

### Interest Revenue Analysis

This page estimates the revenue generated from loan interest.

It includes:

- estimated interest revenue by branch;
- total loans by branch;
- average interest rate;
- loan count;
- average loan amount;
- total estimated interest revenue.

![Interest Revenue Analysis](screenshots/interest-revenue-analysis.png)

## Key Insights

- The bank recorded **10,000 transactions** and a total transaction value of approximately **$126.1M**.
- Total deposits reached approximately **$30.91M**.
- Total loans reached approximately **$761.46M**, with an average loan amount of about **$253,819**.
- The loan approval rate is approximately **34.03%**.
- The average interest rate is approximately **7.26%**.
- Estimated interest revenue reached approximately **$55.65M**.
- The dashboard allows quarterly filtering, making it possible to compare performance between Q1, Q2, Q3, and Q4.

## Tools Used

- Microsoft Power BI
- Power Query
- Data modeling
- DAX measures
- Interactive slicers
- Map visualization
- Line charts
- Bar charts
- Donut charts
- Matrix and table visuals

## Files

- `banking-finance-dashboard.pbix` - Power BI report file
- `data/banking-finance-dataset.xlsx` - source dataset
- `screenshots/` - dashboard preview images

## Notes

This project was created as part of my data analysis and Power BI portfolio. It demonstrates financial dashboard design, banking KPI analysis, data modeling, DAX calculations, and interactive reporting.
