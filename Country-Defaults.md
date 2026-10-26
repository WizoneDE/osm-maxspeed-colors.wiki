# Country defaults

*Deutsch: [Standardwerte](Standardwerte)*

Where a road has no `maxspeed`, the line stays “missing” (red dashes). In addition a
**grey sign** shows the limit the law of the country sets for this kind of road, e.g. in
Germany 50 inside and 100 outside built-up areas. Hovering over it names the country, the
road type and the tags it was recognised by (e.g. “recognised by:
zone:traffic=DE:rural”). A tagged `maxspeed` always wins.

The grey sign is a hint, not a value: it does not colour the line, and it is no reason not
to tag `maxspeed`. It can be switched off in the [settings](Settings).

## Source

The values come from the OSM wiki page
[Default speed limits](https://wiki.openstreetmap.org/wiki/Default_speed_limits) by its
contributors, licensed [CC BY-SA 2.0](https://wiki.openstreetmap.org/wiki/Wiki_content_license).
They are converted with the parser of
[osm-legal-default-speeds](https://github.com/westnordost/osm-legal-default-speeds). The
road types and the order in which they are tried follow that project's reference
implementation.

The table's living-street row also decides what `highway=living_street` without
`maxspeed` means (see [Signs](Signs#living-streets-per-country)).

Version 0.5.0 contains wiki revision 3108406. The wiki page is checked once a month, see
[Development](Development).

## Inside or outside a built-up area: never guessed

Many countries have different limits inside and outside built-up areas. The extension
**does not guess** which applies: lighting, sidewalks or `highway=residential` exist
outside towns too. It has to be tagged:

| Tag | Example |
|---|---|
| [`zone:traffic`](https://wiki.openstreetmap.org/wiki/Key:zone:traffic) | `zone:traffic=DE:urban`, `zone:traffic=DE:rural` |
| `zone:traffic:left` / `:right` | used if both sides are the same |
| `rural` | `rural=yes` / `rural=no` |
| a code in `maxspeed:type` or `source:maxspeed` | `source:maxspeed=DE:rural` |

Without it, roads in countries with this distinction get **no grey sign**. Motorways do,
because their limit does not depend on it.

This is deliberate: a grey sign that shows the wrong limit is worse than none. The missing
grey sign is a hint that `zone:traffic` is worth tagging.

## Lanes per direction

Some road types depend on the lanes per direction. In Germany the limit outside built-up
areas is 100, but not on roads with at least two marked lanes **in each direction**; there
the advisory speed 130 applies. For this the table only sees `lanes` (`lanes=4` on a
two-way road stands for 2 + 2).

Where the directions are tagged, the direction with fewer lanes that go straight on counts:

| Tags | counted |
|---|---|
| `lanes:forward=3`, `lanes:backward=1` | 1 per direction → 100 |
| `lanes:forward=2`, `lanes:backward=2` | 2 per direction → 130 |
| `turn:lanes:forward=left\|through`, `turn:lanes:backward=left\|through` | 1 per direction → 100 |
| `oneway=yes`, `turn:lanes=through\|right` | 1 → 100 |

A lane goes straight on with `through`, with no value or with `none`. Turn lanes (`left`,
`right`, `slight_…`) and merging lanes (`merge_to_…`) do not count.

## Which country

The country is found with the borders iD itself uses. If the whole visible map lies in one
country, it applies to all ways; otherwise each way is looked up on its own.

States and provinces (USA, Canada, Australia, Belgium …) are not known to iD. The code in
`zone:traffic` names them, e.g. `zone:traffic=BE-VLG:rural` for Flanders.

## Vehicles

The table has values of their own for trucks, buses, coaches and trailers where the law
sets them. How they interact with a tagged `maxspeed` is described under
[Vehicles](Vehicles#a-general-limit-above-the-vehicles-own-default).
