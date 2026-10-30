# Installation

*Deutsch: [Installieren](Installieren)*

The extension is not in the Chrome Web Store. You load it as an unpacked extension.

## Install

1. Open the [latest release](https://github.com/WizoneDE/osm-maxspeed-colors/releases/latest)
   and download *Source code (zip)*. Unpack it.
2. Open `chrome://extensions` and switch on **Developer mode** (top right).
3. Click **Load unpacked** and choose the unpacked folder, the one that contains
   `manifest.json`. On Windows, **Extract All** creates a second folder of the same name
   inside the first; choose the inner one, or Chrome reports that the manifest file is
   missing.
4. Open [openstreetmap.org](https://www.openstreetmap.org), click **Edit** (iD) and reload
   the page once.

The roads are now coloured, and the toolbar icon opens the [settings](Settings).

## Update

1. Download the new *Source code (zip)* and unpack it over the old folder (or into a new
   folder that you load instead).
2. In `chrome://extensions`, click the reload arrow on the extension's card.
3. Reload the iD tab.

Your settings are kept. When updating from 0.2.x or older, a saved vehicle *Bus* means bus / city
bus; the coach is now a type of its own (see [Vehicles](Vehicles)).

## Requirements

- Google Chrome with Manifest V3 extensions.
- The iD editor on `www.openstreetmap.org` or `openstreetmap.org`. Other editors (JOSM,
  Rapid, the iD instances on other sites) are not supported.

## First steps

- Zoom in until iD shows the roads as lines you can select.
- Every road gets a colour by its speed limit, see [Colours and lines](Colours-and-Lines).
  Red dashes mean: no limit tagged for the selected vehicle.
- Hover over a sign to see which tag it comes from.
- The legend on the map explains the colours; drag it by its title or fold it.

Nothing is loaded from or sent to any server. The extension only reads the tags iD has
already drawn and does not change your edits.
