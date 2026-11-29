# Data Cleaning and Validation Notes

## Source and grain

Source: `01 - Raw Data/sample_-_superstore.xls`, with `Orders`, `People`, and `Returns` sheets. Orders is at product-line grain: one row represents one product line, and Order ID can therefore repeat across several rows. The cleaned Orders table contains 10,194 rows, 5,111 distinct orders, 9,994 U.S. rows, and 200 Canadian rows.

## Checks recorded in the audit

- Missing values in Orders: 0.
- Exact duplicate rows: 0; duplicate Row IDs: 0.
- Repeated Order ID and Product ID pairs: 11 groups (22 rows). Nine groups contain different line details. Two groups match across every cleaned field except the unique Row ID (391/392 and 1699/1700).
- All rows were retained. A repeated order/product pair can represent separate order lines, and the source file does not establish that the two identical-looking lines are errors. Removing one line from each of those two groups would reduce full-file sales by $380.49 and profit by $23.36. This is a sensitivity estimate, not a correction.
- Date range: 2023-01-03 through 2026-12-30. Ship-before-order records: 0.
- Audit as-of date: 2026-11-24. Rows dated after the cutoff: 553. They remain in the full cleaned file and should be excluded from a historical view through November 24 unless their dates are validated.
- Sales and quantity are positive; discounts range from 0% to 80%.
- Returns contains 296 unique order IDs; all match Orders. People contains one regional manager for each of the four regions.

## Cleaning decisions

- No rows were deleted.
- Surrounding whitespace was trimmed where present.
- Order Date and Ship Date were normalized to `YYYY-MM-DD`.
- Sales, Profit, Discount, Quantity, and Row ID remain numeric.
- Postal Code is an identifier and is stored as text. U.S. ZIP codes were padded to five characters to preserve leading zeroes. The 200 Canadian postal entries are three-character prefixes; they were kept as supplied rather than padded with invented characters.
- Orders, People, and Returns remain separate tables for analysis.
- The raw source workbook was not changed.

## Reconciled totals

Calculated from `Superstore_Orders_Clean.csv` and `Superstore_Returns_Clean.csv`:

| Measure | Full cleaned file | Through 2026-11-24 |
|---|---:|---:|
| Order lines | 10,194 | 9,641 |
| Distinct orders | 5,111 | 4,835 |
| Sales | $2,326,534.35 | $2,216,976.62 |
| Profit | $292,296.81 | $281,358.67 |
| Profit margin | 12.56% | 12.69% |
| Returned orders | 296 | 276 |
| Return rate | 5.79% | 5.71% |

Return rate is distinct returned orders divided by distinct orders in the same period. The cutoff contains 276 returned orders; 20 returned orders in the full file are dated after November 24, 2026.

## Output files

- `Superstore_Orders_Clean.csv`
- `Superstore_People_Clean.csv`
- `Superstore_Returns_Clean.csv`
- `cleaning_analysis.json`
