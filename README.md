# Executive KPI Dashboard

An AI-assisted portfolio demonstration by Carlo Chica for founders and operations leaders.

Download [index.html](index.html) and open it in a browser. No installation, internet connection or external dependencies needed. Choose a fictional reporting period to view an executive scorecard. All figures are synthetic USD/hours/counts, not actual client results.

| Metric | Definition | Proposed target | Owner role | Action on miss |
|---|---|---|---|---|
| Gross margin | (Revenue − direct costs) / revenue | ≥50% | Finance lead | Review delivery costs |
| Capacity load | Assigned hours / available hours | ≤90% | Ops lead | Rebalance workload |
| On-time delivery | On-time completed jobs / completed jobs | ≥95% | Delivery lead | Review delays |
| Cash collection | Cash collected against period invoices / invoiced amount | ≥90% | Finance lead | Review overdue balances |

Weekly snapshot. Inputs are aggregate demo totals, not transactional data. Missing or zero denominators display N/A. Targets are illustrative, not benchmarks. Cash collection is limited to invoices issued in the selected period. No live integration.

## Validation
13 calculation checks passed for the embedded sample periods and missing numerator. Chromium browser checks passed for all three reporting periods, all four displayed values and statuses per period, management action row counts, desktop (1280px) and mobile (375px) visual layouts, mobile page width, and absence of JavaScript errors or network requests. The tested HTML matched Git blob 94d000bfbd6c3c5d81ebcb8e36dbc1569e389895. HTML was loaded directly into the browser test context; file URL navigation was blocked by the test environment. Other browsers were not tested. Not a production financial reporting tool.

## Additional management scorecard
[People, process and communication scorecard](people-process-scorecard.md) adapts personal Notion dashboard structures. The interactive HTML remains a supplemental synthetic-data prototype; it does not yet implement the additional metrics.
