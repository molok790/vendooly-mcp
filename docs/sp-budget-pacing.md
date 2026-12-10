# Sponsored Products: budget pacing without chasing an intraday number

For sellers and agencies who need to decide whether a campaign is genuinely constrained by budget, or simply spending too fast.

Prerequisites: the selected Amazon seller outpost, its Ads authorization and profile, access to the relevant current and historical Sponsored Products data. See [connection troubleshooting](connection-troubleshooting.md) if a read is unavailable.

## Copy this read-only prompt

> For the selected marketplace and Ads profile, read current budget usage for enabled Sponsored Products campaigns and compare with historical spend, attributed sales and orders over the last 14 complete days versus the previous 14. Separate current-day usage from completed-day performance. Include currency, timestamp, data freshness and missing reports. Rank campaigns for investigation; do not change budgets, bids or states. For each candidate explain whether budget appears constrained, inefficient or indeterminate and what additional evidence is needed.

Relevant tools, when available: `ads_get_budget_usage` for current usage, `ads_list_sp_campaigns` for live configuration, and `execute_sql` for synchronized historical performance. A current budget reading cannot establish the hour at which a campaign ran out on past days unless separately available data supports that claim.

## Illustrative decision table (synthetic data, not customer results)

| Campaign | Today's budget used | Historical evidence | Decision to evaluate |
| --- | --- | --- | --- |
| A | 100% | Positive attributed contribution after known costs, several complete days with demand | Check incremental demand and budget headroom |
| B | 100% | High spend, insufficient attributed return | Investigate targets and listing conversion before raising budget |
| C | 30% | No synchronized historical report | Insufficient evidence; resolve data availability |

The examples are qualitative and deliberately not performance claims. Budget usage is a point-in-time measure; attribution can lag. Return on ad spend is not profit. Obtain your own margin, returns and cost assumptions.

## Controlled next step

If an adjustment is justified, ask for a before/after budget proposal with an explicit daily cap, affected campaign IDs, rationale and rollback value. Approve only after review; no changes are part of this recipe. Re-read current configuration before applying any proposed change and compare a consistent complete-day window afterward.

Measure minutes spent preparing the review and the number of justified decisions, not the number of calls or writes. Compare with [current pricing](https://vendooly.com/pricing.html) during your evaluation.
