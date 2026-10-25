# Schilder

*English: [Signs](Signs)*

Jede Straße bekommt ein Schild mit ihrem Limit für das gewählte [Fahrzeug](Fahrzeuge). Die
Maus über einem Schild zeigt, aus welchem Tag es stammt. Schilder lassen sich in den
[Einstellungen](Einstellungen) abschalten.

## Hauptschilder

| Schild | Bedeutung |
|---|---|
| Roter Ring mit Zahl | Zulässige Höchstgeschwindigkeit (`maxspeed=50`). |
| Blaues Quadrat mit Zahl | Richtgeschwindigkeit (`maxspeed=none` → 130 oder `maxspeed:advisory`). |
| 🚶 | Schrittgeschwindigkeit (`maxspeed=walk`). |
| Dunkles Schild mit ≈ | Wechselverkehrszeichen ohne üblichen Höchstwert (`maxspeed:variable` allein oder das veraltete `maxspeed=signals`). |
| Jedes davon in **Grau** | Nicht explizit getaggt: ein impliziter Code oder ein [Standardwert des Landes](Standardwerte). Siehe [Farben und Linien](Farben-und-Linien#farbig-oder-grau-nur-explizite-tags-zählen). |

Gilt ein Wert nur für das gewählte Fahrzeug (z. B. `maxspeed:hgv` in der LKW-Ansicht),
bekommt das Schild dessen Zusatzzeichen.

## Amtliche Verkehrszeichen

Wo ein amtliches Zeichen alles sagt, ersetzt es das Zahlenschild.

| | Zeichen | Erscheint bei |
|---|---|---|
| <img src="images/signs/325.1.svg" width="60"> | 325.1 verkehrsberuhigter Bereich | `highway=living_street` mit Schrittgeschwindigkeit (Deutschland, Österreich, unbekanntes Land) |
| <img src="images/signs/242.1.svg" width="44"> | 242.1 Fußgängerzone | `highway=pedestrian` |
| <img src="images/signs/274.1.svg" width="44"> | 274.1 Tempo-30-Zone | `zone:maxspeed=DE:30`, `source:maxspeed=DE:zone30`, `maxspeed=DE:zone30` … |
| <img src="images/signs/274.1-20.svg" width="44"> | 274.1-20 Tempo-20-Zone | dasselbe mit `DE:20` / `DE:zone20` |
| <img src="images/signs/244.1.svg" width="44"> | 244.1 Fahrradstraße | `bicycle_road=yes`, `cyclestreet=yes` oder `source:maxspeed=DE:bicycle_road` |

**Zonen:** Mit `maxspeed` ist das Zonen-Zeichen farbig. Nur mit `source:maxspeed`,
`maxspeed:type` und/oder `zone:maxspeed` ohne `maxspeed` ist es grau (implizit).

### Zonen in anderen Ländern

Zonen-Codes werden für jedes Land gelesen: `maxspeed:type=CH:zone30`,
`source:maxspeed=PL:zone40`, `zone:maxspeed=NL:60` … (`maxspeed:type` ist nicht veraltet; in
der Schweiz ist es die häufigste Form). Das Zeichen wird in dieser Reihenfolge gewählt:

1. das eigene Zonenzeichen des Landes für dieses Tempo, wenn es in der Tabelle unten steht,
2. sonst das deutsche Zeichen 274.1 / 274.1-20 für 30 und 20,
3. sonst die Zahl.

| Land | Zeichen | Tempo |
|---|---|---|
| Österreich | <img src="images/signs/AT-11a.svg" height="56"> 11a | 30 |
| Belgien | <img src="images/signs/BE-F4a.svg" height="56"> F4a | 30 |
| Schweiz | <img src="images/signs/CH-2.59.1.svg" height="56"> 2.59.1 · <img src="images/signs/CH-2.59.5.svg" height="56"> 2.59.5 Begegnungszone | 30 · 20 |
| Frankreich | <img src="images/signs/FR-B52.svg" height="56"> B52 zone de rencontre | 20 |
| Italien | <img src="images/signs/IT-II-323a.svg" height="56"> II 323/a | 30 |
| Niederlande | <img src="images/signs/NL-A1-30-ZB.svg" height="56"> · <img src="images/signs/NL-A1-60-ZB.svg" height="56"> A1 Zone | 30 · 60 |
| Norwegen | <img src="images/signs/NO-366-30.svg" height="56"> 366 | 30 |
| Polen | <img src="images/signs/PL-B-43-20.svg" height="56"> <img src="images/signs/PL-B-43-30.svg" height="56"> <img src="images/signs/PL-B-43-40.svg" height="56"> B-43 | 20 · 30 · 40 |
| Slowenien | <img src="images/signs/SI-III-29-40.svg" height="56"> III-29 | 40 |

Codes von Ländern, die in mph beschildern (`GB:zone20`, auch USA und einige andere), werden
als mph gelesen (20 mph ≈ 32 km/h) und zeigen die Zahl, kein Zonenzeichen.

### Verkehrsberuhigte Bereiche je Land

`highway=living_street` ohne `maxspeed` bedeutet das Tempo des Landes dafür aus den
[Standardwerten](Standardwerte) und ist farbig wie ein getaggter Wert:

| Land | Tempo | Zeichen |
|---|---|---|
| Deutschland, Österreich, unbekanntes Land | Schrittgeschwindigkeit | 325.1 |
| Schweiz | 20 | 2.59.5 Begegnungszone |
| Frankreich | 20 | B52 zone de rencontre |
| Niederlande | 15 | Zahl |
| andere mit Wert in der Tabelle | dieser Wert | Zahl |

**Fahrradstraßen:** In Deutschland ist eine Fahrradstraße für andere Fahrzeuge
standardmäßig gesperrt, und es gilt 30 km/h.

| Tagging | Anzeige |
|---|---|
| ohne `maxspeed` | 244.1 grau (30 gilt implizit) |
| `maxspeed=30` | 244.1 farbig, allein |
| anderes Tempo | Tempo- oder Zonen-Zeichen mit 244.1 daneben (z. B. 20, oder 274.1-20 mit `zone:maxspeed=DE:20`) |
| für Fahrzeuge freigegeben (`vehicle`, `motor_vehicle` oder `motorcar` nicht `no`), ohne `maxspeed` | 244.1 grau, die Linie gilt als fehlend, der Tooltip sagt warum |

## Zusatzzeichen

Unter dem Schild erscheinen Bedingungen als Zusatzzeichen wie in echt.

| | Zeichen | Für |
|---|---|---|
| <img src="images/signs/1053-35.svg" width="60"> | 1053-35 | bei Nässe |
| <img src="images/signs/snow.svg" width="60"> | Sinnbild Schnee- oder Eisglätte | Schnee, Eis |
| <img src="images/signs/1053-33.svg" width="60"> | 1053-33 | 7,5 t |
| <img src="images/signs/1010-51.svg" width="60"> | 1010-51 | Lkw |
| <img src="images/signs/1010-57.svg" width="60"> | 1010-57 | Bus |
| <img src="images/signs/1010-59.svg" width="60"> | 1010-59 | Pkw mit Anhänger |
| <img src="images/signs/1012-50.svg" width="60"> | 1012-50 | Schule |

Andere Bedingungen bekommen eine Tafel im selben Stil mit Text aus der Bedingung, in der
Sprache aus den [Einstellungen](Einstellungen#arten-von-zusatzschildern), z. B.

| Bedingung | Deutsch | Englisch |
|---|---|---|
| `Mo-Fr 07:00-17:00` | ![](images/panel-time.svg) | ![](images/panel-time.svg) |
| `sunset-sunrise` | ![](images/panel-daytime.svg) | ![](images/panel-daytime-en.svg) |
| `PH` | ![](images/panel-holiday.svg) | ![](images/panel-holiday-en.svg) |

## Zusatzschilder

Neben dem Hauptschild, jeweils mit eigenen Zusatzzeichen:

- **Bedingte Limits** (`maxspeed:conditional` und für das gewählte Fahrzeug
  `maxspeed:<fahrzeug>:conditional`). Beide erscheinen zusammen. Welche Arten (Nässe,
  Schnee, Uhrzeiten, Gewicht …) gezeigt werden, lässt sich in den
  [Einstellungen](Einstellungen) wählen.
- **Wechselverkehrszeichen** (`maxspeed:variable`). Hauptschild und Linie zeigen `maxspeed`
  als üblichen Höchstwert. Das Zusatzschild ist ein dunkles Wechselverkehrszeichen mit den
  Gründen als Tafeln: `weather` → „Wetter“, `peak_traffic` → „Verkehrslage“,
  `school_zone` → 1012-50 …
- Bei **`maxspeed=none` mit `maxspeed:variable`** ist das Hauptschild die
  Richtgeschwindigkeit 130, und das Wechselverkehrszeichen zeigt Zeichen 282 (Ende
  sämtlicher Streckenverbote).

<img src="images/signs/282.svg" width="44" alt="Zeichen 282">

Eine Bedingung, die genau das gewählte Fahrzeug nennt (`maxspeed:conditional=60 @ (hgv)`),
ist kein Zusatzschild, sondern der Hauptwert dieses Fahrzeugs, siehe [Fahrzeuge](Fahrzeuge).

## Bildquellen

Alle Verkehrszeichen stammen von [Wikimedia Commons](https://commons.wikimedia.org/) und
sind mit svgo optimiert.

- **Deutsche Zeichen** („Zeichen …, StVO …“ und „Zusatzzeichen …“): amtliche Werke,
  gemeinfrei (§ 5 UrhG).
- **Zeichen anderer Länder:** nur Dateien, die auf Commons als gemeinfrei oder CC0
  gekennzeichnet sind. Die einzelnen Dateien mit Links stehen in der Tabelle unter
  [Signs → Image sources](Signs#image-sources).
