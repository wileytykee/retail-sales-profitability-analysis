# Retail Sales Analysis Interview Study Guide

This guide walks through the project in the order a recruiter or hiring manager is likely to ask about it. It gives you the project story, the numbers to use, the reasoning behind the data decisions, and a practice set of follow-up questions. Keep the November 24, 2026 reporting cutoff clear whenever you discuss historical results.

## 1. The short project story

**30-second version:**

> I analyzed the fictional Sample Superstore dataset to understand where sales translated into profit and where product or regional patterns deserved a closer look. I reviewed 10,194 order lines, separated Orders, People, and Returns, checked data quality, and compared sales, profit margin, discounts, segments, and returns in Excel and Power BI. For a consistent historical view, I used the documented November 24, 2026 cutoff, which leaves 9,641 order lines and 4,835 distinct orders. The analysis highlighted low-margin Furniture, losses in Tables and Bookcases, and a lower margin in Central than West. I treated the discount pattern as a lead for investigation, not as proof of cause.

**Dashboard status:** I verified the saved four-page PBIX and recalculated its source values through November 24, 2026. The Snapshot View cards reconcile to $2,216,976.62 sales, $281,358.67 profit, 4,835 distinct orders, and 12.69% margin. Two duplicate daily-trend visuals are hidden. The full report is not yet portfolio-ready: Executive Overview contains overlapping visuals, Product Profitability has one chart, and Regional Performance has one chart. The Snapshot is the only page with a visible page heading and year slicer. Use the Snapshot figures as verified, and explain the other pages as unfinished until their layouts and visual behavior are reviewed.

## 2. Step-by-step walkthrough

### Step 1: Frame the business question

The project asks where sales and profit are generated and which areas warrant a deeper review of margin, discounting, or returns. The point is to distinguish high revenue from healthy profit. A large sales number alone does not mean the business is earning a strong return.

If asked why this question matters, explain that a manager needs to know where to protect profitable sales and where to investigate pricing, product mix, costs, fulfillment, or returns before changing policy.

### Step 2: Describe the data

The source is the fictional Sample Superstore training workbook. It includes three logical tables:

- **Orders:** product, customer, date, location, sales, quantity, discount, and profit fields.
- **People:** the regional manager associated with each sales region.
- **Returns:** returned order IDs.

The Orders table is at **order-line grain**. One row represents one product line on an order. An order with several products appears in several rows. This is why order counts must use distinct Order IDs instead of counting rows.

The cleaned file contains 10,194 order lines, 5,111 distinct orders, 4 regional managers, and 296 unique returned order IDs. Its date range is January 3, 2023 through December 30, 2026.

### Step 3: Explain data-quality checks

The documented audit checked for missing cells, exact duplicate rows, unique row IDs, repeated order/product pairs, order and ship date order, valid quantity and sales, discount bounds, duplicate return IDs, and whether return IDs match an order.

Results to remember:

- Orders has no missing cells, no exact duplicate rows, and no duplicate Row IDs.
- Eleven order/product pairs were reviewed. Nine contain different line values. Two are identical across cleaned fields except for unique Row IDs 391/392 and 1699/1700. All were retained because each has a distinct Row ID and the supplied source does not prove the two identical-looking lines are errors. Removing one row from each would reduce full-file sales by $380.49 and profit by $23.36. Treat that as a sensitivity estimate, not a corrected total.
- There are no ship-before-order dates. Sales and quantity are positive, and discounts fall between 0% and 80%.
- All 296 return IDs match an order in the full Orders table.
- The audit date is November 24, 2026. There are 553 order lines after that date, so full-file totals include dates that are future-dated relative to the audit.

A strong explanation is: “I kept questionable rows visible and documented their impact rather than deleting them based on a guess.”

### Step 4: Explain the cleaning decisions

