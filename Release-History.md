# Release history

*Deutsch: [Versionen](Versionen)*

Full notes and downloads: [Releases](https://github.com/WizoneDE/osm-maxspeed-colors/releases).

## 0.5.0 (2026-10-26)

**New**

- The tooltip of a grey default sign names the tags the road type was
  [recognised by](Country-Defaults), e.g. “recognised by: zone:traffic=DE:rural”.

**Fixed**

- [Lanes per direction](Country-Defaults#lanes-per-direction): a two-way road with
  `lanes=4` but 3 + 1 lanes, or with turn or merging lanes, got the advisory 130 of a road
  with two lanes in each direction. Now the direction with fewer through lanes counts
  (`lanes:forward/backward`, `turn:lanes`), and the default is 100.

**Other**

- The sign artwork and the country defaults are in files of their own (`generated/`); the
  map script is split into named parts. Nothing changes on the map.

## 0.4.1 (2026-10-26)

- Own icon in the toolbar and in `chrome://extensions`: a road with a speed limit sign.

## 0.4.0 (2026-10-25)

**New**

- [Zones in every country](Signs#zones-in-other-countries): `maxspeed:type=CH:zone30`,
  `source:maxspeed=PL:zone40`, `zone:maxspeed=NL:60` … show a zone sign.
- Zone signs of the country where a public-domain one exists (AT, BE, CH, FR, IT, NL, NO,
  PL, SI), otherwise the German sign for 30 and 20.
- [Living streets per country](Signs#living-streets-per-country): 20 in Switzerland
  (2.59.5) and France (B52), 15 in the Netherlands, walking pace in Germany and Austria.

**Fixed**

- Signs and stripes stayed on the map after zooming out below level 16.
- `GB:zone20` and other codes of mph countries were read as km/h.
- Upright signs (Swiss zone sign, Dutch A1 …) were drawn too narrow.

## 0.3.0 (2026-10-25)

**New**

- [Truck classes](Vehicles#truck-classes) C1, C, CE, N2, N3: weight conditions become the
  main value, are left out or stay extra signs, depending on the class.
- Coach as a vehicle type of its own (`maxspeed:coach`, then `maxspeed:bus`). *Bus* now
  reads only `maxspeed:bus`.
- `maxspeed:motorcar` is read for cars, and last for trailers.
- A condition that names the vehicle (`@ (hgv)`, `@ trailer`) is that vehicle's value.
- General and vehicle conditions are shown together.

**Changed**

- Only explicit values in colour for trucks, buses and trailers too: a general `maxspeed`
  above the vehicle's own default does not apply to it.
- Legal conditions below a tagged value are shown as grey extra signs.

## 0.2.1 (2026-10-25)

**Fixed**

- Country defaults in the car view no longer show truck conditions (over 3.5 t, 7.5 t …).
- Default extra signs that are not below the main value are left out.

## 0.2.0 (2026-10-25)

**New**

- [Country defaults](Country-Defaults) as grey signs; inside / outside built-up areas is
  never guessed.
- Only explicit values in colour; implicit values grey.
- Bicycle roads with sign 244.1 in all variants.
- `highway=service` without `maxspeed`: red dashes on grey.
- Walking pace in the colour band “≤ 5”.
- New switch *Country defaults (grey)*.

**Fixed**

- iD could fail to draw areas because of the sign artwork.
- Grey signs stayed in colour on openstreetmap.org (Content Security Policy).

## 0.1.0 (2026-10-24)

First version: colour bands in km/h and mph, speed signs, German official signs and
panels, extra signs for conditional limits and electronic signs, line patterns, directions
and lanes, vehicle types, legend, settings popup in German and English.
