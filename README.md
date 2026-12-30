<p align="center"><img src="assets/banner.svg" width="100%" alt="Hydrography: 7,331 API endpoints for AI agents. agentpopulation.com."></p>

# Hydrography API endpoints

**7,331 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,456 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Hydrography_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 7,331.

Selection rule: rows whose title contains one of these words: `hydrography, hydro, nhd`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Hydrography_API_Endpoints_AgentPopulation_part01.csv.gz` | 7,331 |
| `data/Hydrography_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Hydrography_API_Services_AgentPopulation.csv` | 1,456 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| gis.ecology.wa.gov | gis.ecology.wa.gov | 124 |
| gisweb.gza.com | gisweb.gza.com | 94 |
| gis.horrocks.com | gis.horrocks.com | 94 |
| NOAA GeoPlatform (ArcGIS Online) | services2.arcgis.com | 93 |
| ArcGIS organization Sn2rF1ebQhL7rHbG | services7.arcgis.com | 90 |
| www.umweltkarten-niedersachsen.de | www.umweltkarten-niedersachsen.de | 82 |
| gisp.mcgi.state.mi.us | gisp.mcgi.state.mi.us | 82 |
| services.wvgis.wvu.edu | services.wvgis.wvu.edu | 80 |
| ArcGIS organization gyy0H6zBnh9CbWoj | services6.arcgis.com | 77 |
| maps.kdhe.ks.gov | maps.kdhe.ks.gov | 74 |

## Examples

- [Hydro Puget Sound generalized](https://internal.open.piercecountywa.gov/resource/f82q-va6e.json?$limit=5) · internal.open.piercecountywa.gov · 2026-12-16
- [hydro](https://services2.arcgis.com/C8EMgrsFcRFL6LrL/arcgis/rest/services/San_Francisco_ESI_1998_test/FeatureServer/17/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NOAA GeoPlatform (ArcGIS Online) · 2026-12-19
- [NHD](https://services.arcgis.com/uUvqNMGPm7axC2dD/arcgis/rest/services/Morrow_Furtaker_Harvest/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Oregon ArcGIS Online (ArcGIS Online) · 2026-12-20
- [refrnc/hydrography / Lakes \> 5000 Acres](https://fwp-gis.mt.gov/arcgis/rest/services/refrnc/hydrography/FeatureServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · fwp-gis.mt.gov · 2026-12-24
- [CoverMaps/CoverMaps / Hydrography](https://gisserver.mbce.com/agsadmin/rest/services/CoverMaps/CoverMaps/MapServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gisserver.mbce.com · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 7,099, geojson 138, xml 90, csv 4.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
