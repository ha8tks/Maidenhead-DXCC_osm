# Maidenhead-DXCC_osm — Maidenhead locator → DXCC entity

**Live demo:** <https://ha8tks.github.io/Maidenhead-DXCC_osm/demo/>

(Formerly `qra-osm`; the old address redirects here.)

Which DXCC entity (or entities) does a 2-, 4- or 6-character Maidenhead locator (field, square or cell) belong to?
This repository answers that for the whole world, for all **340 current DXCC entities**,
from OpenStreetMap boundaries clipped to the coastline.

| File | What it is |
|---|---|
| `data/qra_osm.bin` | world raster, run-length coded and compressed, **141 KB** — the fast lookup |
| `data/qra_osm.dat` | the same, one text line per DXCC (locator rectangles), 450 KB |
| `data/dxcc_names.tsv`, `data/dxcc_names.json` | DXCC code → entity name |
| `php/QraOsmLookup.php` | reader for `qra_osm.bin` (PHP 7.4+) |
| `php/lookup.php` | demo page / JSON service over the reader |
| `python/qra_osm.py` | reader for `qra_osm.bin` (Python 3, no dependencies) |
| `js/qra6rle.js` | reader for the browser / Node.js |
| `python/qra_dat.py`, `php/QraDat.php`, `js/qradat.js` | readers for the `.dat` file (Python, PHP, JavaScript) |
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

### Reading the .dat file instead

The same answers come from the text file `data/qra_osm.dat` (readers: `python/qra_dat.py`, `php/QraDat.php`,
`js/qradat.js`, identical in every repository). The file is read once (0.1–0.2 s) into rectangles of cells;
a lookup then takes a few microseconds. The `.bin` readers are faster to open and need less memory.

```python
from qra_dat import QraDat
q = QraDat('data/qra_osm.dat')
q.lookup('JN97KM')   # [239]
```

```php
require 'php/QraDat.php';
$q = new QraDat('data/qra_osm.dat');
$q->lookup('JN97KM');
```

```js
const q = await QraDat.load('data/qra_osm.dat');
q.lookup('JN97KM');
```

## How the lists were made

1. **Borders**: OpenStreetMap administrative boundary relations (countries, and for the DXCC entities that
   are parts of a country — islands, regions, Asiatic / European Russia, … — the relations of those parts).
2. **Coastline**: the borders are clipped with the OSM land polygons (osmdata.openstreetmap.de), so a cell
   of open sea inside a territorial-water border does not count.
3. **Cells**: a 6-character cell (2.5′ × 5′) belongs to an entity when any of 64 × 64 sample points of the
   cell lies on its land. Separate DXCC entities inside a country (e.g. Corsica, Sardinia, Hong Kong) are
   taken out of the parent; their border cells belong to both.
4. **Scarborough Reef (506)**: OpenStreetMap has no land there (only rocks); the outline of the reef
   (OSM `natural=reef`, the lagoon included) is used instead.

## qra_osm.bin format

Little endian. The world is 4320 × 4320 cells; `x` = column (longitude), `y` = row (latitude):

```
x = (L0-'A')*240 + D2*24 + (L4-'A')        locator L0 L1 D2 D3 L4 L5
y = (L1-'A')*240 + D3*24 + (L5-'A')
```

```
0   'QRA6RLE2'                      8 bytes
8   uint32 rows (4320), uint32 combos, uint32 K (rows per group, 64), uint32 groups
24  uint32 group_start[groups + 1]  relative to D = 24 + 4*(groups + 1)
D + group_start[g]:       group g (rows g*K .. g*K+K-1), raw deflate (zlib wbits -15)
D + group_start[groups]:  per combo id 1..combos: varint n, n × varint dxcc
```

A row is a list of segments (len, combo) covering x = 0..4319 west to east; combo 0 = no code.
Inside an inflated group:

```
first row:    varint nseg, nseg × (varint len, varint combo)
other rows:   varint 3 = the same as the row before; otherwise operations on the row before, ended by 4:
                0 n  copy the next n segments, each followed by a zigzag varint: how far its east end moved
                1 n  drop the next n segments
                2 n  n new segments: n × (varint len, varint combo)
```

Varints are LEB128 (7 bits per byte, high bit = more); zigzag: 0, -1, 1, -2, … = 0, 1, 2, 3, ….
A lookup inflates one group (a few KB) and walks its rows; the readers keep the decoded rows.
The readers also open the older `QRA6RLE1` files (rows not compressed).

## qra_osm.dat format

One line per DXCC (`#` = comment):

```
<dxcc>:[<block>, <block>, ...]
```

A block is one of:

* `NP` — a whole 2-character field; `JN86` — a whole 4-character square; `JN97XA` — one 6-character cell;
* `AA-RA`, `JN26-JN59` — a **rectangle** of whole fields / whole squares between its south-west and north-east
  corner (first character: longitude, second: latitude): `JN26-JN59` = JN26..JN29, JN36..JN39, JN46..JN49, JN56..JN59;
* `JN97[{AA-QX;RB-RX}]` — a square with its cells listed, as rectangles of the last two letters in the same way
  (`AA-QX` = columns A..Q, rows A..X), separated by `;`.

A cell on a border is listed in the line of every code it belongs to.

## License

* **Data** (`data/`): derived from OpenStreetMap, © OpenStreetMap contributors, available under the
  [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). If you use it, credit
  “© OpenStreetMap contributors”; a modified database you publish must stay under the ODbL.
* **Code** (`php/`, `python/`, `js/`, `demo/`): MIT, see `LICENSE`.

DXCC entity numbers are those of the ARRL DXCC list.

## Related

* [Maidenhead-DXCC_osm](https://github.com/ha8tks/Maidenhead-DXCC_osm) — locator → DXCC entity
* [Maidenhead-CQ_osm](https://github.com/ha8tks/Maidenhead-CQ_osm) — locator → CQ zone
* [Maidenhead-ITU_osm](https://github.com/ha8tks/Maidenhead-ITU_osm) — locator → ITU zone
* [Maidenhead_DXCC_CQ_ITU_6char](https://github.com/ha8tks/Maidenhead_DXCC_CQ_ITU_6char) — one demo page for all three
* [Maidenhead_DXCC_CQ_ITU_10char](https://github.com/ha8tks/Maidenhead_DXCC_CQ_ITU_10char) — the same for 8- and 10-character locators

Made by HA8TKS.