The preparation notes say that surrounding whitespace was trimmed where present, Order Date and Ship Date were normalized to `YYYY-MM-DD`, and numeric fields remained numeric. Postal Code was treated as an identifier rather than a quantity. U.S. ZIP codes were padded to five characters to preserve leading zeros; the three-character Canadian postal prefixes were kept as supplied rather than padded with invented characters.

Orders, People, and Returns were kept in separate files so each table has a clear role and can be reviewed independently. The original source workbook was not changed.

If asked which steps were automated, describe only the steps you can demonstrate in the workbook or Power Query. The written cleaning notes describe the decisions and outputs; do not claim a specific script or query that you cannot show.

### Step 5: Describe the model and counting logic

The intended analytical model uses Orders as the line-level fact table. Date provides calendar context for order dates, People supplies region-manager context, and Returns identifies returned orders. The shared order identifier is the key for matching returns. Confirm the actual relationship cardinality and filter direction in Power BI Model view before claiming those exact settings.

The key modeling decision is to respect table grain:

- Use **sum of Sales** for sales totals.
- Use **sum of Profit** for profit totals.
- Divide total profit by total sales for overall margin. Do not average row-level margins.
- Use a distinct count of Order ID for orders.
- Count unique returned orders and divide by distinct orders for return rate. Do not count order lines as returned orders.

Typical measure logic, expressed in DAX, is:

```DAX
Total Sales = SUM ( Orders[Sales] )
Total Profit = SUM ( Orders[Profit] )
Profit Margin = DIVIDE ( [Total Profit], [Total Sales] )
Total Orders = DISTINCTCOUNT ( Orders[Order ID] )
Average Order Value = DIVIDE ( [Total Sales], [Total Orders] )
```

The report’s displayed cutoff cards were reconciled against the cleaned CSVs. Before describing implementation details such as relationship cardinality, filter direction, or a particular DAX formula, verify those items in Model view. The returned-order visual compares distinct orders by returned status; the cutoff has 276 returned orders among 4,835 orders (5.71%).

### Step 6: Explain the reporting cutoff

Use November 24, 2026 as the historical as-of date because that is the date recorded in the data-quality audit. The full source has 553 lines after it. For the historical view, keep order dates on or before November 24, 2026.

Do not call the later rows invalid without checking the source owner. They are **future-dated relative to the selected as-of date** and are excluded from the historical Snapshot. The report-wide filter and the daily trend end at November 24, 2026. State this cutoff when presenting results; the full-period Excel workbook includes all source rows.

### Step 7: Present the verified source results

The table below is calculated from the cleaned CSV files. Use the **through November 24** column when describing the historical findings.

| Measure | Full cleaned file | Through 2026-11-24 |
|---|---:|---:|
| Order lines | 10,194 | 9,641 |
| Distinct orders | 5,111 | 4,835 |
| Sales | $2,326,534.35 | $2,216,976.62 |
| Profit | $292,296.81 | $281,358.67 |
| Profit margin | 12.56% | 12.69% |
| Average order value | $455.20 | $458.53 |
| Returned orders | 296 | 276 |
| Return rate | 5.79% | 5.71% |

The cutoff return rate is 276 returned orders divided by 4,835 distinct orders. Twenty of the 296 returned orders in the full file are dated after the cutoff.

### Step 8: Explain the findings and recommendations

- **Category mix:** Furniture produced $709.5K sales and $18.6K profit, a 2.63% margin. Technology was $810.9K sales with $139.2K profit and a 17.17% margin. Office Supplies was $696.6K sales with $123.5K profit and a 17.73% margin.
- **Sub-categories:** Tables generated $195.1K sales and lost $15.8K (−8.09% margin). Bookcases generated $110.6K sales and lost $3.2K (−2.85%). Review unit economics, discounts, costs, fulfillment, and return reasons before changing prices or assortment.
- **Regions:** Central margin was 8.36% on $478.3K sales; West margin was 15.00% on $708.9K sales. The simple average line discount was 24.31% in Central and 10.85% in West.
- **Segments:** Home Office had the strongest segment margin at 13.75% on $414.8K sales. Consumer was largest, with $1.112M sales and $130.7K profit.
- **Returns:** 276 distinct orders were returned in the cutoff period, or 5.71% of distinct orders. This is worth monitoring by product and region.

