# Richtungen und Spuren

*English: [Directions and lanes](Directions-and-Lanes)*

## Einbahnstraßen

Eine Einbahnstraße (`oneway=yes` oder `oneway=-1`) zeigt nur ihre Fahrtrichtung, in voller
Breite.

## Verschiedene Limits je Richtung

Unterscheiden sich `maxspeed:forward` und `maxspeed:backward`, wird die Straße als zwei
Hälften gezeichnet:

- in Zeichenrichtung des Wegs gesehen ist die **rechte Hälfte `forward`**, die **linke
  Hälfte `backward`** (wie bei Rechtsverkehr),
- jede Hälfte hat ihre eigene Farbe und ihr eigenes Schild.

```
         backward  ← 50
  ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━▶   Zeichenrichtung des Wegs
         forward   → 70
```

**Zweibahnige Straßen** (zwei Einbahn-Wege nebeneinander): Jedes Schild rückt auf die
Außenseite seines Wegs, damit sich die Schilder beider Fahrbahnen nicht überdecken.

## Spuren

Mit `maxspeed:lanes` (auf Zweirichtungsstraßen `maxspeed:lanes:forward` /
`maxspeed:lanes:backward`) wird die Breite der Richtung in einen Streifen je Spur geteilt,
jeder in seiner Farbe. Das Schild zeigt z. B. `100|80|60`.

OSM zählt Spuren **in Fahrtrichtung von links nach rechts**. Daher gilt:

| Straße | Spur 1 liegt … |
|---|---|
| Zweirichtungsstraße | an der Mittellinie |
| `oneway=yes` | am linken Rand |
| `oneway=-1` | am rechten Rand |
