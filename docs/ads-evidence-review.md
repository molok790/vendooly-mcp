# Amazon Ads: distinguish zero sales from missing evidence
           
A read-only Vendooly worksheet for Seller + Ads or Ads-authorized teams. Use it before recommending budget or bid changes, particularly when reviewing several accounts. It is an operating method, not a promise that every report is available. The examples below are fictional; no customer results or Amazon writes are involved.

## 1. Establish the data boundary

- Identify one authorized seller/outpost and marketplace, one Ads profile, the report period and currency. Two sellers in the same marketplace are not interchangeable.
- For historical campaign or keyword performance, use the historical DataHub when available. Check the source, last sync, coverage and reporting window before interpreting a total. Use the same dates for the comparison period and document any incomplete dates. Do not mix incomplete dates into a full-period comparison.
- For current campaign state, bid or budget, use the authorized live Ads read tools. Historical spend does not establish a current budget or current campaign state.
- For a Seller + Ads account, check live sellable inventory and the own offer separately when authorized. If the Seller scope is absent, mark those checks unavailable.
- Do not interpret an empty result, an API error, a zero denominator, or an unsynchronized day as zero sales. Do not retry the same failing request blindly.

## 2. Synthetic review

| Fictional case | Evidence | Read-only decision |
| --- | --- | --- |
| A | EUR 120 spend; EUR 400 attributed sales; complete comparable window | ACoS 30%; compare with operator's target, not a universal target |
| B | EUR 45 spend; zero attributed sales; confirmed complete window | ACoS undefined; review attribution lag, clicks and threshold before proposing changes |
| C | No returned rows; last synchronization/coverage unverified | Unknown, not zero; resolve coverage first |
| D | Historical campaign spend but live state unavailable | Do not assume the campaign is still active; check live state when authorized |

ACoS = spend / attributed sales, expressed as a percentage when the denominator is positive. Do not silently substitute total seller revenue for attributed sales. Attribution can mature after the reporting day.

## 3. Copy-ready prompts

**Italiano**

> In sola lettura, per il solo outpost e profilo Ads autorizzati che seleziono, confronta due periodi completi e di pari durata di Sponsored Products. Verifica prima fonte, copertura, ultimo sync e valuta. Se mancano dati, non trasformarli in zero. Restituisci spesa, vendite attribuite, clic e ACoS solo se calcolabile, con eccezioni separate e una proposta da verificare. Per stato, budget e bid correnti usa le letture Ads live disponibili. Nessuna modifica ad Amazon.

**English**

> Read only, for the one authorized outpost and Ads profile I select, compare two equally long complete Sponsored Products periods. Check source, coverage, last sync and currency first. Do not turn missing data into zero. Return spend, attributed sales, clicks and ACoS only when defined; separate unknowns and propose an investigation. For current state, budgets and bids use available live Ads reads. Do not change Amazon.

**Deutsch**

> Vergleiche ausschließlich lesend für den ausgewählten autorisierten Outpost und das Ads-Profil zwei gleich lange vollständige Sponsored-Products-Zeiträume. Prüfe Quelle, Abdeckung, letzte Synchronisierung und Währung. Fehlende Daten sind nicht null. Zeige Ausgaben, zugeordnete Umsätze, Klicks und ACoS nur wenn berechenbar; trenne Unklarheiten. Nutze verfügbare Live-Abfragen für aktuellen Status, Budgets und Gebote. Keine Änderungen bei Amazon.

**Français**

> En lecture seule, pour le seul outpost autorisé et le profil Ads sélectionnés, compare deux périodes Sponsored Products complètes de même durée. Vérifie source, couverture, dernière synchronisation et devise. Ne transforme pas les données manquantes en zéro. Présente dépenses, ventes attribuées, clics et ACoS seulement si défini, et isole les inconnues. Utilise les lectures Ads en direct disponibles pour état, budgets et enchères actuels. Aucune modification Amazon.

**Español**

> Solo lectura, para el outpost autorizado y perfil Ads seleccionados, compara dos períodos completos de Sponsored Products de igual duración. Comprueba fuente, cobertura, última sincronización y moneda. No conviertas datos ausentes en cero. Devuelve gasto, ventas atribuidas, clics y ACoS solo cuando esté definido; separa incógnitas. Usa las lecturas Ads en directo disponibles para estado, presupuestos y pujas actuales. No modifiques Amazon.

## 4. For technical operators

When using the supported historical SQL tool, use the documented `sql` argument and one read-only statement. Inspect the schema if unsure; filter by the authorized outpost and period, group consistently and use explicit nonambiguous aliases such as `ad_spend` and `latest_day`. Use a null-safe denominator, e.g. `SUM(cost) / NULLIF(SUM(sales_7d), 0)` for the ratio in the documented campaign fact table. Verify coverage separately; the formula does not establish coverage. If a query fails, report the error class and correct the specific issue rather than silently switching accounts. Do not expose customer identifiers, tokens or raw logs in public reports.

## 5. Pilot scorecard

Record: selected account/market/profile, evidence freshness, number of unknowns, one validated decision, elapsed operator time versus the usual method, and date for repeating the review. No performance guarantee; evaluate whether the workflow saves time and yields a decision you can verify against your authorized Amazon account.

Next: [budget pacing](sp-budget-pacing.md), [negative keyword decisions](sp-negative-keyword-preflight.md), or [agency review](agency-workflows.it.md). [Try Vendooly](https://vendooly.com/signup.html?lang=it&utm_source=github&utm_medium=docs&utm_campaign=activation&utm_content=20261221-ads-evidence) · [Current pricing](https://vendooly.com/pricing.html).
