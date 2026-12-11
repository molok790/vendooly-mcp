# Controllo settimanale Account Health Amazon: priorità basate sulle evidenze

Per seller e agenzie che utilizzano Vendooly con un seller account Amazon autorizzato. Revisione in sola lettura: non certifica la conformità e non predice la sospensione. La disponibilità dei dati dipende da piano, marketplace, permessi e API Amazon.

## 1. Definisci il perimetro

> Seleziona il seller account e il marketplace autorizzati. Leggi le metriche Account Health e i problemi dei listing disponibili. Distingui indicatori dell'account e problemi delle singole offerte. Mostra fonte, data, stato e dati mancanti. Non modificare listing, non presentare ricorsi e non caricare documenti.

Usa `get_account_health` e `get_listing_issues` se visibili nella connessione. Controlla i risultati critici nella pagina Stato dell'account di Seller Central. Un dato assente non è zero.

## 2. Coda delle attività

Esempi illustrativi, non risultati di clienti:

| Segnalazione | Evidenza | Responsabile / passo |
| --- | --- | --- |
| Tasso cancellazioni segnalato | Periodo, denominatore, marketplace | Operations: verifica cause |
| Problema di policy listing | Codice Amazon e SKU/ASIN | Catalogo: verifica requisito |
| Attributi di conformità mancanti | Tipo prodotto, paese e requisito | Compliance: verifica documenti e applicabilità |
| Metrica non accessibile | Permesso o campo API assente | Owner: verifica in Seller Central |

Se disponibili, usa `audit_compliance` e `audit_title_compliance` sul perimetro pertinente. L'audit degli attributi non certifica la conformità legale né l'accettazione dei documenti.

## 3. Ripeti il controllo

Registra data, perimetro, fonte, responsabile e prova di risoluzione. Non chiudere una segnalazione solo perché scompare dal report. Inoltra subito le notifiche critiche al responsabile del seller account. Eventuali modifiche ai listing richiedono una proposta separata e approvazione esplicita.

Misura problemi confermati e prioritizzati, tempo di presa in carico e risoluzioni verificate. Una revisione in sola lettura può già avere valore.

[Prima settimana](first-week.it.md) · [Prezzi correnti](https://vendooly.com/pricing.html) · [Wiki](https://vendooly.com/wiki/).
