# Bergwanderer

Planer für Bergwanderungen: Man beantwortet Fragen zu Datum, Dauer, Teilnehmern, Gebiet und Wetter.
Danach erstellt die App eine Mindmap der Tour, eine abhakbare Packliste mit Rucksackgewicht,
einen Zeitplan und Hinweise zur Sicherheit.

## Aufbau

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App (HTML, CSS, JavaScript in einer Datei) |
| `manifest.webmanifest` | Name, Farben und Symbol für „Zum Startbildschirm hinzufügen“ |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App-Symbole |
| `vercel.json` | Einstellungen für Vercel |

Es gibt keinen Build-Schritt: Vercel liefert die Dateien direkt aus.
Die Eingaben werden nur im Browser gespeichert (localStorage), nicht auf einem Server.

## Veröffentlichen

1. Auf vercel.com mit GitHub anmelden.
2. „Add New…“ → „Project“ → dieses Repository importieren → „Deploy“.
3. Jeder Push auf `main` wird automatisch neu veröffentlicht.

## Lokal ansehen

`index.html` einfach im Browser öffnen.
