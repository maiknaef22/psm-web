# PSM-Verzeichnis – Webversion

Pflanzenschutzmittelverzeichnis des BLV mit Stichtag-Abfrage, als Webseite (PWA).

- Die Daten kommen von der Apps-Script-Web-App (`?api=stands`, `?api=datei`) und werden im Browser (IndexedDB) gespeichert.
- Die Seite selbst hält ein Service Worker offline verfügbar. Nach dem ersten Besuch funktioniert sie auch ohne Internet.
- Favoriten werden lokal im Browser gespeichert.
- Installierbar über «Zum Startbildschirm hinzufügen» bzw. «App installieren».

## Veröffentlichen
1. Secret `PSM_WEBAPP_URL` mit dem `/exec`-Link der Web-App anlegen (Settings → Secrets and variables → Actions).
2. Settings → Pages → Source: **GitHub Actions**.
3. Jeder Push auf `main` veröffentlicht die Seite neu.

Im Zweifelsfall gelten ausschliesslich die Originaldokumente der Zulassung.
