# Colours and lines

*Deutsch: [Farben und Linien](Farben-und-Linien)*

Every road is coloured by its speed limit for the [vehicle](Vehicles) selected in the
popup. The line pattern tells you *how* the limit applies: always, only under a condition,
as an advisory speed, or not at all.

## Colour bands in km/h

The colour family shows the kind of road at a glance. Each band starts at a real posted
limit, so 30 and 39 share a colour.

| | Speed | Family |
|---|---|---|
| ![](images/kmh-le5.svg) | ≤ 5 (walking pace, `walk`, living street in Germany) | red |
| ![](images/kmh-6-29.svg) | 6–29 | red |
| ![](images/kmh-30-39.svg) | 30–39 | red |
| ![](images/kmh-40-49.svg) | 40–49 | orange |
| ![](images/kmh-50-59.svg) | 50–59 | orange |
| ![](images/kmh-60-69.svg) | 60–69 | blue |
| ![](images/kmh-70-79.svg) | 70–79 | blue |
| ![](images/kmh-80-89.svg) | 80–89 | blue |
| ![](images/kmh-90-99.svg) | 90–99 | blue |
| ![](images/kmh-100-109.svg) | 100–109 | green |
| ![](images/kmh-110-119.svg) | 110–119 | green |
| ![](images/kmh-120-129.svg) | 120–129 | pink |
| ![](images/kmh-130plus.svg) | 130 and above | purple |

Walking pace counts as 5 km/h.

## Colour bands in mph

With the unit set to mph there is one band per 5 mph. US limits are posted in steps of
5 mph up to 85, UK limits are 20, 30, 40, 50, 60 and 70.

| | mph | | mph | | mph |
|---|---|---|---|---|---|
| ![](images/mph-le5.svg) | ≤ 5 | ![](images/mph-31-35.svg) | 31–35 | ![](images/mph-61-65.svg) | 61–65 |
| ![](images/mph-6-10.svg) | 6–10 | ![](images/mph-36-40.svg) | 36–40 | ![](images/mph-66-70.svg) | 66–70 |
| ![](images/mph-11-15.svg) | 11–15 | ![](images/mph-41-45.svg) | 41–45 | ![](images/mph-71-75.svg) | 71–75 |
| ![](images/mph-16-20.svg) | 16–20 | ![](images/mph-46-50.svg) | 46–50 | ![](images/mph-76-80.svg) | 76–80 |
| ![](images/mph-21-25.svg) | 21–25 | ![](images/mph-51-55.svg) | 51–55 | ![](images/mph-81-85.svg) | 81–85 |
| ![](images/mph-26-30.svg) | 26–30 | ![](images/mph-56-60.svg) | 56–60 | ![](images/mph-over85.svg) | over 85 |

## Line patterns

| | Meaning |
|---|---|
| ![](images/kmh-50-59.svg) | A limit that always applies (solid band colour). |
| ![](images/line-conditional.svg) | Long dashes: only a conditional limit (`maxspeed:conditional`), no general one. |
| ![](images/line-advisory.svg) | Yellow dots on the band colour: advisory speed. `maxspeed=none` with `maxspeed:advisory`, otherwise the advisory 130. |
| ![](images/line-variable.svg) | White dashes on blue-grey: electronic signs without a usual maximum (`maxspeed:variable` alone, or the outdated `maxspeed=signals`). |
| ![](images/line-missing.svg) | Red dashes on white: **no limit for this vehicle**. This is what you are looking for. |
| ![](images/line-missing-restricted.svg) | Red dashes on grey: no limit, but restricted access or `highway=service`. A missing limit may well be correct there. |
| ![](images/line-nospeed.svg) | Thin white dashes: a way that normally has no speed limit (see below). |

“Restricted access” means `access`, `vehicle`, `motor_vehicle` or `motorcar` is
`private`, `destination`, `no` or similar. `highway=service` is drawn the same way because
such ways are not part of the public road network and rarely need a limit of their own.

## Ways without a speed limit

These ways become a thin white dashed line as long as they carry no `maxspeed`. If they do,
the value is shown as usual.

`highway=footway`, `path`, `cycleway`, `bridleway`, `steps`, `pedestrian`, `corridor`,
`track`, and `service=parking_aisle`, `service=driveway`.

## Colour or grey: only explicit tags count

**Only a speed that is tagged explicitly is in colour**: a number, `none` or `walk`, per
direction, lane, vehicle and condition. Everything the extension can only infer is shown
with a **grey sign**:

- implicit codes such as `maxspeed=DE:urban`,
- `source:maxspeed`, `maxspeed:type` or `zone:maxspeed` without `maxspeed`,
- a bicycle road without `maxspeed` (30 is implied),
- the advisory 130 for `maxspeed=none` without `maxspeed:advisory`, except on motorways,
- the [country defaults](Country-Defaults).

With an implicit value the line keeps its band colour; only the sign is grey. Where there is
no value at all, the line stays “missing” and a grey default sign may show what the law
says.

Two cases are in colour without a number:

- **Living streets** (`highway=living_street`) mean the country's living-street speed by
  themselves, so they are in colour even without `maxspeed`: walking pace (“≤ 5”) in
  Germany and Austria, 20 in Switzerland and France, 15 in the Netherlands. See
  [Signs](Signs#living-streets-per-country).
- **`maxspeed=none` on motorways** shows the advisory 130 in colour. In Germany it is the
  rule itself, signed at the border, and not tagged per road.
