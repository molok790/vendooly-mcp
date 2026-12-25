# FBM delivery evidence — a read-only decision exercise (IT/EN)

Educational worksheet, 25 December 2026. **All rows are fictional.** This is not a measurement of a seller account, a live integration between logistics tools, or an assessment of Amazon Account Health.

## Italiano — Spedito in tempo non significa consegnato in tempo

Per ogni ordine FBM, confronta separatamente l'evidenza di spedizione e la promessa di consegna con l'ultimo evento di consegna documentato dal corriere.

1. Identifica l'outpost (seller account + marketplace) e la finestra temporale. Usa esclusivamente dati autorizzati.
2. Verifica che la fonte restituisca il campo della promessa di consegna, non una data di acquisto o di spedizione. Se non lo espone, lascia la promessa ignota.
3. Riconcilia l'ID esatto dell'ordine e il canale, il corriere e il tracking o la mappa dei pacchi; non unire su SKU, nome o solo importo. Un ordine può avere più pacchi.
4. Normalizza i timestamp in UTC con offset esplicito, non assumere un fuso orario per dati privi di offset. Considera consegna completa solo quando tutti i pacchi richiesti sono identificati e consegnati.
5. Se match, copertura, promessa o eventi sono mancanti o dubbi, restituisci **non valutabile**, non un ritardo certo. Un evento tracking non è un POD firmato.

Il confronto è un controllo diagnostico, non una ricostruzione delle metriche ufficiali Amazon, una promessa di rimborso o una raccomandazione di apertura di un reclamo.

### Esercizio

Tutte le promesse, salvo I e J, sono il 7 gennaio 2027 alle 18:00 CET (17:00 UTC). Gli eventi sono date/ore sintetiche di consegna, non timestamp di aggiornamento del sistema.

| Ordine fittizio | Evidenza spedizione | Evento/i consegna | Match/completezza | Esito atteso |
|---|---|---|---|---|
| A | In tempo | 07/01 17:59 CET | Sì | Entro promessa |
| B | In tempo | 10/01 18:00 CET | Sì | Oltre promessa |
| C | In tempo | 07/01 12:00 CET | Tracking discordante | Non valutabile |
| D | In tempo | Nessun evento | Sì | Non valutabile |
| E | In ritardo | 07/01 17:00 UTC | Sì | Entro promessa |
| F | Ignoto | 07/01 17:01 UTC | Sì | Oltre promessa |
| G | In tempo | 06/01 16:00 CET + 08/01 14:00 CET | Due pacchi, entrambi consegnati | Oltre promessa |
| H | In tempo | 06/01 16:00 CET | Secondo pacco non verificato | Non valutabile |
| I | In tempo | 06/01 16:00 CET | Promessa assente | Non valutabile |
| J | In tempo | 07/01 16:00 UTC | Promessa 07/01 18:00 senza fuso | Non valutabile |

Risultato della regola deterministica sul dataset: 2 entro promessa, 3 oltre, 5 non valutabili. Copertura classificabile: 5/10. Fra i 5 classificabili, 3 risultano oltre promessa: non è una stima del tasso di ritardo complessivo né della performance di un corriere.

### Prompt riutilizzabile

> In sola lettura, seleziona un solo outpost e un intervallo definito. Verifica quali fonti autorizzate espongono ID ordine, promessa di consegna, evidenza di spedizione e gli eventi del corriere. Se un campo non è esposto, dichiaralo. Per ciascun ordine riconcilia canale, ordine, corriere/tracking e tutti i pacchi richiesti. Normalizza timestamp con fuso esplicito. Classifica entro promessa, oltre promessa o non valutabile e motiva ogni riga con fonti, date e dati mancanti. Non leggere dati degli acquirenti, non modificare ordini, non inviare messaggi e non aprire reclami.

## English — Separate dispatch from delivery

Run this same fictional exercise using one seller account and marketplace (outpost). Verify that the promised delivery timestamp and carrier events are actually available from your authorized sources. Join on exact order/channel and carrier/tracking or a verified parcel mapping; require all parcels and explicit timezone offsets. If the evidence is missing, unmatched or ambiguous, mark the result unknown. Do not equate carrier tracking with signed proof of delivery.

> Read-only: for one selected outpost and date window, reconcile the promised delivery timestamp with the latest documented delivery event for every required parcel. Keep dispatch status separate. List on-time, late and unknown cases with source, timestamp, match evidence and missing fields. Do not access buyer details, change orders, send messages or open claims.

The exercise expects 2 on-time, 3 late and 5 unknown. Measure classification accuracy on all ten known cases, match coverage and time on identical inputs. A live evaluation requires independently authorized sources, field coverage and permission checks. Vendooly can read order-level identifiers, dates and status when the corresponding tools and permissions are available; specific promise, tracking and parcel fields must be verified before attempting this workflow. No carrier integration is implied.

Learn about the independent Vendooly service and current scope: [vendooly.com](https://vendooly.com/?utm_source=github&utm_medium=docs&utm_campaign=activation&utm_content=20261225-fbm-evidence).
