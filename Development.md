# Development

*Deutsch: [Entwicklung](Entwicklung)*

## How it works

iD keeps every way's tags on its SVG line on the map. The extension reads them there,
colours the lines and draws signs and the legend on top. No requests, no change to iD's
data.

| File | Purpose |
|---|---|
| `content.js` | Runs inside the iD page: reads the tags, colours roads, draws signs and legend. |
| `generated/` | Data written by the scripts in `dev/`, loaded just before `content.js`: sign artwork (`signs.js`) and country defaults (`default-speeds.js`). Not edited by hand. |
| `bridge.js` | Passes settings and shared tables from Chrome's storage to `content.js`. |
| `popup.html`, `popup.js` | The settings popup. |
| `settings.js` | Shared defaults, tables and the settings check, used by popup and bridge. |
| `_locales/` | Name and description in English and German. |
| `dev/test.js` | Tests for tag reading and line styles. |
| `dev/signs/`, `dev/build-signs.js` | Sign artwork and the script that writes it into `generated/signs.js`. |
| `dev/build-defaults.js` | Writes the country defaults into `generated/default-speeds.js` and checks the wiki for changes. |

`content.js` runs in the page world, where Chrome does not share variables with other
scripts; it therefore gets the tables from `settings.js` through `bridge.js`.

## Tests

```
node dev/test.js
```

## Sign artwork

The SVG files in `dev/signs/` come from Wikimedia Commons and are optimised with svgo.
After changing them:

```
node dev/build-signs.js
```

## Updating the country defaults (monthly)

The wiki page *Default speed limits* is edited often. Check once a month:

```
node dev/build-defaults.js --check
```

It compares the wiki revision stored in `generated/default-speeds.js` with the current one. If the wiki is
newer, generate the JSON with the parser of
[osm-legal-default-speeds](https://github.com/westnordost/osm-legal-default-speeds)
(`parser/main.py`, Python with `requests`, `beautifulsoup4`, `pycountry` and `lark`; the
package `lark-parser` from its `requirements.txt` no longer runs on current Python) and
write it into `generated/default-speeds.js`:

```
python parser/main.py legal_default_speeds.json
node dev/build-defaults.js legal_default_speeds.json
node dev/test.js
```

The ready-made JSON in that repository is only regenerated now and then and can be older
than the wiki.

## License

Code: [MIT](https://github.com/WizoneDE/osm-maxspeed-colors/blob/main/LICENSE). German
traffic signs: public domain (§ 5 UrhG), not covered by the MIT license. Country defaults:
OSM wiki contributors, [CC BY-SA 2.0](https://wiki.openstreetmap.org/wiki/Wiki_content_license).
