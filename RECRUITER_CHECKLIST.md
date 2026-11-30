# Recruiter Readiness Checklist

Use this checklist to confirm that the repository is easy to review, the analysis is reproducible, and every claim can be defended in an interview.

**Current review status (Nov 30, 2026):** The Snapshot View uses the November 24 cutoff and navy/teal theme. Its four headline cards reconcile to the cleaned CSVs. Two overlaid trend duplicates are hidden. Review found 11 repeated order/product pairs, including two identical-looking pairs with distinct Row IDs; the rows remain included and their impact is documented. The cutoff KPI and category, region, and subcategory figures are documented in the interview guide. The public repository is [wileytykee/retail-sales-profitability-analysis](https://github.com/wileytykee/retail-sales-profitability-analysis). All four report pages were reviewed in Power BI Service and render populated data. Both the Service_Updated PBIX and repository PBIX refreshed successfully with reconciled Snapshot KPIs. The GitHub PBIX is identical to the local repository PBIX. A fresh GitHub ZIP was opened and refreshed, but all three queries still pointed to OneDrive files available on this computer, so extracted-folder path independence remains unverified. The service-saved PBIX is a separate file and has not been reconciled into the repository copy. The Tableau sample-data page invites practice downloads, but the current site terms do not give a clear public redistribution grant; reuse rights remain unconfirmed.

## Project story

- [x] State a specific business question and explain why it matters.
- [x] Identify the dataset as fictional Sample Superstore training data.
- [x] Explain that each Orders row is an order line, not a whole order.
- [x] Describe the analysis from source review through recommendations.
- [x] Separate measured facts from hypotheses and recommendations.

## Data and analysis

- [x] Document the source tables, row counts, distinct order count, and date range.
- [x] Document missing-value, duplicate, key, date, discount, and return-match checks.
- [x] Explain why repeated Order ID and Product ID pairs were retained for review.
- [x] Identify and handle the 553 rows after the November 24, 2026 as-of date.
- [x] Define sales, profit, margin, orders, average order value, and return rate.
- [x] Recalculate the documented cutoff totals from the cleaned CSVs.
- [x] Explain the 11 repeated order/product pairs, document the two identical-looking pairs and their hypothetical total impact, and retain them without unsupported deletion.
- [x] Verify that the Excel Project Summary formulas and cached results tie to the full cleaned CSV totals; document that the workbook is full-period and the dashboard is cutoff-only.

## Power BI dashboard

- [x] Reconcile the Snapshot View KPI cards to the documented cutoff: $2.22M sales, $281.36K profit, 4,835 distinct orders, and 12.69% margin. Values are rounded except the order count.
- [x] Apply a report-wide date filter through November 24, 2026; the README and study guide document the reporting scope.
- [x] Hide the two overlaid duplicate Daily Sales Trend visuals on Snapshot View; one remains visible.
- [x] Review each page for clear page/visual titles, useful report-wide date and Snapshot year filters, readable chart labels, and empty/redundant content. All four pages render populated data; the Executive Overview charts are now in separate rows.
- [x] Apply the report-wide date filter so the historical date axis excludes dates after November 24, 2026.
- [x] Recalculate the cutoff KPIs and category, regional, and subcategory profit totals from the cleaned Orders CSV; results and chart interpretation are documented in the interview guide. Visual page layout review remains open above.
- [x] Capture a clean Snapshot View image for the README from the Power BI PDF export. The `.pbix` is included in the repository.

## Power BI account

- [x] Import the reviewed local PBIX into My workspace as `Retail_Sales_Profitability_Analysis` and verify that Snapshot View opens with the reconciled $2.22M sales, $281.36K profit, 4,835 orders, and 12.69% margin cards.
- [x] Pin Snapshot View as a live page to the My workspace dashboard `Retail Sales Profitability Dashboard`; verify that the dashboard tile displays the same cutoff values.
- [ ] Reconcile the saved Power BI Service revision with the repository PBIX, then open a fresh GitHub ZIP in Power BI Desktop and point all three CSV queries to the matching files inside the extracted `02 - Clean Data` folder. Refresh and confirm the Snapshot KPIs remain reconciled. The Service PBIX is saved locally at `04 - Dashboard/Retail_Sales_Profitability_Analysis_Service_Updated.pbix`; it refreshed successfully and its KPIs reconciled. The GitHub PBIX also refreshed, is byte-identical to the published file, and its four Snapshot KPIs remained reconciled. On November 30, 2026, the fresh ZIP PBIX opened and refreshed, but the queries still pointed to OneDrive source files available on this computer. Its paths have not been retargeted to the extracted ZIP, and the distinct Service PBIX revision is not yet reconciled into the repository copy.

## Presentation and access

- [x] Include a concise README with project scope, methods, findings, and limitations.
- [x] Include a recruiter checklist and a detailed interview study guide.
- [x] Provide a resume summary that avoids unsupported claims.
- [x] Correct the malformed Excel workbook filename and clearly identify the intended workbook.
- [x] Remove or archive redundant working copies so the top-level project is easy to navigate.
- [x] Verify the final report and interview guide against documented figures and visually review the saved Word layouts.
- [x] Add download and refresh instructions with repository-relative file locations; clean-copy refresh testing is tracked separately below.
- [x] Scan reviewed text and project files for credentials; no credential patterns were found. The public dataset is fictional Sample Superstore training data.

## GitHub publishing

- [x] Initialize version control, create a local commit with the reviewed 17-file portfolio list, and exclude the local archive.
- [ ] Confirm that the source terms permit redistribution of the Sample Superstore workbook and derived data. The Tableau Sample Data page invites practice downloads but does not state a public redistribution license; the current site terms do not provide a clear grant for this use. Attribution alone does not resolve the rights question. Keep this unchecked unless written permission or a clear license is obtained.
- [x] Add a suitable `.gitignore`; keep temporary files and the local archive out of the repository.
- [x] Create a public portfolio repository with a clear name and description: [retail-sales-profitability-analysis](https://github.com/wileytykee/retail-sales-profitability-analysis).
- [x] Upload the project files and verify that the README renders and the report, study guide, workbook, data, and Power BI files appear in their folders.
- [x] Downloaded a fresh published ZIP and verified its project folders and referenced guide, workbook, and PBIX paths against the README. The clean-copy PBIX opened and refreshed on November 30, 2026; it used existing OneDrive sources available on this computer, so extracted-folder path independence remains open under the Power BI checkpoint above.

## Completion standard

**Recruiter presentation status: Ready for review.** The account dashboard and repository PBIX show reconciled headline metrics, and the repository PBIX refreshes locally. The open items below are still required for full reproducibility and confirmed dataset redistribution rights; they are disclosed in the README and must not be described as complete until verified. A recruiter can review the work through the report image, findings, and study guide.






