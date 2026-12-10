# Risolvere i problemi del primo collegamento a Vendooly

Ti sei registrato ma non riesci ancora a ottenere una risposta utile in ChatGPT o Claude? Verifica il passaggio che fallisce, senza ripetere l'intera configurazione.

| Passaggio | Verifica | Esito atteso |
| --- | --- | --- |
| 1. Vendooly | Accedi alla tua azienda nell'app. | L'app si apre. |
| 2. Seller / Vendor | Autorizza il rapporto Amazon corretto nella regione corretta tramite OAuth ufficiale. | Il collegamento previsto compare nell'app. |
| 3. Amazon Ads | Autorizza separatamente Ads se ti serve la pubblicità. | Il profilo Ads corretto è disponibile. |
| 4. IA | Segui la guida [Claude](connect-claude.md) o [ChatGPT](connect-chatgpt.md). | Il connettore remoto è autorizzato. |
| 5. Prima lettura | Scegli seller e marketplace, poi fai una domanda circoscritta. | Dati riferiti all'outpost e al periodo scelti. |

Endpoint: `https://mcp.vendooly.com/mcp`. Il supporto ai connettori personalizzati dipende dal piano e dalla configurazione del client IA.

## Prompt diagnostico (sola lettura)

> Verifica soltanto il collegamento Vendooly. Dimmi se puoi individuare gli strumenti ed elencare seller account e marketplace autorizzati. Se un passaggio fallisce, distingui autenticazione, scope/piano, dati Amazon non disponibili ed errore del servizio. Non ripetere tentativi in ciclo, non chiedere password, token o API key. Non modificare Amazon. Chiedimi di scegliere l'outpost prima di leggere dati operativi.

La discovery pubblica degli strumenti e un ping riuscito non dimostrano l'accesso ai dati del seller.

- Connettore non visibile: controlla se il client supporta MCP remoto con OAuth.
- Autorizzazione negata: verifica azienda e permessi dell'amministratore Amazon.
- Seller funziona ma Ads no: controlla OAuth Ads e profilo, senza ricollegare Seller alla cieca.
- Storico assente: verifica fonte, periodo e sincronizzazione; assenza di dati non equivale a zero.
- Prova o abbonamento: controlla lo stato di billing e il [listino corrente](https://vendooly.com/pricing.html), senza presumere proroghe o gratuità permanente.

## Assistenza

Scrivi a hello@vendooly.com indicando client IA, ora e fuso, passaggio, errore non sensibile, regione/marketplace e se la lettura riesce nell'app. Oscura credenziali, token, codici OAuth e dati dei clienti.

Una volta collegato, scegli una decisione da ripetere con la [guida della prima settimana](first-week.it.md). Questo documento non è un test live né garantisce la disponibilità degli strumenti.
