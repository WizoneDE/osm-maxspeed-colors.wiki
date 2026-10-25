# Standardwerte des Landes

*English: [Country defaults](Country-Defaults)*

Fehlt an einer Straße `maxspeed`, bleibt die Linie „fehlt“ (rote Striche). Zusätzlich zeigt
ein **graues Schild**, was das Gesetz des Landes für diese Straßenart vorsieht, in
Deutschland z. B. 50 innerorts und 100 außerorts. Die Maus darüber nennt Land und
Straßenart. Ein getaggtes `maxspeed` geht immer vor.

Das graue Schild ist ein Hinweis, kein Wert: Es färbt die Linie nicht und ist kein Grund,
`maxspeed` nicht zu taggen. Es lässt sich in den [Einstellungen](Einstellungen) abschalten.

## Quelle

Die Werte stammen von der OSM-Wiki-Seite
[Default speed limits](https://wiki.openstreetmap.org/wiki/Default_speed_limits) und ihren
Autoren und stehen unter
[CC BY-SA 2.0](https://wiki.openstreetmap.org/wiki/Wiki_content_license). Umgewandelt
werden sie mit dem Parser von
[osm-legal-default-speeds](https://github.com/westnordost/osm-legal-default-speeds). Die
Straßenarten und die Reihenfolge, in der sie geprüft werden, folgen der
Referenzimplementierung dieses Projekts.

Die Zeile „living street“ der Tabelle bestimmt auch, was `highway=living_street` ohne
`maxspeed` bedeutet (siehe [Schilder](Schilder#verkehrsberuhigte-bereiche-je-land)).

Version 0.4.0 enthält die Wiki-Revision 3108406. Die Wiki-Seite wird monatlich geprüft,
siehe [Entwicklung](Entwicklung).

## Innerorts oder außerorts: wird nie geschätzt

Viele Länder haben innerorts und außerorts verschiedene Limits. Die Erweiterung **schätzt
nicht**, was gilt: Beleuchtung, Gehwege oder `highway=residential` gibt es auch außerhalb
von Ortschaften. Es muss getaggt sein:

| Tag | Beispiel |
|---|---|
| [`zone:traffic`](https://wiki.openstreetmap.org/wiki/Key:zone:traffic) | `zone:traffic=DE:urban`, `zone:traffic=DE:rural` |
| `zone:traffic:left` / `:right` | zählt, wenn beide Seiten gleich sind |
| `rural` | `rural=yes` / `rural=no` |
| ein Code in `maxspeed:type` oder `source:maxspeed` | `source:maxspeed=DE:rural` |

Ohne das gibt es in Ländern mit dieser Unterscheidung **kein graues Schild**. Autobahnen
bekommen eins, weil ihr Limit nicht davon abhängt.

Das ist Absicht: Ein graues Schild mit falschem Limit ist schlechter als keins. Das fehlende
graue Schild ist ein Hinweis, dass sich `zone:traffic` lohnt.

## Welches Land

Das Land ergibt sich aus den Grenzen, die iD selbst verwendet. Liegt die ganze sichtbare
Karte in einem Land, gilt es für alle Wege; sonst wird jeder Weg einzeln bestimmt.

Bundesstaaten und Provinzen (USA, Kanada, Australien, Belgien …) kennt iD nicht. Der Code in
`zone:traffic` nennt sie, z. B. `zone:traffic=BE-VLG:rural` für Flandern.

## Fahrzeuge

Die Tabelle hat eigene Werte für LKW, Busse, Reisebusse und Anhänger, wo das Gesetz welche
vorsieht. Wie sie mit einem getaggten `maxspeed` zusammenspielen, steht unter
[Fahrzeuge](Fahrzeuge#ein-allgemeines-limit-über-dem-eigenen-standardwert).
