# Maidenhead-DXCC_osm — Maidenhead locator → DXCC entity

**Live demo:** <https://ha8tks.github.io/Maidenhead-DXCC_osm/demo/>

(Formerly `qra-osm`; the old address redirects here.)

Which DXCC entity (or entities) does a 2-, 4- or 6-character Maidenhead locator (field, square or cell) belong to?
This repository answers that for the whole world, for all **340 current DXCC entities**,
from OpenStreetMap boundaries clipped to the coastline.

| File | What it is |
|---|---|
| `data/qra_osm.bin` | world raster, run-length coded, **434 KB** — the fast lookup |
| `data/qra_osm.dat` | the same, one text line per DXCC (locator ranges), 453 KB |
| `data/dxcc_names.tsv`, `data/dxcc_names.json` | DXCC code → entity name |
| `lists/<dxcc>.txt` | the source lists: every 6-character cell of the entity, one per line |
| `php/QraOsmLookup.php` | reader for `qra_osm.bin` (PHP 7.4+) |
| `php/lookup.php` | demo page / JSON service over the reader |
| `python/qra_osm.py` | reader for `qra_osm.bin` (Python 3, no dependencies) |
| `js/qra6rle.js` | reader for the browser / Node.js |
| `demo/index.html` | demo page (HTML + JavaScript, no server code) |

Numbers: 6,478,670 land cells, 6,529,717 cell–entity memberships,
844 different entity combinations (border cells belong to every entity they touch).

## Usage

```python
from qra_osm import QraOsm
q = QraOsm('data/qra_osm.bin')
q.lookup('JN97KM')   # [239]       Hungary
q.lookup('KP00NH')   # [5, 224]    border cell: Aland Is. + Finland
q.lookup('JN18EU')   # [227]       France
q.lookup('IN50AA')   # []          sea
q.lookup('JN97')     # [239, 504]  a square on a border: Hungary + Slovakia
```

```php
require 'php/QraOsmLookup.php';
$q = new QraOsm\QraOsmLookup('data/qra_osm.bin');
$q->lookup('JN97KM');                            // [239]
QraOsm\QraOsmLookup::inEntity('JN97KM', '239');  // true
```

```js
const q = await Qra6Rle.load('data/qra_osm.bin');
q.lookup('JN97KM');   // [239]
```

2-character fields (`JN`) and 4-character squares (`JN97`) work too: the answer is every code the field or square
overlaps. 8- and 10-character locators: the first 6 characters count.
An empty result means sea, or a cell without any DXCC land.

## How the lists were made

1. **Borders**: OpenStreetMap administrative boundary relations (countries, and for the DXCC entities that
   are parts of a country — islands, regions, Asiatic / European Russia, … — the relations of those parts).
2. **Coastline**: the borders are clipped with the OSM land polygons (osmdata.openstreetmap.de), so a cell
   of open sea inside a territorial-water border does not count.
3. **Cells**: a 6-character cell (2.5′ × 5′) belongs to an entity when any of 64 × 64 sample points of the
   cell lies on its land. Separate DXCC entities inside a country (e.g. Corsica, Sardinia, Hong Kong) are
   taken out of the parent; their border cells belong to both.

## qra_osm.bin format

Little endian. The world is 4320 × 4320 cells; `x` = column (longitude), `y` = row (latitude):

```
x = (L0-'A')*240 + D2*24 + (L4-'A')        locator L0 L1 D2 D3 L4 L5
y = (L1-'A')*240 + D3*24 + (L5-'A')
```

```
0   'QRA6RLE1'                      8 bytes
8   uint32 rows (4320), uint32 combos, uint32 combo_offset, uint32 rows_offset
24  uint32 row_start[rows + 1]      relative to rows_offset
rows_offset:  per row: varint nruns, then nruns × (varint skip, varint len, varint combo)
              skip = empty cells before the run, counted from the end of the previous run
combo_offset: per combo id 1..combos: varint n, n × varint dxcc
```

Varints are LEB128 (7 bits per byte, high bit = more). A lookup reads one `row_start` pair and one row.

## qra_osm.dat format

One line per DXCC (`#` = comment):

```
<dxcc>:[<block>, <block>, ...]
```

A block is one of:

* `JN86` — a whole 4-character square; `JN97XA` — one 6-character cell;
* `JN86-JN89` — whole squares, counted as numbers: JN86, JN87, JN88, JN89. A run may go on into the next column:
  `CO71-CO99` = CO71…CO79, CO80…CO89, CO90…CO99; a whole 2-character field is `AA00-AA99`;
* `JN97[{AA-QX;RB-RX}]` — a square with its cells listed, separated by `;`: a single cell (`QX`) or the rectangle
  between two cells (`AA-QX` = columns A…Q, rows A…X; first letter: longitude, second: latitude);
* `JN86-JN89[{…}]` — the same cells in every square of the run.

A cell on a border is listed in the line of every code it belongs to. (The same format as the classic `qra.dat`.)

## License

* **Data** (`data/`, `lists/`): derived from OpenStreetMap, © OpenStreetMap contributors, available under the
  [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). If you use it, credit
  “© OpenStreetMap contributors”; a modified database you publish must stay under the ODbL.
* **Code** (`php/`, `python/`, `js/`, `demo/`): MIT, see `LICENSE`.

DXCC entity numbers are those of the ARRL DXCC list.

## Related

* [Maidenhead-DXCC_osm](https://github.com/ha8tks/Maidenhead-DXCC_osm) — locator → DXCC entity
* [Maidenhead-CQ_osm](https://github.com/ha8tks/Maidenhead-CQ_osm) — locator → CQ zone
* [Maidenhead-ITU_osm](https://github.com/ha8tks/Maidenhead-ITU_osm) — locator → ITU zone
* [Maidenhead_DXCC_CQ_ITU](https://github.com/ha8tks/Maidenhead_DXCC_CQ_ITU) — one demo page for all three

Made by HA8TKS.