Recommendations are investigation steps, not proof that a policy change will work. The higher average discount in Central appears alongside a lower margin, but this observational comparison does not establish that discounts caused the margin gap. Product mix, costs, customers, and fulfillment could also contribute.

### Step 9: Walk through the Excel and Power BI work

The Excel workbook contains the complete source period, including 553 lines after the November 24 cutoff. Its summary and pivot pages therefore use full-file scope and should not be compared directly with the cutoff-only Power BI cards. The cutoff values in this guide come from the cleaned CSV calculations and are independently reconciled to the Snapshot cards.

The PBIX has four pages: Executive Overview, Product Profitability, Regional Performance, and Snapshot View. The Snapshot contains four KPI cards, a daily sales trend, sales by category, profit by region, a returned-order donut, and a year slicer. It has one visible trend; two overlaid duplicate trends are hidden. The page uses the custom theme and its cards reconcile. The Executive Overview still has overlapping visuals, and the Product Profitability and Regional Performance pages each currently have only one chart. Those pages need layout improvements before the complete report is ready to share.

Walk through the Snapshot from the KPI cards to the daily trend, category sales, regional profit, and returned-order share. Then explain the category/sub-category and regional findings using the cleaned CSVs and the cutoff period. Tie each recommendation to a specific chart or calculation.

### Step 10: Reconcile the dashboard measures and charts

I used the same cleaned Orders rows and the same report-wide Order Date cutoff for these comparisons. The cutoff is inclusive: dates on or before November 24, 2026. Sales and profit are summed at order-line grain. Orders and returned orders are counted as distinct Order IDs. Profit margin is total profit divided by total sales; average order value is total sales divided by distinct orders; return rate is distinct returned orders divided by distinct orders.

| Snapshot measure | Source calculation through 2026-11-24 | Verified result |
|---|---|---:|
| Total sales | Sum of Sales for 9,641 eligible order lines | $2,216,976.62 |
| Total profit | Sum of Profit for those same lines | $281,358.67 |
| Total orders | Distinct Order IDs | 4,835 |
| Profit margin | $281,358.67 ÷ $2,216,976.62 | 12.69% |
| Average order value | $2,216,976.62 ÷ 4,835 | $458.53 |
| Returned orders | Distinct returned Order IDs in the period | 276 |
| Return rate | 276 ÷ 4,835 | 5.71% |

**Category chart values:** Technology: $810,897.15 sales, $139,247.10 profit, 17.17% margin. Office Supplies: $696,609.87 sales, $123,474.65 profit, 17.73% margin. Furniture: $709,469.61 sales, $18,636.92 profit, 2.63% margin. These three groups sum to the cutoff sales and profit totals, subject to rounding.

**Regional chart values:** West: $708,881.52 sales and $106,320.72 profit (15.00% margin). East: $657,707.90 sales and $90,284.32 profit (13.73%). South: $372,068.91 sales and $44,753.72 profit (12.03%). Central: $478,318.29 sales and $39,999.91 profit (8.36%). The regional sales and profit values sum to the headline totals, subject to rounding.

**Profit by sub-category:** The existing Product Profitability chart uses Total Profit by Sub-Category. The source values are: Copiers $53,544.86; Phones $41,842.95; Accessories $40,357.52; Binders $33,812.81; Paper $32,536.32; Chairs $24,522.97; Storage $19,890.31; Appliances $17,683.02; Furnishings $13,059.15; Envelopes $6,777.07; Art $6,388.41; Labels $5,354.77; Machines $3,501.77; Fasteners $2,324.03; Supplies −$1,292.08; Bookcases −$3,154.24; and Tables −$15,790.96. The sub-category profits sum to $281,358.67. Tables are the largest loss in the period.

