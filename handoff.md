# Übergabe: Bergwanderer

## 1. Hauptziel

Ein Planer für Bergwanderungen als Web-App, die auf iPhone/iPad vom Home-Bildschirm wie eine App läuft: auch offline, mit durchsichtiger Statusleiste. Die Fragen und Ergebnisse (Mindmap, Checkliste, Zeitplan) werden nach den Wünschen der Nutzerin bzw. des Nutzers angepasst.
**Erledigt ist eine Änderung, wenn:**
- sie im Artefakt veröffentlicht ist,
- sie auf `main` von `zhenja-ua/Wanderer` gepusht ist (Vercel veröffentlicht automatisch),
- sie im lokalen Browser-Test im iPhone-Format ohne Fehler läuft.

## 2. Aktueller Stand

- Alle gewünschten Änderungen sind umgesetzt. Artefakt und GitHub sind gleich.
  - Artefakt-Version: `1797028368-4e49`
  - Letzter Commit auf `main`: `56b78cc`
- Es ist keine Aufgabe offen.
- Die Statusleiste auf dem iPad bestätigte der Nutzer als „Problem gelöst“.
- Abgelehnt hat der Nutzer:
  - weitere Hinweistexte zu kürzen (Pausen, Fitness, „Wer kommt mit?“, Klettersteig),
  - „Deine Antworten“ zu behalten. Diese Entscheidung hat er widerrufen, der Bereich ist entfernt.
- Nur in Chromium im iPhone-Format getestet, **nicht auf echtem Gerät**: die Datumsauswahl, das Doppeltippen ohne Zoom und der Offline-Modus.

## 3. Schlüsseldateien

| Pfad | Zuständig für |
|---|---|
| `index.html` | Die ganze App (HTML, CSS, JS). Kopf aus dem Repository, Rest aus dem Artefakt |
| `sw.js` | Service Worker für den Offline-Modus. `VERSION = 'v3'`, bei Änderungen an Symbolen oder Manifest erhöhen |
| `manifest.webmanifest` | App-Name, `display: standalone`, `theme_color`/`background_color` |
| `vercel.json` | `cleanUrls`; `sw.js` mit `Cache-Control: no-cache` |
| `README.md` | Aufbau, Hinweis zum Offline-Modus |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App-Symbole |
| Artefakt https://claude.ai/artifact/62pwJ5uYPpmc56FHHMwpnV | Quelle für den Inhalt von `index.html` ab `<link rel="preconnect" href="https://fonts.googleapis.com">` |
| Skill `github-update` | Abgleich Artefakt → `index.html`. Enthält das Skript `merge.py`, das an der Google-Fonts-Zeile zusammenführt |

Feste Einstellungen im Kopf von `index.html`:
- `viewport-fit=cover`
- `theme-color #24543F`
- `apple-mobile-web-app-status-bar-style black-translucent`

## 4. Bisherige Änderungen

**Repository-Dateien**
- `sw.js` neu, die Anmeldezeile am Skriptende steht auch im Artefakt. Zweck: Die App startet ohne Internet. Offline-Neuladen wurde mit Playwright getestet.
- `vercel.json` liefert `sw.js` mit `no-cache` aus. Zweck: Neue Versionen kommen an.
- Statusleiste:
  - `black-translucent` und `viewport-fit=cover`. Die Kopfzeile bekam oben den Abstand `env(safe-area-inset-top)`.
  - Theme-Farbe `#24543F` statt Gelb `#f2c230`.
  - Zweck: Die Leiste ist durchsichtig und nicht mehr gelb.

**Artefakt bzw. `index.html`**
- Knopf „Neu starten“ in der Mindmap entfernt. Zweck: Es gibt oben schon „Neuer Plan“.
- Menüleiste unten mit `rgba(18,53,38,.5)` und Unschärfe dahinter. Zweck: Wunsch „dunkelgrün, 50 % transparent“.
- Feld „Name der Tour“ auf Frage 1. Der Name steht ab Frage 2 oben (`.wtitle h1`) und auf den Ergebnisseiten (`#rname`).
- Frage 1 hat keinen Zurück-Knopf. Ab Frage 2 sind Bild und Untertitel ausgeblendet. Zweck: kein Scrollen zur Frage.
- „Infos & Sicherheit“: Datum, Strecke & Zeit, Zeit, Verpflegung und Wasser entfernt, weil sie schon in der Mindmap stehen. Übrig sind „Tempo“ (nur wenn zutreffend) und „Puffer“.
- Bereich „Deine Antworten“ entfernt, auf Wunsch.
- Legende im Zeitplan: Gehen `#5FA582`, Pause `#F28C28`. Zweck: passt zu den Balken.
- Leiste mit Sonnenauf- und -untergang (`sunTimes()`, NOAA-Näherung, 48,4° N / 9,9° O, Ortszeit Europe/Berlin). Sie ersetzt die alte Monatstabelle und ist klein gehalten, Text „Für Süddeutschland.“
- Startzeit als `fmtT` (08:00). Die Eingabe versteht `8:45`, `7.15` und `9,3` (= 09:30).
- `.pc`-Kästen hell statt `var(--deep)`. Zweck: keine dunklen Flächen in den Fragen.
- Die Datumsänderung baut die Frage nicht mehr neu auf. Zweck: Die iOS-Auswahl blieb sonst nicht offen.
- Plus und Minus als CSS-Striche (`::before`/`::after`). Zweck: genau mittig.
- Start- und Endzeit unter den Balken „Dein Plan“ und „Realistisch“ (`.tt`).
- `planW` und `realW` auf 5 Minuten gerundet. Zweck: Ablauf, Ankunft und Balkenende stimmen überein. Geprüft an 116 Zeilen ohne Abweichung.
- „Wähle eine Antwort.“ entfernt. Alle vier Mehrfachfragen haben nur noch „Mehrere Antworten möglich.“
- Bei der Tourlänge „Grob schätzen reicht.“, bei Mehrtagestouren zusätzlich „Jeder Tag einzeln.“ (`q.h` kann jetzt eine Funktion sein).
- „Anzahl Wandertage“ statt „Wandertage / Anzahl Tage“.
- `touch-action: manipulation` für `html`, `button`, `input`, `label` und `a`. Zweck: kein Zoom bei Doppeltippen.

