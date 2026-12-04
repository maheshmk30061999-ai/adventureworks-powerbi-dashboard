# AdventureWorks Online Sales Dashboard | SQL & Power BI

## Business Problem
Retail sales data contains customer, product, territory and order information. The objective is to identify sales patterns by weekday, calendar quarter, geography and customer commute distance to support business performance analysis.

## Dataset
The supplied Excel workbook contains a Sales sheet with 60,398 data rows (excluding the header) and 22 columns. Relevant fields include OrderDate, SalesAmount, SalesTerritoryCountry, CommuteDistance, ProductCategory and ProductSubcategory. Customer names and email addresses are not needed for the dashboard; remove these before publishing data publicly.

## Technology Stack
- SQL database / SQL Server: relational data storage and analytical querying (reported project workflow).
- SQL: aggregation, grouping and date-based sales analysis.
- Microsoft Power BI Desktop: report creation and data visualization.
- Excel: supplied source dataset.

## End-to-End Workflow
Excel sales dataset → SQL database import → data preparation and analytical queries → Power BI data connection → sales aggregation → interactive visualizations → report export.

The SQL database step is described by the project author. The supplied files establish the Excel dataset and Power BI report, but do not include the original SQL scripts or independently establish the database connection settings.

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
The following queries are reproducible examples based on the supplied workbook column names, not recovered original scripts. Import the Sales sheet into dbo.Sales and set OrderDate to a date-compatible type and SalesAmount to a numeric type.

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
1. Import a privacy-reviewed copy of the Sales worksheet into SQL Server.
2. Validate dates, numeric sales values and missing categories.
3. Run the example queries to check aggregate results.
4. In Power BI Desktop, select Get Data → SQL Server and connect to the database.
5. Build the four report visuals using sales amounts and the corresponding category fields.
6. Compare the results against the exported report.

## Project Files
Original PBIX and PDF report are available locally; binary upload is pending. Review the PBIX for embedded personal data before publishing it. The raw workbook is not published because it contains customer names and email addresses.

## Author
Mahesh S — [GitHub Portfolio](https://github.com/maheshmk30061999-ai)
