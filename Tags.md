# Tag-Übersicht

*English: [Tag reference](Tag-Reference)*

Alle Tags, die die Erweiterung liest, und was sie damit macht. Sie schreibt keine Tags.

## Tempolimits

| Tag | Wofür |
|---|---|
| `maxspeed` | Das Limit für alle Fahrzeuge: eine Zahl (km/h, oder mit ` mph` / ` knots`), `none`, `walk`, ein impliziter Code wie `DE:urban` / `CH:zone30` (Codes von mph-Ländern wie `GB:zone20` in mph) oder das veraltete `signals`. |
| `maxspeed:forward`, `maxspeed:backward` | Verschiedene Limits je Richtung, siehe [Richtungen und Spuren](Richtungen-und-Spuren). |
| `maxspeed:lanes`, `maxspeed:lanes:forward`, `maxspeed:lanes:backward` | Ein Limit je Spur. |
| `maxspeed:advisory` | Die Richtgeschwindigkeit bei `maxspeed=none`. |
| `maxspeed:conditional` | Bedingte Limits → Zusatzschilder mit Tafeln. |
| `maxspeed:variable` | Wechselverkehrszeichen; Werte wie `weather`, `peak_traffic`, `school_zone` werden zu Tafeln. |
| `maxspeed:motorcar`, `:hgv`, `:bus`, `:coach`, `:trailer`, `:caravan` | Limits für einen Fahrzeugtyp, siehe [Fahrzeuge](Fahrzeuge). |
| `maxspeed:<fahrzeug>:conditional` | Bedingte Limits für einen Fahrzeugtyp. |

## Implizite Werte und Zonen

| Tag | Wofür |
|---|---|
| `source:maxspeed`, `maxspeed:type` | Impliziter Wert (graues Schild), wenn `maxspeed` fehlt; Codes wie `DE:rural` legen auch innerorts/außerorts fest. |
| `zone:maxspeed` | Tempozonen jedes Landes (`DE:30`, `NL:60` …) → Zonenzeichen, siehe [Schilder](Schilder#zonen-in-anderen-ländern). Zonen-Codes in `maxspeed:type` und `source:maxspeed` (`CH:zone30`) zählen genauso. |
| `zone:traffic`, `zone:traffic:left`, `zone:traffic:right` | Innerorts/außerorts für die [Standardwerte](Standardwerte). |
| `rural` | Dasselbe, als `yes` / `no`. |

## Straßenart und Zufahrt

| Tag | Wofür |
|---|---|
| `highway` | Welche Straßen ein Limit brauchen; verkehrsberuhigte Bereiche, Fußgängerzonen, Wege ohne Limit; Straßenart für die Standardwerte. |
| `service` | `parking_aisle` und `driveway` gelten als Wege ohne Limit; andere `service`-Straßen werden ruhiger gezeichnet. |
| `bicycle_road`, `cyclestreet` | Fahrradstraße, Zeichen 244.1. |
| `access`, `vehicle`, `motor_vehicle`, `motorcar` | Beschränkte Zufahrt → fehlendes Limit auf Grau; freigegebene Fahrradstraßen. |
| `oneway` | Einbahnstraßen und die Reihenfolge der Spuren. |
| `lanes`, `lanes:forward`, `lanes:backward`, `turn:lanes`, `turn:lanes:forward`, `turn:lanes:backward` | Fahrstreifen je Richtung für die [Standardwerte](Standardwerte#fahrstreifen-je-richtung); Abbiege- und Einfädelspuren zählen nicht. |

## Tipps zum Taggen

Das sind keine Regeln der Erweiterung, sondern von OSM; die Links führen ins OSM-Wiki.

- Das Limit taggen, das auf dem Schild steht:
  [`maxspeed`](https://wiki.openstreetmap.org/wiki/DE:Key:maxspeed). Ein implizites Limit
  lässt sich zusätzlich mit
  [`maxspeed:type`](https://wiki.openstreetmap.org/wiki/Key:maxspeed:type) oder
  `source:maxspeed` dokumentieren.
- Innerorts/außerorts mit
  [`zone:traffic`](https://wiki.openstreetmap.org/wiki/Key:zone:traffic) taggen; dann
  erscheinen auch die grauen Standardwerte.
- Bedingungen folgen der Syntax der
  [bedingten Beschränkungen](https://wiki.openstreetmap.org/wiki/DE:Conditional_restrictions),
  z. B. `maxspeed:conditional=80 @ (22:00-06:00)`.
