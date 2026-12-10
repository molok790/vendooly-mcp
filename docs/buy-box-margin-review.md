# Buy Box and price floors: decide before repricing

For sellers who need to investigate lost Featured Offers without automatically following competitors below a commercially acceptable price.

Prerequisites: authorized seller outpost, current pricing/Featured Offer reads and the seller's own cost and minimum-price policy. Amazon fee estimates are estimates; use your own full cost model.

## Copy this read-only prompt

> For my selected marketplace, examine up to 10 high-priority SKUs where the Featured Offer has been lost, if data is available. Show my current price, observed Featured Offer price and condition, shipping/landed price basis, stock/fulfillment context, currency, timestamp and any missing evidence. Ask me for the minimum acceptable selling price and cost assumptions rather than inventing them. Do not update prices. Separate candidates that satisfy the floor from those requiring investigation or no action.

Relevant documented tools include `get_my_pricing`, `get_buybox_prices`, `get_competitive_pricing` and `get_fee_estimate` when available. Choose the correct tool for a current observation rather than treating an old snapshot as live.

## Illustrative calculation (fictional EUR amounts)

| Scenario | Proposed landed price | Seller-defined floor | Result |
| --- | ---: | ---: | --- |
| A | 24.90 | 24.00 | Eligible for review, not automatic approval |
| B | 22.00 | 24.00 | Reject the proposal |
| C | 27.00 | Unknown | Ask for the floor; no proposal to execute |

A seller-defined floor must account for the relevant tax basis, product cost, shipping, fees, returns and other variable costs. Check like-for-like landed prices; a competitor's offer is not necessarily comparable.

## If you choose to make a change

Ask for a preview with selected SKU, current and proposed price, floor, currency, rationale, constraints and rollback price. Review the intended seller and marketplace. Approve only the exact proposed changes you wish to apply. A price change does not guarantee Featured Offer eligibility or winning it.

Record the observed outcome and estimated contribution after the change; compare to the decision without repricing. This is an evaluation method, not financial or commercial performance evidence.

[First-week guide](first-week.md) · [Security](security.md) · [Current pricing](https://vendooly.com/pricing.html)
