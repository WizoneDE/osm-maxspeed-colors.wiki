# Vehicles

*Deutsch: [Fahrzeuge](Fahrzeuge)*

Colours and signs always apply to **one vehicle type**, chosen in the [settings](Settings).
The legend on the map shows which one.

## Vehicle types and tags

| Type | Tags looked up, in this order |
|---|---|
| 🚗 Car | `maxspeed:motorcar`, then `maxspeed` |
| 🚛 Truck | `maxspeed:hgv`, then `maxspeed` |
| 🚌 Bus / city bus | `maxspeed:bus`, then `maxspeed` |
| 🚍 Coach | `maxspeed:coach`, then `maxspeed:bus`, then `maxspeed` |
| 🚐 Trailer | `maxspeed:trailer`, then `maxspeed:caravan`, then `maxspeed:motorcar`, then `maxspeed` |

A car with a trailer is still a motorcar, so `maxspeed:motorcar` comes last for the
trailer. A coach is a bus too, so without a value of its own `maxspeed:bus` applies; in
Germany the coach default on motorways is 100 instead of 80.

## Conditions that name the vehicle

A conditional limit that names exactly the selected vehicle is **its value**, not an extra
sign:

- `maxspeed:conditional=60 @ (hgv)` → main sign 60 in the truck view,
- `maxspeed:motorcar:conditional=80 @ trailer` → main sign 80 in the trailer view.

It comes after `maxspeed:<vehicle>` and before plain `maxspeed`. In all other views it
stays an extra sign with its panel. Other conditions (`@ (weight>7.5)`) stay extra signs,
except for the truck classes below.

## Truck classes

In OSM, `hgv` is every truck over 3.5 t. With *Truck* selected, the popup also offers a
class by permissible maximum mass. Default: no filter.

| Class | Mass | Group |
|---|---|---|
| C1 | over 3.5 up to 7.5 t | German licence classes |
| C | over 7.5 up to 18 t | German licence classes |
| CE | over 18 up to 44 t | German licence classes |
| N2 | over 3.5 up to 12 t | EU vehicle categories |
| N3 | over 12 t | EU vehicle categories |

A weight condition (`weight`, `weightrating` or `maxweightrating`, all read as permissible
maximum mass) is judged against the class:

| The condition is met by … | Result | Example: `60 @ (weightrating>7.5)` |
|---|---|---|
| the whole class | becomes the main value | C, CE, N3: 60 |
| none of the class | left out | C1: no 60 |
| part of the class | stays an extra sign | N2: extra sign 60 with the 7.5 t panel |

The same holds for the country defaults: on German rural roads C1 shows 80, C, CE and N3
show 60, N2 shows 80 with an extra sign 60 (panel 7.5 t). Other conditions such as
`trailer` or `articulated` always stay extra signs: whether a trailer is attached is not
guessed.

## A general limit above the vehicle's own default

Trucks, buses and trailers often have a lower legal limit than cars. A value for all
vehicles (`maxspeed`, also `none`) that is **above the vehicle's own country default**
does not apply to that vehicle:

- Example: a German rural road with `maxspeed=100`, truck view → the grey default 80 is
  shown, the line counts as missing, and the tooltip says that `maxspeed=100` is above it.
- At or below the default, the tagged value stays in colour.
- Where the country has no default of the vehicle's own (Germany inside built-up areas) or
  inside / outside is not tagged, the tagged value stays in colour.

Below a tagged general value, the legal conditions for the vehicle still apply and are
shown as **grey extra signs**: e.g. a 70 sign plus a grey extra sign 60 (panel 7.5 t) for
trucks.

## Car view and truck conditions

The country defaults contain conditions for all vehicles (Germany, rural: 80 over 3.5 t,
60 over 7.5 t). In the car view, conditions no car can meet are left out: over 3.5 t,
articulated, 10 or more seats, two trailers, over 12 m. Trailers, wet roads and times stay.
Conditions tagged on the way (`maxspeed:conditional`) are always shown: they stand for real
signs.
