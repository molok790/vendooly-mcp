# Your first week with Vendooly: from connection to a decision

A practical evaluation for Amazon sellers and agencies using ChatGPT or Claude. Start with one seller account and one marketplace. The goal is to find a repeatable workflow that helps you make a better operational decision, not to maximize tool calls.

## Day 1 — connect and establish a baseline

[Create a Vendooly account](https://vendooly.com/signup.html), connect your Amazon account through OAuth, then follow the [ChatGPT](connect-chatgpt.md) or [Claude](connect-claude.md) setup guide. Connect Amazon Ads separately if you want to analyze advertising.

Use this first message:

> Read-only evaluation. List the Amazon seller accounts and marketplaces available to my connection. Ask me to select one before doing any analysis. Confirm which tools and data are available. Do not modify listings, prices, inventory or campaigns.

Record the account, marketplace, date range and currency. If a permission or report is missing, identify it instead of treating missing data as zero.

## Days 2–3 — choose one relevant recipe

### FBA inventory: prioritize stockout risks

> For my selected seller account and marketplace, review FBA inventory and recent sales. Where the required data is available, estimate days of cover using recent daily unit sales. Return the 10 most urgent SKUs with available units, inbound units separately, period, sales velocity, estimated cover and the next decision to evaluate. Flag unavailable or stale data and any unusual sales pattern. Read only.

Check the results against Seller Central for two SKUs. An estimate of days of cover is not a forecast of the exact stockout date. Do not include unreceived inbound units as immediately available stock.

### Sponsored Products: investigate inefficient spend

> For the selected marketplace and Ads profile, examine Sponsored Products over the last 14 complete days. Identify keywords or targets with spend but no attributed orders, where data is available. Include spend, clicks, attributed orders, date range, currency and data freshness. Separate low-volume observations from stronger evidence, and flag attribution lag. Rank candidates for manual investigation. Do not change campaigns.

Review conversion history, attribution lag, strategic keywords and margins before proposing bid or campaign changes. Zero orders alone is not sufficient justification to pause a target.

### Catalog: create a prioritized listing audit

> Read the listings and available issue information for my selected marketplace. Separate inactive or suppressed listings from other issues. Return SKU, ASIN, reported issue, evidence, data limitations, priority and the next diagnostic step. Do not rewrite or submit any listing.

Cross-check a high-priority issue in Seller Central. Do not infer the cause of an issue if the source only shows a status.

## Days 4–5 — repeat the most useful workflow

Run the same recipe with the same account, marketplace and measurement rules. For agencies, select another authorized client only when deliberately switching context. Keep client results separate.

If you decide a change is appropriate, ask for a proposed before/after preview. Review the affected objects, constraints, evidence and reversibility. Only approve a change when you intend to execute it; this guide itself requires no writes.

## Days 6–7 — evaluate whether to subscribe

Use this scorecard for your own results, not vendor-provided estimates.

| Check | Your evidence |
| --- | --- |
| First useful result | Which decision did the analysis clarify? |
| Accuracy | Did sample values match Seller Central or Ads? |
| Repeatability | Can the same recipe be run next week? |
| Time | Measured time with and without the workflow |
| Limits | Which permissions, reports or features were missing? |
| Economics | Measured benefit versus current subscription cost |

A successful read-only workflow can already be valuable. Executing a write is not a prerequisite for evaluating the service.

Review [current pricing](https://vendooly.com/pricing.html), [more example prompts](prompts.md), [security](security.md) and the [official product wiki](https://vendooly.com/wiki/en/). If a connection or capability is missing, contact hello@vendooly.com. Feature visibility depends on the selected plan, permissions and connected platforms.
