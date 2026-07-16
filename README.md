# Slope Unit based Landslide Data Matrix Generation

## Overview

This notebook builds a **per-Slope-Unit (SU) predictor data matrix** for landslide susceptibility modelling. It combines a landslide inventory with a set of raster and vector factor maps (DEM, slope, aspect, hillshade, land use, geology, soil type, distance to roads) and computes zonal statistics for each slope unit polygon. The output is a clean, ML-ready CSV (plus a matching shapefile) where each row is one slope unit and each column is a predictor variable.

## What it does

1. **Load base data**
   - Slope Units (`SlopeUnitsGeom.shp`) — the spatial units of analysis
   - Landslide inventory (`ls_hmaria_2017.shp`)
   - Contours and Buildings shapefiles (loaded, currently unused downstream)
   - Fixes invalid geometries in the landslide layer (`make_valid`) and reprojects layers to a common CRS

2. **Assign SU IDs**
   - Creates a `SU_ID` field if one doesn't already exist (from `cat` or a generated sequence)

3. **Landslide–SU association**
   - Computes landslide centroids and joins them to slope units (presence/count of landslides per SU) — *note: this step is currently commented out (Cell 6), so `count`/`presence` are produced downstream but the join logic that creates `LS_points`/`LS_centroids` needs to be re-enabled before running end-to-end*
   - Computes landslide **area** intersecting each SU via `gpd.overlay`

4. **Zonal statistics per slope unit** (via `rasterstats.zonal_stats`)
   - **DEM**: min, max, mean, relief (with a cleaning step to remove `-inf` values before computing stats)
   - **Slope**: mean, std
   - **Aspect**: majority class
   - **Hillshade**: mean, std
   - **Land use (LULC)**: majority class
   - **Geology**: majority class
   - **Soil type**: majority class
   - **Distance to roads**: mean, min, max
   - Each block reprojects the SU layer to match the raster's CRS before running stats

5. **Export outputs**
   - `Maria_output/M_landslide_centroids_with_SU.csv` — landslide centroids joined to SU
   - `Maria_output/M_SU_Area.csv` — landslide count/presence/area per SU
   - `Maria_output/M_SU_data_matrix.csv` — final combined predictor matrix (one row per SU), geometry stored as WKT
   - `Maria_output/M_SU_with_predictors.shp` — same data as a shapefile (with real geometry)

## Expected folder structure

Run the notebook from a working directory containing:

```
Factor_Maps(CleanedDataset)/
├── SlopeUnits/SlopeUnit_Geom/SlopeUnitsGeom.shp
├── LS_/LS_ALL/ls_hmaria_2017.shp
├── DEM_products/
│   ├── Elevation.tif
│   ├── Slope.tif
│   ├── Aspect_categorized.tif
│   ├── Hillshade.tif
│   └── Contours.shp
├── Buildings/Buildings.shp
├── LandUse/Landuse.tif
├── DistancetoRoad/distance_to_road.tif
├── Geology/Geology_classified.tif
└── SoilType/soiltype_classified.tif

Maria_output/        # must exist beforehand — outputs are written here
```

## Requirements

```
python >= 3.9
numpy
pandas
geopandas
rasterio
rasterstats
shapely
```

Install with:

```bash
pip install numpy pandas geopandas rasterio rasterstats shapely
```

## Output: final data matrix columns

| Column | Description |
|---|---|
| `SU_ID` | Slope unit identifier |
| `count` | Number of landslides in the SU |
| `presence` | 1 if any landslide present, else 0 |
| `area` | Landslide area within the SU |
| `dem_min`, `dem_max`, `dem_mean`, `relief` | Elevation statistics |
| `slope_mean`, `slope_std` | Slope statistics |
| `aspect_majority` | Dominant aspect class |
| `hillshade_mean`, `hillshade_std` | Hillshade statistics |
| `lulc_majority` | Dominant land use class |
| `geology_majority` | Dominant geology class |
| `soil_type_majority` | Dominant soil type class |
| `distance_to_roads_mean/min/max` | Distance-to-road statistics |
| `geometry_wkt` / `geometry` | SU geometry (WKT in CSV, native in shapefile) |

## Known issues / things to check before re-running

- **Cell 6 (landslide–SU join) is commented out**, but Cell 5 references `LS_points`, which is only ever created if that block is run. Uncomment/restore this cell (or point it at the intended variable name) before running the notebook top-to-bottom.
- **Cell 4** (initiation-zone extraction from top-% DEM elevation within each landslide polygon) is fully commented out and unused — remove it or wire it in if the initiation-zone feature is still needed.
- **Cell 20** checks for leftover `-inf` DEM values after cleaning — worth checking this output before trusting `dem_min`/`relief`.
- Some raster stats blocks reproject SU into a raster's CRS (e.g. `SU_aspect`, `SU_dist`) but then call `zonal_stats` on `SU_wgs` instead of the reprojected version — double check CRS alignment is actually correct for aspect, hillshade, landuse, geology, and soil type layers.
