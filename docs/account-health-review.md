# Weekly Amazon account health review: prioritize issues, not tool calls

For sellers and agency operators using Vendooly with an authorized Amazon seller account. This is a read-only review, not a guarantee of compliance or a prediction of suspension. Availability depends on your plan, marketplace, permissions and Amazon data.

## 1. Establish scope and evidence

> Select my authorized seller account and marketplace. Read available account health metrics and listing issues. Separate account-level indicators from individual listing issues. Show source, observation date, current status, and unavailable metrics. Do not modify listings, submit appeals or upload documents.

Use available account-health and listing tools (such as `get_account_health` and `get_listing_issues`) only when visible to your connection. Compare critical findings with Seller Central's Account Health page. Missing metrics are unknown, not zero.

## 2. Make a review queue

Illustrative rows only — not customer results:

| Finding | Evidence to verify | Owner / next step |
| --- | --- | --- |
| Cancellation rate flagged | Metric, period, denominator and marketplace | Operations: investigate root cause |
| Listing policy issue | Amazon issue code and affected SKU/ASIN | Catalog: inspect exact requirement |
| Product-type compliance evidence missing | Applicable marketplace, product type and required attributes | Compliance: verify documents and applicability |
| No accessible account-health metric | Missing permission or unavailable API field | Account owner: verify directly in Seller Central |

Where available, run `audit_compliance` or `audit_title_compliance` for the relevant scope. An attribute audit is not legal certification or evidence that a document has been accepted.

## 3. Review again next week

Keep date, scope, source, accountable owner, and evidence of resolution. Never mark an issue resolved merely because a tool no longer returns it. Escalate critical notices to the account owner immediately. Prepare any proposed listing change separately and require explicit approval before execution.

Measure useful outcomes: confirmed issues prioritized, time to human review, and independently verified resolutions. No write is required to obtain value.

[First-week guide](first-week.md) · [Listing recovery](listing-recovery.md) · [Current pricing](https://vendooly.com/pricing.html) · [Official wiki](https://vendooly.com/wiki/en/).
