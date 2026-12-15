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

## When a price guard blocks the proposal

A commercially sensible price is not necessarily an executable change. Vendooly can reject an excessive price delta even after human review. Keep the guard in place: do not split the change into several smaller updates to get around it.

Example (fictional amounts, same currency and price basis): current price €40, proposed price €66, absolute change 65%. A €35 commercial floor is satisfied, but a hypothetical 50% guard would reject the proposal. Mark it **blocked**, not approved. The actual configured limit and server decision prevail.

| Evidence | What to record |
| --- | --- |
| Identity | Organization, authorized seller, marketplace, SKU, condition |
| Current price | Live offer and last known snapshot, timestamps, currency, shipping/tax basis |
| Target | Proposed exact price, commercial floor, absolute percentage change |
| Guard | Exact sanitized rejection message; no retry or write if evidence is missing |
| Handoff | Request supported review through hello@vendooly.com; never send credentials or customer data |

A supported exception is not guaranteed. Do not claim a price change succeeded until an authorized post-change read confirms the exact price in the intended marketplace.

### Read-only prompt — five languages

- EN: Compare the current price and proposed price for each selected marketplace; show timestamps, currencies, floors, absolute percentage change and any missing evidence. If a protection blocks a change, stop and explain it; do not retry, split or write.
- IT: Confronta prezzo attuale e proposto per ogni marketplace selezionato; mostra date, valute, soglie minime, variazione percentuale assoluta e dati mancanti. Se interviene una protezione, fermati e spiegala; non riprovare, suddividere o scrivere.
- DE: Vergleiche aktuellen und vorgeschlagenen Preis je ausgewähltem Marketplace; zeige Zeitstempel, Währung, Preisuntergrenze, absolute prozentuale Änderung und fehlende Daten. Bei einer Schutzsperre stoppen und erklären, nicht erneut versuchen, aufteilen oder schreiben.
- FR: Compare les prix actuels et proposés par marketplace sélectionnée, avec dates, devises, prix planchers, variation absolue en pourcentage et données manquantes. Si une protection bloque la modification, arrête-toi et explique-la, sans réessayer, fractionner ni écrire.
- ES: Compara el precio actual y el propuesto por marketplace seleccionado; muestra fechas, divisas, precios mínimos, variación porcentual absoluta y datos que falten. Si una protección bloquea el cambio, detente y explícalo; no reintentes, dividas ni escribas.

Record the observed outcome and estimated contribution after the change; compare to the decision without repricing. This is an evaluation method, not financial or commercial performance evidence.

[First-week guide](first-week.md) · [Security](security.md) · [Current pricing](https://vendooly.com/pricing.html)
