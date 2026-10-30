# Installieren

*English: [Installation](Installation)*

Die Erweiterung steht nicht im Chrome Web Store. Sie wird als entpackte Erweiterung geladen.

## Installieren

1. Die [neueste Version](https://github.com/WizoneDE/osm-maxspeed-colors/releases/latest)
   öffnen, *Source code (zip)* herunterladen und entpacken.
2. `chrome://extensions` öffnen und oben rechts den **Entwicklermodus** einschalten.
3. **Entpackte Erweiterung laden** und den entpackten Ordner wählen, den mit
   `manifest.json`. Unter Windows legt **Alle extrahieren** darin einen zweiten,
   gleichnamigen Ordner an; den inneren wählen, sonst meldet Chrome, die Manifest-Datei
   fehle.
4. [openstreetmap.org](https://www.openstreetmap.org) öffnen, **Bearbeiten** (iD) wählen
   und die Seite einmal neu laden.

Die Straßen sind jetzt gefärbt; das Erweiterungs-Icon öffnet die
[Einstellungen](Einstellungen).

## Aktualisieren

1. Die neue *Source code (zip)* herunterladen und über den alten Ordner entpacken (oder in
   einen neuen Ordner, den man stattdessen lädt).
2. In `chrome://extensions` auf der Karte der Erweiterung den Neu-laden-Pfeil klicken.
3. Den iD-Tab neu laden.

Die Einstellungen bleiben erhalten. Beim Update von 0.2.x oder älter bedeutet ein gespeichertes
Fahrzeug *Bus* den Linien- bzw. Stadtbus; der Reisebus ist jetzt ein eigener Typ (siehe
[Fahrzeuge](Fahrzeuge)).

## Voraussetzungen

- Google Chrome mit Manifest-V3-Erweiterungen.
- Der Editor iD auf `www.openstreetmap.org` oder `openstreetmap.org`. Andere Editoren
  (JOSM, Rapid, iD auf anderen Seiten) werden nicht unterstützt.

## Erste Schritte

- So weit hineinzoomen, bis iD die Straßen als wählbare Linien zeigt.
- Jede Straße bekommt eine Farbe nach ihrem Tempolimit, siehe
  [Farben und Linien](Farben-und-Linien). Rote Striche heißen: Für das gewählte Fahrzeug
  ist kein Limit getaggt.
- Die Maus über einem Schild zeigt, aus welchem Tag es stammt.
- Die Legende auf der Karte erklärt die Farben; sie lässt sich verschieben und einklappen.

Es wird nichts von einem Server geladen oder an einen geschickt. Die Erweiterung liest nur
die Tags, die iD schon gezeichnet hat, und verändert die Bearbeitung nicht.
