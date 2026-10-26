# Entwicklung

*English: [Development](Development)*

## Funktionsweise

iD hängt die Tags jedes Wegs an dessen SVG-Linie auf der Karte. Die Erweiterung liest sie
dort, färbt die Linien und zeichnet Schilder und Legende darüber. Keine Anfragen, keine
Änderung an iDs Daten.

| Datei | Aufgabe |
|---|---|
| `content.js` | Läuft in der iD-Seite: liest die Tags, färbt Straßen, zeichnet Schilder und Legende. |
| `generated/` | Von den Skripten in `dev/` erzeugte Daten, geladen direkt vor `content.js`: Verkehrszeichen (`signs.js`) und Standardwerte (`default-speeds.js`). Nicht von Hand ändern. |
| `bridge.js` | Reicht Einstellungen und gemeinsame Tabellen aus dem Chrome-Speicher an `content.js` weiter. |
| `popup.html`, `popup.js` | Das Einstellungs-Popup. |
| `settings.js` | Gemeinsame Standardwerte, Tabellen und die Prüfung der Einstellungen, genutzt von Popup und Bridge. |
| `_locales/` | Name und Beschreibung auf Englisch und Deutsch. |
| `dev/test.js` | Tests für das Lesen der Tags und die Linienstile. |
| `dev/signs/`, `dev/build-signs.js` | Verkehrszeichen und das Skript, das sie in `generated/signs.js` schreibt. |
| `dev/build-defaults.js` | Schreibt die Standardwerte in `generated/default-speeds.js` und prüft das Wiki auf Änderungen. |

`content.js` läuft in der Seitenwelt, in der Chrome keine Variablen mit anderen Skripten
teilt; es bekommt die Tabellen aus `settings.js` deshalb über `bridge.js`.

## Tests

```
node dev/test.js
```

## Verkehrszeichen

Die SVG-Dateien in `dev/signs/` stammen von Wikimedia Commons und sind mit svgo optimiert.
Nach einer Änderung:

```
node dev/build-signs.js
```

## Standardwerte aktualisieren (monatlich)

Die Wiki-Seite *Default speed limits* wird oft geändert. Einmal im Monat prüfen:

```
node dev/build-defaults.js --check
```

Das vergleicht die in `generated/default-speeds.js` gespeicherte Wiki-Revision mit der aktuellen. Ist das
Wiki neuer, das JSON mit dem Parser von
[osm-legal-default-speeds](https://github.com/westnordost/osm-legal-default-speeds)
erzeugen (`parser/main.py`, Python mit `requests`, `beautifulsoup4`, `pycountry` und
`lark`; das Paket `lark-parser` aus dessen `requirements.txt` läuft unter aktuellem Python
nicht mehr) und in `generated/default-speeds.js` schreiben:

```
python parser/main.py legal_default_speeds.json
node dev/build-defaults.js legal_default_speeds.json
node dev/test.js
```

Das fertige JSON in jenem Repository wird nur ab und zu neu erzeugt und kann älter sein als
das Wiki.

## Lizenz

Code: [MIT](https://github.com/WizoneDE/osm-maxspeed-colors/blob/main/LICENSE).
Verkehrszeichen: gemeinfrei (§ 5 UrhG), nicht von der MIT-Lizenz erfasst. Standardwerte:
Autoren des OSM-Wikis, [CC BY-SA 2.0](https://wiki.openstreetmap.org/wiki/Wiki_content_license).
