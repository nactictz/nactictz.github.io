# Gym Tracker PWA

## Lokal testen
Die App benoetigt einen lokalen Webserver (Service Worker funktionieren nicht zuverlaessig ueber `file://`). Im Ordner ausfuehren:

```bash
python -m http.server 8000
```

Dann `http://localhost:8000` im Browser oeffnen.

## Installieren
- Android/Chrome: Menue > "App installieren" oder "Zum Startbildschirm hinzufuegen".
- iPhone/iPad: in Safari oeffnen > Teilen > "Zum Home-Bildschirm".

Die App speichert Daten lokal im Browser. Ueber "Daten exportieren" kannst du ein JSON-Backup erstellen. Ueber "Daten importieren" laesst sich ein Backup oder `beispieldaten-statistik.json` einlesen. Der Import ersetzt die aktuell gespeicherten Daten und fragt vorher nach Bestaetigung.