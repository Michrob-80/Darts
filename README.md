# Steeldart – Dart-Scoreboard (iPhone, Android, Tablet)

Installierbare Web-App (PWA). Funktioniert offline, Daten bleiben lokal auf dem Gerät.

## Auf GitHub veröffentlichen
1. Auf github.com ein neues Repository anlegen (z. B. `steeldart`), Sichtbarkeit: Public.
2. „uploading an existing file" wählen und ALLE Dateien aus diesem Ordner hochladen
   (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`).
3. Repository › Settings › Pages › Source: „Deploy from a branch", Branch `main`, Ordner `/ (root)` › Save.
4. Nach 1–2 Minuten ist die App erreichbar unter `https://DEIN-NAME.github.io/steeldart/`.

## Auf dem Handy oder Tablet installieren
- iPhone/iPad (Safari): Teilen › Zum Home-Bildschirm.
- Android (Chrome): Menü › App installieren (oder „Zum Startbildschirm").

## Updates
Dateien im Repository ersetzen, App einmal schließen und neu öffnen.
Falls noch die alte Version erscheint: in `sw.js` `steeldart-v10` auf `steeldart-v11` ändern.
