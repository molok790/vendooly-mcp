# Wöchentlicher Amazon-Kontozustand: Probleme anhand von Belegen priorisieren

Für Händler und Agenturen mit einem autorisierten Amazon-Verkäuferkonto in Vendooly. Diese Prüfung ist schreibgeschützt; sie ist weder eine Konformitätsbescheinigung noch eine Prognose einer Sperrung. Daten hängen von Tarif, Marketplace, Berechtigungen und Amazon-API ab.

## 1. Prüfumfang festlegen

> Wähle mein autorisiertes Verkäuferkonto und den Marketplace. Lies die verfügbaren Kennzahlen zum Kontozustand und die Listing-Probleme. Trenne Kontokennzahlen von einzelnen Angebotsproblemen. Zeige Quelle, Datum, Status und fehlende Daten. Ändere keine Listings, reiche keine Einsprüche ein und lade keine Dokumente hoch.

Nutze `get_account_health` und `get_listing_issues`, sofern verfügbar. Prüfe kritische Befunde in Seller Central. Fehlende Daten sind keine Nullwerte.

## 2. Aufgaben priorisieren

Beispielzeilen, keine Kundenergebnisse:

| Befund | Zu prüfender Beleg | Nächster Schritt |
| --- | --- | --- |
| Auffällige Stornorate | Zeitraum, Nenner, Marketplace | Operations: Ursache untersuchen |
| Richtlinienproblem eines Listings | Amazon-Fehlercode, SKU/ASIN | Katalog: Anforderung prüfen |
| Fehlende Compliance-Attribute | Produkttyp, Land, Anforderung | Compliance: Dokumente und Geltung prüfen |
| Nicht verfügbare Kennzahl | Berechtigung oder API-Feld fehlt | Verantwortliche: Seller Central prüfen |

Verwende bei Verfügbarkeit `audit_compliance` oder `audit_title_compliance` für den gewählten Umfang. Eine Attributprüfung ersetzt keine rechtliche Konformitätsbewertung.

## 3. Wöchentlich wiederholen

Dokumentiere Datum, Umfang, Quelle, Verantwortliche und bestätigte Lösung. Ein verschwundener Befund allein ist kein Lösungsnachweis. Leite kritische Hinweise unverzüglich weiter. Listing-Änderungen benötigen einen separaten Vorschlag und ausdrückliche Freigabe.

Miss bestätigte und priorisierte Probleme, Bearbeitungszeit und verifizierte Lösungen. Auch schreibgeschützte Analysen schaffen Nutzen.

[Erste Woche](first-week.de.md) · [Aktuelle Preise](https://vendooly.com/pricing.html) · [Wiki](https://vendooly.com/wiki/de/).
