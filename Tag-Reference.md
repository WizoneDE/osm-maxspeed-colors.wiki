# Tag reference

*Deutsch: [Tag-Übersicht](Tags)*

All tags the extension reads, and what it does with them. It never writes tags.

## Speed limits

| Tag | Used for |
|---|---|
| `maxspeed` | The limit for all vehicles: a number (km/h, or with ` mph` / ` knots`), `none`, `walk`, an implicit code such as `DE:urban` / `CH:zone30` (codes of mph countries such as `GB:zone20` in mph), or the outdated `signals`. |
| `maxspeed:forward`, `maxspeed:backward` | Different limits per direction, see [Directions and lanes](Directions-and-Lanes). |
| `maxspeed:lanes`, `maxspeed:lanes:forward`, `maxspeed:lanes:backward` | One limit per lane. |
| `maxspeed:advisory` | The advisory speed with `maxspeed=none`. |
| `maxspeed:conditional` | Conditional limits → extra signs with panels. |
| `maxspeed:variable` | Electronic signs; values such as `weather`, `peak_traffic`, `school_zone` become panels. |
| `maxspeed:motorcar`, `:hgv`, `:bus`, `:coach`, `:trailer`, `:caravan` | Limits for one vehicle type, see [Vehicles](Vehicles). |
| `maxspeed:<vehicle>:conditional` | Conditional limits for one vehicle type. |

## Implicit values and zones

| Tag | Used for |
|---|---|
| `source:maxspeed`, `maxspeed:type` | Implicit value (grey sign) if `maxspeed` is missing; codes such as `DE:rural` also mark inside / outside built-up areas. |
| `zone:maxspeed` | Speed zones of any country (`DE:30`, `NL:60` …) → zone sign, see [Signs](Signs#zones-in-other-countries). Zone codes in `maxspeed:type` and `source:maxspeed` (`CH:zone30`) count the same. |
| `zone:traffic`, `zone:traffic:left`, `zone:traffic:right` | Inside / outside built-up areas for the [country defaults](Country-Defaults). |
| `rural` | The same, as `yes` / `no`. |

## Road type and access

| Tag | Used for |
|---|---|
| `highway` | Which roads need a limit; living streets, pedestrian zones, ways without a limit; road type for the country defaults. |
| `service` | `parking_aisle` and `driveway` count as ways without a limit; other `service` roads are drawn quieter. |
| `bicycle_road`, `cyclestreet` | Bicycle road, sign 244.1. |
| `access`, `vehicle`, `motor_vehicle`, `motorcar` | Restricted access → missing limit drawn on grey; opened bicycle roads. |
| `oneway` | One-way roads and the order of lanes. |
| `lanes`, `lanes:forward`, `lanes:backward`, `turn:lanes`, `turn:lanes:forward`, `turn:lanes:backward` | Lanes per direction for the [country defaults](Country-Defaults#lanes-per-direction); turn and merging lanes do not count. |

## Tagging tips

These are not rules of the extension but of OSM; links go to the OSM wiki.

- Tag the limit you see on the sign: [`maxspeed`](https://wiki.openstreetmap.org/wiki/Key:maxspeed).
  An implicit limit can be documented in addition with
  [`maxspeed:type`](https://wiki.openstreetmap.org/wiki/Key:maxspeed:type) or
  `source:maxspeed`.
- Tag inside / outside built-up areas with
  [`zone:traffic`](https://wiki.openstreetmap.org/wiki/Key:zone:traffic); then the
  grey country defaults appear too.
- Conditions follow the
  [conditional restrictions](https://wiki.openstreetmap.org/wiki/Conditional_restrictions)
  syntax, e.g. `maxspeed:conditional=80 @ (22:00-06:00)`.
