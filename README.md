# Gebetszeiten – PWA

Offline-fähige Web-App (Progressive Web App) für islamische Gebetszeiten.
Entstanden aus dem Design `design/gebetzeiten/` auf dem Design-Canvas.

**Live:** https://mnt-moe.github.io/gebetzeiten/

## Funktionen

- **Heute**: nächstes Gebet mit Live-Countdown, Tagesfortschritt, alle sechs Zeiten
  (Fadschr, Schams, Duhr, Asr, Maghrib, Ischa) mit Status
- **Wochenplan**: berechnete Zeiten für die laufende Woche (Mo–So), heute hervorgehoben
- **Qibla**: Großkreis-Bearing + Entfernung zur Kaaba; optionaler Live-Kompass
  (DeviceOrientation, mit iOS-Berechtigungsabfrage)
- **Einstellungen**: Berechnungsmethode (MWL / ISNA / Egyptian / Umm al-Qura),
  Asr-Schatten (Standard/Hanafi), Benachrichtigungen, Standort ermitteln
- **Offline**: alle Zeiten werden lokal astronomisch berechnet; die App-Shell
  wird per Service Worker gecacht
- Größere Schrifttypografie (angelehnt an den Wunsch nach gut lesbarer UI)

## Lokal starten

Service Worker und Geolocation brauchen `http://localhost` bzw. HTTPS:

```bash
cd pwa
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Auf dem iPhone installieren

1. Seite in **Safari** öffnen (HTTPS-URL oder localhost)
2. Teilen-Button → **„Zum Home-Bildschirm“**
3. App startet ohne Browser-Leiste; beim ersten Start Standort +
   optional Benachrichtigungen erlauben

## Deployen

Deployt über **GitHub Pages** aus diesem Repo (`main`, Root):
https://mnt-moe.github.io/gebetzeiten/

Aktualisieren: Datei ändern, committen, pushen — und in `sw.js` die
`CACHE`-Version hochzählen (z. B. `gebetzeiten-v2`), damit Clients den
neuen Stand holen.

HTTPS ist Pflicht für Geolocation, Service Worker und Benachrichtigungen
(GitHub Pages liefert es von Haus aus).

## Bekannte Grenzen (iOS-PWA)

- **Keine Hintergrund-Alarme**: iOS erlaubt Web-Apps keine lokalen
  Hintergrund-Wecker. Die Erinnerung erscheint nur, solange die App offen
  ist (bzw. beim nächsten Öffnen). Wer zuverlässige Adhan-Alarme will,
  braucht eine native App (App Store / TestFlight).
- Benachrichtigungen brauchen Erlaubnis; auf iOS erst ab Version 16.4
  und nur bei installierter PWA.

## Genauigkeit

Standard-Astronomie-Algorithmus (ähnlich PrayTimes.org), Sonnendeklination
und Zeitgleichung mit niedriger Präsenz gerechnet: typisch ±1–2 Minuten.
Methode und Asr-Schatten sind in den Einstellungen umschaltbar.