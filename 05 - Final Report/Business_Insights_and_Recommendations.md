# Business Insights and Recommendations

**Scope:** Cleaned Sample Superstore data through **November 24, 2026**, the as-of date recorded in the quality audit. The source contains 553 later-dated order lines; they are excluded from the historical figures below pending date validation. The data is fictional training data, not actual company performance.

## Findings

1. **Furniture has the weakest category margin.** It has $709.5K in sales and $18.6K in profit (2.63% margin). Technology has a 17.17% margin on $810.9K in sales; Office Supplies has a 17.73% margin on $696.6K in sales.
2. **Tables are the largest sub-category loss.** Tables have $195.1K in sales and a $15.8K loss (−8.09% margin). Bookcases have $110.6K in sales and a $3.2K loss (−2.85%).
3. **Central has the lowest regional margin.** It has $478.3K in sales and an 8.36% margin. The simple average line discount is 24.31%, versus 10.85% in West, which has a 15.00% margin. This pattern merits investigation; it does not establish that discounting caused the margin gap.
4. **Consumer is the largest segment.** It has $1.112M in sales and $130.7K profit. Home Office has the strongest segment margin at 13.75%, on $414.8K in sales.
5. **Returned orders are worth monitoring.** There are 276 distinct returned orders among 4,835 distinct orders through the cutoff (5.71%). Use an order-level denominator so multiple order lines do not inflate the rate.

## Recommendations

- Review Tables and Bookcases at product level. Compare unit economics, discount bands, costs, fulfillment, and return reasons before changing assortment or price.
- Compare Central and West using like-for-like categories, products, and customer segments. Treat the discount difference as a hypothesis to test, not a demonstrated cause.
- Protect the profitable mix in Technology and Office Supplies. Look at sub-category performance before making broad pricing changes.
- Monitor distinct returned-order rate by product, region, and segment, using the same date window in numerator and denominator.
- Validate the 553 rows after November 24 with the source owner before including them in historical trends or year-over-year comparisons.

## Scope and interpretation

The cutoff totals are $2,216,976.62 in sales and $281,358.67 in profit across 9,641 order lines and 4,835 distinct orders. Profit margin is total profit divided by total sales (12.69%). Average order value is sales divided by distinct orders ($458.53). These values reconcile to the cleaned CSVs and to the Power BI Snapshot View KPI cards (rounded for display). The Excel workbook uses full-file scope, so its totals are intentionally different.

