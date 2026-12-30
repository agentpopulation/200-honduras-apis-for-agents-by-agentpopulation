<p align="center"><img src="assets/banner.svg" width="100%" alt="Honduras: 200 API endpoints for AI agents. agentpopulation.com."></p>

# Honduras API endpoints

**200 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 13 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Honduras_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 200 rows; the `part` files hold all 200.

Selection rule: rows where `country` is `HN` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-19 and 2026-12-30 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Honduras_API_Endpoints_AgentPopulation_part01.csv.gz` | 200 |
| `data/Honduras_API_Endpoints_AgentPopulation_Sample.csv` | 200 |
| `data/Honduras_API_Services_AgentPopulation.csv` | 13 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization 55yGI6O3ERFwt3Le | services3.arcgis.com | 50 |
| City of Cloud Creek (ArcGIS Online) | services.arcgis.com | 48 |
| COPECO (ArcGIS Online) | services7.arcgis.com | 21 |
| CartografiaINE (ArcGIS Online) | services7.arcgis.com | 20 |
| ArcGIS organization IezsYs0CsN9xU9Rk | services3.arcgis.com | 14 |
| ArcGIS organization NXnEafJLSC6FL0Rv | services.arcgis.com | 13 |
| ArcGIS organization N6ACd7VxjnIsHptG | services6.arcgis.com | 10 |
| ArcGIS organization iK0DlPLAQwA4wQr1 | services5.arcgis.com | 8 |
| ArcGIS organization P8Cok4qAP1sTVE59 | services.arcgis.com | 6 |
| ArcGIS organization 7J7WB6yJX0pYke9q | services3.arcgis.com | 5 |

## Examples

- [USA 113th Congressional Districts](https://services.arcgis.com/e8gGAYmR5kxEFApE/arcgis/rest/services/Travel2015Final/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Cloud Creek (ArcGIS Online) · 2026-12-19
- [Cartografia CARGADA VIVIENDAS](https://services7.arcgis.com/ftQEQGt3uNPDIBH7/arcgis/rest/services/Cartografia_CARGADA_VIVIENDAS/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · CartografiaINE (ArcGIS Online) · 2026-12-20
- [saldos repeat](https://services7.arcgis.com/9VdBKpC9MKeAJ394/arcgis/rest/services/survey123_2cece7440fc842208165fa18d3348c06_results/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · COPECO (ArcGIS Online) · 2026-12-20
- [Mapa de dengue 2023 WFL1 (layer 0)](https://services3.arcgis.com/55yGI6O3ERFwt3Le/arcgis/rest/services/Mapa_de_dengue_2023_WFL1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 55yGI6O3ERFwt3Le · 2026-12-30
- [UNICEF Honduras (layer 0)](https://services3.arcgis.com/7J7WB6yJX0pYke9q/arcgis/rest/services/UNICEF_Honduras/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 7J7WB6yJX0pYke9q · 2026-12-30

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 200.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
