# Tables margin deep dive

**Decision:** Investigate East first for dollars lost, and Central next for the severity of losses on deeply discounted items. Do not change discount policy on this analysis alone.

![Tables margin by region and discount band with order-line counts, and regional net profit](Tables_Margin_Deep_Dive.png)

## What the data shows

- **Tables overall:** 310 order lines, $195,146.30 sales, −$15,790.96 profit, and −8.09% weighted margin.
- **East is the biggest dollar problem:** −$10,329.76 total profit. Its over-35% discount band accounts for −$9,115.46 on 57 lines at −33.29% margin.
- **Central is the steepest percentage problem:** Its over-35% band returned −65.79% margin on 18 lines. West was profitable overall (+$1,535.68) even though its over-35% band was loss-making (−$4,170.56 on 17 lines).
- **Discount pattern:** No-discount Tables earned $12,874.51 at 18.88% margin; the over-35% band lost $25,113.93 at −42.70%. This is a descriptive comparison, not an estimate of what would happen if discounts changed. East’s 0% group has just two lines and $21.81 in sales.

## What I would do next

Review East’s deeply discounted Tables by SKU and order. Check whether a few products drive the loss, and request product cost, freight and promotion details where available. Compare matched SKUs across comparable periods before proposing a tightly scoped price or promotion test. Track profit dollars, weighted margin and sales volume together so an apparent margin improvement does not hide lost volume.

## Scope, metrics, and validation

- Source: [Tableau Sample Superstore workbook](https://public.tableau.com/app/sample-data/sample_-_superstore.xls), fictional training data. Order-line grain. Scope: Tables with order dates on or before November 24, 2026; no return flag or freight adjustment applied.
- Bands cover 0%, over 0% through 20%, over 20% through 35%, and over 35%. Empty combinations are not zero margin. Weighted margin is total profit divided by total sales, not an average of row margins. Counts are order lines, not unique orders.
- The source had 10,194 rows and 5,111 distinct orders. The historical filter reproduced 9,641 lines, 4,835 orders, $2,216,976.62 sales and $281,358.67 profit. The 11 observed region/band combinations were independently checked using grouped SQL and reconcile to the Tables KPIs.

[Download the aggregate CSV](Tables_Margin_By_Region_And_Discount.csv) · [Power BI page setup](Power_BI_Page_Setup.md)

The graphic is a static preview of this analysis, not an export from an edited Power BI report. The CSV contains aggregate data only.
