# Fahrzeuge

*English: [Vehicles](Vehicles)*

Farben und Schilder gelten immer für **einen Fahrzeugtyp**, gewählt in den
[Einstellungen](Einstellungen). Die Legende auf der Karte zeigt, welchen.

## Fahrzeugtypen und Tags

| Typ | Gesuchte Tags, in dieser Reihenfolge |
|---|---|
| 🚗 PKW | `maxspeed:motorcar`, dann `maxspeed` |
| 🚛 LKW | `maxspeed:hgv`, dann `maxspeed` |
| 🚌 Bus / Linienbus / Stadtbus | `maxspeed:bus`, dann `maxspeed` |
| 🚍 Reisebus | `maxspeed:coach`, dann `maxspeed:bus`, dann `maxspeed` |
| 🚐 Anhänger | `maxspeed:trailer`, dann `maxspeed:caravan`, dann `maxspeed:motorcar`, dann `maxspeed` |

Ein PKW mit Anhänger bleibt ein PKW, deshalb kommt `maxspeed:motorcar` beim Anhänger
zuletzt. Ein Reisebus ist auch ein Bus: Ohne eigenen Wert gilt `maxspeed:bus`. In
Deutschland liegt der Standardwert für Reisebusse auf Autobahnen bei 100 statt 80.

## Bedingungen, die das Fahrzeug nennen

Ein bedingtes Limit, das genau das gewählte Fahrzeug nennt, ist **dessen Wert** und kein
Zusatzschild:

- `maxspeed:conditional=60 @ (hgv)` → Hauptschild 60 in der LKW-Ansicht,
- `maxspeed:motorcar:conditional=80 @ trailer` → Hauptschild 80 in der Anhänger-Ansicht.

Es kommt nach `maxspeed:<fahrzeug>` und vor dem allgemeinen `maxspeed`. In allen anderen
Ansichten bleibt es Zusatzschild mit seiner Tafel. Andere Bedingungen (`@ (weight>7.5)`)
bleiben Zusatzschilder, außer bei den LKW-Klassen unten.

## LKW-Klassen

In OSM ist `hgv` jeder Lkw über 3,5 t. Ist *LKW* gewählt, bietet das Popup zusätzlich eine
Klasse nach zulässiger Gesamtmasse. Standard: keine Filterung.

| Klasse | Masse | Gruppe |
|---|---|---|
| C1 | über 3,5 bis 7,5 t | DE-Führerscheinklassen |
| C | über 7,5 bis 18 t | DE-Führerscheinklassen |
| CE | über 18 bis 44 t | DE-Führerscheinklassen |
| N2 | über 3,5 bis 12 t | EU-Fahrzeugklassen |
| N3 | über 12 t | EU-Fahrzeugklassen |

Eine Gewichtsbedingung (`weight`, `weightrating` oder `maxweightrating`, alle als
zulässige Gesamtmasse gelesen) wird an der Klasse gemessen:

| Die Bedingung erfüllt … | Ergebnis | Beispiel: `60 @ (weightrating>7.5)` |
|---|---|---|
| die ganze Klasse | wird zum Hauptwert | C, CE, N3: 60 |
| keiner der Klasse | entfällt | C1: keine 60 |
| ein Teil der Klasse | bleibt Zusatzschild | N2: Zusatzschild 60 mit Tafel 7,5 t |

Dasselbe gilt für die Standardwerte: Außerorts in Deutschland zeigt C1 80, C, CE und N3
zeigen 60, N2 zeigt 80 mit Zusatzschild 60 (Tafel 7,5 t). Andere Bedingungen wie `trailer`
oder `articulated` bleiben immer Zusatzschilder: Ob ein Anhänger dran ist, wird nicht
geschätzt.

## Ein allgemeines Limit über dem eigenen Standardwert

LKW, Busse und Anhänger haben oft ein niedrigeres gesetzliches Limit als PKW. Ein Wert für
alle Fahrzeuge (`maxspeed`, auch `none`), der **über dem eigenen Standardwert des
Fahrzeugs** liegt, gilt für dieses Fahrzeug nicht:

- Beispiel: Außerortsstraße in Deutschland mit `maxspeed=100`, LKW-Ansicht → der graue
  Standardwert 80 erscheint, die Linie gilt als fehlend, und der Tooltip sagt, dass
  `maxspeed=100` darüber liegt.
- Bis zum Standardwert bleibt der getaggte Wert farbig.
- Wo das Land keinen eigenen Wert für das Fahrzeug hat (Deutschland innerorts) oder
  innerorts/außerorts nicht getaggt ist, bleibt der getaggte Wert farbig.

Unter einem getaggten allgemeinen Wert gelten die gesetzlichen Bedingungen für das
Fahrzeug weiter und stehen als **graue Zusatzschilder** daneben: z. B. 70er-Schild plus
graues Zusatzschild 60 (Tafel 7,5 t) beim LKW.

## PKW-Ansicht und LKW-Bedingungen

Die Standardwerte enthalten Bedingungen für alle Fahrzeuge (Deutschland außerorts: 80 über
3,5 t, 60 über 7,5 t). In der PKW-Ansicht entfallen die, die kein PKW erfüllen kann: über
3,5 t, Sattelzug, ab 10 Sitzen, zwei Anhänger, über 12 m. Anhänger, Nässe und Uhrzeiten
bleiben. Am Weg getaggte Bedingungen (`maxspeed:conditional`) erscheinen immer: Sie stehen
für echte Zusatzzeichen.
