# FAQ

*Deutsch: [Häufige Fragen](Fragen)*

### The map looks as usual, nothing is coloured.

- Is it the iD editor on `openstreetmap.org` (*Edit*)? Other editors and other sites are
  not supported.
- Reload the iD tab after installing or updating the extension.
- Zoom in until iD draws the roads as lines.
- Check that *Colouring* is on in the [settings](Settings).

### Why are the red dashes on this road?

No limit is tagged for the selected vehicle. On grey instead of white, access is
restricted or it is a `highway=service`: a missing limit may be correct there. See
[Colours and lines](Colours-and-Lines#line-patterns).

### Why is the sign grey?

The value is not tagged explicitly: an implicit code (`DE:urban`), only
`source:maxspeed` / `zone:maxspeed`, a bicycle road without `maxspeed`, or a
[country default](Country-Defaults). Hover over the sign to see where it comes from.

### Why is there no grey default sign on this road?

Most likely the country distinguishes inside and outside built-up areas and neither is
tagged. Add [`zone:traffic`](https://wiki.openstreetmap.org/wiki/Key:zone:traffic), e.g.
`DE:urban` or `DE:rural`. The extension does not guess it.

### The road has `maxspeed=100`, but the truck view shows a grey 80.

`maxspeed=100` is above the legal limit for trucks on that road, so it does not apply to
trucks. Tag `maxspeed:hgv` if trucks have a limit of their own there. See
[Vehicles](Vehicles#a-general-limit-above-the-vehicles-own-default).

### Why does `maxspeed=none` show 130?

130 is the advisory speed in Germany, shown as a blue square with yellow dots on the line.
On motorways it is in colour (it applies there by law). Elsewhere it is grey unless
`maxspeed:advisory` is tagged.

### The line is coloured but the sign is grey. Which is right?

Both: the line shows the value, the grey sign says that it is only implied (e.g.
`maxspeed=DE:urban` → 50). An explicit `maxspeed` turns the sign into colour.

### A living street without `maxspeed` is not red-dashed.

`highway=living_street` means the country's living-street speed by itself (walking pace in
Germany, 20 in Switzerland …), so it counts as tagged.

### A Swiss or Polish zone shows a German sign or a number.

The country's own zone sign is used only where a public-domain one exists for that speed
(see [Signs](Signs#zones-in-other-countries)). Otherwise 30 and 20 show the German zone
sign, other speeds the number. The value is the same either way.

### Does the extension change my edits or send data?

No. It only reads the tags iD has drawn on the map. Nothing is loaded or sent anywhere.

### Does it work in other browsers?

It is built and tested for Google Chrome.

### The country defaults look wrong.

They come from the OSM wiki page
[Default speed limits](https://wiki.openstreetmap.org/wiki/Default_speed_limits). If the
wiki is wrong, please correct it there; otherwise open an issue in the repository.
