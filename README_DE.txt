# PaketManager 1.0 für iPad

## Enthalten
- `index.html`: App
- `manifest.webmanifest`: Installationsbeschreibung
- `sw.js`: Offline-Cache
- `icon-192.png` und `icon-512.png`: App-Symbole

## Wichtige technische Voraussetzung
Eine installierbare Offline-Web-App (PWA) benötigt eine HTTPS-Adresse für die erste Einrichtung. Eine lokale HTML-Datei aus der Dateien-App reicht auf iPadOS nicht aus, um den Service Worker zu installieren. Nach dem ersten Laden über HTTPS kann die App die Oberfläche offline aus dem Cache laden. Die Paketdaten bleiben im Browser-Speicher dieses iPads.

## Kostenloser Weg: GitHub Pages
1. Auf github.com ein kostenloses Konto erstellen oder anmelden.
2. Ein neues öffentliches Repository namens `paketmanager` anlegen.
3. Die vier Dateien aus diesem Ordner (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`) in das Repository hochladen.
4. In den Repository-Einstellungen unter **Pages** die Veröffentlichung aus dem Branch `main` und Ordner `/ (root)` aktivieren.
5. Die von GitHub angezeigte HTTPS-Adresse auf dem iPad in Safari öffnen.
6. Einmal vollständig laden lassen, während Internet vorhanden ist.
7. In Safari auf **Teilen** → **Zum Home-Bildschirm** → **Hinzufügen** tippen.
8. Die App einmal vom Home-Bildschirm öffnen. Danach Flugmodus testen.

## PIN und Daten
Erst-PIN: `1234`. Nach dem ersten Start über „PIN ändern“ anpassen.
Daten werden nur lokal auf diesem Gerät gespeichert. Es gibt keine automatische Synchronisierung mit anderen Geräten. Regelmäßig über „Backup exportieren“ sichern. Import ersetzt den aktuellen Datenbestand; vorher immer exportieren.

## Grenzen
Die PIN ist eine einfache Zugangssperre, keine starke Authentifizierung. Wer Zugriff auf das entsperrte iPad hat, kann unter Umständen Browserdaten erreichen. Gerät mit Code schützen und Kundendaten nur so lange speichern, wie betrieblich und rechtlich erforderlich.
