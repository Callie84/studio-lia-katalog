# Studio Lia – Download-Katalog

Zusatz-Inhalte für die App Studio Lia (Knopf „Mehr laden“ auf der Startseite).

## Adresse für die App

`https://raw.githubusercontent.com/Callie84/studio-lia-katalog/main/`

Den Prüf-Schlüssel (eine lange Zeile) steht nach dem ersten Unterschreiben in `oeffentlicher-schluessel.txt`.

## Inhalt

- `sticker/`: 44 selbst gezeichnete Sticker (Schrift-Sticker, Sprechblasen, Pfeile, Herzen, Sterne, Rahmen …),
  erzeugt mit `tools/katalog/inhalte/sticker_zeichnen.py` aus dem App-Repo. Frei nutzbar.
  Die Schrift-Sticker nutzen freie Schriften (SIL Open Font License 1.1) aus der App.
- `schrift/`: 16 freie Schriften aus github.com/google/fonts (SIL Open Font License 1.1 bzw. Apache 2.0,
  Lizenztexte in `schrift/lizenzen/`). In der App unter Text → Schriften → „Geladen“ nutzbar.
- `musik/`: 15 ganze Instrumentalstücke von HoliznaCC0 (freemusicarchive.org), CC0 1.0 (gemeinfrei), AAC 128 kbit/s,
  Lautheit etwa −16 LUFS. Lizenz, „AI generated? No“ und „Instrumental: Yes“ am 2026-12-21 auf jeder Titelseite geprüft;
  die Titelseite steht je Stück als `quelle` in `eintraege.json`.
- `eintraege.json`: Liste aller Einträge (Quelle für die Liste).
- `katalog.json` + `katalog.json.sig`: die unterschriebene Liste, die die App liest.

## So kommt Neues dazu

1. Dateien in den passenden Ordner legen und in `eintraege.json` eintragen.
2. Auf dem eigenen Rechner unterschreiben:
   `python tools\katalog\katalog_bauen.py bauen <dieser Ordner> <privater-Schluessel.pem>`
3. Nur `katalog.json`, `katalog.json.sig` und die neuen Dateien hochladen.

Der private Schlüssel liegt nur auf Kalles Rechner. Er gehört nie in dieses Repo.
Zeilenenden werden nie umgewandelt (`.gitattributes`), sonst passt die Unterschrift nicht mehr.
