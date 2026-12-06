# ⏲️ Müde-Koch

**Tür 7** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Montag, 7. Dezember 2026 · Lifehelp

> Mehrere Koch-Timer, jeder mit eigener Farbe, eigenem Ton und Sprachansage.

[Müde-Koch öffnen](https://24times26.github.io/07-muede-koch/). Die App folgt der Browsersprache (EN, DE, FR oder ES) und fällt auf Englisch zurück. Die Sprachauswahl oben überschreibt das für dieses Gerät.

## Update vom 6. Dezember

- **Common Design** wie [Clean Now](https://github.com/24times26/19-putz-pegel) und [Leave Now](https://github.com/24times26/04-leave-now): Papierfarbe, Signalpalette, Zuricc-Schriften. Die grosse Fläche zeigt den Timer, der als Nächstes fertig wird. Ihre Farbe wird lauter, je näher das Ende kommt (Kobalt → Messing → Zinnober → Karmin).
- **Sprüche** pro Zustand und pro Vorlage, z. B. «Der Rauchmelder ist kein Timer.» oder «Bissfest war vor einer Weile.»
- **Vorlagen mit Zeit**: Pasta 9, Reis 18, weiches Ei 6, hartes Ei 10, Kartoffeln 20, Tiefkühlpizza 12, Aufbackbrötli 10, Ofengemüse 30, Polenta 40, Fleisch ruhen 5, Tee 4, Powernap 20 Minuten. Die Auswahl füllt Name und Minuten vor und wählt eine freie Farbe und einen anderen Ton als die laufenden Timer. Alles bleibt änderbar.
- **Jetzt starten** direkt beim Erfassen. «Nur speichern» legt den Timer bereit.
- **Kochmodus**: hält den Bildschirm dauerhaft an (Wake Lock), auch wenn gerade kein Timer läuft. Ohne Kochmodus bleibt er an, solange ein Timer läuft oder klingelt. Kann der Browser den Bildschirm nicht wach halten, sagt die App das.
- **Nachklingeln**: Ein fertiger Timer zählt die Überzeit hoch («+01:23») und klingelt alle 30 Sekunden erneut (max. 10×), bis du «Gehört» tippst. «+1 Min.» verlängert.
- Countdown im Tab-Titel, «fertig um 19:42» auf jeder Kachel, Timer bearbeiten.

Die Schriften stehen unter der [SIL Open Font License](fonts/OFL.txt). Bestehende Timer aus der ersten Version werden übernommen.

## MVP / PoC

- [x] Timer anlegen: Name, Minuten, Farbe (6), Ton (4)
- [x] Kacheln im Vollbild-Raster, Start/Pause/Reset
- [x] Ablauf: Ton + Sprachansage («Nudeln fertig»)
- [x] Wake Lock, Presets lokal gespeichert

**Fertig, wenn** Drei Timer laufen parallel, jeder klingt anders.

## Optionale Ziel-Funktionen

- [ ] Timer-Sets als Rezept-Vorlagen
- [ ] Stufen-Timer (erst anbraten, dann köcheln)
- [x] Countdown im Tab-Titel
- [ ] Sprachbefehl «Nudeln 9 Minuten»

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: web
- Ähnlichster bekannter Titel: 60% iOS-Uhr (mehrere Timer seit iOS 17)

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Update 6.12.: Common Design, Sprüche, Vorlagen, Startbutton beim Erfassen, Kochmodus (Claude Opus 5.5)
- Bester Prompt: PROMPT.md unverändert
- Link: https://24times26.github.io/07-muede-koch/
