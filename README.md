# Tibber Dashboard

Eine einzelne HTML-Datei, die Strompreise, Verbrauch und Kosten aus einem
[Tibber](https://tibber.com)-Konto übersichtlich als Diagramme anzeigt.
Kein Server, kein Build, keine Installation: Datei im Browser öffnen, Token
einfügen, fertig.

![Dashboard mit Beispieldaten (hell)](docs/screenshot-light-1200.png)

*Screenshots mit Beispieldaten.*

## Funktionen

**Kennzahlen**

| Kachel | Inhalt |
|---|---|
| Preis jetzt | aktueller Preis in ct/kWh mit Tibber-Preisstufe |
| Günstigster Zeitpunkt | günstigstes Zeitfenster ab jetzt, heute oder morgen |
| Ø Preis heute | Tagesdurchschnitt mit Minimum und Maximum |
| Verbrauch heute | kWh seit Mitternacht |
| Kosten heute | Euro seit Mitternacht mit Ø-Preis pro kWh |
| Kosten *Monat* | laufender Monat mit kWh, Hochrechnung bis Monatsende und Vormonat |
| Leistung live | aktuelle Leistung in W (nur mit Tibber Pulse) |

**Diagramme**

- **Strompreis heute & morgen**: wahlweise in 15-Minuten- oder Stundenauflösung,
  Balken nach Tibber-Preisstufe eingefärbt (sehr günstig … sehr teuer), mit
  Markierung für „jetzt“ und den Tageswechsel. Tooltip mit Aufteilung in
  Energiepreis und Steuern/Abgaben.
- **Verbrauch**: letzte 48 Stunden oder letzte 30 Tage, mit Kosten im Tooltip.
  Bei Haushalten mit PV-Anlage wird die Einspeisung als zweite Reihe angezeigt.
- **Leistung live**: Verlauf der letzten 15 Minuten über die Tibber-Pulse-Schnittstelle
  (WebSocket), inklusive Einspeisung, falls vorhanden.

**Sonstiges**

- Automatische Aktualisierung: Preise alle 15 Minuten, Verbrauch alle 30 Minuten
- Auswahl bei mehreren Zuhause im Konto
- Heller und dunkler Modus (folgt der Systemeinstellung), auch für das Handy geeignet
- Demo-Modus mit dem öffentlichen Demo-Token von Tibber, ganz ohne eigenes Konto

<img src="docs/screenshot-dark-390.png" alt="Dashboard mit Beispieldaten (dunkel, Handy)" width="260">

## Benutzung

1. `index.html` herunterladen (oder das Repo klonen).
2. Datei per Doppelklick in einem aktuellen Browser öffnen (Chrome, Edge, Firefox, Safari).
3. Auf [developer.tibber.com → Access Token](https://developer.tibber.com/settings/access-token)
   mit dem Tibber-Konto anmelden und einen persönlichen Token erzeugen.
4. Token in das Feld einfügen und **Verbinden** klicken.

Ohne eigenes Konto lässt sich die Seite mit **Mit Tibber-Demodaten testen** ausprobieren.

Eine Internetverbindung wird benötigt: für die Tibber-API und für
[Chart.js](https://www.chartjs.org/), das von cdnjs geladen wird.

## Datenschutz & Token

- Der Token wird **nur** direkt an `api.tibber.com` gesendet, es gibt keinen
  Zwischenserver.
- Mit „Token in diesem Browser merken“ wird er im `localStorage` des Browsers
  gespeichert, und zwar nur auf diesem Gerät. Über **Token → Token löschen** wird er wieder entfernt.
- Im Repository ist **kein** persönlicher Token enthalten. Die einzige
  Zeichenkette im Code ist der öffentlich dokumentierte
  [Demo-Token von Tibber](https://developer.tibber.com/docs/overview).
- Den eigenen Token nicht in die Datei schreiben und nicht committen.

## Technik

- Eine Datei, reines HTML/CSS/JavaScript, einzige Abhängigkeit ist Chart.js 4.4.1 (CDN)
- Tibber GraphQL-API `https://api.tibber.com/v1-beta/gql`
  - `viewer.homes`: Zuhause, Adresse, Pulse-Verfügbarkeit
  - `currentSubscription.priceInfo(resolution: QUARTER_HOURLY | HOURLY)`: Preise heute/morgen;
    falls das Argument nicht unterstützt wird, wird automatisch auf Stundenpreise ausgewichen
  - `consumption(resolution: HOURLY | DAILY | MONTHLY)`: Verbrauch und Kosten
  - `production(...)`: Einspeisung (optional)
- Live-Daten über `liveMeasurement`-Subscription (`graphql-transport-ws`), sofern
  `features.realTimeConsumptionEnabled` aktiv ist

### Hinweise zu den Werten

- Kosten sind die **verbrauchsabhängigen Kosten**, wie Tibber sie liefert.
  Grundgebühr und Fixkosten sind nicht enthalten.
- Stündliche Verbrauchsdaten stellt Tibber mit etwas Verzögerung bereit.
  Ohne Pulse zeigen „Verbrauch heute“ und „Kosten heute“ deshalb den Stand bis
  zur letzten verfügbaren Stunde (z. B. „bis 13:00 Uhr“).
- Die Monatskosten setzen sich aus den Tageswerten der abgeschlossenen Tage
  und dem heutigen Stand zusammen. Die Prognose rechnet den bisherigen
  Tagesschnitt linear auf den ganzen Monat hoch.
- Die Tibber-Preisstufen (`VERY_CHEAP` … `VERY_EXPENSIVE`) beziehen sich laut
  Tibber auf den Preisdurchschnitt der vergangenen Tage.

## Fehlerbehebung

| Meldung | Ursache / Lösung |
|---|---|
| „Tibber lehnt den Token ab“ | Token falsch kopiert oder widerrufen, auf developer.tibber.com neu erzeugen |
| „Keine Verbindung zur Tibber-API“ | Internetverbindung prüfen; manche Browser oder Erweiterungen blockieren Anfragen aus lokal geöffneten Dateien. Dann anderen Browser probieren oder die Datei über einen lokalen Webserver ausliefern (`python3 -m http.server` im Ordner, dann `http://localhost:8000`) |
| „Diagramm-Bibliothek konnte nicht geladen werden“ | cdnjs.cloudflare.com nicht erreichbar (Internet, Proxy, Firewall) |
| Keine Live-Kachel | Kein Tibber Pulse im Konto bzw. Echtzeitdaten nicht aktiviert |
| 15-min-Schalter ausgegraut | Die API liefert für diesen Tarif keine Viertelstundenpreise |

## Lizenz

MIT, siehe [LICENSE](LICENSE).

*Kein offizielles Produkt von Tibber.*
