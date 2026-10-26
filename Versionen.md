# Versionen

*English: [Release history](Release-History)*

Vollständige Texte und Downloads: [Releases](https://github.com/WizoneDE/osm-maxspeed-colors/releases).

## 0.5.0 (2026-10-26)

**Neu**

- Der Tooltip eines grauen Standardwert-Schilds nennt die Tags, an denen die Straßenart
  [erkannt wurde](Standardwerte), z. B. „erkannt an: zone:traffic=DE:rural“.

**Behoben**

- [Fahrstreifen je Richtung](Standardwerte#fahrstreifen-je-richtung): Eine Straße in beide
  Richtungen mit `lanes=4`, aber 3 + 1 Fahrstreifen oder mit Abbiege- bzw. Einfädelspuren,
  bekam die Richtgeschwindigkeit 130 einer Straße mit zwei Fahrstreifen je Richtung. Jetzt
  zählt die Richtung mit weniger durchgehenden Fahrstreifen (`lanes:forward/backward`,
  `turn:lanes`), der Standardwert ist dann 100.

**Sonstiges**

- Verkehrszeichen und Standardwerte stehen in eigenen Dateien (`generated/`); das
  Kartenskript ist in benannte Teile gegliedert. Auf der Karte ändert sich nichts.

## 0.4.1 (2026-10-26)

- Eigenes Icon in der Symbolleiste und in `chrome://extensions`: eine Straße mit Tempo-Schild.

## 0.4.0 (2026-10-25)

**Neu**

- [Zonen in allen Ländern](Schilder#zonen-in-anderen-ländern): `maxspeed:type=CH:zone30`,
  `source:maxspeed=PL:zone40`, `zone:maxspeed=NL:60` … zeigen ein Zonenzeichen.
- Zonenzeichen des Landes, wo ein gemeinfreies vorliegt (AT, BE, CH, FR, IT, NL, NO, PL,
  SI), sonst das deutsche Zeichen für 30 und 20.
- [Verkehrsberuhigte Bereiche je Land](Schilder#verkehrsberuhigte-bereiche-je-land): 20 in
  der Schweiz (2.59.5) und Frankreich (B52), 15 in den Niederlanden, Schrittgeschwindigkeit
  in Deutschland und Österreich.

**Behoben**

- Schilder und Streifen blieben nach dem Herauszoomen unter Stufe 16 stehen.
- `GB:zone20` und andere Codes von mph-Ländern wurden als km/h gelesen.
- Hochformatige Zeichen (Schweizer Zonensignal, niederländisches A1 …) waren zu schmal.

## 0.3.0 (2026-10-25)

**Neu**

- [LKW-Klassen](Fahrzeuge#lkw-klassen) C1, C, CE, N2, N3: Gewichtsbedingungen werden je
  nach Klasse zum Hauptwert, entfallen oder bleiben Zusatzschild.
- Reisebus als eigener Fahrzeugtyp (`maxspeed:coach`, dann `maxspeed:bus`). *Bus* liest
  jetzt nur `maxspeed:bus`.
- `maxspeed:motorcar` wird beim PKW gelesen und beim Anhänger zuletzt.
- Eine Bedingung, die das Fahrzeug nennt (`@ (hgv)`, `@ trailer`), ist dessen Wert.
- Allgemeine und fahrzeugeigene Bedingungen erscheinen zusammen.

**Geändert**

- Auch bei LKW, Bus und Anhänger ist nur Explizites farbig: Ein allgemeines `maxspeed`
  über dem eigenen Standardwert des Fahrzeugs gilt für dieses nicht.
- Gesetzliche Bedingungen unter einem getaggten Wert erscheinen als graue Zusatzschilder.

## 0.2.1 (2026-10-25)

**Behoben**

- Standardwerte zeigen beim PKW keine LKW-Bedingungen mehr (über 3,5 t, 7,5 t …).
- Zusatzschilder der Standardwerte, die nicht unter dem Hauptwert liegen, entfallen.

## 0.2.0 (2026-10-25)

**Neu**

- [Standardwerte des Landes](Standardwerte) als graue Schilder; innerorts/außerorts wird
  nie geschätzt.
- Farbig nur explizite Werte, implizite grau.
- Fahrradstraßen mit Zeichen 244.1 in allen Varianten.
- `highway=service` ohne `maxspeed`: rote Striche auf Grau.
- Schrittgeschwindigkeit in der Farbstufe „≤ 5“.
- Neuer Schalter *Standardwerte des Landes (grau)*.

**Behoben**

- iD konnte wegen der Verkehrszeichen-Grafiken beim Zeichnen von Flächen abbrechen.
- Graue Schilder blieben auf openstreetmap.org farbig (Content-Security-Policy).

## 0.1.0 (2026-10-24)

Erste Version: Farbstufen in km/h und mph, Tempo-Schilder, amtliche Verkehrszeichen und
Zusatzzeichen, Zusatzschilder für bedingte Limits und Wechselverkehrszeichen, Linienmuster,
Richtungen und Spuren, Fahrzeugtypen, Legende, Einstellungs-Popup auf Deutsch und Englisch.
