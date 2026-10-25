# Settings

*Deutsch: [Einstellungen](Einstellungen)*

Click the extension's icon in the Chrome toolbar. Changes apply at once to all open iD tabs.

| Setting | Default | Effect |
|---|---|---|
| Colouring | on | Colour the roads at all. |
| Signs | on | Draw the speed-limit signs on the roads. |
| Extra signs (wet, times …) | on | Draw the extra signs for conditional limits and electronic signs. |
| Types shown | all | Which kinds of extra signs appear (see below). |
| Country defaults (grey) | on | Grey sign with the legal default where `maxspeed` is missing, see [Country defaults](Country-Defaults). |
| Legend on map | on | Show the legend box. |
| Vehicle | Car | Which vehicle the colours and signs are for, see [Vehicles](Vehicles). |
| Class | no filter | Only for trucks: C1, C, CE, N2 or N3. |
| Unit | km/h | km/h or mph; changes the [colour bands](Colours-and-Lines). |
| Language | Deutsch | German or English for popup, legend and tooltips. |

## Kinds of extra signs

The panel is the one the legend shows for each kind; the same panel appears under the
signs on the map. The emoji is only the icon in the popup. Text panels follow the language
setting; shown here is English.

| Panel (legend and map) | Popup | Kind | Covers | Legend example |
|---|---|---|---|---|
| ![](images/panel-wet.svg) | 💧 | Wet | when wet | `wet` |
| ![](images/panel-snow.svg) | 🌨️ | Snow/ice | snow or ice | `snow` |
| ![](images/panel-fog-en.svg) | 🌫️ | Fog | in fog | `fog` |
| ![](images/panel-daytime-en.svg) | 🌙 | Time of day | night, day, sunrise / sunset | `sunset-sunrise` |
| ![](images/panel-time.svg) | 🕒 | Times/days | times, weekdays, periods | `Mo-Fr 07:00-17:00` |
| ![](images/panel-school.svg) | 🏫 | School | school hours | `school` |
| ![](images/panel-holiday-en.svg) | 🏖️ | Holidays | public and school holidays | `PH` |
| ![](images/panel-season-en.svg) | 🍂 | Season | months and seasons | `Nov-Mar` |
| ![](images/panel-vehicle.svg) | ⚖️ | Vehicle | weight, length, trailer … | `weight>7.5` |
| ![](images/panel-other.svg) | ❔ | Other | any other condition | – |

Text panels are made from the condition: the legend shows one example per kind, the map
shows what is tagged on the way. Panels with official artwork are shown in [Signs](Signs#supplementary-panels).

## Legend

The legend on the map lists the colour bands, line patterns and the selected vehicle
(with truck class). Drag it to move it, or fold it. Its position and folded state are
remembered.
