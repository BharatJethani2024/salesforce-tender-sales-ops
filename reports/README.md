# Sample reports

These are the 14 reports behind the two dashboards, as of 13 Dec 2026. Amounts are in ₹ millions (M), the same as the Salesforce dashboards. All of it is sample data.

- **Tables below:** click any report to see it as a table in your browser. The totals match the Salesforce exports.
- **[salesforce-exports/](salesforce-exports/):** the actual reports exported from Salesforce as Excel files, with the filters and every record. GitHub can't preview Excel, so click a file and then "View raw" to download it.

## Weekly Sales Review

| File | Salesforce setup | What to look at |
|---|---|---|
| [01_won_this_quarter.csv](01_won_this_quarter.csv) | Opportunities, Closed Won, close date this quarter, grouped by Segment | ₹88M won against a ₹280M target |
| [02_forecast_call_this_quarter.csv](02_forecast_call_this_quarter.csv) | Opportunities closing this quarter, not lost, grouped by Forecast Call | Commit ₹53M. That's the number to defend |
| [03_pipeline_by_stage.csv](03_pipeline_by_stage.csv) | Open opportunities closing this quarter or next, grouped by Stage | ₹1,013M across 210 deals, and where it is stuck |
| [04_deals_needing_attention_by_am.csv](04_deals_needing_attention_by_am.csv) | Needs Attention = True, grouped by Account Manager | 197 of 265 open deals, and why |
| [05_slipping_deals.csv](05_slipping_deals.csv) | Open, Close Date Pushes ≥ 2 | 49 deals to question in the review |
| [06_win_loss_by_segment.csv](06_win_loss_by_segment.csv) | Closed opportunities grouped by Segment and Stage | 34% win rate overall |
| [07_why_we_lose.csv](07_why_we_lose.csv) | Closed Lost grouped by Loss Reason | Price first, technical disqualification second |

## Tender & Delivery Review

| File | Salesforce setup | What to look at |
|---|---|---|
| [08_bids_at_risk.csv](08_bids_at_risk.csv) | Tenders, Bid At Risk = True | 11 bids to save this week |
| [09_tender_funnel.csv](09_tender_funnel.csv) | Live tenders grouped by Tender Stage | 256 live tenders, 101 still at pre-bid |
| [10_why_we_get_disqualified.csv](10_why_we_get_disqualified.csv) | Tech Bid Result = Disqualified, grouped by reason | 42 bids, mostly lost on paperwork |
| [11_near_misses_vs_l1.csv](11_near_misses_vs_l1.csv) | Result = Lost, Tech Bid = Qualified, Gap vs L1 % ≤ 5, grouped by Portal | 89 bids, ₹504M. Pricing talks with the OEM |
| [12_delivered_not_paid.csv](12_delivered_not_paid.csv) | Installed, bill submitted or on hold | ₹173M of cash to chase |
| [13_renewals_due_90_days.csv](13_renewals_due_90_days.csv) | Closed Won, Licence End Date in the next 90 days | ₹157M across 22 licences to renew |
| [14_pipeline_by_funding_source.csv](14_pipeline_by_funding_source.csv) | Open opportunities closing this quarter or next, grouped by Funding Source | Scheme money that must be used by 31 March |
