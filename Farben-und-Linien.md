# Farben und Linien

*English: [Colours and lines](Colours-and-Lines)*

Jede Straße wird nach ihrem Tempolimit für das im Popup gewählte [Fahrzeug](Fahrzeuge)
gefärbt. Das Linienmuster zeigt, *wie* das Limit gilt: immer, nur unter einer Bedingung,
als Richtgeschwindigkeit oder gar nicht.

## Farbstufen in km/h

Die Farbfamilie zeigt die Art der Straße auf einen Blick. Jede Stufe beginnt bei einem
real beschilderten Wert; 30 und 39 haben also dieselbe Farbe.

| | Tempo | Familie |
|---|---|---|
| ![](images/kmh-le5.svg) | ≤ 5 (Schrittgeschwindigkeit, `walk`, verkehrsberuhigter Bereich in Deutschland) | Rot |
| ![](images/kmh-6-29.svg) | 6–29 | Rot |
| ![](images/kmh-30-39.svg) | 30–39 | Rot |
| ![](images/kmh-40-49.svg) | 40–49 | Orange |
| ![](images/kmh-50-59.svg) | 50–59 | Orange |
| ![](images/kmh-60-69.svg) | 60–69 | Blau |
| ![](images/kmh-70-79.svg) | 70–79 | Blau |
| ![](images/kmh-80-89.svg) | 80–89 | Blau |
| ![](images/kmh-90-99.svg) | 90–99 | Blau |
| ![](images/kmh-100-109.svg) | 100–109 | Grün |
| ![](images/kmh-110-119.svg) | 110–119 | Grün |
| ![](images/kmh-120-129.svg) | 120–129 | Pink |
| ![](images/kmh-130plus.svg) | ab 130 | Lila |

Schrittgeschwindigkeit zählt als 5 km/h.

## Farbstufen in mph

Mit der Einheit mph gibt es eine Stufe je 5 mph. In den USA wird in 5-mph-Schritten bis 85
beschildert, in Großbritannien 20, 30, 40, 50, 60 und 70.

| | mph | | mph | | mph |
|---|---|---|---|---|---|
| ![](images/mph-le5.svg) | ≤ 5 | ![](images/mph-31-35.svg) | 31–35 | ![](images/mph-61-65.svg) | 61–65 |
| ![](images/mph-6-10.svg) | 6–10 | ![](images/mph-36-40.svg) | 36–40 | ![](images/mph-66-70.svg) | 66–70 |
| ![](images/mph-11-15.svg) | 11–15 | ![](images/mph-41-45.svg) | 41–45 | ![](images/mph-71-75.svg) | 71–75 |
| ![](images/mph-16-20.svg) | 16–20 | ![](images/mph-46-50.svg) | 46–50 | ![](images/mph-76-80.svg) | 76–80 |
| ![](images/mph-21-25.svg) | 21–25 | ![](images/mph-51-55.svg) | 51–55 | ![](images/mph-81-85.svg) | 81–85 |
| ![](images/mph-26-30.svg) | 26–30 | ![](images/mph-56-60.svg) | 56–60 | ![](images/mph-over85.svg) | über 85 |

## Linienmuster

| | Bedeutung |
|---|---|
| ![](images/kmh-50-59.svg) | Ein Limit, das immer gilt (Stufenfarbe, durchgehend). |
| ![](images/line-conditional.svg) | Lange Striche: nur ein bedingtes Limit (`maxspeed:conditional`), kein allgemeines. |
| ![](images/line-advisory.svg) | Gelbe Punkte auf der Stufenfarbe: Richtgeschwindigkeit. `maxspeed=none` mit `maxspeed:advisory`, sonst die Richtgeschwindigkeit 130. |
| ![](images/line-variable.svg) | Weiße Striche auf Blaugrau: Wechselverkehrszeichen ohne üblichen Höchstwert (`maxspeed:variable` allein oder das veraltete `maxspeed=signals`). |
| ![](images/line-missing.svg) | Rote Striche auf Weiß: **kein Limit für dieses Fahrzeug**. Das ist es, wonach man sucht. |
| ![](images/line-missing-restricted.svg) | Rote Striche auf Grau: kein Limit, aber beschränkte Zufahrt oder `highway=service`. Dort kann ein fehlendes Limit stimmen. |
| ![](images/line-nospeed.svg) | Feine weiße Striche: ein Weg, der normalerweise kein Tempolimit hat (siehe unten). |

„Beschränkte Zufahrt“ heißt: `access`, `vehicle`, `motor_vehicle` oder `motorcar` ist
`private`, `destination`, `no` oder ähnlich. `highway=service` wird genauso gezeichnet, weil
solche Wege nicht zum öffentlichen Straßennetz gehören und selten ein eigenes Limit brauchen.

## Wege ohne Tempolimit

Diese Wege werden zur feinen weißen Strichlinie, solange sie kein `maxspeed` tragen. Tragen
sie eins, wird es wie üblich gezeigt.

`highway=footway`, `path`, `cycleway`, `bridleway`, `steps`, `pedestrian`, `corridor`,
`track` sowie `service=parking_aisle` und `service=driveway`.

## Farbig oder grau: Nur explizite Tags zählen

**Farbig ist nur ein Tempo, das explizit getaggt ist**: eine Zahl, `none` oder `walk`, je
Richtung, Spur, Fahrzeug und Bedingung. Alles, was die Erweiterung nur ableiten kann,
bekommt ein **graues Schild**:

- implizite Codes wie `maxspeed=DE:urban`,
- `source:maxspeed`, `maxspeed:type` oder `zone:maxspeed` ohne `maxspeed`,
- eine Fahrradstraße ohne `maxspeed` (30 gilt implizit),
- die Richtgeschwindigkeit 130 bei `maxspeed=none` ohne `maxspeed:advisory`, außer auf
  Autobahnen,
- die [Standardwerte des Landes](Standardwerte).

Bei einem impliziten Wert behält die Linie ihre Stufenfarbe; nur das Schild ist grau. Wo
gar kein Wert da ist, bleibt die Linie „fehlt“, und ein graues Standardwert-Schild kann
zeigen, was das Gesetz vorsieht.

Zwei Fälle sind ohne Zahl farbig:

- **Verkehrsberuhigte Bereiche** (`highway=living_street`) bedeuten von sich aus das Tempo
  des Landes dafür und sind deshalb auch ohne `maxspeed` farbig: Schrittgeschwindigkeit
  („≤ 5“) in Deutschland und Österreich, 20 in der Schweiz und Frankreich, 15 in den
  Niederlanden. Siehe [Schilder](Schilder#verkehrsberuhigte-bereiche-je-land).
- **`maxspeed=none` auf Autobahnen** zeigt die Richtgeschwindigkeit 130 farbig. In
  Deutschland gilt sie von sich aus, ist an der Grenze beschildert und wird nicht je Straße
  getaggt.
