# Probleme bei der ersten Vendooly-Verbindung beheben

Sie haben sich registriert, erhalten aber in ChatGPT oder Claude noch keine brauchbare Antwort? Prüfen Sie den fehlerhaften Schritt, bevor Sie die gesamte Einrichtung wiederholen.

| Schritt | Prüfung | Erwartetes Ergebnis |
| --- | --- | --- |
| 1. Vendooly | Bei der eigenen Vendooly-Organisation anmelden. | Die App ist erreichbar. |
| 2. Seller / Vendor | Die richtige Amazon-Verbindung und Region per offiziellem OAuth autorisieren. | Die gewünschte Verbindung erscheint in der App. |
| 3. Amazon Ads | Werbung bei Bedarf separat autorisieren. | Das richtige Ads-Profil ist verfügbar. |
| 4. KI-Client | Anleitung für [Claude](connect-claude.md) oder [ChatGPT](connect-chatgpt.md) befolgen. | Der Remote-Connector ist autorisiert. |
| 5. Erste Abfrage | Seller und Marktplatz auswählen und eine konkrete Frage stellen. | Die Daten beziehen sich auf den gewählten Outpost und Zeitraum. |

Endpunkt: `https://mcp.vendooly.com/mcp`. Die Verfügbarkeit eigener Connectoren hängt vom Tarif und der Konfiguration des KI-Clients ab.

## Diagnose-Prompt (nur lesend)

> Prüfe ausschließlich die Vendooly-Verbindung. Kannst du die verfügbaren Tools sowie meine autorisierten Seller-Konten und Marktplätze auflisten? Unterscheide bei Fehlern zwischen Authentifizierung, Berechtigungen/Tarif, fehlenden Amazon-Daten und Dienstfehlern. Keine wiederholten Anfragen in einer Schleife; frage nicht nach Passwörtern, Tokens oder API-Schlüsseln. Ändere nichts bei Amazon. Lass mich den richtigen Outpost wählen, bevor du operative Daten liest.

Öffentliche Tool-Discovery und ein erfolgreicher Ping sind noch kein Beleg für den Zugriff auf Seller-Daten.

- Connector fehlt: Unterstützung für Remote-MCP mit OAuth im KI-Client prüfen.
- Autorisierung verweigert: Organisation und Berechtigung des Amazon-Administrators prüfen.
- Seller funktioniert, Ads nicht: separate Ads-Autorisierung und Profil prüfen.
- Historische Daten fehlen: Quelle, Zeitraum und Synchronisierung prüfen; fehlende Daten sind nicht gleich null.
- Testphase/Abonnement: Abrechnungsstatus und [aktuelle Preise](https://vendooly.com/pricing.html) prüfen. Keine dauerhafte Gratisnutzung oder Verlängerung voraussetzen.

## Support

An hello@vendooly.com können Sie den KI-Client, Zeitpunkt mit Zeitzone, Schritt, nicht vertrauliche Fehlermeldung, Region/Marktplatz und das Ergebnis derselben Abfrage in der App melden. Zugangsdaten, Tokens, OAuth-Codes und Kundendaten unbedingt unkenntlich machen.

Danach mit der [Anleitung für die erste Woche](first-week.de.md) einen wiederholbaren Arbeitsablauf auswählen. Diese Anleitung ist kein Live-Test und garantiert nicht die Verfügbarkeit einzelner Tools.
