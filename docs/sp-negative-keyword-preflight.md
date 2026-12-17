# Sponsored Products: negative keyword decision preflight

**Goal:** decide whether a search query deserves a negative keyword, without changing an Amazon campaign during the review. For sellers and agencies using Vendooly with authorized Amazon Ads access.

## Evidence first

Select one seller, marketplace, Ads profile, campaign and date window. Use an available search-term report or supply your own authorized aggregate report if the connected tool cannot retrieve it. A search term is the customer query; a keyword is a targeting instruction. Do not treat them as interchangeable.

Check report freshness and attribution window, campaign/ad group IDs, targeting type and existing negative keywords. Vendooly's documented read tools include `ads_list_sp_campaigns`, `ads_list_sp_keywords`, `ads_list_sp_negative_keywords` and `ads_list_sp_targets`. Availability depends on your scopes. Do not invent report rows or infer a query from a keyword alone.

## Example decision sheet (fictional data, EUR)

| Search query | Spend | Attributed sales | Orders | Decision for review |
| --- | ---: | ---: | ---: | --- |
| replacement filters for a different appliance | 18.00 | 0 | 0 | Verify incompatible intent; candidate for negative exact |
| stainless filter basket | 21.00 | 70.00 | 2 | Review relevance and economics; ACoS 30%, not an automatic exclusion |
| espresso basket accessories | 4.00 | 0 | 0 | Insufficient evidence; observe |
| compatible filter basket | 12.00 | 0 | 0 | Review lag, conversion history and product relevance before deciding |

Spend without orders is not automatically waste. Define your break-even economics, evidence threshold and attribution lag before applying rules. Negative phrase can block more relevant traffic than negative exact; verify scope and possible overlap. A zero-sales row has no meaningful finite ACoS.

## Copyable read-only prompts

- EN: Review my authorized Sponsored Products search-term evidence for the selected marketplace and date range. Separate query from keyword, identify potentially irrelevant queries, check existing negatives and show exact vs phrase implications. Return campaign/ad group IDs, evidence, uncertainty and review priority. Do not create, pause or delete anything.
- IT: Analizza i termini di ricerca Sponsored Products autorizzati per marketplace e periodo selezionati. Distingui query e keyword, controlla le negative già presenti e mostra le implicazioni di esatta e frase. Riporta ID, evidenze, incertezze e priorità. Non modificare nulla.
- DE: Prüfe die autorisierten Sponsored-Products-Suchbegriffe für den gewählten Marktplatz und Zeitraum. Unterscheide Suchanfragen von Keywords, prüfe vorhandene negative Keywords sowie die Auswirkungen von exakt und Wortgruppe. Zeige IDs, Belege und Unsicherheiten. Keine Änderungen.
- FR: Analyse les termes de recherche Sponsored Products autorisés pour la place de marché et la période choisies. Distingue requêtes et mots-clés, vérifie les exclusions existantes et les effets des correspondances exacte et expression. Indique les identifiants, preuves et incertitudes. Aucune modification.
- ES: Revisa los términos de búsqueda autorizados de Sponsored Products para el mercado y período elegidos. Distingue consultas de palabras clave, comprueba negativas existentes y las implicaciones de exacta y de frase. Muestra identificadores, evidencias e incertidumbres. No modifiques nada.

## Before any separate write

Use a human-reviewed candidate list, confirm marketplace, profile, campaign/ad group, match type and duplicate status. If the supported negative-keyword creation tool is available, Vendooly prepares the action for explicit approval; this guide does not request or authorize it. After an approved change, compare traffic, spend and conversions over a comparable window; do not assume causality or guaranteed savings.

Read more: [tool reference](tools.md), [budget pacing](sp-budget-pacing.md), [security](security.md), [search-term analysis](https://vendooly.com/en/amazon-search-term-report-analysis/). [Start a Vendooly evaluation](https://vendooly.com/signup.html?lang=en&utm_source=github&utm_medium=docs&utm_campaign=activation&utm_content=sp-negative-keyword-preflight). Current terms: https://vendooly.com/pricing.html.
