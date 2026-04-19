# Starfile Network — Free public-record APIs

A collection of free, no-auth, CORS-enabled JSON APIs for U.S. government public-record datasets. Refreshed weekly from the source agency. Public domain.

No API key. No rate limit. CORS-enabled. Use directly from browsers.

## APIs

| Dataset | Records | API Base | Source |
|---|--:|---|---|
| **Nursing Homes** | 14,703 | [starfile.org/api](https://starfile.org/api) | CMS Provider Data Catalog |
| **FAA Aircraft Registry** | 311,570 | [n-number.starfile.org/api](https://n-number.starfile.org/api) | FAA Aircraft Registry |
| **Harmonized Tariff Schedule** | 29,581 | [hts.starfile.org/api](https://hts.starfile.org/api) | USITC |
| **FDA Device Recalls** | 57,846 | [recalls.starfile.org/api](https://recalls.starfile.org/api) | openFDA |
| **FDA Drug Recalls** | 17,551 | [drug-recalls.starfile.org/api](https://drug-recalls.starfile.org/api) | openFDA |
| **CPSC Consumer Product Recalls** | 9,742 | [cpsc.starfile.org/api](https://cpsc.starfile.org/api) | saferproducts.gov |
| **Clinical Trials** | 581,105 | [trials.starfile.org/api](https://trials.starfile.org/api) | ClinicalTrials.gov v2 |
| **FDA Food Recalls** | 28,758 | [food-recalls.starfile.org/api](https://food-recalls.starfile.org/api) | openFDA |

## Quick examples

```bash
curl https://starfile.org/api/facility/015009
curl https://n-number.starfile.org/api/aircraft/N12345
curl https://hts.starfile.org/api/code/0101.30.00.00
curl https://drug-recalls.starfile.org/api/brand/tylenol
curl https://cpsc.starfile.org/api/manufacturer/bissell
curl https://trials.starfile.org/api/condition/pancreatic-cancer
curl "https://food-recalls.starfile.org/api/search?q=listeria"
```

## Endpoints

### Nursing Homes — `starfile.org/api`

| Method | Path | Description |
|---|---|---|
| GET | `/api/facility/:ccn` | Single facility by 6-digit CCN |
| GET | `/api/facility/:ccn/deficiencies` | Citation history for a facility |
| GET | `/api/state/:st` | All facilities in a state (2-letter code) |

### FAA N-Number Registry — `n-number.starfile.org/api`

| Method | Path | Description |
|---|---|---|
| GET | `/api/aircraft/:n_number` | Lookup by N-number (e.g. N12345) |
| GET | `/api/mode-s/:hex` | Lookup by Mode S / ADS-B hex code |
| GET | `/api/state/:st` | Aircraft registered in a state |

### Harmonized Tariff Schedule — `hts.starfile.org/api`

| Method | Path | Description |
|---|---|---|
| GET | `/api/code/:htsno` | Single HTS code |
| GET | `/api/chapter/:n` | All codes in chapter 01-99 |
| GET | `/api/search?q=...` | Full-text search |

### FDA Device Recalls — `recalls.starfile.org/api`

| Method | Path | Description |
|---|---|---|
| GET | `/api/recall/:id` | Single recall |
| GET | `/api/firm/:slug` | All recalls by a firm |
| GET | `/api/search?q=...` | Full-text search |

### FDA Drug Recalls — `drug-recalls.starfile.org/api`

| Method | Path | Description |
|---|---|---|
| GET | `/api/recall/:id` | Single recall |
| GET | `/api/brand/:slug` | All recalls for a brand |
| GET | `/api/generic/:slug` | All recalls for a generic drug |
| GET | `/api/search?q=...` | Full-text search |

### CPSC Consumer Product Recalls — `cpsc.starfile.org/api`

| Method | Path | Description |
|---|---|---|
| GET | `/api/recall/:num` | Single recall by number |
| GET | `/api/manufacturer/:slug` | All recalls for a manufacturer |
| GET | `/api/search?q=...` | Full-text search |

### Clinical Trials — `trials.starfile.org/api`

| Method | Path | Description |
|---|---|---|
| GET | `/api/trial/:nct_id` | Single trial by NCT ID |
| GET | `/api/condition/:slug` | All trials for a condition |
| GET | `/api/sponsor/:slug` | All trials by a sponsor |
| GET | `/api/search?q=...` | Full-text search |

### FDA Food Recalls — `food-recalls.starfile.org/api`

| Method | Path | Description |
|---|---|---|
| GET | `/api/recall/:id` | Single recall |
| GET | `/api/firm/:slug` | All recalls by a firm |
| GET | `/api/search?q=...` | Full-text search |

## Caching and terms

- All responses include `Cache-Control: public, s-maxage=86400, stale-while-revalidate=604800`.
- CORS: `Access-Control-Allow-Origin: *`.
- No authentication. No rate limit. **Please cache responses** — these APIs run on a single small VPS.
- Data is U.S. federal public-record (17 USC §105). Attribution appreciated but not required.
- No SLA. For production systems, fetch from the original agency.

## License

MIT (this README). Data is U.S. government public-domain.
