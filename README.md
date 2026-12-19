# Retail Sales Analysis: Where Are We Losing Profit?

![Dashboard](dashboard.png)

## Business problem
Management noticed that profit was not growing as fast as sales. This
analysis finds which products, regions and discount levels drive or
destroy profit.

## Dataset
- About 5,000 retail order lines (2023 to 2025), Indian regions and states
- Synthetic data created for practice, with deliberate data-quality issues
- Columns: order and ship dates, customer, region, category, discount, sales, profit

## Data cleaning (Excel for web)
- Removed 60 duplicate rows
- Standardized text in Region, Segment and Category (TRIM, PROPER)
- Converted about 300 text dates to real dates
- Converted text numbers in Sales and fixed negative values
- Removed 14 invalid rows (bad quantities, ship date before order date)
- Recovered about 59 blank discounts from Sales, UnitPrice and Quantity
- Labelled unrecoverable blanks as "Unknown" or "Not Recorded"
- Final dataset: 4,986 rows

## Analysis
Built with Excel Tables, calculated columns, PivotTables and charts.

## Key findings
1. Discounts of 30% or more lose money. Profit falls from +409,932 at 0%
   discount to -68,810 at 50%.
2. Tables lose money (-25,053) and Bookcases barely break even.
3. Furniture overall is loss-making (-9,432); Technology earns about 90%
   of total profit.
4. East region has the lowest margin (4.9%) versus South (11.2%).
5. 2025 sales fell versus 2024 (1.24M vs 1.56M).

## Recommendations
- Cap discounts at 20% unless approved
- Review pricing and discount practices for Tables and Bookcases
- Investigate costs and discounting in the East region
- Analyze which categories drove the 2025 sales decline

## Tools
Excel for web: Tables, PivotTables, formulas, charts, conditional formatting

## Files
- retail_sales_raw.xlsx: original messy data
- retail_sales_analysis.xlsx: cleaned data, pivots and dashboard
- dashboard.png: screenshot of the dashboard
