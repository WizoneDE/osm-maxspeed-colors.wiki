# Signs

*Deutsch: [Schilder](Schilder)*

Each road gets a sign with its limit for the selected [vehicle](Vehicles). Hover over a
sign to see the tag it comes from. Signs can be switched off in the [settings](Settings).

## Main signs

| Sign | Meaning |
|---|---|
| Red ring with a number | Legal maximum (`maxspeed=50`). |
| Blue square with a number | Advisory speed (`maxspeed=none` → 130, or `maxspeed:advisory`). |
| 🚶 | Walking pace (`maxspeed=walk`). |
| Dark sign with ≈ | Electronic signs without a usual maximum (`maxspeed:variable` alone, or the outdated `maxspeed=signals`). |
| Any of these in **grey** | Not tagged explicitly: an implicit code or a [country default](Country-Defaults). See [Colours and lines](Colours-and-Lines#colour-or-grey-only-explicit-tags-count). |

A value that only applies to the selected vehicle (e.g. `maxspeed:hgv` in the truck view)
gets that vehicle's panel under the sign.

## Official signs

Where one official sign says it all, it replaces the number sign.

| | Sign | Shown for |
|---|---|---|
| <img src="images/signs/325.1.svg" width="60"> | 325.1 living street | `highway=living_street` at walking pace (Germany, Austria, unknown country) |
| <img src="images/signs/242.1.svg" width="44"> | 242.1 pedestrian zone | `highway=pedestrian` |
| <img src="images/signs/274.1.svg" width="44"> | 274.1 30 zone | `zone:maxspeed=DE:30`, `source:maxspeed=DE:zone30`, `maxspeed=DE:zone30` … |
| <img src="images/signs/274.1-20.svg" width="44"> | 274.1-20 20 zone | the same with `DE:20` / `DE:zone20` |
| <img src="images/signs/244.1.svg" width="44"> | 244.1 bicycle road | `bicycle_road=yes`, `cyclestreet=yes` or `source:maxspeed=DE:bicycle_road` |

**Zones:** with `maxspeed` the zone sign is in colour. With only `source:maxspeed`,
`maxspeed:type` and/or `zone:maxspeed` and no `maxspeed`, it is grey (implicit).

### Zones in other countries

Zone codes are read for every country: `maxspeed:type=CH:zone30`,
`source:maxspeed=PL:zone40`, `zone:maxspeed=NL:60` … (`maxspeed:type` is not outdated; in
Switzerland it is the most common form). The sign is chosen in this order:

1. the country's own zone sign for that speed, if one is in the table below,
2. otherwise the German sign 274.1 / 274.1-20 for 30 and 20,
3. otherwise the number.

| Country | Sign | Speed |
|---|---|---|
| Austria | <img src="images/signs/AT-11a.svg" height="56"> 11a | 30 |
| Belgium | <img src="images/signs/BE-F4a.svg" height="56"> F4a | 30 |
| Switzerland | <img src="images/signs/CH-2.59.1.svg" height="56"> 2.59.1 · <img src="images/signs/CH-2.59.5.svg" height="56"> 2.59.5 meeting zone | 30 · 20 |
| France | <img src="images/signs/FR-B52.svg" height="56"> B52 zone de rencontre | 20 |
| Italy | <img src="images/signs/IT-II-323a.svg" height="56"> II 323/a | 30 |
| Netherlands | <img src="images/signs/NL-A1-30-ZB.svg" height="56"> · <img src="images/signs/NL-A1-60-ZB.svg" height="56"> A1 zone | 30 · 60 |
| Norway | <img src="images/signs/NO-366-30.svg" height="56"> 366 | 30 |
| Poland | <img src="images/signs/PL-B-43-20.svg" height="56"> <img src="images/signs/PL-B-43-30.svg" height="56"> <img src="images/signs/PL-B-43-40.svg" height="56"> B-43 | 20 · 30 · 40 |
| Slovenia | <img src="images/signs/SI-III-29-40.svg" height="56"> III-29 | 40 |

Codes of countries that post limits in mph (`GB:zone20`, also US and a few others) are
read as mph (20 mph ≈ 32 km/h) and show the number, not a zone sign.

### Living streets per country

`highway=living_street` without `maxspeed` means the country's living-street speed from
the [country defaults](Country-Defaults), and is in colour like a tagged value:

| Country | Speed | Sign |
|---|---|---|
| Germany, Austria, unknown country | walking pace | 325.1 |
| Switzerland | 20 | 2.59.5 meeting zone |
| France | 20 | B52 zone de rencontre |
| Netherlands | 15 | number |
| others with a value in the table | that value | number |

**Bicycle roads:** in Germany a bicycle road is closed to other vehicles by default, and
30 km/h applies.

| Tagging | Display |
|---|---|
| no `maxspeed` | 244.1 in grey (30 implied) |
| `maxspeed=30` | 244.1 in colour, alone |
| another speed | the speed or zone sign with 244.1 next to it (e.g. 20, or 274.1-20 with `zone:maxspeed=DE:20`) |
| opened to vehicles (`vehicle`, `motor_vehicle` or `motorcar` other than `no`), no `maxspeed` | 244.1 in grey, the line counts as missing, the tooltip says why |

## Supplementary panels

Under a sign, conditions appear as panels, as on real German signs.

| | Panel | For |
|---|---|---|
| <img src="images/signs/1053-35.svg" width="60"> | 1053-35 | wet |
| <img src="images/signs/snow.svg" width="60"> | snow symbol | snow, ice |
| <img src="images/signs/1053-33.svg" width="60"> | 1053-33 | 7.5 t |
| <img src="images/signs/1010-51.svg" width="60"> | 1010-51 | trucks |
| <img src="images/signs/1010-57.svg" width="60"> | 1010-57 | buses |
| <img src="images/signs/1010-59.svg" width="60"> | 1010-59 | cars with trailer |
| <img src="images/signs/1012-50.svg" width="60"> | 1012-50 | school |

Other conditions get a panel in the same style with text made from the condition, in the
language chosen in the [settings](Settings#kinds-of-extra-signs), e.g.

| Condition | English | German |
|---|---|---|
| `Mo-Fr 07:00-17:00` | ![](images/panel-time.svg) | ![](images/panel-time.svg) |
| `sunset-sunrise` | ![](images/panel-daytime-en.svg) | ![](images/panel-daytime.svg) |
| `PH` | ![](images/panel-holiday-en.svg) | ![](images/panel-holiday.svg) |

## Extra signs

Next to the main sign, each with its own panels:

- **Conditional limits** (`maxspeed:conditional`, and `maxspeed:<vehicle>:conditional` for
  the selected vehicle). Both are shown together. Which kinds appear (wet, snow, times,
  weight …) can be chosen in the [settings](Settings).
- **Electronic signs** (`maxspeed:variable`). The main sign and the line show `maxspeed`
  as the usual maximum. The extra sign is a dark electronic sign with the reasons as
  panels: `weather` → “weather”, `peak_traffic` → “traffic”, `school_zone` → 1012-50 …
- With **`maxspeed=none` and `maxspeed:variable`**, the main sign is the advisory 130 and
  the electronic sign shows sign 282 (end of all restrictions).

<img src="images/signs/282.svg" width="44" alt="Sign 282">

A condition that names exactly the selected vehicle (`maxspeed:conditional=60 @ (hgv)`)
is not an extra sign but that vehicle's main value, see [Vehicles](Vehicles).

## Image sources

All sign artwork comes from [Wikimedia Commons](https://commons.wikimedia.org/) and was
optimised with svgo.

- **German signs** (“Zeichen …, StVO …” and “Zusatzzeichen …”): official works, public
  domain (§ 5 UrhG).
- **Signs of other countries:** only files marked public domain or CC0 on Commons were
  used.

| File | Commons | License |
|---|---|---|
| `AT-11a` | [Vorschriftszeichen 11a (2010).svg](https://commons.wikimedia.org/wiki/File:Vorschriftszeichen_11a_(2010).svg) | Public domain |
| `BE-F4a` | [Belgian road sign F4a.svg](https://commons.wikimedia.org/wiki/File:Belgian_road_sign_F4a.svg) | Public domain |
| `CH-2.59.1` | [CH-Vorschriftssignal-Zonensignal-1.svg](https://commons.wikimedia.org/wiki/File:CH-Vorschriftssignal-Zonensignal-1.svg) | Public domain |
| `CH-2.59.5` | [CH-Vorschriftssignal-Begegnungszone-1.svg](https://commons.wikimedia.org/wiki/File:CH-Vorschriftssignal-Begegnungszone-1.svg) | Public domain |
| `FR-B52` | [France road sign B52.svg](https://commons.wikimedia.org/wiki/File:France_road_sign_B52.svg) | Public domain |
| `IT-II-323a` | [Italian traffic signs - zona a velocità limitata (figura II 323-a).svg](https://commons.wikimedia.org/wiki/File:Italian_traffic_signs_-_zona_a_velocit%C3%A0_limitata_(figura_II_323-a).svg) | Public domain |
| `NL-A1-30-ZB` | [Nederlands verkeersbord A1 30 Zone.svg](https://commons.wikimedia.org/wiki/File:Nederlands_verkeersbord_A1_30_Zone.svg) | Public domain |
| `NL-A1-60-ZB` | [Netherlands traffic sign A1-60-ZB.svg](https://commons.wikimedia.org/wiki/File:Netherlands_traffic_sign_A1-60-ZB.svg) | CC0 |
| `NO-366-30` | [NO road sign 366.svg](https://commons.wikimedia.org/wiki/File:NO_road_sign_366.svg) | Public domain |
| `PL-B-43-20/30/40` | [PL road sign B-43-20.svg](https://commons.wikimedia.org/wiki/File:PL_road_sign_B-43-20.svg), [-30](https://commons.wikimedia.org/wiki/File:PL_road_sign_B-43-30.svg), [-40](https://commons.wikimedia.org/wiki/File:PL_road_sign_B-43-40.svg) | Public domain |
| `SI-III-29-40` | [Slovenia road sign III-29 (40).svg](https://commons.wikimedia.org/wiki/File:Slovenia_road_sign_III-29_(40).svg) | Public domain |

For the Austrian and Swiss signs Commons has several versions; all of them are public
domain.