**What I found in the PBIX layout:** Executive Overview contains one daily sales line chart and two sales-by-category bar charts; their saved positions overlap. Product Profitability contains only the profit-by-sub-category chart. Regional Performance contains only the profit-by-region chart. Snapshot View contains the reconciled cards, daily sales trend, category sales, regional profit, returned-order share, a year slicer, and a heading; two duplicate trend charts are hidden. The report-wide date filter applies through the cutoff, but the three other pages still need clear visible titles, useful filters, balanced layouts, and a visual review. Reconcile these source calculations again after those pages are repaired, and do not describe the entire report as finished until that visual review is complete.

## 3. Common recruiter questions and answers

### What was the most important data issue?

The file includes 553 order lines after the November 24, 2026 audit date. I used the audit date as the cutoff for historical results and kept the full-file totals separate. I would verify those later dates with the source owner before using them in a time-based business decision.

### Why did you keep repeated order/product rows?

An order can contain multiple lines for the same product. I found 11 order/product pairs with separate Row IDs. Nine pairs have different line values. Two are identical apart from their Row IDs. I kept all rows because the available data does not establish that either is an error. Removing one row from each identical-looking pair would lower full-file sales by $380.49 and profit by $23.36; I treat that only as a sensitivity, not a proposed adjustment.

### Why use profit margin as well as sales?

Sales shows revenue volume, while profit margin shows how much profit remains relative to sales. Furniture has substantial sales but a much lower margin than Technology or Office Supplies, so the measures answer different questions.

### Does discounting cause Central's lower margin?

The data shows an association: Central's average line discount is higher and its margin is lower than West's. This analysis cannot isolate causality. I would compare like-for-like products and customers, examine discount bands and costs, and test a controlled pricing change before recommending a policy shift.

### How did you avoid double-counting orders?

Orders contains one row per product line, so I used distinct Order IDs for order counts. The same rule applies to returned orders and return rate. Summing row-level sales and profit is appropriate because those fields belong to each order line.

### Why keep People and Returns separate?

They provide context about a region's manager and whether an order was returned. Keeping them separate makes their grain and keys explicit. The Orders table remains at line grain, while return reporting is at order grain.

### What would you improve next?

I would fix the overlapping Executive Overview visuals, add clear headings and useful filters to every page, and build the Product Profitability and Regional Performance pages beyond their current single-chart layouts. Then I would verify each visual in Power BI Desktop against the source values above, capture a clean overview image, and test refresh from a fresh GitHub download. The public repository already contains the project, but I still need to resolve the dataset reuse terms before treating redistribution as cleared. The PBIX is saved locally; Power BI Desktop is signed out, so saving a copy to my Power BI workspace still requires account sign-in and a successful publish.

### What are the limitations?

This is fictional training data and cannot be generalized to a real retailer. The analysis is descriptive, not causal. The source owner has not confirmed whether the two identical-looking order lines are true duplicates, so both remain in the totals. The 553 post-cutoff rows need source validation before they are included in historical trends. The cutoff KPI cards and the source aggregations for category, region, and sub-category reconcile, but the report's three non-Snapshot pages still need layout repair and a visual review in Power BI Desktop. The workbook uses the full source period while the dashboard filter ends November 24, 2026. Tableau's sample-data page does not state a separate redistribution license, so the public data files remain subject to confirmation of reuse terms.

## 4. Final rehearsal checklist

Before an interview, practice this order without reading from the guide:

1. State the business question in one sentence.
2. Explain the dataset, table roles, and order-line grain.
3. Name the key data checks and the 553 future-dated rows.
4. Explain the November 24 cutoff and the distinct-order calculations.
5. Present two or three findings using the cutoff figures.
6. Separate evidence from interpretation, especially for discounting.
7. Show the reconciled Snapshot cards, explain the category, regional, and sub-category checks, state that the other pages still need layout review, and close with a limitation and practical next step.


