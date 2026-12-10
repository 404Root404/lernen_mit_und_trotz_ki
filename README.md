# Lernen mit und trotz KI

Kartenset mit Masterprompts für den bewussten KI-Einsatz im Studium.
Studentisches Projekt, Modul „Lernen trotz und mit KI“, HdM Stuttgart, WS 2026/27.

Seite: https://404root404.github.io/lernen_mit_und_trotz_ki/

Direktlinks pro Karte (für QR-Codes): `…/lernen_mit_und_trotz_ki/#lea`, `#nele`, `#mia`, `#schweinehund`, `#kim`, `#iris`, `#rio`

## Aufbau

- `index.html`: Seite (Layout, Kartentexte, Kopierfunktion)
- `prompts/<karte>.md`: der Prompt jeder Karte. Einzige Quelle, die Seite lädt ihn beim Aufruf.

Jede Prompt-Datei beginnt mit einem Kopf, der auf der Seite als Version angezeigt und beim Kopieren weggelassen wird:

```
---
version: 2
stand: 2026-12-12
notiz: Metaphern reduziert nach Interviewrunde 1
---
```

## Prompt ändern

1. Nur `prompts/<karte>.md` bearbeiten.
2. `version` um 1 erhöhen, `stand` und `notiz` anpassen.
3. Commit-Message mit Karte und Grund, z. B. `Rio v2: Metaphern reduziert (Interviews 07.–10.12., Feedback „zu bildlich“)`.
4. Version, mit der getestet wurde, in der Ergebnismatrix eintragen.

Verlauf einer Karte: `git log -p prompts/rio.md` oder auf GitHub über „Änderungsverlauf“ unter jedem Prompt.

## Lokal ansehen

Die Prompts werden per `fetch()` geladen, das funktioniert nicht per Doppelklick auf `index.html`. Stattdessen im Repo-Ordner:

```
python -m http.server
```

und http://localhost:8000 öffnen.
