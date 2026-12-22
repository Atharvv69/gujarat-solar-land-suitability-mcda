# GIS-Based Land Suitability Assessment for Solar Energy Development in Gujarat

This repository contains a single self-contained Jupyter Notebook that performs a preliminary GIS-based solar land suitability screening across Patan District, Gujarat, India (`5,797.33 km²`). Using free, publicly accessible Earth Engine and OpenStreetMap datasets aligned to a common `100 m × 100 m` UTM Zone 43N (`EPSG:32643`) grid, it applies a hard land-cover exclusion mask followed by a transparent weighted overlay (MCDA) and a three-scenario weight sensitivity check. All tables, statistics, and static `matplotlib` maps are generated directly by executing the notebook.

## Data & Method

- **Study Area Boundary:** `FAO/GAUL/2025/level2` filtered to `GAUL1_NAME == 'Gujarat'` and `GAUL2_NAME == 'Patan'`, reprojected to `EPSG:32643`.
- **Land Cover:** `ESA/WorldCover/v200` (2021, 10 m) aggregated to 100 m via `mode` resampling (using seamless `2 × 4` Earth Engine tiles to stay within single-request limits and preserve categorical integrity).
- **Elevation & Slope:** `COPERNICUS/DEM/GLO30` (30 m) resampled to 100 m via `bilinear` resampling; slope in degrees computed via `numpy.gradient` (`dx = dy = 100 m`) on the unmasked extent before clipping.
- **Road Network:** OpenStreetMap major roads (`motorway`, `trunk`, `primary`, `secondary`, `tertiary`) retrieved via the Overpass API and clipped to the Patan District polygon (`1,108` segments, `2,530.32 km` total); Euclidean distance computed with `scipy.ndimage.distance_transform_edt`.
- **Settlements:** Derived from `ESA/WorldCover/v200` class `50` (Built-up) at 100 m resolution for wall-to-wall coverage, avoiding incomplete rural OSM settlement polygons; Euclidean distance computed with `scipy.ndimage.distance_transform_edt`.
- **Hard Exclusion Mask:** Removes WorldCover classes `10` (Tree cover), `50` (Built-up), `80` (Permanent water bodies), `90` (Herbaceous wetland), and `95` (Mangroves) prior to scoring.
- **Weighted Overlay Formula (`1–5` scale per factor):**
  `Suitability_Score = 0.35 * LC_Score + 0.30 * Slope_Score + 0.20 * Road_Score + 0.15 * Settlement_Score`
  - Land Cover (`0.35`): Bare/sparse (`60` = 5), Grassland (`30` = 4), Shrubland (`20` = 3), Cropland (`40` = 2)
  - Slope (`0.30`): `0–3°` (5), `3–6°` (4), `6–10°` (3), `10–15°` (2), `≥ 15°` (1)
  - Road Distance (`0.20`): `< 0.1 km` (2), `0.1–2 km` (5), `2–5 km` (4), `5–10 km` (3), `10–15 km` (2), `> 15 km` (1)
  - Settlement Distance (`0.15`): `< 0.5 km` (1), `0.5–1 km` (2), `1–3 km` (4), `3–8 km` (5), `> 8 km` (3)

## Key Results

### Baseline Suitability Breakdown (`5,797.33 km²` Rasterized District Area)

| Category | Pixels (100 m) | Area (km²) | % of District | % of Candidate Land |
| :--- | ---: | ---: | ---: | ---: |
| Excluded | 31,629 | 316.29 | 5.46% | — |
| Low Suitability (`< 3.0`) | 12,628 | 126.28 | 2.18% | 2.30% |
| Moderate Suitability (`3.0–4.0`) | 491,882 | 4,918.82 | 84.85% | 89.74% |
| High Suitability (`≥ 4.0`) | 43,594 | 435.94 | 7.52% | 7.95% |
| **Total** | **579,733** | **5,797.33** | **100.00%** | **100.00%** |

### Weight Sensitivity Check (`5,481.04 km²` Candidate Land)

| Scenario | Weights (LC / Slope / Road / Sett.) | Low (% of Cand.) | Moderate (% of Cand.) | High (% of Cand.) |
| :--- | :---: | ---: | ---: | ---: |
| Baseline | `0.35 / 0.30 / 0.20 / 0.15` | 2.30% | 89.74% | 7.95% |
| Terrain-Focused | `0.25 / 0.45 / 0.15 / 0.15` | 0.00% | 47.51% | 52.49% |
| Infrastructure-Focused | `0.25 / 0.20 / 0.35 / 0.20` | 2.76% | 48.89% | 48.35% |

Because `99.90%` of candidate land in Patan lies below `3°` slope and `82.52%` of the district is cropland (`LC = 2`), the `LC` weight determines whether flat farmland can reach the `≥ 4.0` threshold: under Baseline weights (`LC = 0.35`), a cropland pixel with perfect `5` scores on all other factors caps at `3.95`, keeping active farmland out of *High Suitability*; under both alternative schemes (`LC = 0.25`), the same pixel reaches `4.25`.

## Limitations

This notebook is a **preliminary geographical screening**, not a construction, permitting, or bankable feasibility study. It does not account for:

- Land ownership, cadastral parcel fragmentation, or acquisition cost.
- Statutory protected areas, wildlife sanctuaries, reserve forests, or eco-sensitive zones.
- Actual electrical grid infrastructure, substations, transmission lines, or injection capacity.
- Environmental clearances, monsoon flooding, soil salinity, geotechnical conditions, or water availability.
- Intra-district solar irradiance variation (treated as uniform within Patan District).
- Sub-100 m features smoothed by raster aggregation (narrow canals, village tracks, isolated farmsteads, recent builds), road clipping edge effects near district borders, and linear highway segments tagged as class `50` in WorldCover.
- Changes occurring after the 2021 `ESA/WorldCover/v200` snapshot (`COPERNICUS/DEM/GLO30` also emits an Earth Engine deprecation notice pointing to `COPERNICUS/DEM/GLO30_2024_1`).

## How to Run

Everything lives in `gujarat_solar_land_suitability_mcda.ipynb` — there are no separate `.py` scripts, web apps, or dashboards.

1. Install open-source Python dependencies:
   ```bash
   pip install earthengine-api geemap geopandas rasterio scipy numpy pandas matplotlib shapely requests jupyter
   ```
2. Authenticate Google Earth Engine and configure a default project (or pass `GEE_PROJECT_ID` to `ee.Initialize(project=...)` in Section 6 if no default project is stored in your credentials):
   ```bash
   python -c "import ee; ee.Authenticate(); ee.Initialize(project='GEE_PROJECT_ID')"
   ```
3. Open `gujarat_solar_land_suitability_mcda.ipynb` and run all cells from top to bottom. Downloaded OSM road vectors are cached only in the OS temporary directory so the repository stays clean.
