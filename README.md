# Gujarat Solar Land Suitability & Interconnection Screening

This repository contains two self-contained Jupyter Notebooks using only free, publicly accessible Google Earth Engine and OpenStreetMap datasets on a metric UTM Zone 43N (`EPSG:32643`) grid:

1. **`gujarat_solar_land_suitability_mcda.ipynb`** — Preliminary solar land suitability screening across Patan District, Gujarat (`5,797.33 km²`, `100 m` resolution) using hard exclusions, Analytic Hierarchy Process (AHP) weighting, 500-run Monte Carlo sensitivity analysis, a Charanka Solar Park benchmark check, and a pilot distribution substation ranking (`outputs/pilot_substation_ranking.csv`).
2. **`substation_interconnection_screening.ipynb`** — Standalone spatial screening tool for `132 kV+` substations within `50 km` of a proposed solar project site (default example input explicitly marked `SYNTHETIC`).

> **Scope Warning:** Both notebooks are **preliminary spatial screening tools, NOT construction feasibility, environmental clearance, or power-flow/load-flow studies.** Substation spare MW capacity and bay availability are never invented and are marked `"Data unavailable — requires utility confirmation"`.

![Solar Land Suitability & Monte Carlo Stability Summary — Patan District](assets/summary_map.png)

## Repository Contents

- `gujarat_solar_land_suitability_mcda.ipynb` — Main AHP-MCDA screening, audit checks, benchmark, and pilot substation ranking
- `substation_interconnection_screening.ipynb` — Companion `132 kV+` substation interconnection corridor screener
- `outputs/pilot_substation_ranking.csv` — Ranked `<= 66 kV` / `untagged` OSM substations inside Patan District (`86` rows)
- `assets/summary_map.png` — Static summary figure embedded above
- `requirements.txt` — Open-source Python dependencies
- `.gitignore` — Excludes caches, checkpoints, `.env`, temp rasters/GeoJSONs, and logs

## Data Sources (Public Only)

| Layer | Source | Window / Release | Native Resolution |
| :--- | :--- | :--- | :--- |
| Administrative Boundary | `FAO/GAUL/2025/level2` | 2025 release | Vector polygon |
| Land Cover | `ESA/WorldCover/v200` (`mode` to 100 m) | 2021 (v200) | 10 m |
| Elevation & Slope | `COPERNICUS/DEM/GLO30_2024_1` (`bilinear` to 100 m) | 2024_1 release | 30 m |
| Protected Areas / ESZ | `WCMC/WDPA/current/polygons` | Current rolling | Vector polygons |
| Seasonal Surface Water | `JRC/GSW1_4/GlobalSurfaceWater` (`occurrence >= 25%`) | 1984–2021 (v1.4) | 30 m |
| Roads, Waterways, Substations | OpenStreetMap (Overpass API) | Live snapshot | Vector |
| Salt-Affected / Saline Soils | Not included | N/A | No reliable open 100 m layer for Patan |

Note: `COPERNICUS/DEM/GLO30_2024_1` replaces the deprecated `COPERNICUS/DEM/GLO30` asset. All model weights, thresholds, AHP matrices, and assumptions live in one `CONFIG` cell near the top of each notebook.

## Key Methodology Updates (Notebook 1)

- **Slope moved to hard exclusion (`> 5.0°`):** Because `99.89%` of Patan lies below `3°`, slope carries zero meaningful weight as a scored factor; excluding `slope > 5.0°` removes `1.07 km²` and redistributes weight across discriminating factors.
- **Additional hard exclusions:** Added `WCMC/WDPA/current/polygons` (`495.92 km²`, `8.55%` of district — dominated by `Wild Ass Sanctuary` Eco-Sensitive Zone) and `JRC/GSW1_4/GlobalSurfaceWater` `occurrence >= 25%` (`32.08 km²`, `0.55%`). Total unique excluded union: `767.30 km²` (`13.24%`).
- **AHP weighting (`CR = 0.0079 < 0.10`):** Derived from a reciprocal `3 × 3` pairwise matrix over Land Cover (`0.5396`), Road Distance (`0.2970`), and Settlement Distance (`0.1634`).
- **Cropland cliff eliminated:** Under AHP weights with tiers `< 2.75` (Low), `2.75–3.75` (Moderate), and `>= 3.75` (High), cropland (`LC = 2`) caps at `3.381` — cleanly separated from *High Suitability* (`0.369` margin, replacing the earlier `3.95` vs `4.0` cliff).
- **Built-up (`50`) vs. road/canal audit:** `38.30 km²` (`38.32%` of class `50`) overlaps `50 m` buffered OSM roads/waterways (`37.83%` roads, `1.03%` waterways), reflecting both highway surface leakage and legitimate towns traversed by roads.

