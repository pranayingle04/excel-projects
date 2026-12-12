# Superstore Executive Sales & Profitability Dashboard

An Excel-based executive dashboard analyzing Superstore sales and profitability from **2014 to 2017**. The workbook includes 9,994 transaction line items and explores revenue, profit, profit margin, order volume, shipping turnaround, product performance, regional results, customer segments, yearly trends, and discount impact.

## Project Overview

This project transforms transaction-level sales data into an executive reporting workbook. It combines raw records, a cleaned analysis sheet with calculated fields, aggregated summary tables, and a dashboard with five KPI cards and five visualizations.

## Key Performance Indicators (KPIs)

| KPI | Result |
| --- | --- |
| Transaction Line Items | 9,994 |
| Distinct Orders | 5,009 |
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Overall Profit Margin | 12.47% |
| Average Shipping Time | 3.96 Days |

## Key Business Insights

-   **Technology** is the largest category by sales ($836,154.03) and profit ($145,454.95).

-   **Furniture** generates $741,999.80 in sales but has a relatively low profit margin of approximately 2.49%.

-   The **West Region** leads in sales ($725,457.82) and profit ($108,418.45).

-   The **Consumer Segment** contributes the highest sales ($1,161,401.35).

-   **2017** recorded the highest annual sales, reaching $733,215.26.

-   **Copiers** are the most profitable sub-category, generating $55,617.82 in profit.

-   **Tables** record the highest sub-category loss of $17,725.48.

These findings are descriptive observations based on the available dataset.

## Dashboard Features

-   Executive KPI cards.

-   Monthly sales and profit trend analysis.

-   Customer segment sales distribution.

-   Product sub-category profitability analysis.

-   Category-wise sales and profit comparison.

-   Profit margin analysis by discount tier.

## Workbook Structure

| Worksheet | Description |
| --- | --- |
| Dashboard | Interactive-style executive dashboard with KPIs and charts. |
| Summary\_Tables | Aggregated analysis by category, region, segment, year, discount, sub-category, and month. |
| Cleaned\_Data | Cleaned transaction-level dataset with calculated fields. |
| Raw\_Data | Original transaction-level data. |

## Tools & Technologies Used

-   Microsoft Excel

-   Excel Formulas and Functions

-   Data Cleaning and Transformation

-   Data Analysis

-   Pivot-style Summary Tables

-   Data Visualization

-   Dashboard Development

## Excel Functions Used

-   `SUM` – Calculates total sales and profit.

-   `AVERAGE` – Calculates average shipping time.

-   `COUNT` / `COUNTA` – Counts records and orders.

-   `YEAR` – Extracts the year from order dates.

-   `TEXT` – Extracts month-year information.

-   `IF` – Handles conditional calculations.

-   Date subtraction – Calculates shipping duration.

## How to Use This Project

1.  Clone or download this repository.

2.  Open `Superstore_Executive_Dashboard.xlsx` using Microsoft Excel.

3.  Navigate to the **Dashboard** worksheet.

4.  Review the KPIs and visualizations.

5.  Explore the **Summary\_Tables** worksheet for detailed business insights.

6.  Explore the **Cleaned\_Data** worksheet to understand the underlying calculations.

**Note:** Some calculated columns use Excel formulas. Open the workbook in Microsoft Excel and recalculate formulas if results appear blank in spreadsheet previews.

## Project Objective

The main objective of this project is to demonstrate how Microsoft Excel can be used to transform raw sales data into meaningful business insights through data cleaning, analysis, KPI development, and dashboard visualization.

## Repository Structure

```
Superstore-Executive-Dashboard/
│
├── Superstore_Executive_Dashboard.xlsx
├── Superstore_Executive_Dashboard_Project_Report.docx
└── README.md
```


## License

Add an appropriate open-source license if you intend to allow others to reuse or modify this project.