## 5. Was NICHT funktioniert hat und warum

- **NICHT WIEDERHOLEN:** Pushen, ohne vorher `main` zu holen.
  - Fehler: Der Push wurde als non-fast-forward abgelehnt, weil auf `main` inzwischen vier neue Artefakt-Commits lagen.
  - Lösung: `git fetch origin main` und `git rebase origin/main`.
- **NICHT WIEDERHOLEN:** Den Push auf `main` ohne ausdrückliche Freigabe in der Sitzung erneut versuchen.
  - Fehler: Der Auto-Mode-Classifier lehnte zweimal ab („Destructive or Unwanted Actions“). Erst die Freigabe durch den Nutzer für genau den Befehl `git push -u origin main 2>&1 | tail -1` half.
- **NICHT WIEDERHOLEN:** Das HTML aus `Artifact read` direkt zusammenführen oder veröffentlichen.
  - Ursache: Die Datei enthält vorne eine Plattform-Hülle (`<!doctype html><html><head>…<body>`) und am Ende ein zusätzliches `</body></html>`.
  - Fehler: Die Zusammenführung ergab einen falschen Diff mit `+</body></html>`.
- **NICHT WIEDERHOLEN:** Die Hülle per `rindex('</html>')` abschneiden.
  - Fehler: Damit bleibt das Hüllen-`</body></html>` am Ende stehen.
  - Richtig: Ab `<!DOCTYPE html>` nehmen und das abschließende `</body></html>` entfernen.
- **NICHT WIEDERHOLEN:** Server-Start, Heredoc und Test in einem langen Bash-Befehl.
  - Fehler: Die eingebaute Sicherheitsprüfung lehnte den Befehl ab („can't be sure it read this command“), obwohl nichts gelöscht wurde.
  - Lösung: Testskript mit Write anlegen und den Server getrennt starten.
- **NICHT WIEDERHOLEN:** Bei Datums-`change` `renderQ()` aufrufen.
  - Ursache: iOS setzt beim ersten Öffnen sofort das heutige Datum. Das Neuaufbauen ersetzt das Feld, und die Auswahl schließt sich.
- **NICHT WIEDERHOLEN:** `+` und `−` als Textzeichen in den Kreisen.
  - Ursache: Je nach Schrift sitzen sie nicht mittig.
- **NICHT WIEDERHOLEN:** `var(--sky)` als Grün verwenden.
  - Ursache: `--sky` ist `#F28C28` (Orange). Deshalb war die Legende „Gehen“ orange.
- **NICHT WIEDERHOLEN:** Ungerundete Gehzeit in `sched()`.
  - Fehler: Ankunft 12:26, aber 11:30 + 55 Min. = 12:25.
- **NICHT WIEDERHOLEN:** `display: fullscreen` im Manifest, wenn die Leiste durchsichtig sein soll.
  - Ursache: Vollbild blendet die Statusleiste auf Android aus. Der Nutzer wollte sie sichtbar und durchsichtig. Zurück auf `standalone`.
- **NICHT WIEDERHOLEN:** Das Vercel-Projekt per `list_projects` mit `search: "wander"` suchen, oder per `gh api repos/zhenja-ua/Wanderer/deployments`.
  - Fehler: Die Suche lieferte keine Projekte, die API antwortete mit 404. Die Vercel-Adresse und der Auslieferungsstand sind daher nicht überprüft.

## 6. Nächster Schritt

Auf einem echten iPad prüfen lassen, was nur in Chromium getestet wurde:
- Die Datumsauswahl bleibt beim ersten Antippen offen.
- Doppeltippen auf Plus oder Minus vergrößert nicht.
- Die App startet offline.

Dazu die App vorher einmal mit Internet öffnen und neu starten. Vor jeder weiteren Änderung das Artefakt neu lesen (`Artifact read`) und die Hülle entfernen.
