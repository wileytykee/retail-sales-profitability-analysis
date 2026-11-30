# Retail Sales and Profitability Analysis

An end-to-end portfolio project using the fictional Sample Superstore training dataset. The analysis examines sales, profit, product mix, discounts, regions, customer segments, and returned orders with Excel and Power BI.

> **Dataset note:** Sample Superstore is fictional training data. These results describe the supplied file only and are not real company results.


> **Recruiter review status:** Ready to review. The Power BI account dashboard is saved, and the repository PBIX refreshes locally with reconciled KPIs. Two follow-ups remain disclosed in the checklist: reconciling the service-saved PBIX revision and validating refresh paths from a fresh GitHub ZIP; reuse rights for the bundled Tableau sample data are also unconfirmed. The analysis findings and visuals are available here, but do not treat the repository as a cleared redistribution of the dataset.

## Business question

Where does the business generate sales and profit, and which product or regional patterns deserve a closer review of margin, discounting, or returns?

## Project contents

| Folder | Contents |
|---|---|
| `01 - Raw Data` | Original Superstore workbook with Orders, People, and Returns sheets |
| `02 - Clean Data` | Prepared CSV tables, cleaning decisions, and the audit summary |
| `03 - Excel Analysis` | [Retail_Sales_Analysis.xlsx](03%20-%20Excel%20Analysis/Retail_Sales_Analysis.xlsx) |
| `04 - Dashboard` | Power BI report (`.pbix`) |
| `05 - Final Report` | [Findings report](05%20-%20Final%20Report/Retail_Sales_Analysis_Report_2026-11-29_FINAL.docx), resume summary, and [detailed interview guide](05%20-%20Final%20Report/Retail_Sales_Interview_Study_Guide_FINAL.docx) |

## Workflow

1. Reviewed the source workbook and confirmed that Orders is at order-line grain: one row represents one product line, so an Order ID can appear on several rows.
2. Checked missing values, exact duplicates, unique row IDs, repeated order/product pairs, date order, positive quantity and sales, discount bounds, and links between returns and orders.
3. Prepared separate Orders, People, and Returns tables. Preserved postal codes as identifiers and standardized dates for import.
4. Built Excel summaries and a Power BI report to examine category, sub-category, region, time, segment, and returns performance.
5. Compared business observations with the cleaned source and documented decision caveats before making recommendations.

## Data quality and reporting scope

The cleaned Orders table contains **10,194 order lines** and **5,111 distinct orders**. It has no missing cells, exact duplicate rows, or duplicate Row IDs. There are 11 repeated Order ID/Product ID pairs. Nine pairs contain different line values. Two pairs are identical apart from unique Row IDs 391/392 and 1699/1700. Both rows in each pair were retained because the source does not prove they are errors. Removing one row from each would reduce full-file sales by $380.49 and profit by $23.36. The Returns table contains 296 unique order IDs, all matched to Orders. The People table has one regional manager for each of four regions.

The source spans **2023-01-03 through 2026-12-30**. The audit's as-of date is **2026-11-24**. There are **553 order lines dated after that date**, so full-file totals include future-dated records relative to the audit. For a historical view as of November 24, exclude those rows or validate the dates with the source owner.

| Metric | Full cleaned file | Through 2026-11-24 |
|---|---:|---:|
| Order lines | 10,194 | 9,641 |
| Distinct orders | 5,111 | 4,835 |
| Sales | $2,326,534.35 | $2,216,976.62 |
| Profit | $292,296.81 | $281,358.67 |
| Profit margin | 12.56% | 12.69% |
| Average order value | $455.20 | $458.53 |
| Returned orders | 296 (5.79%) | 276 (5.71%) |

The cutoff metrics are calculated from order dates on or before November 24, 2026. Return rate uses distinct returned orders divided by distinct orders in the same period. All percentages are rounded for display. The Excel workbook retains full-file summaries across the source date range; those workbook totals are a separate scope and should not be compared directly with cutoff-only results. Use the cutoff column for historical claims.

## Findings through 2026-11-24

- **Furniture is the main category margin concern:** $709.5K sales and $18.6K profit, a 2.63% margin. Technology generated $139.2K profit on $810.9K sales (17.17% margin); Office Supplies generated $123.5K profit on $696.6K sales (17.73% margin).
- **Tables show the largest sub-category loss:** $195.1K sales and a $15.8K loss (−8.09% margin). Bookcases also lost $3.2K (−2.85%). These results support an investigation of cost, pricing, product mix, and fulfillment; they do not alone prove which action will improve profit.
- **Central has the lowest regional margin:** 8.36% on $478.3K sales. Its average line discount was 24.31%, versus 10.85% in the West, which had a 15.00% margin. This is an association to investigate, not proof that discounting caused the regional gap.
- **Returns merit monitoring:** 276 distinct returned orders out of 4,835 orders in the cutoff period (5.71%). Use a distinct-order denominator so multiple order lines do not inflate the rate.
- **Home Office has the strongest segment margin:** 13.75% on $414.8K sales. Consumer is the largest segment, with $1.112M sales and $130.7K profit.

