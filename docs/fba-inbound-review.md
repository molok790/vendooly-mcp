# FBA inbound discrepancies: prepare a reconciliation worksheet

Before raising a claim for a missing FBA unit, reconcile what was shipped, what Amazon received and what has already been reimbursed. The analysis is a read-only evidence-gathering workflow, not an automatic reimbursement claim.

Prerequisites: authorized seller connection and availability of the applicable inbound shipment data for the selected marketplace.

## Copy this prompt

> Review recent FBA inbound discrepancies for my selected outpost. For each shipment and SKU where source data exists, report shipped units, received units, unresolved differences, any already reconciled or reimbursed units, shipment status, dates and data freshness. Keep pending receiving separate from finalized discrepancies. Flag missing records; do not file claims, submit documents or change shipments. Return an evidence checklist for cases worth manual review.

Use `fba_inbound_discrepancies` if exposed to your connection. Inbound plan detail and other inventory reads may provide context where available. Amazon status and eligibility need to be checked separately.

## Illustrative reconciliation (fictional data)

| Shipment | SKU | Shipped | Received | Already reconciled | Next step |
| --- | --- | ---: | ---: | ---: | --- |
| DEMO-01 | A | 100 | 96 | 4 | Confirm the resolution record; do not claim twice |
| DEMO-02 | B | 100 | 90 | Unknown | Retrieve evidence; do not assert 10 claimable units |
| DEMO-03 | C | 50 | 40 | 0 | Check receiving status and eligibility before opening a case |

The figures are invented solely to demonstrate the worksheet. Outstanding difference is not necessarily reimbursable. Do not value potential claims as booked revenue.

## Review checklist

Record the shipment ID, SKU/FNSKU where available, shipping proof, receipt/status evidence, any reimbursement reference, applicable Amazon deadline and owner of the next action. Use authorized Amazon channels and do not upload documents or initiate changes without the appropriate approval.

Measure the number of reconciled exceptions and actual confirmed outcomes. See the [tool reference](tools.md) for documented capabilities and [current pricing](https://vendooly.com/pricing.html) for the subscription.
