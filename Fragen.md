# Häufige Fragen

*English: [FAQ](FAQ)*

### Die Karte sieht aus wie immer, nichts ist gefärbt.

- Ist es der Editor iD auf `openstreetmap.org` (*Bearbeiten*)? Andere Editoren und andere
  Seiten werden nicht unterstützt.
- Den iD-Tab nach dem Installieren oder Aktualisieren neu laden.
- So weit hineinzoomen, bis iD die Straßen als Linien zeichnet.
- Prüfen, ob *Färbung* in den [Einstellungen](Einstellungen) an ist.

### Warum hat diese Straße rote Striche?

Für das gewählte Fahrzeug ist kein Limit getaggt. Liegen die Striche auf Grau statt Weiß,
ist die Zufahrt beschränkt oder es ist ein `highway=service`: Dort kann ein fehlendes Limit
stimmen. Siehe [Farben und Linien](Farben-und-Linien#linienmuster).

### Warum ist das Schild grau?

Der Wert ist nicht explizit getaggt: ein impliziter Code (`DE:urban`), nur
`source:maxspeed` / `zone:maxspeed`, eine Fahrradstraße ohne `maxspeed` oder ein
[Standardwert des Landes](Standardwerte). Die Maus über dem Schild zeigt die Herkunft.

### Warum gibt es an dieser Straße kein graues Standardwert-Schild?

Meist unterscheidet das Land innerorts und außerorts, und keins von beiden ist getaggt.
[`zone:traffic`](https://wiki.openstreetmap.org/wiki/Key:zone:traffic) ergänzen, z. B.
`DE:urban` oder `DE:rural`. Die Erweiterung schätzt das nicht.

### Die Straße hat `maxspeed=100`, aber die LKW-Ansicht zeigt eine graue 80.

`maxspeed=100` liegt über dem gesetzlichen Limit für LKW auf dieser Straße und gilt deshalb
für LKW nicht. Hat der LKW dort ein eigenes Limit, `maxspeed:hgv` taggen. Siehe
[Fahrzeuge](Fahrzeuge#ein-allgemeines-limit-über-dem-eigenen-standardwert).

### Warum zeigt `maxspeed=none` eine 130?

130 ist in Deutschland die Richtgeschwindigkeit, gezeigt als blaues Quadrat mit gelben
Punkten auf der Linie. Auf Autobahnen ist sie farbig (sie gilt dort von sich aus), sonst
grau, solange kein `maxspeed:advisory` getaggt ist.

### Die Linie ist farbig, das Schild grau. Was stimmt?

Beides: Die Linie zeigt den Wert, das graue Schild sagt, dass er nur implizit ist (z. B.
`maxspeed=DE:urban` → 50). Ein explizites `maxspeed` macht das Schild farbig.

### Ein verkehrsberuhigter Bereich ohne `maxspeed` hat keine roten Striche.

`highway=living_street` bedeutet von sich aus das Tempo des Landes dafür
(Schrittgeschwindigkeit in Deutschland, 20 in der Schweiz …) und gilt deshalb als getaggt.

### Eine Zone in der Schweiz oder Polen zeigt ein deutsches Zeichen oder eine Zahl.

Das eigene Zonenzeichen des Landes erscheint nur, wo es ein gemeinfreies für dieses Tempo
gibt (siehe [Schilder](Schilder#zonen-in-anderen-ländern)). Sonst zeigen 30 und 20 das
deutsche Zonenzeichen, andere Tempi die Zahl. Der Wert ist in jedem Fall derselbe.

### Ändert die Erweiterung meine Bearbeitung oder schickt sie Daten?

Nein. Sie liest nur die Tags, die iD auf der Karte gezeichnet hat. Es wird nichts geladen
oder verschickt.

### Läuft sie in anderen Browsern?

Sie ist für Google Chrome gebaut und getestet.

### Die Standardwerte sehen falsch aus.

Sie stammen von der OSM-Wiki-Seite
[Default speed limits](https://wiki.openstreetmap.org/wiki/Default_speed_limits). Ist das
Wiki falsch, bitte dort korrigieren; sonst ein Issue im Repository anlegen.