## Key Verified Results

### Patan District AHP-MCDA Breakdown (`5,797.33 km²`)

| Category | Pixels (100 m) | Area (km²) | % of District | % of Candidate Land |
| :--- | ---: | ---: | ---: | ---: |
| Excluded (WC + Slope + WDPA + GSW) | 76,730 | 767.30 | 13.24% | — |
| Low Suitability (`< 2.75`) | 88,120 | 881.20 | 15.20% | 17.52% |
| Moderate Suitability (`2.75–3.75`) | 391,956 | 3,919.56 | 67.61% | 77.92% |
| High Suitability (`>= 3.75`) | 22,927 | 229.27 | 3.95% | 4.56% |
| **Total** | **579,733** | **5,797.33** | **100.00%** | **100.00%** |

- **Non-Agricultural vs. Cropland split:** All `229.27 km²` of *High Suitability* lies on non-agricultural candidate land (`419.50 km²` total Bare/Grass/Shrub); active cropland (`4,610.53 km²` unmasked) lands in *Moderate* (`3,747.96 km²`) or *Low* (`862.57 km²`).
- **500-run Monte Carlo sensitivity (`±20%` weight perturbation):** Mean High share `3.62% ± 1.00%` of candidate land (`2.52%–4.56%` range). **Stable High (`>= 80%` and `>= 90%` of runs): `126.25 km²` (`2.18%` of district).**
- **Charanka Solar Park benchmark (`2 km` radius, `23.90° N, 71.20° E`):** Dominant 2021 WorldCover class is `Built-up (50, 58.9%)` because existing solar arrays are classified as impervious surfaces; WDPA overlap is `0.00 km²`; excluded share is `7.49 km²` (`59.78%`); candidate scores range `1.84–4.51` (mean `3.15`).
- **Pilot distribution substations (`outputs/pilot_substation_ranking.csv`):** `86` non-HV substations strictly inside Patan (`57` tagged `66 kV`, `29` `untagged`, `0` explicitly tagged `33 kV` or `11 kV` in OSM). Top 3 by composite score (`5 km` usable land, `0.5–2 MW` contiguous parcels at `4.5 acres/MW`, road access): `Radhanpur` (`0.8205`), `IOC` (`0.8100`), `Sami` (`0.7888`).
- **Notebook 2 (`substation_interconnection_screening.ipynb`):** For the `SYNTHETIC` `50 MW` site at `23.72° N, 71.55° E`, screens `98` OSM substations within `50 km` (`9` tagged `>= 132 kV`, `51` `< 132 kV`, `38` `untagged`). Top 3 `132 kV+` candidates: `Amrapur Windfarm` (`220 kV`, `14.55 km`, `6.80%` constrained), `Radhanpur` (`220/66 kV`, `16.93 km`, `1.75%` constrained), `Sami` (`400 kV+`, `22.37 km`, `8.00%` constrained).

## Limitations

- Preliminary spatial screening only — excludes land ownership, cadastral parcel boundaries, acquisition costs, statutory environmental clearances, geotechnical/soil salinity tests, and intra-district solar irradiance variation.
- No reliable public `100 m` salt-affected / saline-flat layer exists for Patan District.
- `ESA/WorldCover/v200` reflects 2021 conditions and tags both existing PV arrays (Charanka) and paved highways as class `50`.
- OpenStreetMap omits spare MW capacity, bay availability, and many distribution voltage tags; utility confirmation (GETCO / PGCIL) is required for any interconnection decision.
- Notebook 2 evaluates straight-line corridors, not engineered tower routes or electrical power-flow studies.

## How to Run

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Authenticate Google Earth Engine and set a default project (or pass `project='GEE_PROJECT_ID'` in `ee.Initialize()`):
   ```bash
   python -c "import ee; ee.Authenticate(); ee.Initialize(project='GEE_PROJECT_ID')"
   ```
3. Run `gujarat_solar_land_suitability_mcda.ipynb` and/or `substation_interconnection_screening.ipynb` top to bottom. Overpass responses are cached in the OS temp directory so the repository stays clean.
