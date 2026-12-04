# AdventureWorks Online Sales Dashboard | SQL & Power BI

## Business Problem
Retail sales data contains customer, product, territory and order information. The objective is to identify sales patterns by weekday, calendar quarter, geography and customer commute distance to support business performance analysis.

## Dataset
The project uses an existing AdventureWorks SQL database as its data source, connected directly to Power BI Desktop. A supplied Excel reference workbook contains a Sales sheet with 60,398 data rows (excluding the header) and 22 columns. Relevant fields include OrderDate, SalesAmount, SalesTerritoryCountry, CommuteDistance, ProductCategory and ProductSubcategory. Customer names and email addresses are not needed for the dashboard; remove these before publishing data publicly.

## Technology Stack
- SQL database: existing AdventureWorks relational data source.
- Microsoft Power BI Desktop: database connectivity, report creation and data visualization.
- Excel: supporting reference workbook, not the dashboard connection source.

## End-to-End Workflow
Existing AdventureWorks SQL database → Power BI Desktop database connection → select relevant sales data → prepare report visuals → analyze sales patterns → export report.

The database connection workflow is confirmed by the project author. The exact server, database schema and connection mode (Import or DirectQuery) have not been independently verified.

## Dashboard Visualizations
| Visual | Business question |
| --- | --- |
| Column chart | Which weekdays generate the most sales? |
| Donut chart | How are sales distributed across calendar quarters? |
| Map | How do sales vary across countries? |
| Funnel chart | Which commute-distance segments generate the most sales? |

## Findings from the Exported Report
- Sunday leads the displayed weekday comparison at approximately ₹4.3M.
- The largest displayed quarter segment contributes approximately ₹8.94M (30.44%).
- Customers in the 0–1 mile commute segment contribute approximately ₹11.21M, the highest displayed segment.
- The map includes Australia, Canada, France, Germany, the United Kingdom and the United States.
- Figures are rounded and use the currency formatting shown in the report; underlying currency conversion is not verified.

## Example SQL Analysis (SQL Server)
The following optional SQL validation examples illustrate the business questions using reference workbook column names. They are not original project scripts and are not required to build the Power BI report. Adapt dbo.Sales and field names to the existing database schema.

```sql
SELECT DATENAME(weekday, OrderDate) AS DayOfWeek,
       SUM(SalesAmount) AS TotalSales
FROM dbo.Sales
GROUP BY DATENAME(weekday, OrderDate)
ORDER BY TotalSales DESC;

SELECT DATEPART(quarter, OrderDate) AS CalendarQuarter,
       SUM(SalesAmount) AS TotalSales
FROM dbo.Sales
GROUP BY DATEPART(quarter, OrderDate)
ORDER BY CalendarQuarter;

SELECT SalesTerritoryCountry, SUM(SalesAmount) AS TotalSales
FROM dbo.Sales
GROUP BY SalesTerritoryCountry
ORDER BY TotalSales DESC;

SELECT CommuteDistance, SUM(SalesAmount) AS TotalSales
FROM dbo.Sales
GROUP BY CommuteDistance
ORDER BY TotalSales DESC;
```

## How to Reproduce
1. Open Power BI Desktop and select Get Data → SQL Server (for a SQL Server source).
2. Connect to the existing AdventureWorks database using authorized credentials.
3. Select the relevant sales tables or views in Navigator and load them into the report using the appropriate connection mode.
4. Build the four report visuals using sales amounts and corresponding category fields.
5. Compare the results against the exported report. No Excel-to-SQL import is required.

## Project Files
Original PBIX and PDF report are available locally; binary upload is pending. Review the PBIX for embedded personal data before publishing it. The raw workbook is not published because it contains customer names and email addresses.

## Author
Mahesh S — [GitHub Portfolio](https://github.com/maheshmk30061999-ai)
