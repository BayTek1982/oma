# Stand: Oma-Brücke
Zuletzt bearbeitet: 03.12.2026

## Fertig
- App gebaut: eine HTML-Datei (`index.html`). Startseite mit Uhr, Datum, Gruß und 4 Kacheln: Familie, Fotos, Tabletten, Notfall.
- Familie: Fotokarten mit „Anrufen“ (tel:) und „Video“ (wa.me, öffnet den WhatsApp-Chat).
- Fotos: ein Bild pro Bildschirm, große Pfeile, Wischen, Diashow (alle 6 s).
- Tabletten: Liste für heute mit „Genommen“ und „Rückgängig“. Zur Uhrzeit erscheint ein großes Erinnerungsfenster mit Ton (abschaltbar) und „In 10 Minuten erinnern“.
- Notfall: 112, ein Angehöriger, „Meine Angaben für den Notarzt“ (die Tabletten stehen automatisch dabei).
- Einrichten mit 4-stelliger PIN (als SHA-256 gespeichert): Kontakte, Fotos, Tabletten, Notfall-Angaben, Name/Schriftgröße/Farben/Ton, PIN ändern, sichern und laden (JSON), alles löschen. Nach 5 falschen PINs gibt es die Möglichkeit „PIN vergessen, alles löschen“.
- Beispiel-Daten mit gezeichneten Bildern, wählbar beim ersten Start.
- Getestet mit Playwright in Handygröße 390 px, Hell, Dunkel und „Sehr groß“: keine Fehler, nichts ragt über den Rand, Daten bleiben nach dem Neuladen erhalten.
- Als Artefakt veröffentlicht: https://claude.ai/artifact/V9Ds6eKcfddWtWVFgcLpRv
- Webseiten-Fassung vorbereitet in `site/` (index.html mit vollem Grundgerüst, manifest.json, Symbole, sw.js, CNAME) und lokal getestet.

## Entschieden (mit Grund)
- Hell ist Standard. Der Hell/Dunkel-Umschalter steht nur unter „Einrichten“, nicht auf der Startseite. Grund: Barrierefreiheit geht vor, auf der Startseite sollen so wenige Elemente wie möglich sein.
- Schrift: Atkinson Hyperlegible (für Menschen mit Sehschwäche entwickelt). Mono-Schrift (JetBrains Mono) nur für Uhr und Uhrzeiten.
- Keine Lektionen und kein Quiz: Es ist eine Werkzeug-App, keine Lern-App.
- Daten liegen nur lokal in IndexedDB. Fotos werden verkleinert gespeichert (1.400 px, Kontaktfotos 480 px).
- „Video“ öffnet über wa.me nur den WhatsApp-Chat. Einen direkten Videoanruf erlaubt WhatsApp per Link nicht. Deshalb steht in der App ein Hinweis.
- Die Erinnerung klappt nur, solange die App geöffnet ist (eine Web-App kann sich nicht selbst wecken).
- Keine Shorts und Reels (so von Tekin gewünscht).

## Offen / als Nächstes
1. Tekin schaltet GitHub Pages ein (Branch main, Ordner / , Domain oma.kompassapps.de, HTTPS erzwingen). Claude kann das von der Cloud-Sitzung aus nicht: Die Pages-Schnittstelle ist dort gesperrt.
2. Danach die App am echten Handy prüfen: Anruf, WhatsApp, Installieren, Erinnerung.

## Warten auf Tekin
- GitHub Pages einschalten: https://github.com/BayTek1982/oma/settings/pages
- Repo und DNS-Eintrag sind laut Tekin erledigt (03.12.2026). Alle Dateien sind hochgeladen (Branch main).

## Verbrauch bisher
- 03.12.2026 · Konzept, Bau, Test, Artefakt, Webseiten-Dateien · Opus, hoch · geschätzt ca. 10–15 % des 5-Stunden-Fensters (nicht gemessen)

## Wo liegt was
- Im Repo liegt die fertige Webseiten-Fassung. Die Artefakt-Fassung (ohne HTML-Grundgerüst) und `bauen.py` lagen in der Cloud-Sitzung unter `oma/`.
- Webseite: `oma/site/` → https://oma.kompassapps.de (Dateien hochgeladen, wartet auf GitHub Pages)
- Artefakt: https://claude.ai/artifact/V9Ds6eKcfddWtWVFgcLpRv
- Hinweis: Im Artefakt funktionieren „Daten sichern“ (Download) und Anrufe eventuell nicht. Auf der Webseite schon.
