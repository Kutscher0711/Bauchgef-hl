# Bauchgefühl auf dein Handy bringen

Die App ist eine PWA (Progressive Web App). Du legst sie einmal online ab, öffnest sie auf dem Handy und fügst sie zum Home Bildschirm hinzu. Danach startet sie wie eine normale App im Vollbild, mit eigenem Icon, und deine Daten bleiben lokal auf dem Gerät gespeichert.

## Weg 1 mit GitHub Pages (empfohlen, kostenlos)

1. Erstelle auf github.com ein neues Repository, zum Beispiel mit dem Namen bauchgefuehl. Wähle Public.
2. Lade alle Dateien aus diesem Ordner hoch (index.html, manifest.webmanifest, sw.js und die drei Icon Dateien). Das geht direkt im Browser über Add file und dann Upload files.
3. Gehe im Repository auf Settings, dann Pages. Wähle unter Source den Branch main und den Ordner /root, dann Save.
4. Nach ein bis zwei Minuten ist deine App erreichbar unter https://DEINNAME.github.io/bauchgefuehl/

## Weg 2 mit Netlify Drop (noch schneller)

1. Öffne app.netlify.com/drop
2. Ziehe den ganzen Ordner ins Browserfenster. Fertig, du bekommst sofort eine URL.

## Auf dem Handy installieren

**iPhone (Safari)**
1. Öffne die URL in Safari
2. Tippe auf das Teilen Symbol
3. Wähle Zum Home Bildschirm

**Android (Chrome)**
1. Öffne die URL in Chrome
2. Tippe auf das Drei Punkte Menü
3. Wähle App installieren oder Zum Startbildschirm hinzufügen

## KI verbinden (einmalig)

Der Foto Scanner und die Analyse laufen über die Anthropic API mit deinem eigenen Schlüssel.

1. Gehe auf console.anthropic.com und erstelle unter API Keys einen neuen Schlüssel
2. Hinterlege bei Billing ein kleines Guthaben (5 Dollar reichen lange, ein Foto Scan kostet etwa einen halben Cent)
3. Öffne in der App das Zahnrad oben rechts und füge den Schlüssel ein

Der Schlüssel wird ausschließlich lokal auf deinem Handy gespeichert und nur direkt an die Anthropic API gesendet. Teile die App URL trotzdem nicht mit Fremden, solange dein Schlüssel dort eingetragen ist, bzw. jeder Nutzer trägt seinen eigenen Schlüssel ein.

## Gut zu wissen

1. Alle Tracking Daten liegen im lokalen Speicher des Browsers auf deinem Gerät. Kein Server, kein Account.
2. Die App funktioniert nach dem ersten Laden auch offline (nur Scanner und Analyse brauchen Internet).
3. Wenn du später Updates machst, einfach die neue index.html ins Repository hochladen. Beim nächsten Öffnen lädt die App die neue Version.
