# Sponsored Products campaign build: read-only preflight

Use this worksheet before creating a new Amazon Sponsored Products campaign. It is an operating recipe for a connected AI assistant, not a promise of autonomous campaign creation or a performance result.

## Inputs and decision gates

Select one authorized account, marketplace and Ads profile. Confirm the currency, campaign objective, ASIN/SKU, advertised offer eligibility, stock and maximum daily budget supplied by the operator. Read existing campaigns, ad groups and product ads to check for overlapping coverage. If Ads or inventory data is absent or stale, mark that explicitly; do not conclude that a product has no advertising.

Relevant read tools, where exposed by your connection: `ads_list_sp_campaigns`, `ads_list_sp_ad_groups`, `ads_list_sp_product_ads`, `ads_list_sp_keywords`, `ads_list_sp_targets`, `ads_catalog_coverage`. Amazon Ads authorization is separate from Seller Central authorization. See [tool reference](tools.md).

## Proposed structure — fictional example

| Candidate | Targeting | Proposed daily budget | Decision |
| --- | --- | ---: | --- |
| Product A discovery | AUTO | EUR 5 | Review existing coverage and stock; no creation |
| Product A keywords | MANUAL keyword | EUR 5 | Confirm keyword evidence and operator bid ceiling |
| Product A competitor ASINs | MANUAL product | EUR 5 | Separate product-target ad group; verify target relevance |

These are synthetic amounts, not recommended spend. Total proposed budget EUR 15/day exceeds an illustrative EUR 10/day operator cap, so the proposal is **blocked** until revised. Do not silently increase that cap or claim that a daily budget guarantees a maximum actual charge.

- An AUTO campaign does not take manually added keywords or product targets in the same manner as a MANUAL campaign. Existing automatic targeting groups must be inspected rather than recreated.
- In a MANUAL campaign, keep keyword-targeted and product-targeted ad groups separate. Negative targets are a separate decision.
- Check for duplicates and naming conflicts; distinguish a new campaign from an existing campaign needing adjustment.
- Present the proposed campaign, groups, products, targets, bids, budget and unresolved evidence. No write calls are required for this exercise.
- If an operator later requests a change, supported creation tools and approval flow depend on the authorized connection. Show the complete plan, verify created object IDs and states step by step, stop on a failed or partial operation, and obtain approval before any correction or activation. Never infer that a preview is a successful campaign launch.

## Copyable read-only prompts

**EN:** For my selected Amazon Ads account, marketplace and profile, review Sponsored Products coverage for my chosen SKU. Return a proposed AUTO or MANUAL campaign structure, separate keyword and product-target ad groups, budget total, duplicate risks, eligibility and stock evidence, and missing data. Compare against my stated daily budget limit. Do not create, enable or change anything.

**IT:** Per l'account Amazon Ads, marketplace e profilo selezionati, verifica la copertura Sponsored Products dello SKU scelto. Proponi una struttura AUTO o MANUAL, separa gruppi keyword e target prodotto, indica budget totale, duplicati, idoneità, stock e dati mancanti. Confronta con il mio limite giornaliero. Non creare, attivare o modificare nulla.

**DE:** Prüfe für mein ausgewähltes Amazon-Ads-Konto, den Marktplatz und das Profil die Sponsored-Products-Abdeckung der gewählten SKU. Schlage eine AUTO- oder MANUAL-Struktur vor, trenne Keyword- und Produkttargeting-Anzeigengruppen und zeige Gesamtbudget, Duplikatrisiken, Berechtigung, Bestand und Datenlücken. Vergleiche mit meinem Tagesbudgetlimit. Nichts erstellen, aktivieren oder ändern.

**FR:** Pour le compte Amazon Ads, le marketplace et le profil sélectionnés, vérifie la couverture Sponsored Products du SKU choisi. Propose une structure AUTO ou MANUAL, sépare les groupes de mots-clés et de ciblage produit, indique le budget total, les doublons, l'éligibilité, le stock et les données manquantes. Compare avec ma limite quotidienne. Ne rien créer, activer ni modifier.

**ES:** Para la cuenta de Amazon Ads, el marketplace y el perfil seleccionados, revisa la cobertura de Sponsored Products del SKU elegido. Propón una estructura AUTO o MANUAL, separa los grupos de palabras clave y segmentación por producto e indica presupuesto total, duplicados, elegibilidad, stock y datos faltantes. Compara con mi límite diario. No crees, actives ni modifiques nada.

## Evaluate the workflow

Record whether the proposal uses the correct account, identifies existing coverage, respects your cap and explains missing evidence. Compare manual preparation time and accuracy with the connected workflow. A valid outcome can be “do not launch”. No performance lift is assumed.

[Budget pacing](sp-budget-pacing.md) · [Negative keyword preflight](sp-negative-keyword-preflight.md) · [Security](security.md) · [Start evaluating Vendooly](https://vendooly.com/signup.html?lang=en&utm_source=github&utm_medium=docs&utm_campaign=activation&utm_content=sp-campaign-build-preflight) · [Current pricing](https://vendooly.com/pricing.html)