## Power BI report

The report file is `04 - Dashboard/Retail_Sales_Profitability_Analysis.pbix`. It contains Executive Overview, Product Profitability, Regional Performance, and Snapshot View pages.

The Snapshot View uses a report-wide Order Date cutoff through November 24, 2026. Its headline cards reconcile to the cleaned CSV: $2.22M sales, $281.36K profit, 4,835 distinct orders, and 12.69% profit margin (rounded for display except order count). A navy-and-teal theme is applied. The page includes daily sales, category sales, regional profit, returned-order share, and a year slicer. The Executive Overview has a daily sales trend and category comparison in separate rows. Product Profitability shows profit by sub-category, and Regional Performance shows profit by region. All four pages were reviewed in Power BI Service; no report page is empty. The refreshed layout was saved in the Power BI account. The service-saved copy, `04 - Dashboard/Retail_Sales_Profitability_Analysis_Service_Updated.pbix`, and the repository-named PBIX were both refreshed in Power BI Desktop: all three cleaned CSV queries loaded without errors, and the Snapshot KPIs remained reconciled. The repository PBIX was confirmed byte-identical to the file on GitHub main. The saved service revision has not yet been reconciled into the repository PBIX, and source-path independence from a freshly extracted GitHub ZIP remains unverified.

![Power BI Snapshot View with reconciled KPI cards and charts](04%20-%20Dashboard/Retail_Sales_Profitability_Snapshot.jpg)

## Repository checklist

See [`RECRUITER_CHECKLIST.md`](RECRUITER_CHECKLIST.md) for evidence-based portfolio criteria and remaining validation items. The findings are summarized in [`Business_Insights_and_Recommendations.md`](05%20-%20Final%20Report/Business_Insights_and_Recommendations.md), and the detailed Word guide is [`Retail_Sales_Interview_Study_Guide_FINAL.docx`](05%20-%20Final%20Report/Retail_Sales_Interview_Study_Guide_FINAL.docx).

## Skills demonstrated

Data quality review, Excel analysis, data preparation, dimensional modeling concepts, Power BI report design, KPI definition, reconciliation, and evidence-based business communication.


## Portfolio handoff

The archived folder retains superseded working copies for recovery and is intentionally excluded from the public portfolio files. Start with this README, then use the findings report and detailed interview guide for a technical walkthrough. The PBIX includes an imported model, and the cleaned CSVs are included for review.

### Refresh notes

#### Power BI (after downloading the repository)

1. Download the repository from GitHub using **Code → Download ZIP**, then extract the folder.
2. Open `04 - Dashboard/Retail_Sales_Profitability_Analysis.pbix` in Power BI Desktop.
3. If Power BI reports that a source cannot be found, open **Home → Transform data → Data source settings**. Select each file source and choose **Change Source** (or open the query's **Source** step) to point to the matching CSV in the extracted `02 - Clean Data` folder. Keep the supplied Orders, People, and Returns tables paired with their corresponding cleaned files.
4. Choose **Close & Apply**, then **Refresh**. Review the report-wide Order Date filter and confirm its end date is November 24, 2026.
5. Recheck the Snapshot View cards against the cutoff table above: $2,216,976.62 sales, $281,358.67 profit, 4,835 orders, and 12.69% margin (display rounding may differ).

The report uses an imported model. The source location after a download should be the extracted repository's project folder, not the author's OneDrive path. I verified the published archive and the file paths in these instructions from a fresh download. The repository PBIX was refreshed successfully in its project folder. A fresh extracted GitHub ZIP was not opened, so independent path resolution from the extracted folder remains unverified.

#### Excel

Open `03 - Excel Analysis/Retail_Sales_Analysis.xlsx`. It contains embedded Orders, People, and Returns sheets. Its Project Summary intentionally uses the **full source period**, not the dashboard's cutoff. If replacing the data with a different row count, extend the fixed formula ranges (currently through row 10,195), refresh the PivotTables, and reconcile the updated totals before reporting them.

## Data source

The fictional Sample Superstore training dataset is available from Tableau's [Sample Data page](https://public.tableau.com/app/learn/sample-data), which invites users to download it for practice. The page identifies the data as sample data for visualization and links to downloads, but it does not grant redistribution rights. Tableau's [Site Usage Agreement](https://www.tableau.com/tos) says content from the service may not be used unless Salesforce or the owner grants permission, or use is otherwise permitted by law. Attribution is included here, but that is not a redistribution license. Rights to redistribute the workbook and derived data remain unconfirmed; do not claim a license that the source does not provide. Results are not real company or customer performance.





