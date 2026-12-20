# Add the Tables deep dive in Power BI Desktop

1. Save a copy of the existing report. Add a report page called **Tables Margin Deep Dive**.
2. Use Get Data → Text/CSV and import Tables_Margin_By_Region_And_Discount.csv. Name the imported table `Tables Margin`. Set Band Sort and Order Lines to Whole number, and sales and profit to Decimal number. This is a separate aggregate table; do not connect it to the existing Orders table or use it for order-level filters.
3. Select Discount Band and sort it by Band Sort. Create the following measures. Format sales and profit as USD, margin as percentage, and lines as a whole number.

```dax
Tables Sales = SUM('Tables Margin'[Sales USD])
Tables Profit = SUM('Tables Margin'[Profit USD])
Tables Margin % = DIVIDE([Tables Profit], [Tables Sales])
Tables Order Lines = SUM('Tables Margin'[Order Lines])
```

4. Create four KPI cards with these measures. Set a matrix with Region in Rows, Discount Band in Columns, and Margin % in Values. Use red below 0% and teal above 0% for conditional formatting, and display order lines as a second value or tooltip. Keep empty cells blank.
5. Add a horizontal bar chart showing Tables Profit by Region, in ascending profit order. Keep the zero axis visible. Add a caption: “Sample Superstore, fictional data through Nov. 24, 2026. Association, not causation.”
6. With filters cleared, confirm output: $195,146.30 sales, −$15,790.96 profit, −8.09% margin, 310 lines. Filter East and verify −$10,329.76 profit; filter East + over 35% and verify 57 lines and −$9,115.46. Clear the filters and save. No PBIX was edited or tested as part of this add-on.
