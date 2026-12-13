# Daily ecommerce operating cockpit — from data to decisions

Vendooly connects authorized Amazon operations to a compatible AI assistant. A cockpit groups the seller–marketplace combinations (outposts) you are permitted to see, with sales progress, targets, exceptions and advertising metrics where available. It is not a forecast guarantee or a substitute for Seller Central.

## A five-minute first run

1. [Connect Vendooly](https://vendooly.com/signup.html?lang=en&utm_source=github&utm_medium=docs&utm_campaign=activation&utm_content=cockpit-guide-en). Authorize the relevant Amazon seller and, if needed, Amazon Ads profiles. Current subscription conditions: [pricing](https://vendooly.com/pricing.html).
2. Ask the assistant to discover the tools available to your connection. If exposed, use `list_clients`, `list_cockpits` and `get_cockpit`. Start with the visible outposts or an existing cockpit; do not create or alter one for this read-only exercise.
3. Read the current calendar month with `include_health=true` if available. If this call fails, do not interpret unknown health as healthy; show the error and retry without the live health read only if appropriate.
4. Ask for the three decisions that need a human today, with the evidence, outpost, reporting dates and source. Missing targets, dormant markets, incomplete Ads connections and stale data must be marked separately.

### Copy into your assistant (EN)

> Using only my authorized Vendooly connection, show the current-month cockpit for my visible Amazon outposts. Discover and use the read-only cockpit tools if available; include live account health when supported. For each outpost, show month-to-date sales (state the VAT basis), validated target if available, projection if provided, ACoS/TACoS with dates, and the most important exception. Label missing data and dormant marketplaces separately. Give me at most three evidence-backed actions to review, not execute. Do not change any prices, campaigns, inventory, targets, cockpit definitions or SOPs.

### Localized prompts

**IT:** Usa soltanto il mio collegamento Vendooly autorizzato. Mostra il cockpit del mese corrente per gli outpost Amazon visibili, usando gli strumenti di lettura disponibili e la salute account live quando supportata. Indica vendite e base IVA, target validato, proiezione se presente, ACoS/TACoS con date, eccezioni e dati mancanti. Separa i marketplace dormienti. Suggerisci al massimo tre azioni da valutare, senza eseguirle. Non modificare campagne, prezzi, stock, target, cockpit o SOP.

**DE:** Nutze nur meine autorisierte Vendooly-Verbindung. Zeige das Cockpit des laufenden Monats für die sichtbaren Amazon-Outposts (Seller × Marktplatz) mit verfügbaren Lesetools und, wenn unterstützt, aktuellem Kontozustand. Nenne Umsatz und MwSt.-Basis, bestätigtes Ziel, verfügbare Projektion, ACoS/TACoS mit Zeitraum, Auffälligkeiten und fehlende Daten. Liste inaktive Marktplätze separat. Empfiehl höchstens drei überprüfbare Maßnahmen, ohne sie auszuführen. Keine Änderungen an Kampagnen, Preisen, Bestand, Zielen, Cockpits oder SOPs.

**FR:** Utilise uniquement ma connexion Vendooly autorisée. Affiche le cockpit du mois en cours pour les outposts Amazon visibles (vendeur × marketplace), en lecture seule et avec la santé du compte en direct si disponible. Indique les ventes et leur base TVA, l'objectif validé, la projection disponible, l'ACoS/TACoS avec dates, les exceptions et les données manquantes. Sépare les marketplaces inactives. Propose au maximum trois actions vérifiables sans les exécuter. Ne modifie ni campagnes, ni prix, ni stocks, ni objectifs, ni cockpits, ni SOP.

**ES:** Usa únicamente mi conexión autorizada de Vendooly. Muestra el cockpit del mes actual para los outposts de Amazon visibles (vendedor × marketplace), con herramientas de solo lectura y salud de cuenta en directo si está disponible. Indica ventas y base de IVA, objetivo validado, proyección disponible, ACoS/TACoS con fechas, incidencias y datos ausentes. Separa los marketplaces inactivos. Propón como máximo tres acciones verificables sin ejecutarlas. No cambies campañas, precios, inventario, objetivos, cockpits ni SOP.

## What a useful answer looks like

Illustration only; not a customer result or a live screenshot.

| Outpost | Sales MTD (VAT included) | Validated target | Projection | Evidence | Next decision |
| --- | ---: | ---: | ---: | --- | --- |
| Example seller / DE | €12,000 | €25,000 | €22,000 | Projected gap €3,000 | Inspect recent demand and stock |
| Example seller / IT | €8,000 | Not validated | Not assessed | Missing target | Ask owner to validate a target |
| Example seller / FR | Not available | €10,000 | Not available | Data not current | Check connection and freshness |

Do not total amounts in different currencies or on different VAT bases. A projection is not a guaranteed outcome. A missing placement, incomplete report or missing health read is not zero performance. In a custom cockpit, the displayed fields can differ from the classic view.

## Make the cockpit your own (only if available)

Discover `list_cockpit_widgets` to see the allowed widgets and thresholds. Ask for a proposed private or organization cockpit definition before saving it. `save_cockpit` is a write to Vendooly configuration; show the name, visibility, outposts and widgets and obtain explicit confirmation before using it. Permissions differ between owners/admins and members. Do not assume that a publicly shareable template or a marketplace of templates is available to every connection.

To make this a daily routine, reuse the read-only prompt in your own supported assistant's scheduling feature, if available. The scheduling feature belongs to the assistant; the connector does not guarantee scheduling in every client.

## Evaluate the trial

After three real reviews, compare the time required with your existing process and record the exceptions you could verify, the missing data and any decisions you could confidently make. This is your own evidence for a subscription decision; there is no promised time saving or financial result.

- [Connection troubleshooting](connection-troubleshooting.md)
- [Agency workflows](agency-workflows.md)
- [Current pricing](https://vendooly.com/pricing.html)
- [Public tool discovery listing](https://glama.ai/mcp/connectors/com.vendooly/vendooly) — observed metadata on 13 December 2026; actual availability depends on your connection.
