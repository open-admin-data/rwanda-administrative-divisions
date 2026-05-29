# Rwanda Administrative Divisions / Rwanda



## Overview

| Item | Details |
|------|---------|
| Province | 5 |
| District | 30 |
| Sector | 416 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-05-29 |
| Website | [openadmindata.org/rw](https://openadmindata.org/rw/) |
| API | [openadmindata.org/api/rw](https://openadmindata.org/api/rw/) |

## Browse by Province

| # | Province | Districts | Sectors | Link |
|---|----|----|----|------|
| 1 | Kigali City | 3 | 35 | [Browse](divisions/kigali-city/) |
| 2 | Southern Province | 8 | 101 | [Browse](divisions/southern-province/) |
| 3 | Western Province | 7 | 96 | [Browse](divisions/western-province/) |
| 4 | Northern Province | 5 | 89 | [Browse](divisions/northern-province/) |
| 5 | Eastern Province | 7 | 95 | [Browse](divisions/eastern-province/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-province.json](data/all-province.json) | JSON | All 5 province records |
| [all-district.json](data/all-district.json) | JSON | All 30 district records |
| [all-sector.json](data/all-sector.json) | JSON | All 416 sector records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-2 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-province.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['district']} districts")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-province.json", "utf-8"));
console.log(`Total: ${data.length} provinces`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=province, 2=district, 3=sector |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{province-slug}/
divisions/{province-slug}/{district-slug}/
```

Sectors are listed inline in each district's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-province links
- [Per-province data](docs/llms-full/) — Full data by province

## Citation

```
Rwanda Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/rwanda-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
