# Einstellungen

*English: [Settings](Settings)*

Ein Klick auf das Icon der Erweiterung in der Chrome-Symbolleiste öffnet das Popup.
Änderungen gelten sofort in allen offenen iD-Tabs.

| Einstellung | Standard | Wirkung |
|---|---|---|
| Färbung | an | Straßen überhaupt färben. |
| Schilder | an | Tempo-Schilder auf die Straßen zeichnen. |
| Zusatzschilder (Nässe, Uhrzeit …) | an | Zusatzschilder für bedingte Limits und Wechselverkehrszeichen zeichnen. |
| Arten anzeigen | alle | Welche Arten von Zusatzschildern erscheinen (siehe unten). |
| Standardwerte des Landes (grau) | an | Graues Schild mit dem gesetzlichen Standardwert, wo `maxspeed` fehlt, siehe [Standardwerte](Standardwerte). |
| Legende auf der Karte | an | Den Legendenkasten zeigen. |
| Fahrzeug | PKW | Für welches Fahrzeug Farben und Schilder gelten, siehe [Fahrzeuge](Fahrzeuge). |
| Klasse | keine Filterung | Nur bei LKW: C1, C, CE, N2 oder N3. |
| Einheit | km/h | km/h oder mph; ändert die [Farbstufen](Farben-und-Linien). |
| Sprache | Deutsch | Deutsch oder Englisch für Popup, Legende und Tooltips. |

## Arten von Zusatzschildern

Die Tafel ist die, die die Legende für jede Art zeigt; dieselbe Tafel steht auf der Karte
unter den Schildern. Das Emoji ist nur das Symbol im Popup. Text-Tafeln folgen der
Spracheinstellung; hier gezeigt ist Deutsch.

| Tafel (Legende und Karte) | Popup | Art | Umfasst | Beispiel der Legende |
|---|---|---|---|---|
| ![](images/panel-wet.svg) | 💧 | Nässe | bei Nässe | `wet` |
| ![](images/panel-snow.svg) | 🌨️ | Schnee/Eis | bei Schnee oder Eis | `snow` |
| ![](images/panel-fog.svg) | 🌫️ | Nebel | bei Nebel | `fog` |
| ![](images/panel-daytime.svg) | 🌙 | Tageszeit | nachts, tagsüber, Sonnenauf- und -untergang | `sunset-sunrise` |
| ![](images/panel-time.svg) | 🕒 | Uhrzeit/Tage | Uhrzeiten, Wochentage, Zeiträume | `Mo-Fr 07:00-17:00` |
| ![](images/panel-school.svg) | 🏫 | Schulzeit | Schulzeiten | `school` |
| ![](images/panel-holiday.svg) | 🏖️ | Feiertage | Feiertage und Ferien | `PH` |
| ![](images/panel-season.svg) | 🍂 | Jahreszeit | Monate und Jahreszeiten | `Nov-Mar` |
| ![](images/panel-vehicle.svg) | ⚖️ | Fahrzeug | Gewicht, Länge, Anhänger … | `weight>7.5` |
| ![](images/panel-other.svg) | ❔ | Sonstige | jede andere Bedingung | – |

Text-Tafeln entstehen aus der Bedingung: Die Legende zeigt ein Beispiel je Art, die Karte
das, was am Weg getaggt ist. Tafeln mit amtlicher Grafik stehen unter
[Schilder](Schilder#zusatzzeichen).

## Legende

Die Legende auf der Karte zeigt Farbstufen, Linienmuster und das gewählte Fahrzeug (mit
LKW-Klasse). Sie lässt sich verschieben und einklappen; Position und eingeklappter Zustand
werden gemerkt.
