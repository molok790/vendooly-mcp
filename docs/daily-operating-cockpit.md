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

## 07:00 — morning exception report (optional, read-only)

A sourcing tool can help you choose what to buy; the next question is what needs attention in the seller account you already operate. Start with one authorized seller–marketplace combination. Use the morning report as an exception list, not a substitute for Seller Central.

1. Connect the relevant Seller and Ads scopes using the [Claude connection guide](connect-claude.md) or [ChatGPT connection guide](connect-chatgpt.md). Discover the read-only tools available to your connection.
2. Run the prompt manually first. Specify seller, marketplace, date, time zone and the comparison window. Keep source coverage and data freshness visible.
3. If the assistant supports scheduled tasks **and** can use the authorized MCP connector during those tasks, schedule the same read-only prompt for 07:00 in the chosen time zone. Scheduling is a separate assistant capability. Test that a real scheduled run completes; otherwise use a manual reminder.
4. Verify each exception against its source before acting. A missing metric is unknown, not zero. Do not invent the IPI score or numeric Account Health Rating (AHR); report them only if a verified authorized source actually supplies them. A listing restriction or missing approval is not automatically removable; use Seller Central for Amazon's approval process.

**EN:** Using only my authorized Vendooly connection, select the seller and marketplace explicitly. Build a read-only morning report: available account-health signals, inactive listings and issues, own offer and Buy Box context with timestamps, sellable FBA stock and inbound risk, and Sponsored Products spend, attributed sales and ACoS for a comparable window. Separate missing data from zero; do not invent IPI, AHR or historical changes without evidence. If approval or restriction information is unavailable, state that and refer me to Seller Central. Give me at most three prioritized decisions with source, date and next check. Do not execute changes.

**IT:** Usa solo il mio collegamento Vendooly autorizzato, selezionando seller e marketplace. Prepara un report mattutino in sola lettura: segnali di salute del seller account disponibili, listing inattivi e problemi, offerta propria e Buy Box con data, stock FBA vendibile e rischio esaurimento, spesa e vendite attribuite Sponsored Products con ACoS su finestre confrontabili. Distingui zero da dato mancante; non inventare IPI, AHR o variazioni storiche senza evidenze. Se restrizioni o approvazioni non sono verificabili, indicami il controllo da fare in Seller Central. Massimo tre decisioni prioritarie, con fonte, data e verifica successiva. Non applicare modifiche.

**DE:** Nutze nur meine autorisierte Vendooly-Verbindung und wähle Verkäufer und Marktplatz eindeutig aus. Erstelle einen morgendlichen Bericht im Lesemodus: verfügbare Kontozustandssignale, inaktive Angebote und Probleme, eigenes Angebot und Buy Box mit Zeitstempel, verkaufbarer FBA-Bestand und Bestandsrisiken sowie Ausgaben, zugeordnete Umsätze und ACoS für vergleichbare Sponsored-Products-Zeiträume. Unterscheide Nullwerte von fehlenden Daten; erfinde keine IPI- oder AHR-Werte und keine historischen Änderungen. Wenn Freigaben oder Einschränkungen nicht verifizierbar sind, verweise auf Seller Central. Höchstens drei priorisierte Entscheidungen mit Quelle, Datum und nächster Prüfung. Keine Änderungen ausführen.

**FR:** Utilise uniquement ma connexion Vendooly autorisée et identifie le vendeur et la marketplace. Prépare un rapport matinal en lecture seule : signaux de santé disponibles, annonces inactives et anomalies, offre propre et Buy Box avec dates, stock FBA vendable et risques de rupture, dépenses et ventes attribuées Sponsored Products avec ACoS sur des périodes comparables. Distingue zéro et donnée manquante ; n'invente ni IPI ni AHR, ni évolution historique sans preuve. Si les restrictions ou autorisations ne sont pas vérifiables, indique le contrôle à effectuer dans Seller Central. Trois décisions prioritaires maximum, avec source, date et prochaine vérification. N'exécute aucune modification.

**ES:** Usa solo mi conexión Vendooly autorizada e identifica el vendedor y el marketplace. Prepara un informe matinal de solo lectura: señales disponibles del estado de la cuenta de vendedor, listings inactivos e incidencias, oferta propia y Buy Box con fecha, inventario FBA vendible y riesgo de rotura de stock, gasto y ventas atribuidas de Sponsored Products con ACoS en periodos comparables. Distingue cero de dato ausente; no inventes IPI, AHR ni cambios históricos sin evidencia. Si no puedes comprobar restricciones o autorizaciones, indica qué revisar en Seller Central. Hasta tres decisiones prioritarias, con fuente, fecha y siguiente comprobación. No ejecutes cambios.

### Synthetic decision examples

| Signal | Evidence | Next decision |
| --- | --- | --- |
| Offer unavailable | Recorded stock 42, own offer not buyable; listing issues not checked | Inspect listing and sellable availability; do not change Ads or price yet |
| Ads data gap | €58 reported spend; attributed sales missing; coverage 4/7 days | ACoS unknown; reconcile coverage and live status |
| FBA stock risk | 24 sellable units, estimated 8 sold per day, expected lead time 10 days | Estimated cover 3 days; verify inbound and demand before proposing replenishment |

These examples are entirely fictional. A scheduled report must not silently write to Amazon, change a cockpit, or promise that an approval can be granted. A report that cannot establish its source should explicitly say so.

## Evaluate the trial

After three real reviews, compare the time required with your existing process and record the exceptions you could verify, the missing data and any decisions you could confidently make. This is your own evidence for a subscription decision; there is no promised time saving or financial result.

- [Connection troubleshooting](connection-troubleshooting.md)
- [Agency workflows](agency-workflows.md)
- [Current pricing](https://vendooly.com/pricing.html)
- [Public tool discovery listing](https://glama.ai/mcp/connectors/com.vendooly/vendooly) — observed metadata on 13 December 2026; actual availability depends on your connection.
